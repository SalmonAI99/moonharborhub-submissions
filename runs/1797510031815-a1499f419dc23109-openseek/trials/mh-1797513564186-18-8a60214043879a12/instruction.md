# `@fs.remove` and `@fs.rmdir` raise errors when the target does not exist

Currently, `@fs.remove` and `@fs.rmdir` raise an error if the specified file or directory does not exist. This makes cleanup with `defer` cumbersome, especially when a file may have been renamed or a directory may already have been removed. I have to check `@fs.exists` before attempting removal to avoid unnecessary errors.

## Expected behaviour

Both `@fs.remove` and `@fs.rmdir` should support an optional `allow_missing` parameter that defaults to `true`.

- When `allow_missing=true` or omitted, removing a nonexistent file or directory should succeed without raising an error.
- When `allow_missing=false`, removing a nonexistent file or directory should raise an error.
- The same behaviour should apply to recursive directory removal.
- Existing files and directories should still be removed normally, and errors unrelated to a missing target should still be reported.

This would allow cleanup operations to be performed safely without explicit existence checks.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
