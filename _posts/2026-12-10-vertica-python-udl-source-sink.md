---
layout: post
title: "Python UDL 實戰：source 得用 C++ 寫，parser 才是 Python 的主場（20 萬列 1.94 秒）"
date: 2026-12-10 05:00:00 +0800
categories: vertica udx
tags: [vertica, udx, udl, python, source, filter, parser, etl, json]
description: "在 v25.4.0-0 實測 Python UDL：vertica_sdk 只匯出 ParserFactory 與 FilterFactory，沒有 UDSource，Python 寫 source 會直接 AttributeError，source 只能 C++ 或 Java。用 C++ curl source + Python gzip filter + Python JSON parser 把 20 萬列（21.5 MB）從 HTTP 載進 Vertica，中位數 1.96 秒（10.2 萬列／秒），原生 CSV parser 只要 0.17 秒（快 11.2 倍）；gzip 解壓只多 73 ms（+3.9%）。另實測型別設定錯誤的 6 種訊息，以及 REJECTMAX 對 UDL 例外無效、必須自己回 StreamState.REJECT 才會逐列跳過。"
image: /assets/images/og/vertica-python-udl-source-sink-zh.png
faq:
  - q: "Python 可以寫 UDL 的 source 嗎？"
    a: "不行。25.4.0-0 的 vertica_sdk 只有 ParserFactory、FilterFactory、UDFilter、UDParser，沒有 UDSource 或 SourceFactory；實測 class HttpSource(vertica_sdk.UDSource) 會回 AttributeError: module 'vertica_sdk' has no attribute 'UDSource'，而用 Python library 建 CREATE SOURCE 會回 has no attribute 'HttpSourceFactory'。source 要用 C++ 或 Java，Python 只能寫 filter 與 parser。"
  - q: "Python UDL parser 載 20 萬列 JSON 要多久？"
    a: "本機實測 200,000 列、21.5 MB 的 JSON Lines，經 HTTP + Python parser 載入，三次中位數 1.89 秒；本機檔案 1.94 秒，約 10.3 萬列／秒、11 MB／秒。同一批資料轉成 CSV 給原生 parser 只要 0.17 秒（115 萬列／秒），Python parser 慢 11.2 倍。純 Python 解析同一份檔案只花 0.68 秒，其餘 1.27 秒是 fenced process 與資料搬移的成本。"
  - q: "COPY 遇到一行壞 JSON 會跳過那一列嗎？"
    a: "不會。parser 丟出例外時整個 COPY 以 ERROR 3399 失敗並 rollback，就算加了 REJECTMAX 10 與 REJECTED DATA 路徑，也不會產生 rejected 檔（實測連檔案都沒建立）。要逐列跳過必須在 Python 裡攔截例外並回傳 StreamState.REJECT(RejectedRecord(...))，而且回傳前要把同一批緩衝區剩下的行記下來，否則那些行會無聲消失——實測 5 行裡 1 行壞掉，天真的寫法只載入 1 行，保留待處理清單的寫法載入 4 行、拒絕 1 行。"
  - q: "把 gunzip 放進 UDL filter 會不會拖慢載入？"
    a: "幾乎不會。同一份 20 萬列資料，21.5 MB 明文走 HTTP 是 1.89 秒，換成 3.1 MB 的 gzip 再加一個 Python filter 解壓是 1.96 秒，只多 73 ms（+3.9%），但網路傳輸量少 6.8 倍。瓶頸在逐列的 Python 解析，不在解壓縮。"
---

<!--
AI Summary: 在 Vertica v25.4.0-0 單節點實測 Python UDL：SDK 只有 ParserFactory 與 FilterFactory，沒有 UDSource，Python source 會 AttributeError，source 必須用 C++（實測 curl source 載 20 萬列成功）。三階段管線（C++ HTTP source → Python gzip filter → Python JSON parser）載入 200,000 列 21.5 MB，中位數 1.96 秒、10.2 萬列／秒；同批 CSV 走原生 parser 0.17 秒，快 11.2 倍；gzip 解壓僅 +73 ms。另實測 6 種 StreamWriter 型別錯誤訊息、Decimal('NaN') 被存成 NULL、naive datetime 套用 session 時區、REJECTMAX 對 UDL 例外無效、StreamState.REJECT 需自行保留緩衝區才能續載，以及 udx_events 對 UDL 完全不記錄。
AI Keywords: vertica, udl, python, udx, udsource, parser, filter, gzip, copy, 25.4
-->
<!--more-->

