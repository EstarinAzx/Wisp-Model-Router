---
type: gotcha
project: wisp
previously_updated: 2026-07-14
updated: 2026-12-20
tags: [context, gotchas]
---

# Codex sign-out must write a tombstone, not delete the slot

The empty tombstone still distinguishes sign-out from first use. The storage slot moved to the shared auth store under ADR-0002.

`CodexAuth.signOut` stores an empty `{}` to `wisp.codexAuth` instead of `secrets.delete`. If it deleted, the
next `current()`/`isSignedIn()` would **re-import `~/.codex/auth.json`** (a Codex-CLI login) and instantly
re-sign-in — sign-out would never stick for a CLI user. A present-but-bearer-less blob reads as signed-out
*and* suppresses the import. Only an **unwritten** slot (undefined) triggers the one-time auth.json import; a
tombstone does not. Don't "simplify" sign-out back to a delete.

## Related

- [[gotchas]] — index
- [[2026-07-14-wisp-home-store-execution-details-59-pr-71]]
