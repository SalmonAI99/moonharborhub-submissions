# moon_config misses duplicate is-main options with mixed boolean values

`moon_config` 0.4.6 accepts a duplicate `is-main` option when one declaration is `true` and the other is `false`.

### Reproduction

Run this test with `moonbitlang/moon_config@0.4.6`.

```moonbit
test "duplicate is-main is rejected in both orders" {
  for source in [
    "options(\"is-main\": true, \"is-main\": false)",
    "options(\"is-main\": false, \"is-main\": true)",
  ] {
    let result = @moon_config.parse_moon_pkg(source)
    assert_true(!result.diagnostics.errors.is_empty(), msg=source)
  }
}
```

### Expected behavior

Both inputs report a duplicate `is-main` option, regardless of the values.

### Actual behavior

`diagnostics.errors` is empty for both inputs. `moonc syncheck moon.pkg` also accepts both on `moonc v0.10.22`. `moon check --target wasm` in a minimal module rejects either input with `duplicate key is-main`.

The options validator maps `is-main: true` to the `pkgtype` key before checking uniqueness. `is-main: false` keeps the original key, so the two declarations occupy different entries in the uniqueness check. Checking the original option names before normalization would catch this case and preserve the existing check for conflicts with an explicit `pkgtype` declaration.

---
Repository: moonbitlang/parser (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
