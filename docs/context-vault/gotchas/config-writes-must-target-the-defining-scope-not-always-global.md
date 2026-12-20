---
type: gotcha
project: wisp
previously_updated: 2026-07-14
updated: 2026-12-20
tags: [context, gotchas]
---

# Config writes must target the defining scope, not always Global

**Status:** partial [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Defining scope matters for editor settings. Provider, model and custom URL migrated to Wisp home.

`setModel`/`setProvider`/`setBaseUrl` use `cfg().inspect()` (via `targetFor()`) to write the scope that already defines the value. A blind `ConfigurationTarget.Global` write under a workspace override is silently ineffective and the controlled panel select snaps back. See `targetFor()` in `src/extension.ts`.

## Related

- [[gotchas]] — index
- [[vs-code-wisp-settings-are-dead-knobs-except-maxtokens-temperature]]
