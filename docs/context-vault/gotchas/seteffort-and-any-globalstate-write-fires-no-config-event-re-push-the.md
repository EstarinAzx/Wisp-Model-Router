---
type: gotcha
project: wisp
previously_updated: 2026-07-14
updated: 2026-12-20
tags: [context, gotchas]
---

# `setEffort` (and any globalState write) fires no config event — re-push the panel yourself

**Status:** partial [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - The globalState event caveat remains. Model and effort persistence moved to Wisp home.

`setModel` mirrors into `wisp.model`, and the `onDidChangeConfiguration` listener re-`postState()`s the
panel. A **globalState** write (`wisp.models`, `wisp.effort`) triggers **no** event, so a mutation that only
touches globalState must call `panel.postState()` itself or the controlled input won't reflect the change.
`setEffort` does exactly this. Don't remove that line, and remember it for any future globalState-backed knob.

## Related

- [[gotchas]] — index
