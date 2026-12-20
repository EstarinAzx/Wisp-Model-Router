---
type: decision
project: wisp
date: 2026-11-11
updated: 2026-12-20
tags: [context, decisions]
---

# Account usage refresh is explicit

[2.2.8](../../releases/v2.2.8.md) shipped explicit Anthropic and Codex quota refresh with a shared five-minute cooldown. Plain quota reads and Slot use the account-bound cache without requesting a turn. This complements passive headers. The earlier deferral records the original scope of #207 and is not a current ticket status.

## Related

- [[decisions]]
- [[2026-08-14-the-usage-endpoint-is-the-same-ledger-reached-without-a-turn]]
