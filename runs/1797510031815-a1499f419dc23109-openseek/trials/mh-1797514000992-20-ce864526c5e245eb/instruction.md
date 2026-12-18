# HTTP client mutates supplied headers, sends incorrect Host for CONNECT, and ignores per-request User-Agent overrides

I'm seeing several issues with how the HTTP library handles headers, particularly when reusing header maps, making requests through a proxy, or overriding client defaults.

## Current behaviour

- Creating an `@http.Client` modifies the header map passed to `headers`, which causes unexpected side effects when reusing the same map elsewhere.
- When making a `CONNECT` request through an HTTP proxy, the `Host` header does not match the connection target. Proxies that validate this header can reject the request with `400 Bad Request`.
- Setting `User-Agent` through `extra_headers` does not correctly override the `User-Agent` configured on the client.
- HTTP responses can include request-only headers such as `Host` and `User-Agent`.

## Expected behaviour

- Creating an HTTP client should leave the caller's header map unchanged.
- For regular HTTP requests, `Host` should reflect the client's destination, regardless of any `Host` value supplied through `headers` or `extra_headers`.
- For `CONNECT` requests, `Host` should match the request target, including the port. For example, a request through `proxy.example` to `target.example:443` should contain:
  ```http
  CONNECT target.example:443 HTTP/1.1
  Host: target.example:443
  ```
- A per-request `User-Agent` should take precedence over the client's configured value without affecting subsequent requests. If neither is specified, the default should be `moonbit-http-client/1.1`.
- Each request should contain exactly one appropriate `Host` and `User-Agent` header, including requests with empty or fixed-length bodies.
- HTTP responses should not include `Host` or `User-Agent`, even when those headers are supplied explicitly.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
