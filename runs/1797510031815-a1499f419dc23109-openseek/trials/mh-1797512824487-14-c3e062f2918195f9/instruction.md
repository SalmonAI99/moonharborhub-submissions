# Cannot open files relative to an existing directory handle

## Current behaviour

After opening a directory with `@fs.opendir`, I can list its contents using the directory handle, but I cannot open a file relative to that handle. Instead, I have to construct the file path using the original directory path.

This introduces a race condition if the directory is renamed between listing its contents and opening a file. For example:

1. Create a directory containing a file named `file` with the contents `abcd`.
2. Open the directory and list its contents.
3. Rename the directory.
4. Attempt to read `file` using the original directory path.

The read fails with `ENOENT`, even though the file still exists under the renamed directory and I still have the directory handle open.

## Expected behaviour

I should be able to open a file relative to an existing directory handle using `dir.open("file", mode=ReadOnly)`. The operation should continue to work after the directory is renamed and return the original file contents (`abcd`), without requiring me to know the directory's new path.

Relative paths should also be handled consistently across platforms:

- Accept simple filenames and nested relative paths.
- Ignore redundant separators, trailing separators, and `.` components. For example, `a/b//c/` and `./a/b/./c` should both resolve to `a/b/c`.
- On Windows, accept both `/` and `\` as path separators, including mixed separators.
- Reject `..` components anywhere in the path, including `../a`, `a/../b`, and `a/b/..`, with a clear error indicating that parent directory traversal is unsupported.
- Reject absolute paths with a clear error. On Windows, this should also include rooted paths, drive-qualified paths (including `C:a/b`), UNC paths, and device paths.

These restrictions should apply consistently on Linux, macOS, and Windows.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
