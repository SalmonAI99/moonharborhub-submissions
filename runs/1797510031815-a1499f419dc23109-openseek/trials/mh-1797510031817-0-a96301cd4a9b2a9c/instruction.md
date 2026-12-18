# mtsc reports errors covered by `@ts-ignore` and `@ts-expect-error` and incorrectly rejects computed symbol union keys

## Description

When checking TypeScript sources with mtsc, I get diagnostics for statements that TypeScript accepts because they are preceded by `@ts-ignore` or `@ts-expect-error`. This produces false positives when checking existing TypeScript projects that intentionally suppress specific errors.

I also get unexpected type errors when using computed property keys whose types are unions of unique symbols.

## Directive comments are not respected

For example:

```ts
class C {
  constructor(readonly w: number) {}

  dispose() {
    //@ts-ignore
    this.w = 1;
  }

  update() {
    // @ts-expect-error
    this.w = 2;
  }

  other() {
    this.w = 3;
  }
}
```

mtsc reports read-only property assignment errors even for the assignments preceded by directives. Only the assignment in `other()` should produce an error.

The same problem occurs with incompatible variable initializers, invalid function arguments, and property accesses in conditional and loop expressions.

### Expected behavior

Both directives should suppress errors on the next eligible code line, consistent with TypeScript:

- Blank lines and intervening `//` comments should not prevent suppression.
- Directives without a space after `//`, such as `//@ts-ignore`, should work.
- A directive following code on the same line should apply to the next code line.
- Single-line block directives such as `/* @ts-ignore */` should work. A directive on the opening line of a multiline block comment should not suppress code following the block.
- Directives should work at the top level, inside functions and methods, in namespaces, and inside parenthesized arrow functions.
- A directive inside a multiline expression should suppress the covered error, such as an invalid argument in a multiline function call.

Suppression should remain local. For example:

```ts
function example(c: number) {
  // @ts-ignore
  if (c.nope) {
    const value: string = 123;
  }
}
```

The invalid property access in the condition should be suppressed, but the incompatible assignment inside the body should still be reported. The same distinction should apply to `while` and `for` statements.

A directive on the last statement of a function should not hide unrelated errors, such as a missing return path or an invalid parameter default in the next function.

## Computed keys with unique symbol unions

The following also produces an unexpected string index signature error:

```ts
declare const a: unique symbol;
declare const b: unique symbol;
declare const unionKey: typeof a | typeof b;
declare const mixedKey: typeof a | string;

declare function take(s: { [key: string]: string }): void;

take({ [unionKey]: 1 });
take({ [mixedKey]: 1 });
```

The first call should be accepted because every possible key is a symbol, so the string index signature does not constrain its value.

The second call should still report that `number` is not assignable to the string index type `string`, since the computed key may be a string.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