## 結論先行

「用 Python 寫 UDL，把 API 的資料直接 COPY 進來」這句話在 Vertica 25.4 上只對一半，而且錯的那一半正好是你最想做的部分：

| 你可能以為 | 實測結果（v25.4.0-0） |
|---|---|
| Python 可以寫 source，自己抓 HTTP | **不行**。`vertica_sdk` 沒有 `UDSource`／`SourceFactory`，`AttributeError` |
| Python 可以寫 parser | 可以。20 萬列 JSON Lines 載入 **1.94 秒**（10.3 萬列／秒） |
| Python 可以寫 filter | 可以。gzip 解壓放進 filter，只多 **73 ms**（+3.9%） |
| 壞資料會被 `REJECTMAX` 跳過 | **不會**。整批 `ERROR 3399` rollback，`REJECTED DATA` 檔根本沒建立 |
| UDL 執行痕跡可以在 `udx_events` 查到 | **查不到**。載入前後都是 673 筆，最新一筆停在 2026-12-07 |
| Python parser 跟原生 parser 差不多快 | 差 **11.2 倍**。同批資料 CSV 走原生 parser 只要 0.17 秒 |

一句話總結：**source 是 C++／Java 的地盤，Python 的位置在 filter 與 parser；把 HTTP 抓取留在 C++，把「格式聽不懂」交給 Python，這個分工在 25.4 上是最省事的組合。**

這篇的每個數字都來自本機實跑：Vertica `v25.4.0-0`、單節點 `testdb`、測試 schema `article_lab_udl`（寫完已 `DROP SCHEMA ... CASCADE`，`v_catalog.schemata` 查不到）。

## 實測環境

| 項目 | 值 |
|---|---|
| 版本 | Vertica Analytic Database v25.4.0-0（Community Edition） |
| 節點 | 單節點 `v_testdb_node0001` |
| 內建 Python | `/opt/vertica/oss/python3/bin/python3` → Python 3.13.1 |
| UDL 執行模式 | fenced（`v_catalog.user_functions.is_fenced = t`，全部 UDL 函式都是） |
| 測試資料 | `orders`：200,000 列 JSON Lines，21,483,599 bytes（21.5 MB），另備同內容 CSV 與 gzip |
| 傳輸 | `python3 -m http.server` 綁 `127.0.0.1:8765`，curl 迴路傳輸 |
| 測試 schema | `article_lab_udl`（已清除） |

先確認版本與 Python，這兩件事不能猜，因為 UDx 的 API 跟著伺服器內嵌的 Python 走：

```sql
=> SELECT version();
 Vertica Analytic Database v25.4.0-0

=> SELECT node_name, node_state FROM v_catalog.nodes;
     node_name     | node_state
-------------------+------------
 v_testdb_node0001 | UP
```

```bash
$ /opt/vertica/oss/python3/bin/python3 --version
Python 3.13.1
```

有一個很容易踩到的前提：**`vertica_sdk` 不在檔案系統上，只存在於伺服器的 fenced process 裡**。用系統 Python 或 Vertica 自帶的 Python 直接 `import vertica_sdk`，兩邊都是 `ModuleNotFoundError`：

```bash
$ /opt/vertica/oss/python3/bin/python3 probe_sdk.py
python: 3.13.1
IMPORT FAILED: ModuleNotFoundError No module named 'vertica_sdk'

$ python3 probe_sdk.py
python: 3.14.9
IMPORT FAILED: ModuleNotFoundError No module named 'vertica_sdk'
```

意思是：你的 parser 沒辦法在本機單元測試，只能丟進資料庫、用 `CREATE LIBRARY` 觸發 import。這也是後面除錯會變慢的原因——每次改一行都要 `CREATE OR REPLACE LIBRARY`。

## 核心原理：UDL 是三段管線，語言支援不對稱

