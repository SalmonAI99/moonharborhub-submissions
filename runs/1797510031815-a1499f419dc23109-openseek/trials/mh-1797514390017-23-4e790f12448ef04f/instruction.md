# [http] TCP reset aborts the entire HTTP server process

## Summary

A TCP reset while an HTTP/WebSocket connection has an active read pipeline
can terminate the entire `@http.Server::run_forever` process. The failure is
an uncatchable `guard!` assertion, not a typed error, so handler-level error
handling cannot isolate the affected connection.

The failure path is:

1. `ServerConnection::read_request` calls `Reader::skip_body`.
2. The reset causes `skip_body` to exit without changing `self.body` from a
   non-empty state to `Empty`.
3. `Reader::read_request` evaluates `guard! self.body is Empty`.
4. `guard!` aborts the process.

## Environment

- Reproduced with `moonbitlang/async` 0.22.9, the current registry release.
- 0.22.9, native: 3/3 runs terminated with exit code 134.
- 0.22.7, wasm/moonrun: 3/3 runs terminated with the same failure.
- Toolchain: `moon 0.1.20261104`.
- `parser.mbt` and `server.mbt` at upstream `main` `c9ec9df` are
  byte-identical to `v0.22.9`.

The corresponding checks are at `src/http/parser.mbt:373`
(`read_request`), `src/http/parser.mbt:428` (`read_response`), and
`src/http/parser.mbt:459-466` (`skip_body`).

## Reproduction

Start a server using `@http.Server::run_forever` with a WebSocket-upgrade
handler. Then run:

```python
import base64
import os
import socket
import struct
import time


def upgrade(sock):
    key = base64.b64encode(os.urandom(16)).decode()
    request = (
        "GET /ws HTTP/1.1\r\n"
        "Host: localhost\r\n"
        "Upgrade: websocket\r\n"
        "Connection: Upgrade\r\n"
        f"Sec-WebSocket-Key: {key}\r\n"
        "Sec-WebSocket-Version: 13\r\n"
        "\r\n"
    )
    sock.sendall(request.encode())
    sock.settimeout(2)
    try:
        sock.recv(1024)
        return True
    except OSError:
        return False


sockets = []
for _ in range(50):
    sock = socket.create_connection(("127.0.0.1", 7301))
    if upgrade(sock):
        sockets.append(sock)

for sock in sockets:
    sock.setsockopt(
        socket.SOL_SOCKET,
        socket.SO_LINGER,
        struct.pack("ii", 1, 0),
    )
    sock.close()

time.sleep(1.5)
print(f"RST-closed {len(sockets)} upgraded connections")
```

The server exits with code 134 in every run above. Non-WebSocket variants
tested during the investigation, including partial POST bodies with RST,
truncated headers with RST/FIN, and serial FIN closes, did not trigger the
failure.

## Observed stack

```text
PanicError
    at Reader::read_request
    at ServerConnection::read_request
    at Reader::skip_body
    at impl Reader with drop
```

Release builds terminate without diagnostics and report only exit code 134.

## Impact

This was the only robustness failure observed in an 800,000-connection
WebSocket campaign. The 800,000-connection run remained stable until graceful
shutdown; connection teardown is the exposed failure mode.

## Suggested fix

At minimum, set `self.body = Empty` when `skip_body` reaches EOF or a short
read. The next transport read can then raise `@io.ReaderClosed` and close only
that connection.

Alternatively, replace the `guard!` with a typed error such as
`@io.ReaderClosed`, allowing `run_forever`'s per-connection failure handling
to contain the failure.

Please add a regression test that upgrades a connection, resets it while the
read pipeline is active, and verifies that the server remains alive.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
