---
type: decision
project: wisp
date: 2026-11-21
updated: 2026-12-20
tags: [context, decisions]
---

# Stop on an untimed Antigravity rejection

[2.2.14](../../releases/v2.2.14.md) scoped both cooldowns to the dispatched Antigravity model. [2.3.3](../../releases/v2.3.3.md) stops on `RESOURCE_EXHAUSTED` without retry timing and returns 429. Preserve the classified error, separate cooldowns and the rule against replay after delivery. This change establishes neither the provider's reason nor a successful restoration.

## Related

- [[decisions]]
- [[2026-07-30-a-classified-verdict-rides-on-the-error-not-its-message]]
- [[2026-07-29-retry-wraps-priming-cooldown-channels-are-separate-maps]]