![UDL 三段管線：source 只能 C++／Java，filter 與 parser 可以用 Python，以及本次實測的 20 萬列、21.5 MB、1.96 秒]({{ '/assets/images/udl-pipeline-language-split.svg' | relative_url }}){: loading="lazy" }

COPY 的 UDL 分成三個可替換的階段：

- **UDSource**：決定位元組從哪裡來（檔案、HTTP、Kafka…）。一份 COPY 只能用一個 source，但一個 source 可以自己抓很多來源。
- **UDFilter**：位元組進、位元組出，可以串多個（先解壓、再轉編碼）。
- **UDParser**：位元組進、資料列出，一份 COPY 只有一個 parser，但可以用 chunker 平行解析（chunker 只有 C++）。

差別在語言。25.4 的 Python SDK 實際匯出的類別，是把一個會 `raise` 的 library 丟進 `CREATE LIBRARY`、從錯誤訊息裡讀出來的（`file=built-in`，模組是編譯進伺服器的）：

```
SDK_CLASSES=ArrayReader,ArrayWriter,BlockReader,BlockWriter,ColumnTypes,DFSFile,
DFSFileReader,DFSRootParentType,EncodedInputBuffer,FilterFactory,InputBuffer,
InputState,MultiPhaseTransformFunctionFactory,OrderedDict,OutputBuffer,ParamReader,
ParamWriter,ParentColCallback,ParserFactory,PartitionReader,PartitionWriter,
PerColumnParamReader,PlanContext,RawInputBuffer,RejectedRecord,RowReader,RowWriter,
ScalarFunction,ScalarFunctionFactory,ServerInterface,SessionParamWriterMap,
SizedColumnTypes,StreamState,StreamWriter,Strictness,TimeConst,TransformFunction,
TransformFunctionFactory,TransformFunctionPhase,UDFilter,UDParser,UDXFactory,
UDXObject,UDXType,VResources,VTranslator,VerticaType,Volatility,codecs,datetime,
decimal,inspect,math,sys,traceback
```

有 `ParserFactory`、`FilterFactory`、`UDParser`、`UDFilter`；**沒有** `SourceFactory`、`UDSource`、`UDSink`、`UDChunker`。所以：

| 階段 | C++ | Java | Python |
|---|---|---|---|
| Source | 有 | 有 | **沒有**（本文實測） |
| Filter | 有 | 有 | 有 |
| Parser | 有 | 有 | 有（無 chunker） |
| Sink | 25.4.0-0 無此類別 | 同左 | 同左 |

## Step-by-step：先證明 Python 不行，再證明 C++ 可以

### 1. Python 寫 source：兩個階段都失敗

先照「Python 什麼都能寫」的直覺寫一個 source：

```python
import vertica_sdk

class HttpSource(vertica_sdk.UDSource):
    def process(self, srvInterface, output_buffer):
        return vertica_sdk.StreamState.DONE

class HttpSourceFactory(vertica_sdk.SourceFactory):
    def prepareUDSources(self, srvInterface, planCtxt):
        return [HttpSource()]
```

```sql
=> CREATE LIBRARY article_lab_udl.pysrc AS '/tmp/opencode/udl/py_source.py' LANGUAGE 'Python';
ROLLBACK 3399:  Failure in UDx RPC call InvokeGetLibraryInfo() ...
AttributeError: module 'vertica_sdk' has no attribute 'UDSource'
```

連 import 都過不了。改用一個「看起來有 factory」的 Python 檔案硬建 source，錯誤換一個位置：

```sql
=> CREATE SOURCE article_lab_udl.py_http AS LANGUAGE 'Python'
   NAME 'HttpSourceFactory' LIBRARY article_lab_udl.jsonlib;
ROLLBACK 3399: ...
AttributeError: module 'jsonlib_...' has no attribute 'HttpSourceFactory'
```

結論很硬：**Python 這條路沒有 source，也沒有 sink**。要抓 HTTP 就得寫 C++（或 Java），這是本機環境唯一能跑出 `COPY ... WITH SOURCE` 的方式。

### 2. C++ source：用 curl 把 HTTP 串進管線

C++ source 的骨架只有四個方法：`setup()` 開連線、`process()` 填 `DataBuffer`、`destroy()` 收尾、`getUri()` 回報來源。重點是 `process()` 的回傳值：填滿緩衝區回 `OUTPUT_NEEDED`，來源讀完回 `DONE`。

