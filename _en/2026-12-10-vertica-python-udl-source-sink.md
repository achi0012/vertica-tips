---
layout: post_en
title: "Advanced Python UDx: The Source Has to Be C++, and That Is Where the Parser Wins"
date: 2026-12-10 05:00:00 +0800
categories: vertica udx
tags: [vertica, udx, udl, python, source, filter, parser, etl, json]
description: "Measured on v25.4.0-0: the Python SDK exports ParserFactory and FilterFactory but no UDSource, so a Python source fails with AttributeError and sources must be C++ or Java. A C++ curl source plus a Python gzip filter and a Python JSON parser loaded 200,000 rows (21.5 MB) over HTTP in a median 1.96 s (102k rows/s); the native CSV parser did the same rows in 0.17 s, 11.2x faster, while gzip inflation added only 73 ms (3.9%). The article also captures six StreamWriter type errors, why REJECTMAX is ignored for UDL exceptions, and how a naive StreamState.REJECT silently drops the rest of the buffer."
image: /assets/images/og/vertica-python-udl-source-sink-en.png
faq:
  - q: "Can you write a UDL source in Python?"
    a: "No. On 25.4.0-0 the vertica_sdk module exports ParserFactory, FilterFactory, UDFilter and UDParser, but no UDSource or SourceFactory; class HttpSource(vertica_sdk.UDSource) fails with AttributeError: module 'vertica_sdk' has no attribute 'UDSource', and CREATE SOURCE against a Python library fails with has no attribute 'HttpSourceFactory'. Sources are C++ or Java only; Python is limited to filters and parsers."
  - q: "How fast is a Python UDL parser on 200,000 rows?"
    a: "For 200,000 JSON Lines rows (21.5 MB) loaded over HTTP with a Python parser, the median of three runs was 1.89 s, about 106,000 rows/s. From a local file it was 1.94 s. The same rows as CSV through the native parser took 0.17 s (1.15 million rows/s), so the Python parser is 11.2x slower. Pure Python parsing of the same file takes 0.68 s, so the other 1.27 s is fenced-process and data-movement overhead."
  - q: "Does COPY skip a bad JSON line?"
    a: "No. When the parser raises, the whole COPY fails with ERROR 3399 and rolls back; adding REJECTMAX 10 and a REJECTED DATA path changes nothing and creates no files at all. To skip row by row you must catch the exception in Python and return StreamState.REJECT with a RejectedRecord, and you must also keep the unprocessed remainder of the buffer: in a 5-row file with one bad row, the naive version loaded 1 row and the version that keeps a pending list loaded 4 and rejected 1."
  - q: "Does gunzip inside a UDL filter slow the load down?"
    a: "Barely. The same 200,000 rows took 1.89 s as 21.5 MB of plain text over HTTP and 1.96 s as 3.1 MB of gzip with a Python filter inflating it: 73 ms more (3.9%) while moving 6.8x fewer bytes. The bottleneck is per-row Python parsing, not decompression."
---

<!--more-->

## The short answer

"Write a UDL in Python and COPY an API response straight into Vertica" is only half true on 25.4, and the wrong half is the part you actually wanted:

| What you might assume | What the measurement shows (v25.4.0-0) |
|---|---|
| Python can implement a source and fetch HTTP itself | **No.** `vertica_sdk` has no `UDSource` / `SourceFactory`; `AttributeError` |
| Python can implement a parser | Yes. 200,000 JSON Lines rows loaded in **1.94 s** (103k rows/s) |
| Python can implement a filter | Yes. gzip inflation in a filter costs **73 ms** (3.9%) |
| `REJECTMAX` skips bad rows | **No.** The whole COPY fails with `ERROR 3399`; no `REJECTED DATA` file is even created |
| UDL runs show up in `udx_events` | **They do not.** 673 rows before and after; newest row is from 2026-12-07 |
| A Python parser is roughly as fast as the native one | **11.2x slower.** The same rows as CSV through the native parser take 0.17 s |

