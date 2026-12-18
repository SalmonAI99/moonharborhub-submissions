# fix(web_apis): schedule timers by absolute virtual deadlines

## Problem

**Priority P0** · Timer callbacks scheduled from another callback can jump ahead of work that is already due. The [timer queue](https://github.com/dowdiness/js_engine/blob//web_apis/web_apis.mbt#L198-L258) compares relative delays and reinserts an interval with its original period.

## Reproduction

Install timers and console with `@web_apis.install_all(realm)`, evaluate the following script and call `timers.run_all()`.

```js
setTimeout(() => {
  console.log("A")
  setTimeout(() => console.log("C"), 9)
}, 10)
setTimeout(() => console.log("B"), 15)
```

The deployed Playground produced **A, C, B**. Node.js 24.24.0 produced **A, B, C**. Under a deterministic virtual clock the deadlines are A at 10, B at 15 and C at 19. Use those deadlines as the test oracle.

## Acceptance criteria

- [ ] Add a failing public regression for the script above. Track monotonic virtual time per scheduler and compare absolute deadlines with an insertion-order tie break. Handle deadline arithmetic without wraparound.
- [ ] With a 10 ms interval that cancels itself on its third tick and a 15 ms timeout, assert `tick1, timeout, tick2, tick3`. The Playground currently fires all three ticks first.
- [ ] Cover equal deadlines, cancellation and a timer registered from a callback's microtask. Ensure `run_next` repeated to exhaustion agrees with `run_all`.
- [ ] Preserve #750 dispatch semantics. A budget failure before dispatch must leave the entry pending. Only re-register an interval after a successful callback and microtask drain, respecting cancellation. Exercise the [bounded timer tests](https://github.com/dowdiness/js_engine/blob//integration/external_consumer/bounded_timer_checkpoint_test.mbt).
- [ ] Run identical cases on native, js, wasm and wasm-gc. Document the observable ordering change.

## Scope

Keep the clock internal. Real-time sleeping, new public clock controls, full browser scheduling and async runtime integration are separate design questions. #745 owns the execution-control contract.

---
Repository: dowdiness/js_engine (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
