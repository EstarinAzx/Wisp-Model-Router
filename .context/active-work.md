---
type: active-work
project: wisp
updated: 2026-11-21
tags: [context, active-work, antigravity, release]
---

# Active Work

_Updated 2026-11-21 by Codex. Release revision `2b3e39a48c7730e98481b288069e912f6e1ead72`._

## Current focus

Resume the Antigravity 429 investigation when khitarashi returns. The goal is a successful Claude Code turn through Wisp using the existing Antigravity route. The retry fix shipped. Live bridged generation still fails, and the user explicitly declined a separate Gemini API integration. Preserve the Neon alias, credentials, and Bridge settings.

## Evidence at the pause

- On Nov 12-13 (NZ time), Carbon completed 808 Messages requests. On Nov 13 one conversation recorded a 429 and then successful completions seven seconds later. On Nov 17, nine Carbon requests across two Bridge streams returned 429. Claude Code 2.1.323 appears in both a successful Carbon reply and the Nov 17 failures. The persistent failures predate Neon and Wisp 2.3.x.
- Claude recorded the first Nov 17 failure at **09:16:29.205 UTC**, model `gemini-4-carbon-high`. The nine responses through 09:18:55 UTC contained only code 429, the generic message and `RESOURCE_EXHAUSTED`. The client retained no specific reason, quota metric, retry delay or provider request ID. Neon later showed the same symptom on `gemini-4-neon-xhigh`.
- During the Nov 21 NZ investigation, the catalog reported a Neon remaining fraction of 1 and a small generation request succeeded. A fresh Claude Code 2.1.329 turn (52,903-byte upstream request, 14 tools) received 429. Those observations alone do not isolate request size, tool use, or the limiting rule.
- A local fixture replayed the same Claude Code turn with 23 tools through the released 2.2.14 and 2.3.3 binaries. Their first request bodies matched after excluding generated request and session IDs. Against the simulated rejection, 2.2.14 sent six upstream attempts and 2.3.3 sent one. This comparison covers the tested turn; it does not reconstruct historical server state.
- Google's installed `agy` CLI completed both a simple Neon prompt and a coding task that returned an unpredictable marker from a local file. Wisp selected the intended model on the failing route. Google's FAQ documents the consumer-login restriction for Claude Code. Its role in these particular rejections is a hypothesis. [Google FAQ](https://antigravity.google/docs/faq)

## Pick up here

On resume, open the existing **Antigravity 429 support draft** in this Traycer task (`artifacts/antigravity-429-support/index.md`). It contains the UTC failure window, provider response and successful native comparison. Check for a support reply or other fresh provider evidence first. A provider-side trace or explicit reason tied to a failed turn would distinguish capacity, quota and client eligibility. Keep the draft private until the user authorizes sending it. If a concrete Wisp defect emerges, reproduce it locally and verify a successful end-to-end turn before claiming restoration.

The investigation is paused at the user's request. The resuming coordinator owns follow-through. No review, worker, support submission or reply is pending.

## Completed release

Khitarashi requested "Release and install the Wisp retry fix." Wisp **2.3.3** and VS Code companion **1.14.16** were released and installed. The installed Windows binary surfaced the simulated untimed rejection after one upstream attempt and instructed Claude Code to stop retrying. The installed extension bundles matched the published and locally verified bundles. All 2,180 core tests, 242 TUI tests, 44 terminal snapshots, and four platform builds passed. The earlier README screenshot update is on main at `a55c6c2`. [PR #243](https://github.com/EstarinAzx/Wisp-Model-Router/pull/243) | [Release](https://github.com/EstarinAzx/Wisp-Model-Router/releases/tag/v2.3.3) | [Workflow](https://github.com/EstarinAzx/Wisp-Model-Router/actions/runs/44730987975)

- In the `fix/neon-message-retries` worktree, `out/release-2.3.3/installation.json` and `published/verification.json` record the installed and published hashes. The npm wrapper matched the registry archive. All five GitHub assets were verified. At the release check, Linux x64 and Intel macOS optional npm packages still relied on the verified GitHub fallback.
- [[review-policy]] governs new implementation. The `neon-message-retries` checkpoint passed at **1/3** on `3f8febd`, and `release-wisp-2.3.3` passed at **1/3** on `c998c32`. Both reviews raised zero issues. See `out/neon-429/review.json` and `out/release-2.3.3/review.json` in that worktree. The release tree matches the reviewed head. The previous 2.3.2 release checkpoint remains closed at **3/3**.
- Context is versioned on main. The separate working-tree edit to [[flows]] belongs to the user. Earlier held work stays in [[release-follow-ups]].

## Related

- [[pick-up]]
- [[overview]]
- [[review-policy]]
- [[release-follow-ups]]
- [[flows]]
