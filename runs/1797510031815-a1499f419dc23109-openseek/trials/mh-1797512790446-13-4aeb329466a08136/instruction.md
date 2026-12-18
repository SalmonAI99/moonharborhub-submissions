# Intermittent failures in filesystem watcher debouncing, subprocess execution, and IPv4/IPv6 socket handling

I'm seeing intermittent failures when using `moonbitlang/async`. The behaviour is not always consistent between runs, even when performing the same operations.

## Filesystem watcher debouncing

`@fs.Watcher` can produce unexpected event batches when files are renamed or modified in quick succession.

I would expect the watcher to:
- Group filesystem events occurring within the debounce interval.
- Report separate event batches when the interval between changes exceeds the debounce timeout.
- Respect the maximum debounce delay, even when additional filesystem changes keep occurring.
- Report repeated writes to an existing file as `Modify` events rather than `Create` events.

For example, if I move a file out of a watched directory and repeatedly modify another existing file, the watcher should eventually report `[Modify("another_file"), Remove("file")]`. Moving the original file back under a different name after the maximum debounce delay should produce a separate `[Create("file2")]` event.

## Building and running subprocesses

Building and launching MoonBit helper executables can fail intermittently during operations involving subprocesses, shell commands, file locking, signals, and standard I/O.

I would expect successfully built executables to be consistently available for execution, including when a command runs with a different working directory.

## IPv4 and IPv6 socket handling

TCP and UDP operations against IPv4-only and IPv6-only servers can produce inconsistent results when automatically assigned ports overlap with ports in use by the other address family.

I would expect protocol preferences to be respected consistently:
- IPv4-only servers should accept IPv4 traffic but not IPv6 traffic.
- IPv6-only servers with dual-stack support disabled should accept IPv6 traffic but not IPv4 traffic.
- Clients that permit both address families should be able to communicate with the server using its supported address family.

The results should be predictable across repeated runs for both TCP and UDP.

---
Repository: moonbitlang/async (MoonBit). The code is in the current directory. Run tests with `moon test --target native`. There is no network access.
