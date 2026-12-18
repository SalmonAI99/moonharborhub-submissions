# Incorrect literal widening, control-flow narrowing, and JSX parsing cause false positives in valid TypeScript

I'm seeing several cases where `ts-mbt` reports type errors on valid TypeScript in strict mode, as well as some cases where invalid assignments are accepted. The inferred types and narrowing behavior differ from `tsc`.

## Array literal inference

Given a function with a declared literal union return type:

```ts
declare function getSep(i: number): '-' | '/' | null;
declare const xs: number[];
declare function take(s: '-' | '/'): void;

const seps = xs.map(x => getSep(x));
const sep = seps[0];
if (sep) take(sep);
```

`seps` is inferred as `(string | null)[]`, so `take(sep)` reports a type mismatch. The same happens with `[getSep(1)]`.

I expect both arrays to retain the declared literal union. Arrays initialized from properties with declared literal types or callbacks with explicit literal return types should also reject values outside those types. Ordinary literal initializers, enum members, generic identity calls, and unannotated callbacks returning fresh literals should still widen as usual.

There's a similar issue with object literals returned by `map`:

```ts
interface C { start: number; require: 'a-or-b' | 'a-and-b' }
declare const ranges: { s: number }[];

function getRanges(): C[] {
  const cs = ranges.map(r => ({ start: r.s, require: 'a-or-b' as const }));
  return cs;
}
```

The `require` property incorrectly becomes `string` despite the `as const` assertion. It should retain its literal type whether the mapped array is returned directly or assigned to a local variable first. Without the assertion, an inferred `string` property should still produce a mismatch when returning the local array as `C[]`.

## Optional chaining and nullable values

- `stack?.[stack?.length - 1]` and `stack?.[stack.length - 1]` incorrectly report nullability or arithmetic errors when `stack` is `string[] | null`. The receiver should be known to exist while evaluating the index. The same applies to `p?.a[p.a.length - 1]`. A standalone `stack?.length - 1` should still report an error.
- Given `type Nullable<T> = T | null | undefined | void`, a truthiness guard on `Nullable<Nullable<Cell>> | undefined` still leaves the value possibly undefined. Accessing its properties should be valid after `if (!x) return` and on the right-hand side of `!x || isF(x.f)`. Checking only `x !== null` should not be sufficient.
- For `c: Nullable<Cell>`, the checker still considers `c` possibly `void` after `if (c?.v === undefined || c?.v === null) return`. Comparisons such as `c?.v !== undefined`, `c?.v != null`, and `c?.v === 1` should also establish that `c` exists. In contrast, `c?.v !== null` alone should not.

## Control-flow narrowing

- Comparing a `number | undefined` value with a numeric literal using `r === 0` or `r == -1` should exclude `undefined` in the matching branch. After `if (!result && result !== 0) { result = dflt; }`, where `dflt` is a number, `result` should be usable as a number. `r !== 0` alone should not exclude `undefined`.
- A variable declared as `A | B` and initialized with an instance of `A` is incorrectly treated as the entire union, even when both branches of a conditional initializer are `A`. Its current type should be `A` until reassigned. Initializing or reassigning it with `B` should still prevent it from being returned as `A`.
- Assigning `vp = this.find(n) || this.getDefault()` inside `if (!vp)` leaves `vp` possibly undefined even when `getDefault()` always returns a `Viewport`. The same happens with `new Viewport()` as the fallback. A fallback that can itself return `undefined` should still require a guard.
- A `let` declaration in a `for` loop incorrectly affects the type of an outer variable with the same name. Assignments to the loop-local variable should not change the outer variable's type after the loop. Assignments to an actual outer variable should still be reflected.

## Other type-checking discrepancies

- Valid library string literals such as `'normal'` for `k?: CanvasFontKerning` and `'left'` for `CanvasTextAlign | null` are rejected, even though the equivalent non-optional parameter accepts them. Union types containing enums or library classes should still reject incompatible values, such as a string passed to `E | undefined` or `null` passed to `Date | number | string`.
- A method declared as `read(this: { value: string }) { return this.value; }` is inferred to return `number` when the enclosing class has a numeric `value` field. Its return type should reflect the explicitly declared `this` parameter.
- Diagnostics display a possibly undefined callback as `() => void | undefined`, which reads as a function with a union return type. The expected spelling is `(() => void) | undefined`.

## JSX type arguments

These valid TSX expressions are parsed incorrectly:

```tsx
<Box<() => "<">>08 px</Box>
<Box<'>' /* > */>>08 px</Box>
```

The parser treats `08` and `px` as attributes rather than child text. Angle brackets inside quoted type literals and comments should not affect where the JSX type arguments end. Both expressions should parse successfully, and unrelated type errors later in the file should still be reported.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
