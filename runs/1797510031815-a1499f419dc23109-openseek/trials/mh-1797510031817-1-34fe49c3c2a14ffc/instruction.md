# Checker incorrectly reports errors for generic callbacks, tuple-returning `.map()` calls, and lines covered by `@ts-ignore`

I'm seeing several differences between ts-mbt and TypeScript when checking code that uses generic callbacks, arrays of tuples, and `@ts-ignore` directives.

## Generic callbacks

The checker reports `expected 1 argument(s), got 0` for valid calls to `next()` when the generic type is `void`.

```ts
declare class Sub<T> { next(value: T): void; }
declare class Obs<T> { constructor(subscribe?: (s: Sub<T>) => void); }
declare function take<T>(cb: (s: Sub<T>) => void): T;

new Obs<void>((s) => { s.next(); });
const c: Obs<void> = new Obs((s) => { s.next(); });
take<void>((s) => { s.next(); });
```

TypeScript accepts all three calls. This should also work when the callback has additional optional parameters.

The checker should still report a missing argument when `T` is explicitly `number` or inferred from another argument of type `number` or `any`.

Callback arity should also be checked consistently. A callback requiring two arguments should be rejected when the target signature, including an overload, can supply only one. However, callbacks with multiple parameters should be accepted when the target has a rest parameter, including a rest parameter following a fixed parameter.

## Tuple-returning `.map()` callbacks

The checker reports `expected [number, number][] but got number[][]` for code like this:

```ts
interface Range { startRow: number; endRow: number }
declare const ranges: Range[];

const removed: [number, number][] = ranges.map(
  (r) => [r.startRow, r.endRow]
);
```

The declared destination type should allow the returned array literal to be treated as a tuple. This should work for expression bodies, conditional expressions, and block bodies that return tuples, including those using local constants.

Without an expected tuple type, the result should still be inferred as `number[][]`.

The checker should continue to reject tuples with the wrong length or element types. It should also report incompatible local constants and callbacks that can return without a value, such as a bare `return;` inside a loop.

## `@ts-ignore` coverage

Diagnostics still appear on lines that should be covered by `@ts-ignore`. For example:

```ts
// @ts-ignore
let a: string = 1, b: string = 2;

// @ts-ignore
const value = x as { a: string; a: string };
```

Neither declaration should produce diagnostics, assuming `x` is declared. The same problem occurs with:

- Individual declarators in a multiline declaration group.
- Initializers and update expressions in `for` headers.
- The condition of an `else if` when the directive immediately precedes the `if`.
- Block-level `using` declarations, grouped `using` declarations, and `for (using ...)` headers, including diagnostics related to disposal.
- Statements inside JSX expressions and substitutions in both ordinary and tagged template literals.

The directive should suppress only the covered line. Errors on subsequent lines, including statements inside a loop or conditional body, should still be reported.

## Directive line endings

`@ts-ignore` should behave consistently with LF, CR, CRLF, Unicode line separator (`U+2028`), and Unicode paragraph separator (`U+2029`) line endings. This includes multiline block comments containing directives.

An intervening line containing only a non-breaking space, or an intervening line consisting only of a Unicode line or paragraph separator, should prevent the directive from suppressing the following declaration, matching TypeScript's behavior.

Consecutive `@ts-ignore` comments should cover the same following code line without suppressing errors on later lines or causing a significant slowdown for long runs of directives.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
