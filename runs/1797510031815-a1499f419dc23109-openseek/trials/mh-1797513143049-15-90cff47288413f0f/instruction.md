# Cannot remove a file relative to an open directory handle after the directory is renamed

On native targets, I can open a directory with `@fs.opendir` and access files relative to the returned directory handle, but there is no equivalent operation for removing a file.

If the directory is renamed after I open it, removing a file using its original path fails with `ENOENT`, even though the file still exists in the renamed directory. If another directory takes its place at the original path, I risk deleting an unrelated file instead.

### Expected behaviour

I should be able to call `dir.remove("file")` on an open directory handle to remove a file relative to that directory.

The operation should continue to work if the directory has been renamed since it was opened. It should remove the file from the renamed directory without affecting anything at the original path.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
