# Strict TypeScript checking reports false positives for closures, delete, function guards and methods, and misses JSX diagnostics

I'm seeing several discrepancies between `mtsc` and `tsc` when checking TypeScript in strict mode. Valid code is rejected in some cases, while genuine type errors and JSX syntax errors go unreported.

## Checker false positives

### Assigning to module-level variables inside closures

```ts
let cache: number | null = null;

export function getValue() {
  cache = 1;
  setTimeout(() => { cache = null; }, 10);
}
```

`mtsc` rejects the assignment of `null` inside the callback even though the variable's declared type permits it. This also happens with aliases such as `Nullable<T> = T | null | undefined | void`.

The callback should be allowed to assign any value compatible with the declared type. Assigning a string to `cache` should still produce an error.

### Deleting properties whose types admit `undefined`

`delete` incorrectly produces TS2790 (the operand must be optional) for properties typed through aliases such as `Maybe<T> = T | undefined` or `Nullable<T> = T | null | undefined | void`. This also affects private class fields containing nullable callbacks.

Deleting these properties should be accepted, as should deleting properties typed as `unknown` or `any`, including aliases of those types. Properties whose types only add `null` or `void` to an otherwise required value should still produce TS2790.

### Function guards produce unnecessary TS2774 diagnostics

Given an always-defined function `f`, the following expressions are incorrectly reported as conditions that always return true:

```ts
f && f();
if (f) { f(); }
f ? f() : 0;
if (f && ready) { f(); }
if (ready && f) { f(); }
```

These should be accepted when the function is used in the guarded region, including when it is referenced rather than called. Conditions such as `f && 1` or `if (f) { return 1; }` should still produce TS2774. A use outside the guarded region should not suppress the diagnostic. As in `tsc`, the compound ternary `f && ready ? f() : 0` should still report it.

### Compatible interface implementations are rejected

```ts
type Unit = "day" | "millisecond";
interface IK {
  add(value: number, unit?: Unit): IK;
}
class Example implements IK {
  add(value: number, unit: Unit): IK { return this; }
}
```

This implementation should be accepted, as should one with a default value for `unit`. Instances of the class should also be assignable to `IK`.

Likewise, a method accepting a listener of type `(info: Info) => void` should be compatible with one accepting `(info: Readonly<Info>, options?: Opts) => void`.

Incompatible parameter types, incompatible return types, and mismatches between callable and scalar parameters should still be rejected.

### Optional methods are treated as required in function return types

A function returning a class with just a `value: number` field cannot be assigned to a function returning an otherwise identical class that also declares `optional?(): void`.

The missing optional method should not prevent assignment. Missing required methods, including abstract methods, should still make the return types incompatible.

## Missing type errors for collection fields

An unrelated method parameter named `Map` or `Set` causes type errors involving collection fields to go undetected.

```ts
class C {
  cache = new Map<string, number>();
  unrelated(Map: unknown) {}
  s = new Set<string>();
  m(Set: number) { return Set; }
}
```

`cache.get("a")` should have type `number | undefined`, and `s.has("x")` should have type `boolean`. Assigning those results to `string` and `number`, respectively, should produce errors regardless of the method parameter names.

A custom collection constructor declared in scope at the field initializer should still take precedence over the built-in constructor.

## Missing JSX syntax diagnostics

With JSX enabled, the parser fails to report several malformed expressions:

- `<Box<0x> />` and `(<Box<0x>></Box>)` should report TS1125 (`hexadecimal digit expected`) for the invalid type argument.
- `<p>{(true && <b>{0x}</b>,)}</p>` should retain the hexadecimal digit diagnostic even though the surrounding parenthesized expression is malformed.
- The same diagnostic should be reported for `<b>{0x}</b>` inside a malformed `for` condition.
- Both `<p /> /*` and `<p>a</p> /*` should report an unterminated block comment (`*/` expected).

Ordinary JSX text should remain valid. In particular, `<Box<string>>08 px</Box>` and `<p>a /* b</p>` should not produce JavaScript literal or comment diagnostics for their text content.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
