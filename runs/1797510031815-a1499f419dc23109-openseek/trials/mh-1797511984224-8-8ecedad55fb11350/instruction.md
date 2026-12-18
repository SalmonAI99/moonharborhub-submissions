# `mtsc` JavaScript module no longer exposes `checkModuleGraph` correctly on MoonBit 1.0 RC

After upgrading to MoonBit 1.0 RC, I can no longer use the `mtsc` JavaScript module with Vite as expected. The `checkModuleGraph` entry point that the Vite integration relies on is unavailable, preventing module graph checking.

**Expected behavior**

- `mtsc` should build as a JavaScript library that can be imported by external consumers.
- `checkModuleGraph` should remain available as a named JavaScript export so existing Vite integrations continue to work without changes.
- The previously removed `checkSource` and `checkModuleSources` entry points should remain absent from the public JavaScript API.

---
Repository: mizchi/ts-mbt (MoonBit). The code is in the current directory. Run tests with `moon test`. There is no network access.
