# False diagnostics in JSX text and incorrect type checking for constructors, class returns, and shadowed Map

I'm seeing several cases where ts-mbt reports errors on valid TypeScript or TSX that `tsc` accepts, as well as cases where genuine errors go unreported.

## JSX text and multiline attributes

The following valid TSX produces an `invalid digit in a binary or octal numeric literal` diagnostic:

```tsx
export const a = <div
  className="
    univer-tracking-[0.08em] univer-p-08
  "
/>;
```

I also get unexpected numeric, template literal, or invalid character diagnostics for ordinary JSX text such as:

```tsx
export const a = <p>width 0.08em, 08 px, 017, 0x</p>;
export const b = <p>cost `x</p>;
export const c = <p>a ¬ b</p>;
```

All of these should be accepted without diagnostics, including when the text appears in a nested JSX element.

JavaScript expressions inside `{...}` should still report malformed literals, including in attributes, arrays, and nested elements:

```tsx
export const a = <p>{0x}</p>;
export const b = <p a={0o9} />;
export const c = <p>{[0o9]}</p>;
export const d = <p>{ok && <b>{0x}</b>}</p>;
```

Enabling JSX should also preserve ordinary JavaScript diagnostics outside JSX elements, including leading-zero numeric literals, unterminated template and regular expression literals, and malformed literals inside `declare module` bodies. Repeated identical lexer diagnostics should be reported once per file, consistent with `.ts` files.

## Unicode line breaks in JSX expressions

When a `//` comment inside a JSX expression ends with a Unicode line separator (U+2028) or paragraph separator (U+2029), the expression following the separator can be ignored. Diagnostics for the rest of the file can disappear as well.

Both characters should terminate line comments just like LF and CR. For example, a call to `f("x")` following such a separator should still be checked, and subsequent code should be processed normally.

## Constructor rest parameters

The following assignment is incorrectly rejected:

```ts
declare const cr: new (...args: number[]) => { a: number; b: number };
export const ok: new (...args: number[]) => { a: number } = cr;
```

Both constructors accept the same arguments, and the returned object has all the required properties. This should be accepted. A constructor accepting `string[]` instead of `number[]` should still be rejected.

## Functions returning class instances

Class instance methods are not consistently accounted for when checking function return types.

```ts
class Source { tag = 1; }
class Target { tag = 1; required(): number { return 1; } }

declare const gs: () => Source;
declare const gt: () => Target;

export const bad: () => Target = gs;
export const ok: () => Source = gt;
```

The first assignment should produce a type error because `Source` lacks `required()`. The reverse assignment should be accepted because `Target` satisfies all of `Source`'s requirements.

## Locally defined Map constructors

A class field initialized with `new Map<K, V>()` is incorrectly treated as a built-in `Map` even when the module defines its own value named `Map`.

```ts
class CustomMap<K, V> {
  hello(): string { return "hi"; }
}

const Map = CustomMap;

export class Holder {
  private _m = new Map<string, number>();
  okUse(): string { return this._m.hello(); }
}
```

The field should have type `CustomMap<string, number>`, and calling `this._m.hello()` should be accepted without errors, including in strict mode.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