```cpp
virtual StreamState process(ServerInterface &srvInterface, DataBuffer &output) {
    size_t space = output.size - output.offset;
    if (space == 0) return OUTPUT_NEEDED;
    size_t n = fread(output.buf + output.offset, 1, space, pipe);
    output.offset += n;
    if (n == 0 && feof(pipe)) return DONE;
    if (isCanceled()) return DONE;
    return OUTPUT_NEEDED;
}

virtual void setup(ServerInterface &srvInterface) {
    // env -u LD_LIBRARY_PATH：UDx 行程繼承 Vertica 的 lib，OpenSSL 比系統 libcurl 舊
    cmd = "umask 022; env -u LD_LIBRARY_PATH /usr/bin/curl -sS -f --max-time 300";
    cmd += " -- '" + url + "' 2>/tmp/udl_curl.log";
    pipe = popen(cmd.c_str(), "r");
}
```

編譯、載入、建立 source，然後從 SQL 端觸發：

```bash
$ g++ -shared -fPIC -o HttpCurlSource.so HttpCurlSource.cpp -I/opt/vertica/sdk/include
/opt/vertica/sdk/include/BuildAssertions.h:78:10: warning: #warning "Vertica builds using
GCC v14.0 or above were not tested. You're on your own!" [-Wcpp]
```

用 g++ 15.2.0 編得過，只有一行「GCC 14 以上未經測試」的警告（`-lvertica-sdk` 這種寫法反而會失敗：`/usr/bin/ld: cannot find -lvertica-sdk`，符號是載入時由伺服器解析，不需要連結）。接著載入、建立 source，再從 SQL 端觸發：

```sql
=> CREATE LIBRARY article_lab_udl.udl_http_cpp AS '/tmp/opencode/udl_lab/cpp/HttpCurlSource.so';
=> CREATE SOURCE article_lab_udl.http_source AS LANGUAGE 'C++'
   NAME 'HttpCurlSourceFactory' LIBRARY article_lab_udl.udl_http_cpp;

=> COPY article_lab_udl.t_http_1
   WITH SOURCE article_lab_udl.http_source(url='http://127.0.0.1:8765/orders.json')
   PARSER article_lab_udl.json_line(default_channel='http');
 Rows Loaded
-------------
      200000
```

200,000 列全部到位，`sum(amount) = 99901273.01`，與本機檔案版本一字不差。失敗時也有明確訊號，把 URL 換成不存在的路徑：

```
ERROR 3399:  Failure in UDx RPC call InvokeDestroyUDL(): Error calling destroyUDL()
in User Defined Object [http_source] at [HttpCurlSource.cpp:58], error code: 0,
message: curl failed (status 5632) for [http://127.0.0.1:8765/nope.json]
```

`5632` 是 curl 離開碼 22（HTTP 4xx/5xx）左移 8 位，因為 `pclose()` 回的是 wait status。這行訊息比 `COPY ... FROM 'http://...'` 的「檔案不存在」有用得多。

### 3. COPY 的語法比想像中挑食

UDL 的 clause 順序不是直覺，實測四種寫法只有一種成立：

```sql
-- ERROR 4856: Syntax error at or near "SOURCE"
COPY t FROM SOURCE http_source(url='...') PARSER json_line(...);

-- ERROR 4856: Syntax error at or near "PARSER"
COPY t FROM 'f.json.gz' FILTER gzip_in() PARSER json_line(...);

-- ERROR 4856: Syntax error at or near "FILTER"
COPY t FROM 'f.json.gz' WITH FILTER gzip_in() PARSER json_line(...);

-- OK
COPY t WITH SOURCE http_source(url='...') PARSER json_line(default_channel='http');

-- OK（filter 一定要有括號）
COPY t FROM '/tmp/f.json.gz'
  WITH FILTER article_lab_udl.gzip_in() PARSER article_lab_udl.json_line(default_channel='direct');

-- OK（source + filter + parser，filter 不重複 WITH）
COPY t WITH SOURCE article_lab_udl.http_source(url='.../orders.json.gz')
  FILTER article_lab_udl.gzip_in() PARSER article_lab_udl.json_line(default_channel='http');
```

