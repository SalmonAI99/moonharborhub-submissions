# Incorrect type errors for index-only interfaces, explicit `this` parameters and mapped types, and missing diagnostics after JSX type arguments

I'm seeing several differences between `mtsc` and TypeScript when checking valid code in strict mode. Some valid assignments and function calls are rejected, while certain JSX expressions cause unrelated errors later in the file to go unreported.

## Objects assigned to index-only interfaces

Objects with compatible index signatures are incorrectly rejected when assigned to an interface that contains only index signatures.

```ts
interface IListData { listType: string }
interface ILists { [listType: string]: IListData }
interface NumIdx { [i: number]: string }

declare const lists: { [k: string]: IListData };
declare const values: { [k: string]: any };
declare const strings: { [k: string]: string };

const a: ILists = lists;
const b: ILists = values;
const c: NumIdx = strings;
```

All three assignments should be accepted. Assigning `{ [k: string]: number }` to `ILists` should still produce a type error.

When an interface has both string and number index signatures, every applicable constraint should be respected. For example, given `interface Both { [k: string]: string; [k: number]: "ok" }`, I expect:

- `{ a: string }`, `{ "0": "ok" }` and `{ [k: string]: "ok" }` to be accepted.
- `{ "0": string }` and `{ [k: string]: string }` to be rejected because their numeric keys can have values other than `"ok"`.

## Explicit `this` parameters affect function arity

A function expression with an explicit `this` parameter is treated as requiring an extra argument, including when passed through a generic wrapper.

```ts
declare function throttle<T extends (...args: any[]) => any>(fn: T): T;
const ctx = {
  base: 1,
  throttled: throttle(function (this: { base: number }, step: number) {
    return this.base + step;
  })
};
ctx.throttled(1);
```

This incorrectly reports `expected 2 argument(s), got 1`.

The same problem occurs when passing function expressions as callbacks. A function with parameters `(this: T, e: number)` should be accepted as a `(e: number) => void` callback, and one with only `this: T` should be accepted as a `() => void` callback.

The `this` parameter should not count toward the number of arguments. Calls with too many actual arguments and callbacks requiring more arguments than the caller supplies should still be rejected, with the correct argument counts.

A method's declared `this` type should also be respected when determining its return type. For example, if `read(this: { value: string })` returns `this.value` and the receiver's `value` has type `"a"`, comparing `read()` with `"zzz"` should be legal because the return type is `string`.

## Mapped aliases reject nullable and primitive union members

```ts
type DeepReadonly<T> = { readonly [P in keyof T]: T[P] };
type Nullable<T> = T | null | undefined | void;
interface Cell { r: number; c: number }
declare function get(): Nullable<Cell>;

function getCell(): DeepReadonly<Nullable<Cell>> { return get(); }
function getLiteral(): DeepReadonly<"a" | Cell> { return "a"; }
```

Both returns should be valid. A homomorphic mapped alias should preserve primitive, `null`, `undefined` and `void` members of a union.

Checking circular aliases such as `type R = M<R>` and `type N = M<N | null>`, where `M<T> = { [K in keyof T]: T[K] }`, should also terminate without crashing or preventing diagnostics from being reported on subsequent lines.

## Diagnostics disappear after JSX type arguments

A line comment inside JSX type arguments can cause the checker to miss all subsequent errors when the comment ends with a bare carriage return (`\r`), a Unicode line separator (`U+2028`) or a paragraph separator (`U+2029`) instead of LF.

The same symptom occurs with template literal types containing nested substitutions or quoted backticks:

```tsx
declare function Box<T>(p: { children?: unknown }): any;
export const c = <Box<`x${`y${">"}`}`>>08 px</Box>;
export const a = <Box<`${"`"}`> />;
export const bad: string = 1;
```

The JSX expressions should be accepted, and the final assignment should consistently report that `number` is not assignable to `string`. The contents of a valid JSX type argument should not affect diagnostics for the rest of the file.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
