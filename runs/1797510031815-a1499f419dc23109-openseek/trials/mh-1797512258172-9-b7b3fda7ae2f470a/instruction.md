# [http] Premature EOF in chunked bodies causes infinite recursion and native stack overflow

When a transport reaches EOF while an HTTP chunk still has unread bytes, the chunked-body reader retries the same read recursively without making progress. With a transport that returns EOF immediately, this exhausts the native stack and terminates the process with SIGSEGV instead of reporting an incomplete response.

Reproduced against **moonbitlang/async 0.21.2**. The same missing EOF checks are present in upstream main at [e72901a](https://github.com/moonbitlang/async/blob//src/http/parser.mbt#L165-L228) (source inspected; the runtime reproduction below used 0.21.2).

## In-memory reproduction

This exercises the real private body reader directly. The transport always returns EOF, and the body starts in the valid state “one byte remains in the current chunk.” No HTTP server, TLS, API credentials, or external service is required.

Save as `src/http/early_eof_diagnostic_wbtest.mbt` in the async source tree:

```moonbit
///|
priv struct DiagnosticEofReader {
  buffer : @io.ReaderBuffer
  mut calls : Int
  limit : Int
}

///|
priv suberror RepeatedEof {
  RepeatedEof(Int)
}

///|
impl @io.Reader for DiagnosticEofReader with fn _get_internal_buffer(self) {
  self.buffer
}

///|
impl @io.Reader for DiagnosticEofReader with fn _direct_read(
  self,
  _buf,
  offset~,
  max_len~,
) {
  ignore(offset)
  ignore(max_len)
  self.calls += 1
  // Stop runaway retries so this test fails without crashing the test process.
  guard self.calls <= self.limit else { raise RepeatedEof(self.calls) }
  0
}

///|
async test "diagnostic fixed body rejects immediate EOF" {
  let transport = DiagnosticEofReader::{
    buffer: @io.ReaderBuffer::new(), calls: 0, limit: 256,
  }
  let reader = Reader::new(transport)
  reader.body = Fixed(1)
  let buf = FixedArray::make(1, b'0')
  try reader._direct_read(buf, offset=0, max_len=1) catch {
    @io.ReaderClosed => assert_eq(transport.calls, 1)
    err => fail("Unexpected error: \{err}; reads=\{transport.calls}")
  } noraise {
    _ => fail("Expected ReaderClosed for an incomplete body")
  }
}

///|
async test "diagnostic chunked body rejects immediate EOF" {
  let transport = DiagnosticEofReader::{
    buffer: @io.ReaderBuffer::new(), calls: 0, limit: 256,
  }
  let reader = Reader::new(transport)
  reader.body = Chunked(1)
  let buf = FixedArray::make(1, b'0')
  try reader._direct_read(buf, offset=0, max_len=1) catch {
    @io.ReaderClosed => assert_eq(transport.calls, 1)
    err => fail("Unexpected error: \{err}; reads=\{transport.calls}")
  } noraise {
    _ => fail("Expected ReaderClosed for an incomplete body")
  }
}

///|
async test "diagnostic unbounded chunked EOF stack reproduction" {
  let transport = DiagnosticEofReader::{
    buffer: @io.ReaderBuffer::new(), calls: 0, limit: 1_000_000,
  }
  let reader = Reader::new(transport)
  reader.body = Chunked(1)
  let buf = FixedArray::make(1, b'0')
  ignore(reader._direct_read(buf, offset=0, max_len=1))
}
```

Run the bounded regression tests:

```sh
moon test src/http/early_eof_diagnostic_wbtest.mbt --target native --release --filter 'diagnostic * rejects immediate EOF'
```

Observed:

- Fixed-length control: passes, raising `ReaderClosed` after one read.
- Chunked body: fails after 257 reads with `RepeatedEof`, demonstrating repeated reads of an exhausted transport.

To reproduce the process crash, run the separate high-limit test (the stack overflows before the diagnostic limit):

```sh
moon test src/http/early_eof_diagnostic_wbtest.mbt --target native --release --filter 'diagnostic unbounded*'
```

Observed: test executable exits with signal 11 (SIGSEGV). The OS report places the fault in the main-thread stack guard. The 511 captured frames include the repeating sequence below, matching the original application crash:

```text
Reader::decode_chunk
impl @io.Reader for @http.Reader with _direct_read +564
impl @io.Reader for @http.Reader with _direct_read.*async_driver +5976
impl @io.Reader for @http.Reader with _direct_read +976
impl @io.Reader for @http.Reader with _direct_read.*async_driver +5976
impl @io.Reader for @http.Reader with _direct_read +976
...
```

## Cause and expected behavior

Without gzip, `decode_chunk` returns `(n, n)` from the transport read. EOF therefore yields `(0, 0)`. Both chunked branches leave the remaining length unchanged and recursively call `self._direct_read(...)` when `produced == 0`.

The fixed-length branch already rejects `consumed == 0 && produced == 0` with `@io.ReaderClosed`. The chunked branches should likewise reject premature EOF.

Adding that same guard immediately after `decode_chunk` in both chunked branches, in an isolated copy, makes both bounded tests pass. This must distinguish EOF from valid gzip progress: `consumed > 0, produced == 0` and `consumed == 0, produced > 0` should not be treated as EOF. Replacing recursion with a loop alone would still retry forever on `(0, 0)`.

Related: #427 added premature-EOF validation for fixed-length bodies; #567 / #574 corrected fixed-length gzip EOF detection. The chunked-body no-progress case remains separate.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
