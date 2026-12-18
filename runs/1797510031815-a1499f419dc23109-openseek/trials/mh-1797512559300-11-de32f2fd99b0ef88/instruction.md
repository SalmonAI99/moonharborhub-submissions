# HTTP requests fail with ResolveHostnameError for IPv6 address literals

When I call `@http.get("http://[::1]:8080/")`, I get a `ResolveHostnameError` even though an HTTP server is listening on the IPv6 loopback address. The same error occurs when I configure an HTTP proxy using a URL such as `http://[::1]:3128`.

### Expected behaviour

- HTTP and HTTPS requests should support bracketed IPv6 address literals, with or without an explicit port. For example, `https://[2001:db8::1]/` should use port 443.
- A request to `http://[::1]:8080/` should reach the server and include `Host: [::1]:8080` in the request headers.
- An HTTP proxy at an IPv6 address should be reachable. The `CONNECT` target should retain the bracketed IPv6 address and port (`[::1]:8080`), and a 502 response from the proxy should be reported as a `ProxyError` rather than a `ResolveHostnameError`.
- Invalid bracketed hosts such as `[localhost]:8080` and `[127.0.0.1]`, as well as IPv6 addresses containing zone IDs such as `[fe80::1%eth0]` and `[fe80::1%25eth0]`, should be rejected with `InvalidFormat`.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