In one line: **sources belong to C++ and Java, Python's place is the filter and the parser. Keep the HTTP fetch in C++, hand the "no native parser understands this format" problem to Python, and the split is the cheapest thing you can build on 25.4.**

Every number here comes from a local run: Vertica `v25.4.0-0`, single node `testdb`, lab schema `article_lab_udl` (dropped with `DROP SCHEMA ... CASCADE` afterwards; `v_catalog.schemata` no longer lists it).

## Environment

| Item | Value |
|---|---|
| Version | Vertica Analytic Database v25.4.0-0 (Community Edition) |
| Node | Single node `v_testdb_node0001` |
| Embedded Python | `/opt/vertica/oss/python3/bin/python3` → Python 3.13.1 |
| UDL execution mode | fenced (`v_catalog.user_functions.is_fenced = t` for every UDL function) |
| Test data | `orders`: 200,000 JSON Lines rows, 21,483,599 bytes (21.5 MB), plus a CSV and a gzip copy |
| Transport | `python3 -m http.server` bound to `127.0.0.1:8765`, fetched with curl |
| Lab schema | `article_lab_udl` (removed) |

Confirm the version and the Python build first; UDx behaviour follows the Python embedded in the server, not the one on your PATH:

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

One prerequisite is easy to miss: **`vertica_sdk` is not on the filesystem.** It exists only inside the server's fenced process. Importing it from the system Python or from Vertica's own Python both fail:

```bash
$ /opt/vertica/oss/python3/bin/python3 probe_sdk.py
python: 3.13.1
IMPORT FAILED: ModuleNotFoundError No module named 'vertica_sdk'

$ python3 probe_sdk.py
python: 3.14.9
IMPORT FAILED: ModuleNotFoundError No module named 'vertica_sdk'
```

Which means you cannot unit-test a parser locally. The only way to import it is `CREATE LIBRARY` inside the database, and that is why debugging is slow: every one-line change needs `CREATE OR REPLACE LIBRARY`.

## How it works: three stages, asymmetric language support

![The three-stage UDL pipeline: source is C++/Java only, filter and parser can be Python, with the measured 200,000 rows, 21.5 MB and 1.96 s]({{ '/assets/images/udl-pipeline-language-split.svg' | relative_url }}){: loading="lazy" }

COPY splits the load into three replaceable stages:

- **UDSource**: decides where the bytes come from (a file, HTTP, Kafka...). One COPY can use only one source, but that source can read many inputs.
- **UDFilter**: bytes in, bytes out; several can be chained (inflate, then transcode).
- **UDParser**: bytes in, rows out; one parser per COPY, optionally parallelised by a chunker (C++ only).

The difference is the language. The class list below was measured by loading a library whose module body raises, and reading the traceback back out of `CREATE LIBRARY` (`file=built-in`: the module is compiled into the server):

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

There is `ParserFactory`, `FilterFactory`, `UDParser`, `UDFilter`; there is **no** `SourceFactory`, `UDSource`, `UDSink` or `UDChunker`. So:

| Stage | C++ | Java | Python |
|---|---|---|---|
| Source | yes | yes | **no** (measured below) |
| Filter | yes | yes | yes |
| Parser | yes | yes | yes (no chunker) |
| Sink | no such class in 25.4.0-0 | same | same |

## Step by step: prove Python cannot, then prove C++ can

### 1. A Python source fails in two different places

Write the source the way the "Python can do anything" instinct suggests:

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

It does not even import. Point `CREATE SOURCE` at an existing Python library with a factory name and the failure moves:

```sql
=> CREATE SOURCE article_lab_udl.py_http AS LANGUAGE 'Python'
   NAME 'HttpSourceFactory' LIBRARY article_lab_udl.jsonlib;
ROLLBACK 3399: ...
AttributeError: module 'jsonlib_...' has no attribute 'HttpSourceFactory'
```

That is conclusive: **no source and no sink in Python.** Fetching HTTP from inside a load means writing C++ (or Java), and that is the only way to produce a working `COPY ... WITH SOURCE` on this machine.

