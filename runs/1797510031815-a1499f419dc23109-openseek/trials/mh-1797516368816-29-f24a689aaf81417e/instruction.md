# HTTP Sender fails to handle subsequent writes after a large write in fixed-length mode

When sending an HTTP response with an explicit `Content-Length`, I run into a problem if I write a large block of data followed by a smaller write.

For example, if I set `Content-Length` to the size of a large block plus one byte, write the large block, then write `b"!"` and call `end_body()`, the response fails to complete correctly even though the total number of bytes written matches the declared content length.

I would expect `Sender` to support multiple writes regardless of the size of the first write. The receiver should get the entire body, including the final byte, and `end_body()` should complete successfully when the total number of bytes written matches `Content-Length`.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
