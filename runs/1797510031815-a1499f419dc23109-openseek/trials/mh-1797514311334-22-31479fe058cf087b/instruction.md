# native backend: process aborts when two async tasks write @stdio concurrently

Two concurrent connection handlers writing `@stdio.stdout` abort the
whole process on the native backend. Found in a CalDAV server project
where every request writes an access-log line: the first pair of
parallel client connections kills the server.

### Environment
- moonbitlang/async 0.22.5 (pinned), moonc v0.10.20
- macOS 26 arm64, native release build

### Minimal reproduction (20 lines, no other project code)

```moonbit
async fn main {
  let server = @socket.TcpServer(@socket.Addr::parse("127.0.0.1:18096"), reuse_addr=true)
  server.run_forever((conn, _) => {
    let buf = FixedArray::make(1024, b'\x00')
    let _ = conn.read(buf, max_len=1024)
    @stdio.stdout.write("handled a connection\n")
    conn.write("HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\nhi")
    conn.close()
  })
}
```

Two clients connect simultaneously:

```
with ThreadPoolExecutor(max_workers=2) as ex:  # both connect at once
    ...both send GET, both receive responses...
```

### Observed

- Both clients receive their responses, then the whole process dies with
  no output at all (native abort; no panic message on stderr).
- Control: the same burst against a variant that does NOT write
  @stdio.stdout survives — the trigger is the concurrent @stdio write.
- A single connection never crashes; it takes two handlers interleaving
  at the write.

### Expected

Concurrent @stdio writes from two spawned connection tasks should
interleave (or be serialized by the runtime) instead of aborting the
process.

### Workaround in the application

A global `@async.Semaphore(1)` around every @stdio write
(release after) makes the same burst fully stable — suggesting the fix
belongs in the runtime's stdio layer rather than the application.

### Notes
- Reproduces on the release build; 10-connection bursts also abort
  (5/10 connections handled before the abort).
- `@async.Semaphore` is documented as an async-primitive counter, so the
  serialization workaround behaves correctly under load.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
