# Incorrect TypeScript diagnostics for inherited constructors, nullable values, loop assignments, shadowed bindings and JSX type arguments

I'm seeing several differences between `ts-mbt` and `tsc` when checking TypeScript in strict mode. Valid code produces errors, while some invalid assignments and malformed JSX type arguments go unreported.

## Inherited constructor defaults

```typescript
enum DS { A = 0, B = 1 }
class Base { constructor(d: DS = DS.A) {} }
class Sub extends Base {}

new Base();
new Sub();
new Sub(DS.A, 2);
```

`new Sub()` reports `expected 1 argument(s), got 0`, even though `new Base()` is accepted.

The inherited constructor should accept zero or one argument. Passing two arguments should report `expected 0-1 argument(s), got 2`.

## Nullable variables initialized by factory and method calls

```typescript
type Nullable<T> = T | null | undefined | void;
class B { isError(): boolean { return false; } }
class X extends B {
  static create() { return new X(); }
  self() { return this; }
}

function example(x: X) {
  let a: Nullable<B> = X.create();
  let b: Nullable<B> = x.self();
  return a.isError() || b.isError();
}
```

The checker reports possibly nullish objects even though both calls return an instance. Initializing a variable with a factory call can produce different diagnostics from assigning the same call to an already declared variable.

Both forms should narrow the variable to a non-nullish type when the call cannot return a nullish value. This should also work for singleton factories and methods returning `this`. Calls that can return `undefined` should still produce a diagnostic when their result is dereferenced without a guard.

## Incorrect return type for unannotated getter methods

```typescript
interface Page { pageWidth: number }
interface Data { pages: Page[] }

class Skel {
  private _data: Nullable<Data>;
  getData() { return this._data; }

  read(i: number) {
    const data = this.getData();
    if (data == null) return;
    const { pages } = data;
    let p: Nullable<Page> = null;
    p = pages[i];
    return p.pageWidth;
  }
}
```

`getData()` behaves as though it returns `any`. This causes a spurious nullability error on `p.pageWidth` and allows incompatible assignments to go unnoticed.

The method should have the declared type of `_data`, including its nullable members. After the null check, `pages` should be `Page[]`, and assigning `pages[i]` to `p` should allow access to `p.pageWidth`. Assigning either the original method result or the destructured `pages` to a `string` should be rejected.

## Used-before-assignment errors through type aliases

```typescript
type Maybe<T> = T | undefined;
type OnlyNull<T> = T | null;

function example(): number {
  let e: Maybe<number>;
  return e as number;
}
```

This produces TS2454 (`variable 'e' is used before being assigned`). The same happens with `Nullable<number>`.

An alias that includes `undefined` should behave like the equivalent union written directly. A variable declared as `OnlyNull<number>` should still produce TS2454 because its type does not include `undefined`.

## Assignments inside loops are ignored after the loop

```typescript
class EV { e = 1; }
declare function handle(): number | string | EV;
declare const flag: boolean;

function example() {
  let result: number | string | EV = '';
  while (flag) {
    result = handle();
  }
  return result instanceof EV;
}
```

The `instanceof` expression produces TS2358 as though `result` could only be a string. This also happens with `for` and `for...of` loops, including conditional assignments inside the body.

The type after the loop should include values assigned inside it. An `instanceof` check on a genuinely primitive-only value should still be rejected, and variables declared in the loop header should remain scoped to the loop.

## Destructuring and loop variables incorrectly inherit outer types

```typescript
let a = 'outer';
{
  let { a } = { a: 1 };
  a = 2;
}
a.length;
```

The assignment `a = 2` is rejected as assigning a `number` to a `string`. Similar errors occur with array destructuring and shadowed `let` or `const` bindings in `for...in` and `for...of` headers, including destructured loop variables.

The inner binding should have its own type, and the outer binding should retain its original type after the block or loop. Incompatible assignments to the inner binding should still be rejected.

## Deleting properties whose type includes `unknown`

```typescript
type UnkAlias = unknown;
interface K {
  u: UnkAlias | number;
  w: unknown | number;
}
declare const k: K;

delete k.u;
delete k.w;
```

Both expressions incorrectly report that the operand of `delete` must be optional. These property types admit `undefined`, so both expressions should be accepted, regardless of whether `unknown` is written directly or through an alias.

## Missing syntax errors in JSX function type arguments

```tsx
declare function Box<T>(p: {}): any;
const a = (<Box<() => 0x>></Box>);
const b = <Box<() => 0x> />;
```

Neither malformed hexadecimal literal produces the expected TS1125 (`hexadecimal digit expected`) diagnostic.

Both paired and self-closing JSX elements should report the malformed literal in the function return type. Valid JSX text following a function type argument, such as `<Box<() => string>>08 px</Box>`, should remain accepted without numeric-literal errors.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
