# http: close-delimited gzip responses bypass automatic decoding

## Summary

With automatic gzip decoding enabled, `http.get_stream()` returns compressed bytes for an HTTP 200 response delimited by connection close (no `Content-Length` or `Transfer-Encoding`). A downloader consuming the response can report success while saving compressed data instead of the decoded resource.

## Environment and verification

- Reproduced on macOS with registry dependency `moonbitlang/async@0.22.5`, outside the Proton workspace and with no source overrides.
- Moon `0.1.20261016 (1af328f)`; moonc `v0.10.16+b1a0e846e`.
- Latest main inspected: ``. Both relevant branches are unchanged there; this is source confirmation, not execution against main.
- No custom `Accept-Encoding` header is supplied. The repro asserts that the client actually sends `Accept-Encoding: gzip,identity`.

## Minimal reproduction

Save this single file as `repro.mbtx`. The versioned imports declare all dependencies; no `moon.mod` or `moon.pkg` is needed.

```sh
moon run repro.mbtx --target native
```

```moonbit
///|
import {
  "moonbitlang/async@0.22.5",
  "moonbitlang/async@0.22.5/http",
  "moonbitlang/async@0.22.5/socket",
}

///|
async fn main {
  @async.with_timeout(5000, () => {
    let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:0"))
    defer server.close()
    @async.with_task_group(group => {
      let sender = group.spawn(() => {
        let (connection, _) = server.accept()
        defer connection.close()
        let request = connection.read_until("\r\n\r\n").unwrap()
        assert_true(request.contains("Accept-Encoding: gzip,identity"))
        connection.write(
          "HTTP/1.1 200 OK\r\nContent-Encoding: gzip\r\nConnection: close\r\n\r\n",
        )
        // gzip("hello"), 25 bytes; no Content-Length or Transfer-Encoding.
        connection.write(
          b"\x1f\x8b\x08\x00\x00\x00\x00\x00\x02\x03\xcb\x48\xcd\xc9\xc9\x07\x00\x86\xa6\x10\x36\x05\x00\x00\x00",
        )
      })
      let (_, client) = @http.get_stream("http://\{server.addr}/file")
      defer client.close()
      let body = client.read_all().binary()
      sender.wait()
      println("Expected 5 decoded bytes; received \{body.length()} bytes")
      assert_eq(body, b"hello")
    })
  })
}
```

Verified output from running this script:

```text
Expected 5 decoded bytes; received 25 bytes
```

The subsequent equality assertion fails and the script exits with status 1.

**Expected:** decoded `b"hello"` (5 bytes).

**Actual:** `read_all()` succeeds and returns the 25 gzip bytes beginning `1f 8b 08`. Only the final content assertion fails.

The equivalent gzip response with `Content-Length: 25` decodes correctly in our downstream public-interface test. The newly added close-delimited variant fails. Direct `async/http` reproduction above excludes the downstream file writer.

## Root cause

`Reader::setup_message_body` recognizes gzip and creates a decoder, but the connection-close body path bypasses it in two places:

1. [`Reader::_direct_read`, `WaitConnectionClose`](https://github.com/moonbitlang/async/blob//src/http/parser.mbt#L234) directly invokes `self.transport._direct_read(...)`, unlike `Fixed` and `Chunked`, which use `decode_chunk`.
2. [`Reader::_get_internal_buffer`](https://github.com/moonbitlang/async/blob//src/http/parser.mbt#L245) returns the raw transport buffer for `WaitConnectionClose`, even when a gzip decoder is active. Buffered bytes can therefore also bypass decoding; fixing only `_direct_read` is insufficient.

The close-delimited decoded stream needs to use both the decoder and the decoded-output buffering path. At transport EOF it should validate gzip completion instead of accepting an incomplete gzip stream as successful EOF. True protocol `PassThrough` should retain its raw-byte semantics.

Suggested regression coverage: valid close-delimited gzip, both already-buffered and later-arriving body bytes, truncated gzip at EOF, and fixed-length/chunked gzip controls. The issue is HTTP framing/content-decoding composition, not a file-saving or Proton-specific problem.

Downstream context: moonbit-community/proton#510. We will temporarily request identity encoding and reject encoded responses instead of adding a second gzip implementation in the downloader.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