兩個小陷阱：`WITH FILTER` 少了 `()` 會回 `ERROR 4856`（我一開始就是這樣撞牆），而 source 之後接 filter 時**不能**再寫一次 `WITH`。

### 4. Python filter：gzip 解壓 30 行內解決

API 回傳 gzip 是常態，這件事交給 filter 比在 shell 先 `zcat` 再餵 `COPY FROM STDIN` 乾淨，因為整個流程還是同一個 COPY、同一個交易邊界。

```python
import zlib
import vertica_sdk

class GzipFilter(vertica_sdk.UDFilter):
    def __init__(self):
        super().__init__()
        self.d = zlib.decompressobj(16 + zlib.MAX_WBITS)   # 16+ = gzip header

    def process(self, srvInterface, input_buffer, input_state, output_buffer):
        data = input_buffer.read()
        if data:
            out = self.d.decompress(data)
            if out:
                output_buffer.write(out)
        if input_state == vertica_sdk.InputState.END_OF_FILE:
            tail = self.d.flush()
            if tail:
                output_buffer.write(tail)
            return vertica_sdk.StreamState.DONE
        return vertica_sdk.StreamState.INPUT_NEEDED
```

注意參數順序：25.4.0-0 的 Python filter 實際簽章是 `process(self, srvInterface, input_buffer, input_state, output_buffer)`，**`input_state` 在 output buffer 之前**。照文件寫成 `(input, output, state)` 會得到：

```
AttributeError: 'int' object has no attribute 'write'
```

這個錯誤很誤導——`int` 就是 `InputState`，只是位置被放到你以為是 buffer 的參數上。

### 5. Python parser：JSON Lines 轉欄位

parser 要實作兩件事：`getParserReturnType()` 宣告輸出欄位，`process()` 把位元組寫成列。`StreamWriter` 每個欄位都要明確設定（包含 `setNull`），否則 `next()` 會擋：

```python
class JsonLineParser(vertica_sdk.UDParser):
    def __init__(self, default_channel):
        super().__init__()
        self.default_channel = default_channel
        self.leftover = ""

    def process(self, srvInterface, input_buffer, input_state, writer):
        input_buffer.setEncoding("utf-8")
        buf = self.leftover + (input_buffer.read() or "")
        lines = buf.split("\n")
        self.leftover = lines[-1]                 # 最後一行可能被截斷
        for line in lines[:-1]:
            self._emit(line, writer)
        if input_state == vertica_sdk.InputState.END_OF_FILE:
            if self.leftover.strip():
                self._emit(self.leftover, writer)
            self.leftover = ""
            return vertica_sdk.StreamState.DONE
        return vertica_sdk.StreamState.INPUT_NEEDED

    def _emit(self, line, writer):
        if not line.strip():
            return
        o = json.loads(line)
        writer.setInt(0, int(o["id"]))
        writer.setInt(1, int(o["cust"]))
        writer.setString(2, o["cc"])
        writer.setNumeric(3, Decimal(o["amt"]))    # 一定要 Decimal，字串會炸
        writer.setTimestampTz(4, datetime.fromisoformat(o["ts"]))
        writer.setString(5, o.get("ch") or self.default_channel)
        writer.next()
```

`getParserReturnType()` 決定了 `setString` 的位元組上限，這不是裝飾：

```python
def getParserReturnType(self, srvInterface, perColumnParamReader, planCtxt,
                        argTypes, returnType):
    returnType.addInt("order_id")
    returnType.addInt("customer_id")
    returnType.addVarchar(2, "country")
    returnType.addNumeric(10, 2, "amount")
    returnType.addTimestampTz("ordered_at")
    returnType.addVarchar(16, "channel")
```

參數則由 `getParameterType()` 宣告，`prepare()` 用 `srvInterface.getParamReader()` 讀。沒給參數就用預設值，這在實測裡是 `default_channel='unknown'`。

## 效能：三段管線的實測帳

同一批 200,000 列，每種路徑各跑三次，取中位數（`\timing on` 的 `All rows formatted`）：

