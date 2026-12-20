---
type: decisions-index
project: wisp
previously_updated: 2026-11-11
updated: 2026-12-20
tags: [context, decisions]
---

# Decisions

Newest first. Follow replacement links for changed rules. Each note retains the evidence and original scope. Link major decisions to the ADR in `docs/adr/`.

## November 2026

- [[2026-11-21-antigravity-retry-boundary]] - Untimed 429
- [[2026-11-20-claude-exact-context]] - Exact Claude profiles
- [[2026-11-11-vscode-context-and-replay-boundaries]] - VS Code replay and budgets
- [[2026-11-11-explicit-quota-refresh]] - Quota refresh

## September 2026

- [[2026-09-08-codex-wisp-native-contract-before-implementation]] - Native Codex contract #208
- [[2026-09-08-codex-model-routes]] - Codex routes
- [[2026-09-07-codex-cache-identity-and-ordered-notes]] - Codex cache identity
- [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Account discovery and Ultra
- [[2026-09-04-the-fable-cache-rebill-is-the-backend-classify-dont-chase]] - Fable rebilling controls
- [[2026-09-04-the-server-not-the-proto-says-which-schema-fields-are-required]] - Schema repair for missing items
- [[2026-09-03-quota-ledger-fallback]] - Headerless turns
- [[2026-09-02-the-advertised-claude-cli-version-is-a-per-model-floor]] - Claude version floor

## August 2026

- [[2026-08-14-antigravity-effort-reaches-only-the-tiered-rows]] - Tiered Antigravity effort
- [[2026-08-14-antigravity-model-list-is-live-static-is-fallback]] - Live Antigravity picker
- [[2026-08-14-the-usage-endpoint-is-the-same-ledger-reached-without-a-turn]] [partial] [[2026-11-11-explicit-quota-refresh]] - Refresh shipped
- [[2026-08-14-a-cursor-provider-has-no-wire-to-route-through]] - Cursor feasibility
- [[2026-08-05-a-duplicated-resolver-is-fixtured-with-what-its-caller-sends-not-what-its-source-names]] - Statusline fixtures

## July 2026

- [[2026-07-30-the-statusline-finds-its-quota-by-provider-in-either-of-two-places]] [partial] [[2026-09-03-quota-ledger-fallback]] - Eviction changed
- [[2026-07-30-an-advertised-ceiling-that-never-decrements-is-not-a-meter]] - Meter evidence #200
- [[2026-07-30-a-quota-window-belongs-to-the-account-a-context-reading-to-the-conversation]] [partial] [[2026-09-03-quota-ledger-fallback]] - Retain prior quota
- [[2026-07-30-a-surfaces-section-is-checked-against-the-code-not-copied-from-the-ticket]] - Release coverage #192
- [[2026-07-30-the-antigravity-arm-is-not-a-copy-of-the-anthropic-arm]] - Anthropic adapter differences
- [[2026-07-30-a-classified-verdict-rides-on-the-error-not-its-message]] [partial] [[2026-11-21-antigravity-retry-boundary]] - Untimed 429
- [[2026-07-29-a-public-repo-is-a-publishing-decision-not-a-commit]] - Publication approval
- [[2026-07-29-a-retyped-sse-fixture-cannot-catch-a-crlf-framing-bug]] - CRLF fixtures
- [[2026-07-29-antigravity-narrow-port-never-mint-opaque-tool-ids]] [partial] [[2026-11-11-vscode-context-and-replay-boundaries]] - Native replay
- [[2026-07-29-never-overwrite-a-store-we-could-not-parse]] - Store integrity (ADR-0004)
- [[2026-07-29-a-release-cut-names-its-surfaces-npm-is-one-of-three]] - Release surfaces
- [[2026-07-29-quota-is-a-side-channel-not-a-bridge-stream-event]] [partial] [[2026-07-30-a-quota-window-belongs-to-the-account-a-context-reading-to-the-conversation]] - Ledger added
- [[2026-07-29-a-model-list-is-not-an-accepted-list-whitelist-the-probed-ids]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Fixed list retired
- [[2026-07-29-oauth-credentialed-but-keyed-on-the-wire-resolves-at-the-keyfor-seam]] - Kimi bearer resolution
- [[2026-07-29-chat-completions-usage-is-a-sibling-mapper-not-a-shared-one]] - Chat Completions usage
- [[2026-07-29-retry-wraps-priming-cooldown-channels-are-separate-maps]] [partial] [[2026-11-21-antigravity-retry-boundary]] - Retry eligibility
- [[2026-07-29-two-doors-share-the-error-answer-not-the-request]] [partial] [[2026-07-29-retry-wraps-priming-cooldown-channels-are-separate-maps]] - Retry location
- [[2026-07-29-codex-failures-classified-unmatched-stays-502]] - Codex error mapping
- [[2026-07-29-cliproxyapi-harvest-scoped-minimum-record-usage-first]] - CLIProxyAPI scope #164
- [[2026-07-28-codex-caps-fallback-tiers-picker-fix-ships-in-the-vsix]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Drop tier guesses
- [[2026-07-25-truncation-reason-rides-out-of-band-marker-gated-on-answer-text]] - Truncation and stop reasons
- [[2026-07-25-1m-tier-is-a-harness-label-not-a-wire-model]] [partial] [[2026-11-20-claude-exact-context]] - Exact profiles
- [[2026-07-23-usage-limit-cooldown-family-fallback-only]] [partial] [[2026-07-29-retry-wraps-priming-cooldown-channels-are-separate-maps]] - Separate clocks
- [[2026-07-21-server-cache-diagnosis-adopted]] - Server cache diagnostics
- [[2026-07-21-beta-selection-model-gated-exclusion]] - Model-specific betas
- [[2026-07-21-session-id-per-process-metadata-identity]] - Anthropic session identity
- [[2026-07-21-anthropic-oauth-fingerprint-unvalidated]] - Billing fingerprint probe
- [[2026-07-21-positioned-mid-conversation-system-matters]] - Positioned system turns
- [[2026-07-21-advisor-usage-iterations-shape]] - Advisor accounting
- [[2026-07-20-system-split-at-client-marker]] [partial] [[2026-07-21-positioned-mid-conversation-system-matters]] - Keep the split
- [[2026-07-20-row-based-routing-snapshots-cli]] - Routing snapshots
- [[2026-07-19-advisor-cache-control-mutation-and-reviewer-frame]] - Advisor replay and framing
- [[2026-07-19-wisp-native-advisor-via-door-server-tool]] - Advisor server tool
- [[2026-07-18-anthropic-cache-ttl-is-fixed-per-path-not-turn-count]] - Stable cache TTL
- [[2026-07-18-vscode-panel-mirrors-tui-bridge-no-env-snippets]] [partial] [[2026-07-19-wisp-native-advisor-via-door-server-tool]] - Remove warning
- [[2026-07-18-openclaude-cache-control-steal-list]] [partial] [[2026-07-18-anthropic-cache-ttl-is-fixed-per-path-not-turn-count]] - Replace turn count
- [[2026-07-18-real-usage-meter-forward-not-synthesize]] [partial] [[2026-07-29-cliproxyapi-harvest-scoped-minimum-record-usage-first]] - More usage sources
- [[2026-07-18-slot-parallel-per-family-leases]] [partial] [[2026-07-20-row-based-routing-snapshots-cli]] - CLI owns recovery
- [[2026-07-18-thinking-passthrough-raw-sidecar]] - Thinking replay
- [[2026-07-17-wisp-router-gets-its-own-changelog]] - Changelog ownership
- [[2026-07-17-slot-plugin-only-session-awareness-hook-badge]] [partial] [[2026-07-20-row-based-routing-snapshots-cli]] - Snapshot state
- [[2026-07-17-bridge-idempotent-on-showlog-panel-command-first-headless-cli]] - Bridge commands and logs
- [[2026-07-17-slot-skill-ships-as-repo-plugin-marketplace]] [partial] [[2026-07-17-slot-plugin-only-session-awareness-hook-badge]] - Plugin only
- [[2026-07-17-slot-skill-lease-file-explicit-restore]] [partial] [[2026-07-18-slot-parallel-per-family-leases]] - Independent rows
- [[2026-07-16-anthropic-cache-breakpoints-are-wisp-placed]] [partial] [[2026-07-20-system-split-at-client-marker]] - Read split marker
- [[2026-07-16-routing-cli-plus-slot-skill-not-mcp]] - Routing CLI vs MCP
- [[2026-07-16-providers-submenu-is-the-provider-hub-106]] - Provider action menu
- [[2026-07-16-typescript-7-native-compiler-upgrade]] - TypeScript 7
- [[2026-07-15-anthropic-door-must-honor-stream-false-model-validation]] - JSON validation probes
- [[2026-07-15-catalog-ts-modularization-plan-deferred]] - Four modules extracted
- [[2026-07-15-grok-xai-oauth-provider-shipped-live-verified]] - Grok delivery and billing limits
- [[2026-07-15-grok-xai-oauth-provider-planned-epic-91]] - Grok plan #91
- [[2026-07-15-87-88-fix-landed-anthropicstream-guards-content-less-turns-streaming]] [partial] [[2026-07-25-truncation-reason-rides-out-of-band-marker-gated-on-answer-text]] - Stop reason
- [[2026-07-15-diagnosis-claude-wisp-empty-or-malformed-response-http-200-is-our-end]] - HTTP 200 diagnosis
- [[2026-07-15-alias-only-model-list-defaults-on-spec-78-ticket-81]] - Alias-only defaults
- [[2026-07-14-release-delivery-one-dispatcher-binary-scoped-platform-packages]] - Binary distribution
- [[2026-07-14-routing-map-edits-are-pure-core-fns-refusal-undefined-65-pr-77]] - Pure map edits
- [[2026-07-14-claude-wisp-launcher-execution-details-64-pr-76]] - Launcher probe and exit
- [[2026-07-14-both-faces-host-the-bridge-a-port-collision-fails-loud-63-pr-75]] [partial] [[2026-07-17-bridge-idempotent-on-showlog-panel-command-first-headless-cli]] - No toggle
- [[2026-07-14-test-is-explicit-target-only-failures-are-the-backends-own-words-62]] - Explicit test target
- [[2026-07-14-oauth-managers-live-in-core-active-signed-in-61-pr-73]] - OAuth and selection
- [[2026-07-14-tui-mvp-execution-details-60-pr-72]] - TUI catalogue
- [[2026-07-14-panel-stays-two-full-faces-over-one-backend-66-cancelled]] - Panel retained
- [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Shared store (ADR-0002)
- [[2026-07-14-monorepo-execution-details-58-pr-70]] [partial] [[2026-07-14-oauth-managers-live-in-core-active-signed-in-61-pr-73]] - Manager location
- [[2026-07-14-wisp-tui-arc-prd-57]] [partial] [[2026-07-14-panel-stays-two-full-faces-over-one-backend-66-cancelled]] - Keep both faces
- [[2026-07-14-door-vision-tool-result-images-hoist-into-the-turns-images]] - Tool-result images
- [[2026-07-13-bridge-routing-map-fixed-families-exact-aliases-no-patterns]] [partial] [[2026-09-08-codex-model-routes]] - Exact Codex routes
- [[2026-07-13-oauth-model-lists-caps-go-live-from-models-dev]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Codex only
- [[2026-07-13-the-door-honors-claude-codes-effort-reverses-the-panel-effort-only]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Codex effort
- [[2026-07-13-the-bridge-door-forwards-codex-tools-strict-false-external-toolsets]] - External tools
- [[2026-07-13-gate-44-verdict-picker-filters-plain-ids-claude-wisp-aliases-inbound]] [partial] [[2026-07-15-alias-only-model-list-defaults-on-spec-78-ticket-81]] - Alias discovery
- [[2026-07-13-bridge-anthropic-door-claude-code-as-a-bridge-consumer-prd-43-slices]] [partial] [[2026-07-15-anthropic-door-must-honor-stream-false-model-validation]] - Allow non-streaming

## June 2026

- [[2026-06-24-copilot-cli-shows-the-real-model-name-via-active-provider-routing]] [partial] [[2026-07-13-bridge-routing-map-fixed-families-exact-aliases-no-patterns]] - Route precedence
- [[2026-06-24-anthropic-over-the-bridge-40]] - Anthropic via Chat
- [[2026-06-24-bridge-39-built-codex-over-the-bridge-pure-reuse-of-the-lm-chat]] - Codex via Chat
- [[2026-06-24-bridge-38-built-panel-control-generated-secret-copilot-env-injection]] [partial] [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Secret storage
- [[2026-06-24-bridge-37-built-the-http-listener-keyed-walking-skeleton-live-verified]] - Listener and keyed requests
- [[2026-06-24-bridge-36-built-the-pure-protocol-translator-trust-boundary-guards]] - Protocol guards
- [[2026-06-24-bridge-35-vs-code-copilot-cli-env-var-passing-gate]] - Terminal injection
- [[2026-06-23-the-bridge-an-outward-facing-local-openai-compatible-endpoint-prd-34]] [partial] [[2026-07-13-bridge-anthropic-door-claude-code-as-a-bridge-consumer-prd-43-slices]] - Second protocol
- [[2026-06-23-anthropic-max-effort-picker-mirrors-the-first-party-effort-slider-32]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Codex clamp retired
- [[2026-06-23-anthropic-thinking-effort-parity-slice-31-branch-feat-anthropic]] - Adaptive thinking
- [[2026-06-23-anthropic-tool-calling-parity-slice-30-the-toolcalling-flag-is-now]] - Anthropic tools
- [[2026-06-23-anthropic-native-chat-streaming-slice-29-model-spec-1m-caps-effort]] [partial] [[2026-06-23-anthropic-tool-calling-parity-slice-30-the-toolcalling-flag-is-now]] - Tools implemented
- [[2026-06-23-anthropic-tracer-built-slice-28-the-live-429-resolved-the-recognition]] - Recognition probe
- [[2026-06-22-anthropic-oauth-provider-prd-27-scope-architecture-accepted-risk]] [partial] [[2026-07-14-oauth-managers-live-in-core-active-signed-in-61-pr-73]] - Shared auth
- [[2026-06-21-codex-effort-label-slice-25-prd-23-complete]] - Effort labels
- [[2026-06-21-codex-effort-built-slice-24-scale-widened-to-include-xhigh]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Account efforts
- [[2026-06-20-codex-effort-control-prd-23]] [partial] [[2026-06-21-codex-effort-built-slice-24-scale-widened-to-include-xhigh]] - Scale expanded
- [[2026-06-19-released-v1-1-0-reposition-wisp-as-a-copilot-harness-model-router]] - v1.1 positioning
- [[2026-06-19-codex-tool-calling-parity-slice-15-the-toolcalling-flag-is-now-honest]] - Codex tool calls
- [[2026-06-19-codex-in-native-chat-slice-14-visible-streaming-on-real-caps-vision]] [partial] [[2026-09-06-codex-discovery-is-account-metadata-ultra-is-orchestration]] - Account metadata
- [[2026-06-19-codex-tracer-built-slice-13-live-round-trip-resolved-the-request]] [partial] [[2026-06-20-codex-effort-control-prd-23]] - Configurable effort
- [[2026-06-18-zen-go-split-built-slice-12-keyid-shared-credential-added]] - Shared credential
- [[2026-06-18-opencode-zen-go-split-rename-id-add-the-real-zen]] - Zen and Go IDs
- [[2026-06-18-codex-provider-supersede-the-no-oauth-adr-subscription-backed]] [partial] [[2026-07-14-wisp-home-store-execution-details-59-pr-71]] - Shared credentials
- [[2026-06-18-drop-the-context-guess-table-keep-the-vision-fallback-resolves-the]] - Neutral context fallback
- [[2026-06-18-released-v1-0-0]] - v1.0 release
- [[2026-06-18-context-window-is-decomposed-into-input-output-display-correctness]] - Context arithmetic
- [[2026-06-18-read-real-context-vision-live-from-models-dev-the-big-one]] [partial] [[2026-06-18-drop-the-context-guess-table-keep-the-vision-fallback-resolves-the]] - Neutral fallback
- [[2026-06-18-tool-calling-vision-passthrough-honest-capabilities]] - Tools and images
- [[2026-06-18-lm-chat-provider-slice-7-built-hitl-gate-resolved]] - Native chat API
- [[2026-06-17-edit-blocks-built-slice-8-exact-match-fails-safe-extractedittext]] - Exact block application
- [[2026-06-17-inquire-edit-fidelity-search-replace-edit-blocks-supersedes-whole]] - Search and replace
- [[2026-06-17-completion-removed-slice-5-lands-the-pivots-one-way-step]] [partial] [[2026-06-17-edit-blocks-built-slice-8-exact-match-fails-safe-extractedittext]] - Parser cleanup
- [[2026-06-17-scope-pivot-remove-completion-evolve-inquire-into-an-inline-chat]] [partial] [[2026-06-17-inquire-edit-fidelity-search-replace-edit-blocks-supersedes-whole]] - Targeted edits
- [[2026-06-16-extract-pure-cores-to-a-vscode-free-module-vitest-for-unit-tests]] - Editor-free test cores
- [[2026-06-15-multi-provider-a-provider-catalog-config-only-api-key-openai]] [partial] [[2026-06-18-codex-provider-supersede-the-no-oauth-adr-subscription-backed]] - OAuth exception
- [[2026-06-15-rebrand-to-wisp-product-provider-split-issue-3]] - Wisp naming
- [[2026-06-15-inquire-built-spike-confirmed-resolves-the-2026-06-14-unproven-risk]] [superseded] [[2026-06-17-scope-pivot-remove-completion-evolve-inquire-into-an-inline-chat]] - Ghost text retired
- [[2026-06-14-inquire-a-manual-whole-file-insertable-code-suggestion-new-feature]] [superseded] [[2026-06-17-scope-pivot-remove-completion-evolve-inquire-into-an-inline-chat]] - Append-only retired
- [[2026-06-10-panel-activity-indicator-via-a-dedicated-activity-message]] - Panel activity
- [[2026-06-10-comment-line-clunk-deterministic-guard-not-prompt-only]] [superseded] [[2026-06-17-completion-removed-slice-5-lands-the-pivots-one-way-step]] - Completion removed
- [[2026-06-10-uncapped-tokens-strip-reasoning-corrects-decision-2]] - Uncapped reasoning
- [[2026-06-10-bare-model-ids-required-corrects-decision-5]] - Bare model IDs
- [[2026-06-10-side-panel-implementation-post-review]] [partial] [[2026-07-14-monorepo-execution-details-58-pr-70]] - Bundle extension
- [[2026-06-10-side-panel-feature-planned]] [partial] [[2026-06-17-completion-removed-slice-5-lands-the-pivots-one-way-step]] - Toggle removed
- [[2026-06-10-inline-completion-design-review]] [superseded] [[2026-06-17-completion-removed-slice-5-lands-the-pivots-one-way-step]] - Completion retired

## Related

- [[overview]]
- [[oauth-recon]]
