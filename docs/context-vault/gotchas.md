---
type: gotchas-index
project: wisp
previously_updated: 2026-09-04
updated: 2026-12-20
tags: [context, gotchas]
---

# Gotchas

Resolved entries retain the original symptoms and the version or change that fixed them. Check the affected version before applying a workaround.

## Bridge and provider protocols

- [[a-tool-schema-the-wire-rejects-fails-every-turn-not-one-tool]] [partial] [[2026-09-04-the-server-not-the-proto-says-which-schema-fields-are-required]] - Schema repair
- [[kimi-in-a-model-string-names-the-kimi-code-oauth-row-not-opencode-go]] - Kimi vs OpenCode Go
- [[a-live-negative-on-this-wire-is-usually-the-fixture-or-the-model]] - Live fixture controls
- [[the-anthropic-door-does-not-use-the-executor-records]] - Second protocol coverage
- [[readablestream-error-discards-the-queued-chunks]] - Stream error queues
- [[a-door-commits-its-200-head-before-the-upstream-request-has-run]] [resolved] - Priming #167
- [[codex-502-input-exceeds-context-window-is-the-providers-limit-not-the-bridge]] [partial] [[2026-07-29-codex-failures-classified-unmatched-stays-502]] - Context error
- [[no-fill-in-middle-fim-on-the-zen-endpoint]] - Zen FIM
- [[model-ids-are-bare-on-zen-go-v1-the-opencode-prefix-is-rejected]] - Bare Go IDs
- [[a-shared-credential-provider-must-set-keyid-or-its-hidden-from-the]] - Shared key ID
- [[served-models-are-reasoning-models-strip-think-and-dont-cap-tokens]] - Reasoning tokens
- [[ollama-cloud-base-url-is-v1-not-api-v1]] - Ollama Cloud URL
- [[cline-tos-and-why-copilot-cursor-were-dropped]] - Provider exclusions
- [[codex-bearer-is-the-access-token-not-the-exchanged-api-key]] - Codex bearer
- [[codex-reasoning-models-require-a-reasoning-object-and-gpt-5-codex-is]] - Reasoning object
- [[codex-sign-out-must-write-a-tombstone-not-delete-the-slot]] - Sign-out tombstones
- [[codex-responses-requires-a-non-empty-instructions-default-it-for]] - Required instructions
- [[codex-responses-input-assistant-content-is-output-text-user-system-is]] - Responses part types
- [[codex-caps-come-from-codexmodelcaps-not-models-dev-and-it-is-vision]] [superseded] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Account caps
- [[codex-tools-must-be-strict-and-a-replayed-function-call-needs-only]] - Strict native tools
- [[anthropic-oauth-a-valid-token-still-429s-without-the-claude-code]] - OAuth fingerprint
- [[effort-levels-are-not-one-ladder-xhigh-and-max-are-independent-per]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Codex effort
- [[the-bridge-anthropic-door-forwards-codex-tools-non-strict-external]] - External tool schemas
- [[model-cant-see-the-image-over-the-bridge-read-images-n-in-the-log]] - Image evidence
- [[widening-a-client-stream-event-union-breaks-else-narrowing-vitest]] - Stream unions
- [[a-shared-bearer-rule-or-the-oauth-row-401s-on-half-the-paths]] [resolved] - Shared bearer #170
- [[the-schema-cleaner-is-safe-because-of-its-walker-not-only-its-scope]] - Schema walker

## Caching, transcripts and context

- [[2026-09-04-the-fable-cache-rebill-is-the-backend-not-wisp]] - Fable control
- [[2026-09-03-the-volatile-tail-must-sit-behind-every-message-breakpoint]] - Volatile tail placement
- [[a-live-picker-in-front-of-a-pinned-client-fingerprint-drifts-apart]] - Client version drift
- [[cc-transcript-rows-are-blocks-not-messages]] - Transcript block counting
- [[claude-code-can-refuse-a-turn-before-the-bridge-ever-sees-it]] - Local context refusal
- [[advisor-toggle-forks-the-cache-prefix-two-variants]] - Advisor cache forks
- [[buildanthropicmessagesbody-must-not-mutate-caller-rawcontent]] [resolved] - Replay copy 2.0.22
- [[anthropic-cache-ttl-flip-busts-the-prefix-mid-session]] [resolved] - TTL fix 2.0.20
- [[claude-code-advisor-is-endpoint-gated-past-the-bridge]] [resolved] - Advisor 2.0.21

## Quota, routing and Slot

- [[a-new-quota-source-is-cheapest-to-validate-against-one-already-trusted]] - Quota cross-checks
- [[the-usage-payload-names-most-of-its-buckets-in-unstable-codenames]] - Usage bucket names
- [[a-picked-alias-reaches-the-statusline-prefixed-claude-wisp]] [resolved] - Slot 1.7.3
- [[a-cancelled-response-body-cannot-test-whether-a-counter-decrements]] - Drain response bodies
- [[the-statusline-duplicates-resolveroute-and-drifts]] - Resolver drift
- [[an-empty-quota-ledger-is-usually-correct-not-broken]] [partial] [[2026-09-03-quota-ledger-fallback]] - Fallback
- [[the-wisp-badge-runs-from-the-repo-checkout-not-the-plugin-cache]] - Badge source path
- [[status-json-is-global-so-it-cannot-observe-another-session]] - Cross-session readings
- [[slot-skill-has-two-copies-personal-vs-plugin]] [partial] [[2026-07-17-slot-plugin-only-session-awareness-hook-badge]] - Cache matters
- [[accidental-tui-open-rewrites-all-family-routes]] - Accidental TUI launch
- [[bridged-family-routes-bound-to-anthropic-burn-max-quota]] - Anthropic quota spend
- [[both-oauth-providers-ship-quota-headers-codex-rejects-gpt-5-3-codex]] [partial] [[2026-07-29-a-model-list-is-not-an-accepted-list-whitelist-the-probed-ids]] - Default changed

## VS Code, storage and the terminal

- [[a-bom-in-wisp-config-silently-empties-the-whole-config]] [resolved] - BOM fix #181
- [[select-mouse-leans-on-opentui-privates]] - Mouse internals
- [[opentui-rows-garble-on-small-terminals-without-wrapmode-none-and]] - Small terminals
- [[ts7-drops-types-auto-include-when-types-unset]] - Node types
- [[opentui-selects-are-invisible-without-an-explicit-height-and-bare]] - Select height
- [[webview-csp-tailwind-v4]] - Tailwind CSP
- [[two-typescript-configs-must-stay-separate]] - Separate TS configs
- [[vite-asset-names-must-be-deterministic]] - Fixed asset names
- [[config-writes-must-target-the-defining-scope-not-always-global]] [partial] [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Store migration
- [[server-error-bodies-can-leak-the-key-sanitize-before-posting-to-the]] - Redact errors
- [[key-is-write-only-across-the-webview-boundary]] - Write-only keys
- [[output-channel-logs-persist-on-disk-read-them-to-debug-a-users-error]] - Output log retention
- [[packaging-ships-node-modules-bundling-is-optional-size-only]] [superseded] [[2026-07-14-monorepo-execution-details-58-pr-70]] - Bundled VSIX
- [[the-provider-selector-is-a-key-redirect-vector-keep-it-out-of]] - Provider redirection
- [[vs-code-wisp-settings-are-dead-knobs-except-maxtokens-temperature]] - Editor settings
- [[unit-testable-logic-must-live-vscode-free-in-catalog-ts-not-in]] - Editor-free tests
- [[dont-make-the-inquire-edit-span-the-whole-file-the-model-mangles]] [partial] [[2026-06-17-edit-blocks-built-slice-8-exact-match-fails-safe-extractedittext]] - Edit blocks
- [[edit-blocks-are-flaky-with-reasoning-models-the-failure-is-safe-and]] - Unmatched edits
- [[the-chat-ctrl-i-picker-hard-filters-on-toolcalling-a-text-only-model]] - Picker tool filter
- [[two-wisp-extensions-at-once-already-registered-warnings-a-stale-panel]] - Duplicate installs
- [[seteffort-and-any-globalstate-write-fires-no-config-event-re-push-the]] [partial] [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Shared store
- [[bridge-copilot-env-vars-reach-only-terminals-opened-after-start-38]] - New terminals only
- [[the-standalone-gui-copilot-app-does-not-route-through-the-bridge-b]] - Standalone Copilot
- [[copilot-cli-label-is-a-launch-snapshot-running-terminals-follow-the]] - Launch labels
- [[ctrl-r-in-the-extension-dev-host-runs-the-stale-build-recompile-first]] - Rebuild before reload

## Testing, releases and handoffs

- [[an-upgraded-package-does-not-touch-the-process-already-running]] - Restart stale processes
- [[a-bundled-dependency-is-not-a-face-but-every-face-carries-it]] - Bundled core changes
- [[a-marker-grep-proves-nothing-without-a-marker-present-in-both]] - Marker controls
- [[a-surfaces-section-written-before-the-window-closes-is-stale-at-the-cut]] - Recheck the release range
- [[a-branch-cut-from-an-unpushed-main-sweeps-it-into-the-squash]] - Unpushed main commits
- [[loadcodeassist-answers-with-the-account-email-inside-it]] - Redact account email
- [[relay-legs-on-this-repo-must-spawn-native-claude]] - Relay binary and quoting
- [[a-sandboxed-live-check-dies-by-port-not-by-pkill]] - Isolate by port
- [[verifying-a-fix-release-needs-the-previous-version-as-a-control]] - Baseline comparisons
- [[a-handoff-cannot-predict-a-queue-state-its-own-last-step-changes]] - Queue changes at handoff
- [[harvest-tickets-carry-body-text-blockers-not-native-links]] - Issue dependency text
- [[live-verify-the-bridge-from-source-isolated-wisp-home-on-a-spare-port]] - Isolated Bridge checks
- [[powershell-profile-env-masks-session-env]] - Profile overrides
- [[testing-the-bridge-from-powershell-curl-exe-mangles-inline-json-use]] - PowerShell JSON
- [[npm-spam-filter-a-green-publish-can-vanish-minutes-later]] - npm removal
- [[github-runners-macos-13-is-a-zombie-label-opentui-selects-is]] - macOS runners

## Related

- [[overview]]
