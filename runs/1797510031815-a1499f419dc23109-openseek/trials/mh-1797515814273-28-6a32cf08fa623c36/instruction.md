# Ignore comments separates rewritten documentation lines when an attribute is added

With **Ignore comments** enabled, both Token and Tree diffs can place an added attribute between the old and new versions of the documentation that precedes it. This makes the comments look like they have moved, even though only their wording has changed.

## Example

I noticed this when comparing changes to `encoding/hex/decode.mbt`.

Before:
```moonbit
///|
/// Error type for malformed hexadecimal input.
///
/// `Malformed(input)` reports that `input` has odd length or contains a
/// character that is not a hexadecimal digit.
#derive(@debug.Debug)
pub suberror Malformed {
  Malformed(StringView)
}
```

After:
```moonbit
///|
/// Error type for malformed hexadecimal input.
///
/// Raised when the input has odd length or contains a character that is not
/// a hexadecimal digit.
#visibility(change_to="abstract")
#derive(@debug.Debug)
pub suberror Malformed {
  Malformed(StringView)
}
```

## Actual behavior

The rewritten documentation appears on separate, one-sided rows, with the new `#visibility` attribute between the two versions. Even unchanged comment lines following a rewritten line can lose their alignment.

## Expected behavior

- In **Split** view, old lines 18 and 19 should be paired with new lines 18 and 19, respectively.
- In **Unified** view, all four versions of the rewritten comment lines should appear before the attribute on new line 20, with each old line followed by its new counterpart.
- All rewritten comments should remain marked as ignored. Only `#visibility(change_to="abstract")` should be highlighted as a code addition, with no code deletions.
- The same behavior should apply in Token and Tree modes, including when the diff falls back because of a parse error or graph limit.

Comment alignment should also work when attributes are removed, when comments appear after or between consecutive attributes, and when a documentation block contains repeated or unchanged lines around a rewrite. Each source line should appear exactly once and in source order, without disturbing surrounding code or crossing hunk boundaries.

Where the correspondence between rewritten comments is ambiguous, they should remain unpaired. Blank lines and `///|` separators should only be paired when they match exactly.

---
Repository: moonbit-community/moondiff (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