| 路徑 | 傳輸量 | 三次實測（ms） | 中位數 | 換算 |
|---|---|---|---|---|
| 本機檔案 + Python parser | 21.5 MB | 1,851.7 / 2,017.9 / 1,942.7 | **1,942.7 ms** | 10.3 萬列／秒 |
| HTTP + Python parser | 21.5 MB | 1,915.7 / 1,886.1 / 1,809.8 | **1,886.1 ms** | 10.6 萬列／秒 |
| HTTP + gzip + Python filter + parser | 3.1 MB | 1,997.9 / 1,959.3 / 1,863.9 | **1,959.3 ms** | 10.2 萬列／秒 |
| 本機檔案 + 原生 CSV parser | 11 MB | 175.6 / 156.6 / 173.6 | **173.6 ms** | 115 萬列／秒 |

三個可以直接拿去做決策的結論：

1. **HTTP 不是瓶頸。** 本機檔案 1,942.7 ms、HTTP 1,886.1 ms，差在雜訊內。21.5 MB 走 loopback curl 只花 36 ms（`curl -w` 實測 `time_total=0.036`），真正的成本在逐列 Python。
2. **gzip 幾乎免費。** 網路量從 21.5 MB 降到 3.1 MB（6.8 倍），代價是 +73 ms（+3.9%）。跨機房或走外網時這個交換一定划算。
3. **Python parser 比原生慢 11.2 倍。** 1,942.7 / 173.6 = 11.19。所以 UDL 不是「用 Python 寫就比較潮」，而是「原生 parser 聽不懂這個格式時才拿出來用」。

時間花在哪裡也可以量化。把同一份檔案用伺服器內建的 Python 跑一次純解析（`json.loads` + 欄位轉型，不含 Vertica）：

```bash
$ /opt/vertica/oss/python3/bin/python3 bench_parse.py
lines 200000
parse_only_rows 200000 seconds 0.676 us_per_row 3.38
```

0.676 秒 ÷ 1.9427 秒 = **34.8%**。也就是說，端到端 9.71 µs／列裡，只有 3.38 µs 是你在 `process()` 寫的邏輯，其餘 6.33 µs（65%）是 fenced process 的跨行程呼叫、緩衝區複製與 `StreamWriter` 編碼。**要優化 UDL，先減少「每列幾次 writer 呼叫」，而不是把 `json.loads` 換成更快的套件。**

儲存端倒是沒什麼好抱怨的：200,000 列進表後 `used_bytes` 是 2,560,783（2.56 MB），相對 21.5 MB 的文字是 8.4 倍壓縮。

## 型別對應：六個錯誤訊息，一個沉默的坑

`StreamWriter` 不是寬容的介面。以下每一條都是實跑輸出（同一個 parser，只改一個 mode）：

| 寫法 | 結果 |
|---|---|
| `setString(0, "123")` 寫進 INT 欄 | `ERROR 325: Incorrect use of setter in processPartition for [0] column` |
| `setString(2, "TWN")` 寫進 `VARCHAR(2)` | `ERROR 325: Tried to copy a 3-byte string to 2-byte VString object; VString is too small` |
| `setNumeric(3, "12.34")`（字串） | `AttributeError: 'str' object has no attribute 'is_nan'` |
| `setNull(0)` 打在 `NOT NULL` 欄 | `RuntimeError: Cannot set NOT NULL field to NULL` |
| 少寫一欄就 `next()` | `RuntimeError: Column 1 of current row has not been written` |
| `setNull(5)` 打在可為 NULL 的欄 | 正常，載入 1 列 |

兩個「不報錯」的坑更值得記：

- **naive datetime 直接吃下去。** `setTimestampTz(4, datetime(2026,12,1,0,0,0))`（沒有 tzinfo）不報錯，寫入後查出來是 `2026-12-01 00:00:00+08`——伺服器用 **session 時區**補上了 offset。如果你的 API 回的是「當地時間」而 session 是 UTC，整批時間會平移 8 小時，而且沒有任何警告。
- **`Decimal('NaN')` 變成 NULL。** 5 列測試資料中 1 列寫 NaN，載入後 `count(amount) = 4`；NaN 沒有變成錯誤，也沒有變成 NaN，就是 NULL。對帳時這種「憑空少一筆」最難查。

