# `with_task_group` does not propagate errors raised by group-scoped defer blocks correctly

When the body of `@async.with_task_group` raises an error and a cleanup block registered with `group.add_defer` also raises an error, the original error takes precedence. This hides failures that occur during cleanup.

## Expected behaviour

- An error raised by a group-scoped defer block should replace the error previously raised by the task group.
- If a defer block raises an error, all remaining defer blocks should still execute in reverse registration order.
- If multiple defer blocks raise errors, the error from the last block executed should be propagated to the caller.

For example, if I register two defer blocks that raise `Failure("group defer failure #1")` and `Failure("group defer failure #2")`, respectively, and the group body raises `Failure("with_task_group failure")`, both defer blocks should run, starting with the second one.

The caller should ultimately receive `Failure("group defer failure #1")`, rather than the original `Failure("with_task_group failure")`.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
