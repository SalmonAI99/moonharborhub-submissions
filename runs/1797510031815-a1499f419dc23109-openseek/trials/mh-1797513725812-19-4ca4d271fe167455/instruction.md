# HTTP sends large message bodies in unnecessarily small fragments

When sending large HTTP message bodies, I noticed that the data is split into many small fragments, resulting in unnecessary overhead and reduced send performance.

## Current behavior

- Streaming HTTP requests using `Transfer-Encoding: chunked` produce chunks of only 1,017 bytes (`3f9` in hexadecimal) by default, even when significantly more data is available.
- Fixed-length HTTP message bodies are unnecessarily fragmented when the supplied data exceeds the remaining send buffer space.

This results in excessive write operations and, for chunked requests, additional HTTP framing overhead.

## Expected behavior

- Streaming HTTP requests should produce larger chunks by default, carrying up to 4,089 bytes (`ff9` in hexadecimal) of payload per full chunk.
- Large fixed-length message bodies should be sent without unnecessary fragmentation when the data is already available.
- The original message body and valid HTTP framing should be preserved in both cases.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