### 2. A C++ source: pipe curl into the load

The skeleton is four methods: `setup()` opens the connection, `process()` fills a `DataBuffer`, `destroy()` closes it, `getUri()` reports the source. The important part is the return value: `OUTPUT_NEEDED` when the buffer is full, `DONE` when the input is exhausted.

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
    // env -u LD_LIBRARY_PATH: the UDx process inherits Vertica's lib directory,
    // whose OpenSSL is older than the system libcurl's.
    cmd = "umask 022; env -u LD_LIBRARY_PATH /usr/bin/curl -sS -f --max-time 300";
    cmd += " -- '" + url + "' 2>/tmp/udl_curl.log";
    pipe = popen(cmd.c_str(), "r");
}
```

Compile, load, create the source, then drive it from SQL:

```bash
$ g++ -shared -fPIC -o HttpCurlSource.so HttpCurlSource.cpp -I/opt/vertica/sdk/include
/opt/vertica/sdk/include/BuildAssertions.h:78:10: warning: #warning "Vertica builds using
GCC v14.0 or above were not tested. You're on your own!" [-Wcpp]
```

g++ 15.2.0 builds it with nothing but that "GCC 14 and above are untested" warning. Note that `-lvertica-sdk` does **not** work (`/usr/bin/ld: cannot find -lvertica-sdk`); symbols are resolved by the server at load time, so no link is needed.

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

All 200,000 rows arrive, and `sum(amount) = 99901273.01` matches the local-file load exactly. Failures are equally explicit — point the URL at a missing path:

```
ERROR 3399:  Failure in UDx RPC call InvokeDestroyUDL(): Error calling destroyUDL()
in User Defined Object [http_source] at [HttpCurlSource.cpp:58], error code: 0,
message: curl failed (status 5632) for [http://127.0.0.1:8765/nope.json]
```

`5632` is curl exit code 22 (HTTP 4xx/5xx) shifted left by 8, because `pclose()` returns a wait status. That line is far more useful than the "file not found" you get from `COPY ... FROM 'http://...'`.

### 3. The COPY syntax is pickier than it looks

The clause order is not intuitive. Four variants, one of which parses:

```sql
-- ERROR 4856: Syntax error at or near "SOURCE"
COPY t FROM SOURCE http_source(url='...') PARSER json_line(...);

-- ERROR 4856: Syntax error at or near "PARSER"
COPY t FROM 'f.json.gz' FILTER gzip_in() PARSER json_line(...);

-- ERROR 4856: Syntax error at or near "FILTER"
COPY t FROM 'f.json.gz' WITH FILTER gzip_in() PARSER json_line(...);

-- OK
COPY t WITH SOURCE http_source(url='...') PARSER json_line(default_channel='http');

-- OK (the filter needs parentheses)
COPY t FROM '/tmp/f.json.gz'
  WITH FILTER article_lab_udl.gzip_in() PARSER article_lab_udl.json_line(default_channel='direct');

-- OK (source + filter + parser; the filter does not repeat WITH)
COPY t WITH SOURCE article_lab_udl.http_source(url='.../orders.json.gz')
  FILTER article_lab_udl.gzip_in() PARSER article_lab_udl.json_line(default_channel='http');
```

Two small traps: `WITH FILTER` without `()` returns `ERROR 4856` (my first attempt), and when a filter follows a source you must **not** write `WITH` a second time.

### 4. A Python filter: gzip inflation in 30 lines

APIs return gzip by default, and a filter handles it more cleanly than `zcat | COPY FROM STDIN`, because the whole load stays one COPY with one transaction boundary.

```python
import zlib
import vertica_sdk

class GzipFilter(vertica_sdk.UDFilter):
    def __init__(self):
        super().__init__()
        self.d = zlib.decompressobj(16 + zlib.MAX_WBITS)   # 16+ selects the gzip header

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

Mind the argument order: the actual Python filter signature on 25.4.0-0 is `process(self, srvInterface, input_buffer, input_state, output_buffer)` — **`input_state` comes before the output buffer**. Writing it as the docs suggest (`input, output, state`) produces:

```
AttributeError: 'int' object has no attribute 'write'
```

That error is thoroughly misleading: the `int` *is* `InputState`, sitting in the parameter slot you assumed was the buffer.

### 5. A Python parser: JSON Lines into columns

A parser implements two things: `getParserReturnType()` declares the output columns, `process()` turns bytes into rows. Every column must be set explicitly (including `setNull`), otherwise `next()` refuses:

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
        self.leftover = lines[-1]                 # the last line may be truncated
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
        writer.setNumeric(3, Decimal(o["amt"]))    # Decimal, not str
        writer.setTimestampTz(4, datetime.fromisoformat(o["ts"]))
        writer.setString(5, o.get("ch") or self.default_channel)
        writer.next()
```

`getParserReturnType()` sets the byte width `setString` may write into. It is not decoration:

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

Parameters are declared in `getParameterType()` and read in `prepare()` through `srvInterface.getParamReader()`. Omit them and the defaults apply — in the measurement, `default_channel='unknown'`.

## Performance: the three-stage bill

The same 200,000 rows, three runs per path, median of the `All rows formatted` timing under `\timing on`:

| Path | Bytes moved | Three runs (ms) | Median | Rate |
|---|---|---|---|---|
| Local file + Python parser | 21.5 MB | 1,851.7 / 2,017.9 / 1,942.7 | **1,942.7 ms** | 103k rows/s |
| HTTP + Python parser | 21.5 MB | 1,915.7 / 1,886.1 / 1,809.8 | **1,886.1 ms** | 106k rows/s |
| HTTP + gzip + Python filter + parser | 3.1 MB | 1,997.9 / 1,959.3 / 1,863.9 | **1,959.3 ms** | 102k rows/s |
| Local file + native CSV parser | 11 MB | 175.6 / 156.6 / 173.6 | **173.6 ms** | 1.15M rows/s |

Three conclusions you can act on:

1. **HTTP is not the bottleneck.** 1,942.7 ms from a local file versus 1,886.1 ms over HTTP is noise. Moving 21.5 MB over loopback curl took 36 ms (`curl -w` reported `time_total=0.036`); the real cost is per-row Python.
2. **gzip is nearly free.** Network volume drops from 21.5 MB to 3.1 MB (6.8x) for 73 ms (+3.9%). Across racks or over the internet that trade is always worth it.
3. **A Python parser is 11.2x slower than the native one.** 1,942.7 / 173.6 = 11.19. A UDL is not "cooler because it is Python"; it is what you reach for when no native parser understands the format.

Where the time goes is also measurable. Parsing the same file with the server's own Python (just `json.loads` plus type conversion, no Vertica):

```bash
$ /opt/vertica/oss/python3/bin/python3 bench_parse.py
lines 200000
parse_only_rows 200000 seconds 0.676 us_per_row 3.38
```

0.676 s ÷ 1.9427 s = **34.8%**. Of the 9.71 µs per row end to end, only 3.38 µs is the logic you write in `process()`; the other 6.33 µs (65%) is fenced-process calls, buffer copies and `StreamWriter` encoding. **To speed up a UDL, cut the number of writer calls per row, not the cost of `json.loads`.**

Storage, at least, behaves: 200,000 rows occupy 2,560,783 bytes (2.56 MB) — 8.4x smaller than the 21.5 MB of text that produced them.

## Type mapping: six error messages and one silent trap

`StreamWriter` is not forgiving. Each line below is real output from the same parser with one mode changed:

| Call | Result |
|---|---|
| `setString(0, "123")` into an INT column | `ERROR 325: Incorrect use of setter in processPartition for [0] column` |
| `setString(2, "TWN")` into `VARCHAR(2)` | `ERROR 325: Tried to copy a 3-byte string to 2-byte VString object; VString is too small` |
| `setNumeric(3, "12.34")` (a string) | `AttributeError: 'str' object has no attribute 'is_nan'` |
| `setNull(0)` on a `NOT NULL` column | `RuntimeError: Cannot set NOT NULL field to NULL` |
| `next()` with one column unwritten | `RuntimeError: Column 1 of current row has not been written` |
| `setNull(5)` on a nullable column | Fine, one row loaded |

Two traps are worse because they do not raise:

- **A naive datetime is accepted.** `setTimestampTz(4, datetime(2026,12,1,0,0,0))` with no tzinfo stores `2026-12-01 00:00:00+08` — the server filled the offset in from the **session time zone**. If your API returns local time and the session runs in UTC, every timestamp shifts by eight hours with no warning at all.
- **`Decimal('NaN')` becomes NULL.** One of five test rows wrote NaN; afterwards `count(amount) = 4`. No error, no NaN — just a row that quietly lost its amount, which is the hardest kind of discrepancy to find during reconciliation.

One more common misconception: Vertica's `INT` is 64-bit. `setInt(0, 2**40)` stores `1099511627776` without complaint. What actually fails is setter type and string width.

## Error handling: `REJECTMAX` does not apply to UDL exceptions

This is the most practical section. Take a five-row file whose second row has a broken `amt` (`{"amt":BROKEN}`), the other four fine.

**Naive approach: let the exception escape.** The whole COPY dies:

```
ERROR 3399:  Failure in UDx RPC call InvokeProcessUDL(): Error calling processUDL()
in User Defined Object [json_line] ...
json.decoder.JSONDecodeError: Expecting value: line 1 column 34 (char 33)
```

Adding `REJECTMAX 10 REJECTED DATA '/tmp/udl_rejected.txt' EXCEPTIONS '/tmp/udl_exceptions.txt'` changes nothing: same error, and **neither file is created**. `REJECTMAX` is a row tolerance for native parsers, not for Python exceptions.

**Correct approach: return `StreamState.REJECT` yourself.** On 25.4 the API takes a `RejectedRecord`; it is not a bare constant:

```python
except Exception as e:
    rec = vertica_sdk.RejectedRecord(
        "%s: %s" % (type(e).__name__, e), line, "orders_bad.json")
    return vertica_sdk.StreamState.REJECT(rec)
```

`RejectedRecord` takes **three** arguments (reason, data, filename); passing more returns `TypeError: __init__() takes exactly 4 positional arguments`. When it works, COPY reports and the files explain:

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

**There is a nastier variant.** Returning `REJECT` inside `process()` without preserving the rest of the buffer loses those rows silently:

| Implementation | Result on 5 rows, 1 bad |
|---|---|
| `return REJECT` with no pending queue | **1** row loaded, 1 rejected (rows 3–5 vanish, no error) |
| Keep `self.pending`, resume in the next `process()` | **4** rows loaded, 1 rejected (correct) |

The reason is that `REJECT` aborts the current `process()` call and the remainder of the buffer is not replayed. A correct parser splits the chunk into `self.pending`, emits one row at a time, pops the bad row and returns `REJECT`, then continues from `self.pending` on the next call.

One last operational detail: the `REJECTED DATA` path must be writable **by the database process**. A directory only you can write gives:

```
ERROR 2016:  COPY: Could not open rejected data file [/tmp/opencode/udl/rejected.txt]
for writing: Permission denied
```

Writing to `/tmp/udl_rejected.txt` works. This is the same constraint as `COPY FROM '/path'` needing dbadmin read access.

## Observability: UDL leaves almost no trace

This was the biggest surprise. I expected `v_monitor.udx_events` to prove the parser ran:

```sql
=> SELECT count(*) AS n, max(report_time) AS latest FROM v_monitor.udx_events;
  n  |           latest
-----+----------------------------
 673 | 2026-12-07 05:06:33.092768+08
```

After a dozen 200,000-row loads plus filter and parser invocations, the count is still **673**, and the newest row is three days old. `v_monitor.load_streams` is empty for file and URL COPYs too (that view is for continuous loads).

So when a UDL misbehaves you have three things: the COPY result (rows loaded or the error), the `EXCEPTIONS` file, and whatever you log yourself. If you need monitoring, add it: write counters to a file from the parser's `destroy()`, or reconcile with `SELECT count(*)` after the load. **Do not expect the catalog to remember for you.**

## Common mistakes and anti-patterns

1. **Assuming Python can write a source.** `AttributeError: module 'vertica_sdk' has no attribute 'UDSource'`. Schedule source or sink work as C++ or Java.
2. **Copying the documented filter argument order.** On 25.4.0-0 it is `(srv, input, input_state, output)`; the documented order gives `'int' object has no attribute 'write'`.
3. **Forgetting parentheses after `WITH FILTER`.** `ERROR 4856: Syntax error at or near "PARSER"` points at the wrong clause; the problem is the missing `()`.
4. **Editing the `.py` without recreating the library.** `CREATE LIBRARY` copies the file into the catalog (the copy path appears in error messages as `.../Libraries/<hash>/jsonlib_<hash>.py`), so only `CREATE OR REPLACE LIBRARY` picks up changes.
5. **Trusting `REJECTMAX` to save a UDL.** It will not; no rejected file is even produced. Return `StreamState.REJECT` yourself.
6. **Typo in a parser parameter.** `PARSER json_line(defualt_channel='typo')` returns `WARNING 4320` and then **loads anyway** with the default. A typo never fails the job; it silently changes the data.
7. **Passing local-time strings straight into `setTimestampTz`.** No tzinfo means the session time zone fills it in, which is wrong for every cross-zone source.
8. **Using a Python parser for a format a native parser already reads.** CSV is 11.2x faster natively; there is no reason to pay for Python there.

## Risks and recommendations

**Safe now (read-only, low risk)**

- Inventory existing UDLs: `SELECT function_name, procedure_type, is_fenced FROM v_catalog.user_functions WHERE procedure_type IS NOT NULL ORDER BY 2, 1;` and separate sources (C++/Java) from filters and parsers (possibly Python).
- Check that each parser's `getParserReturnType()` widths match the target table. A 3-byte value into `VARCHAR(2)` is a hard error, not a truncation.
- Add a reconciliation query (row count plus a key `sum`) after every Python UDL load, since `udx_events` will not record it.
- Verify the `REJECTED DATA` path by actually triggering a rejection; a silent `ERROR 2016` is easy to miss in an unattended job.

**Needs change control**

- Adding a C++ source needs a build toolchain (this host has g++ 15.2.0 and `/opt/vertica/sdk/include`) and the `.so` deployed to every node. Only single-node behaviour was verified here.
- Putting an HTTP fetch inside a source gives the database process outbound network access, which is a security review item. Never put credentials in COPY parameters (they land in the catalog and query history); use an external file or environment variable.
- Multi-node work distribution is a separate design: by default a source reads on the initiator only, and splitting requires `plan()` with `setTargetNodes()` or apportioned load. **This article did not test multi-node distribution**; a single node cannot.
- The `REJECT` resume logic is custom code. Treat the five-row case here as the minimum regression test before changing it.

## References

- Vertica 25.4 "User-defined load (UDL)" — the three stages and language support (Source is C++/Java; Filter and Parser include Python): <https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/>
- Vertica 25.4 "UDSource class" — `setup` / `process` / `destroy` / `getUri` and `OUTPUT_NEEDED`: <https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/user-defined-source/udsource-class/>
- Vertica 25.4 "UDFilter class" — `process()` and the `StreamState` return values: <https://docs.vertica.com/25.4.x/en/extending/developing-udxs/user-defined-load-udl/user-defined-filter/udfilter-class/>
- Vertica 25.4 "COPY" — where `WITH SOURCE`, `WITH FILTER` and `PARSER` sit in the grammar (the clause order measured here): <https://docs.vertica.com/25.4.x/en/sql-reference/statements/copy/>
- Vertica 25.4 "CREATE SOURCE" — accepted `LANGUAGE` values and the FENCED default: <https://docs.vertica.com/25.4.x/en/sql-reference/statements/create-statements/create-function-statements/create-source/>
