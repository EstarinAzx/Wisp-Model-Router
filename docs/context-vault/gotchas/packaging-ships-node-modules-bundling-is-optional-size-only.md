---
type: gotcha
project: wisp
previously_updated: 2026-07-14
updated: 2026-12-20
tags: [context, gotchas]
---

# Packaging ships node_modules — bundling is optional (size only)

**Status:** superseded [[2026-07-14-monorepo-execution-details-58-pr-70]] - Packaging now requires the bundled extension entry point. The old VSIX inventory is historical.

**Empirically verified:** `vsce package` includes production `dependencies`, so `node_modules/openai` is inside the `.vsix` and the extension runs installed without esbuild/webpack. (The earlier claim that it "won't ship without bundling" was wrong.) Bundling remains worth doing later to shrink the package — the unbundled `.vsix` is ~1402 files / 2.33 MB and vsce warns about it — but it is not a correctness blocker.

## Related

- [[gotchas]] — index
