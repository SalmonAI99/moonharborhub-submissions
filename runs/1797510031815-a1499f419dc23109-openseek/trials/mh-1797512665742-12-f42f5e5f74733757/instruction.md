# Malformed Set-Cookie headers and invalid Max-Age values cause the entire HTTP response to fail

## Description

When an HTTP server sends a malformed `Set-Cookie` header or a cookie with an invalid `Max-Age` attribute, `read_response` raises `BadRequest` instead of returning the response.

This makes it impossible to read an otherwise valid response, including its body and any other valid cookies.

## Example

The following response triggers the issue:

```http
HTTP/1.1 200 OK
Set-Cookie: nameless
Set-Cookie: Cookie1=value1; Max-Age=soon
Content-Length: 2

ok
```

## Actual behaviour

`Cookie::parse` raises `BadRequest` when the cookie's name-value pair is missing `=` or when `Max-Age` contains an invalid value. This causes `read_response` to fail entirely.

## Expected behaviour

Cookie parsing should follow RFC 6265 §5.2 and §5.2.2:

- A cookie missing `=` in its name-value pair, such as `Cookie` or `Cookie; Path=/`, should be ignored entirely, with `Cookie::parse` returning `None`.
- A valid cookie with an invalid `Max-Age` should be retained with `max_age` set to `None`. This includes non-numeric values, empty values, leading `+` signs, trailing garbage, and values outside the `Int64` range.
- Valid `Max-Age` values, including negative integers such as `-1`, should be preserved.
- Valid cookies, including those with empty values, should return `Some(cookie)` with their attributes preserved.

For the example above, `read_response` should successfully return status `200`, retain `Cookie1=value1` with no `max_age`, and allow the body `ok` to be read.

This leniency should apply only to response headers. `Set-Cookie` fields in requests and chunked trailers should still result in `BadRequest`, regardless of whether the cookie is well-formed.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