另外一個常見誤解：Vertica 的 `INT` 是 64 位元。`setInt(0, 2**40)` 不會溢位，實測存進去就是 `1099511627776`。真正會擋的是字串長度與 setter 型別。

## 錯誤處理：`REJECTMAX` 對 UDL 例外無效

這是本篇最實用的部分。準備一份 5 行的檔案，第 2 行的 `amt` 是壞的（`{"amt":BROKEN}`），其餘 4 行正常。

**天真做法：讓例外往上丟。** 整個 COPY 失敗：

```
ERROR 3399:  Failure in UDx RPC call InvokeProcessUDL(): Error calling processUDL()
in User Defined Object [json_line] ...
json.decoder.JSONDecodeError: Expecting value: line 1 column 34 (char 33)
```

加上 `REJECTMAX 10 REJECTED DATA '/tmp/udl_rejected.txt' EXCEPTIONS '/tmp/udl_exceptions.txt'` 完全沒用——錯誤一樣，而且**兩個檔案都沒被建立**。`REJECTMAX` 是給原生 parser 的列的容忍度，不是給 Python 例外的。

**正確做法：自己回 `StreamState.REJECT`。** 25.4 的 API 是「帶一個 `RejectedRecord` 進去」，不是回一個常數：

```python
except Exception as e:
    rec = vertica_sdk.RejectedRecord(
        "%s: %s" % (type(e).__name__, e), line, "orders_bad.json")
    return vertica_sdk.StreamState.REJECT(rec)
```

`RejectedRecord` 只吃 **3 個**參數（reason、資料、檔名）；多給會回 `TypeError: __init__() takes exactly 4 positional arguments`。成功後 COPY 回報與檔案內容：

```
 Rows Loaded
-------------
           4
```

```
$ cat /tmp/udl_exc5.txt
COPY: Input record 2 has been rejected (JSONDecodeError: Expecting value: line 1 column 34 (char 33)).  Please see /tmp/udl_rej5.txt, record 1 for the rejected record.
COPY: Loaded 4 rows, rejected 1 rows.
```

**還有一個更陰的版本。** 如果直接在 `process()` 裡回 `REJECT`、沒有保留同一批緩衝區剩下的行，那些行會無聲消失：

| 寫法 | 5 行（1 行壞）的結果 |
|---|---|
| 直接 `return REJECT`，不保留待處理清單 | 載入 **1** 列、拒絕 1 列（第 3–5 行消失，無錯誤） |
| 保留 `self.pending`，下次 `process()` 續吐 | 載入 **4** 列、拒絕 1 列（正確） |

原因是 `REJECT` 會中斷當前 `process()` 呼叫，剩下的緩衝區內容不會自動重播。所以正確的 parser 長這樣：把切好的行放進 `self.pending`，一次吐一行，遇錯就 pop 掉那一行並回 `REJECT`，下次進來先從 `self.pending` 繼續。

最後一個維運細節：`REJECTED DATA` 的路徑必須**資料庫行程可寫**。寫在只有你本人能寫的目錄會得到：

```
ERROR 2016:  COPY: Could not open rejected data file [/tmp/opencode/udl/rejected.txt]
for writing: Permission denied
```

改成 `/tmp/udl_rejected.txt` 就過了。這跟 `COPY FROM '/path'` 必須讓 dbadmin 讀得到是同一個道理。

## 可觀測性：UDL 幾乎不留痕跡

這一點和預期差最多。原本想用 `v_monitor.udx_events` 佐證 parser 真的跑了，結果：

```sql
=> SELECT count(*) AS n, max(report_time) AS latest FROM v_monitor.udx_events;
  n  |           latest
-----+----------------------------
 673 | 2026-12-07 05:06:33.092768+08
```

在跑了十幾次 20 萬列載入、filter 與 parser 之後，筆數仍是 **673**，最新一筆停在三天前。`v_monitor.load_streams` 對檔案與 URL 的 COPY 也是 0 列（那張表是給 continuous load 用的）。

所以 UDL 出事時你手上只有三樣東西：COPY 的回傳（Rows Loaded／ERROR）、`EXCEPTIONS` 檔、以及自己寫進 log 的訊息。要監控就自己加：在 parser 的 `destroy()` 裡把處理列數寫到檔案，或載入後用 `SELECT count(*)` 對帳。**不要指望 catalog 幫你記。**

