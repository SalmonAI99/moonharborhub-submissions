# Checker reports incorrect narrowing and type compatibility errors in strict TypeScript code

I'm seeing several differences between `mtsc` and `tsc` when checking TypeScript with `strict: true`. Valid code gets rejected, particularly when working with cached values, callbacks and generic collections. Some invalid assignments also go undetected.

## Control-flow narrowing

- **Equality guards:** Comparing a possibly undefined value with a definitely defined value still produces an `object is possibly undefined` error on the equal branch. For example, `canvas === p.canvas && canvas.w()` should be valid when `p.canvas` is non-nullable. This should also work with reversed operands, inside `if` statements and after an early return on inequality. The unequal branch and comparisons where both operands may be nullish should retain the appropriate nullability.
- **Property existence checks:** Given `p: A | B`, where neither interface declares `k`, checking `"k" in p` should allow reading `p.k` as `unknown` while preserving the original union. The property should not be available on the negative branch or assignable directly to `number`. Checks on DOM unions such as `"clipboardData" in event` for `ClipboardEvent | DragEvent` should continue to expose the actual property type.
- **Nullish coalescing:** A variable initialized from `Map.get()` can remain possibly undefined after assigning a value with a non-nullish fallback. Assignments such as `v = v ?? "none"` or `lang = languages[key] ?? Lang.UNKNOWN` should allow the variable to be returned or passed to a function requiring a defined value. A fallback that can itself be undefined should not remove that possibility.

## Local bindings and inference

- **String destructuring:** With `const [, r, g] = hex`, where `hex` is a string, the checker treats the extracted values as undefined and can infer `r + g` as a number. Each character should be a `string`, and a rest binding should be a `string[]`. This should also work for string literals.
- **Function declarations:** Calls to functions declared later in the same scope lose their return types. For example, assigning `s.body = later(key)` can leave `s.body` typed as `Top | undefined` even when `later` explicitly returns `Top`. Function signatures should be available before their declarations in functions, nested functions, callbacks, blocks, branches and loops.
- **Reassigned callback locals:** A get-or-create callback that initializes a local with `Map.get()`, assigns a new value when it is undefined and then returns it can still be inferred as returning a possibly undefined value. Callers should see the defined return type when every path to the return provides a value.
- **Tuple-returning `.map()` callbacks:** Valid tuple results are rejected when their elements come from grouped declarations such as `const a = n, b = n + 1` or local `let` declarations. Returning `[a, b]` should satisfy a `[number, number][]` context when both values are numbers. Incorrect element types and tuple lengths should still be rejected, and `let s = "x"` should be treated as `string`, not the literal type `"x"`.

## Collections and type compatibility

- **Generic collection constructors:** Explicit type arguments on `new Map<K, V>()`, `new Set<T>()` and their weak variants can be lost, particularly on class fields without separate type annotations. `Map.get()` and `WeakMap.get()` should return `V | undefined`, preserving any declared `null` in `V`, and `Set.has()` should return `boolean`. Incompatible assignments and return types should produce diagnostics.
- **Structural function returns:** A function returning `{ a: number }` should be assignable to `() => A` when `A` declares `a: number`. A return value with `a: string` should still be rejected. Mutable `Map` and `Set` values should also be assignable to their corresponding readonly types, including when nested inside returned objects or generic callbacks.
- **Rest parameters and constructors:** A constructor typed as `new () => U` or `new (a: number, b: string) => U` is incorrectly rejected where `new (...args: any[]) => U` is expected. Functions and constructors with compatible fixed parameters should be accepted by targets ending in an array rest parameter, regardless of arity. Incompatible fixed parameters, rest element types and return types should still produce errors.

I would expect these cases to produce the same diagnostics as `tsc` under strict mode, without requiring additional type annotations or non-null assertions.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
