# [http] @http.post ignores Content-Length and sends non-empty bodies as chunked

## Summary

`@http.post(url, body, headers~)` ignores an explicit `Content-Length` in
`headers~`. For every non-empty body tested, the request is sent with
`Transfer-Encoding: chunked` and no `Content-Length` header.

The body itself is transmitted. A chunked-aware server receives the complete
payload and returns 200. The interoperability problem occurs with servers or
proxies that require a known-length request and do not decode chunked request
bodies; those endpoints observe an empty body or fail while parsing it.

## Environment

- Reproduced with `moonbitlang/async` 0.22.9, the current registry release.
- Native and wasm/moonrun produce the same wire headers.
- String and Bytes bodies produce the same behavior.
- Toolchain: `moon 0.1.20261104`.

## Reproduction

```moonbit
----
import {
  "moonbitlang/async@0.22.9",
  "moonbitlang/async@0.22.9/http",
  "moonbitlang/core/encoding/utf8",
}
----

async fn main {
  let headers : Map[@http.CaseInsensitiveString, String] = Map([])
  headers[@http.CaseInsensitiveString("Content-Type")] = "application/json"
  let payload = @utf8.encode("{\"x\":1}")
  headers[@http.CaseInsensitiveString("Content-Length")] =
    payload.length().to_string()

  let (response, body) = @http.post(
    "http://127.0.0.1:8080/echo",
    payload,
    headers=headers,
  )
  println("status=\{response.code} body=\{body.text()}")
}
```

Observed request headers:

```text
Content-Length: <absent>
Transfer-Encoding: chunked
```

The server decoded the complete body, confirming that the payload was sent and
that the issue is request framing/header selection.

## Cause

`src/http/request.mbt:107` passes `headers~` to `Client::connect`; line 109
calls `Client::request` without per-request `extra_headers`.
`src/http/send.mbt:37-39` includes `Content-Length` in `forbidden_headers`,
and `Sender::new` drops it at lines 67-80. As a result,
`send_request` enters `WaitingRequestBody` and emits chunked encoding
(`src/http/send.mbt:348-353`).

## Suggested fix

For a body with known length, send an explicit `Content-Length` and use a
fixed-length entity. If connection-wide headers and per-request headers need
different treatment, keep them separate and pass request headers through
`Client::request(..., extra_headers)`.

Please add a regression test that verifies the server receives
`Content-Length` equal to the payload length for `@http.post`.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