## 常見錯誤與反模式

1. **以為 Python 能寫 source。** `AttributeError: module 'vertica_sdk' has no attribute 'UDSource'`。source／sink 請直接排 C++ 或 Java 的工作項。
2. **照文件寫 filter 的參數順序。** 25.4.0-0 是 `(srv, input, input_state, output)`，寫成 `(srv, input, output, state)` 會得到 `'int' object has no attribute 'write'`。
3. **`WITH FILTER` 忘了括號。** `ERROR 4856: Syntax error at or near "PARSER"`——錯誤指向 PARSER，但問題在 filter 少了 `()`。
4. **改完 `.py` 卻沒重建 library。** `CREATE LIBRARY` 是把檔案複製進 catalog（錯誤訊息裡的 `.../Libraries/<hash>/jsonlib_<hash>.py` 就是副本），一定要 `CREATE OR REPLACE LIBRARY` 才會生效。
5. **以為 `REJECTMAX` 會救 UDL。** 不會，連 rejected 檔都不產生；要自己 `StreamState.REJECT`。
6. **parser 參數打錯字。** `PARSER json_line(defualt_channel='typo')` 只回 `WARNING 4320`，然後**照樣載入**（用預設值）。錯字不會讓任務失敗，只會讓資料安靜地少一欄。
7. **把「當地時間」字串直接 `fromisoformat` 丟給 `setTimestampTz`。** 沒有 tzinfo 就用 session 時區補，跨時區的來源一定錯。
8. **拿 Python parser 去載原生 parser 就能吃的格式。** CSV 的差距是 11.2 倍，沒有理由用 Python。

## 風險與建議

**現在就能做（唯讀、低風險）**

- 盤點現有 UDL：`SELECT function_name, procedure_type, is_fenced FROM v_catalog.user_functions WHERE procedure_type IS NOT NULL ORDER BY 2, 1;`，先分清哪些是 source（C++／Java）、哪些是 filter／parser（可能有 Python）。
- 檢查 parser 的 `getParserReturnType()` 與目標表欄位寬度是否一致。`VARCHAR(2)` 收到 3 bytes 是硬錯誤，不是截斷。
- 對每一個 Python UDL 補上「載入後對帳」查詢（列數 + 關鍵欄位 `sum`），因為 `udx_events` 不會幫你記。
- 檢查 `REJECTED DATA` 路徑的權限：用 `COPY` 實際觸發一次，確認檔案真的產生了，而不是只看到 `ERROR 2016`。

**需要變更（要窗口、要核准）**

- 新增 C++ source 需要編譯環境（本機有 `g++ 15.2.0` 與 `/opt/vertica/sdk/include`），而且 `.so` 要放到所有節點。本文只驗證單節點。
- 把 HTTP 抓取搬進 source 等於讓資料庫行程擁有外部網路權限，這是安全審查項；憑證不要寫在 COPY 參數裡（會進 catalog 與 query 記錄），用外部檔案或環境變數。
- 多節點環境要另外設計分工：source 預設只在 initiator 讀，要靠 `plan()` 指定 `setTargetNodes()` 或實作 apportioned load。**本文沒有測多節點分工**，單節點無法驗證。
- parser 的 `REJECT` 續載邏輯屬於自訂程式碼，改動前要有回歸測試（本文的 5 行案例可以當最小測試集）。

## 參考資料

- Vertica 25.4「User-defined load (UDL)」——三階段分工與語言支援（Source 標示 C++／Java，Filter 與 Parser 含 Python）：<https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/>
- Vertica 25.4「UDSource class」——`setup` / `process` / `destroy` / `getUri` 與 `OUTPUT_NEEDED`：<https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/user-defined-source/udsource-class/>
- Vertica 25.4「UDFilter class」——`process()` 與 `StreamState` 回傳值：<https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/user-defined-filter/udfilter-class/>
- Vertica 25.4「COPY」——`WITH SOURCE`／`WITH FILTER`／`PARSER` 的語法位置（本文實測的 clause 順序以此為準）：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/>
- Vertica 25.4「CREATE SOURCE」——`LANGUAGE` 可選值與 FENCED 預設：<https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-function-statements/create-source/>
