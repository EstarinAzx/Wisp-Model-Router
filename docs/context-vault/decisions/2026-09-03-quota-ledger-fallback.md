---
type: decision
project: wisp
date: 2026-09-03
updated: 2026-12-20
tags: [context, decisions]
---

# Keep the last reading on an unmetered turn

In [2.0.47](../../../packages/tui/CHANGELOG.md) (#204), a new reading replaces the previous one only when the turn actually supplies meters. An unmetered turn can leave the same Provider in the ledger. Check both locations by Provider, and keep context tied to the matching model. See [mergeStatus](../../../packages/core/src/status.ts).

## Related

- [[decisions]]
- [[2026-07-30-the-statusline-finds-its-quota-by-provider-in-either-of-two-places]]
- [[2026-07-30-a-quota-window-belongs-to-the-account-a-context-reading-to-the-conversation]]
- [[an-empty-quota-ledger-is-usually-correct-not-broken]]
