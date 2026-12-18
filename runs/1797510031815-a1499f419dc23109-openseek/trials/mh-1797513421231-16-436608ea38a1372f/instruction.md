# File locking, watcher debouncing, and child process completion show timing-dependent behaviour

I'm seeing intermittent inconsistencies when using `@fs` and `@process`, particularly when task scheduling is delayed or the system is under load. The observed behaviour seems to depend on how quickly concurrent tasks and child processes run.

## File locking

When multiple processes compete for locks on the same file, lock acquisition can appear to succeed too early or remain unavailable after another process releases its lock.

I expect the following behaviour:

- An exclusive lock prevents other processes from acquiring either shared or exclusive locks until it is released.
- Shared locks allow other shared locks but prevent exclusive locks until **all** shared locks are released.
- Non-blocking lock attempts consistently fail while a conflicting lock is held and succeed once it is released.
- Blocking lock attempts wait until all conflicting locks are released.
- A pending lock acquisition can be cancelled by a timeout without waiting for the lock holder to release its lock.
- Advisory locks do not prevent ordinary file reads.

## File watcher debouncing

`@fs.Watcher` can produce inconsistent event batches when files are moved in and out of a watched directory or when frequent modifications keep the debounce window active.

I expect:

- Moving a file out of the watched directory and back under a different name within the debounce interval produces a single `Rename` event.
- Moving it back after the debounce interval produces separate `Remove` and `Create` events, in that order.
- Continuous modifications do not postpone event delivery indefinitely. When the maximum debounce delay is reached, pending events are delivered together, with repeated modifications to the same file coalesced into a single `Modify` event.

## Child process lifecycle

When spawning child processes in a task group, the observed completion order and process status can be inconsistent with the child's actual progress.

I expect:

- `@async.with_task_group` to wait for spawned child processes to finish, even if the main task completes earlier.
- `Process::wait()` to return only after the child has finished and its final output is available, and to return the same exit code on subsequent calls.
- `Process::try_wait()` to return `None` while the child is running and `Some(exit_code)` once it has exited.
- `Process::cancel()` to send a termination signal and allow the task group to complete before the child's original runtime expires.

These behaviours should remain consistent regardless of scheduling delays or system load.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
