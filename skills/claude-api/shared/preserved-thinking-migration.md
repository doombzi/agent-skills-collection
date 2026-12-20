# Preserved Thinking - Keeping Earlier Reasoning Valid Across a Conversation

> **If you arrived via `/claude-api preserved-thinking-migration` (or opened this file directly):** execute the steps below in order rather than summarizing the guide back to the user. Presenting the break profile, the ranked causes, and the measured result of each fix IS part of the execution. Start with Step 0 and finish with Step 4's two deliverables: the break profile and the changes. Open each step's detail file before doing that step.

Preserved thinking is measured in **conversations that keep their reasoning, not requests that pass**. One edit to an earlier turn invalidates every thinking block after it, and the same stale block fails again on every later request that replays it.

**What the check is.** On models with preserved thinking (Claude Fable 5.2, Claude Mythos 5.2, Claude Fable 5.1, Claude Mythos 5.1, Claude Opus 5.5, Claude Sonnet 5.5, and Claude Haiku 5.5 today; the Prefix checks page lists the models and says to go append-only), each `thinking` block's `signature` records the conversation that produced it - the top-level `system` prompt, the set of `tools`, and every message before the block - and the model that produced it. On replay the API recomputes that record from what you sent and requires a match; a separate model check decides whether the current model can read the block at all (`shared/preserved-thinking-migration/causes.md`, "Switching models mid-conversation"). Integrations that change nothing already sent, even indirectly, never notice. Integrations that rewrite earlier turns - truncation, client-side compaction, a re-rendered system prompt, a tool list that grows when a plugin connects, a per-turn reminder injected then stripped, old tool results trimmed later, media dropped by a size cap, a lossy round trip through the app's own message types - lose the reasoning after the edit point (`drop_block`) or fail the request (`error`). The check compares the conversation *as you sent it*, so the API's own threshold compaction and context editing never count as edits.

The published explanation is `shared/model-migration.md` -> Migrating to Claude Fable 5.1 from Claude Fable 5 -> **Breaking change 3** (read it first if the check is new to you); this workflow is its executable form: scan, measure, fix, re-measure. `cost-optimize` is a sibling, not a prerequisite - most thinking-invalidating edits also restart the prompt cache. With an eval, Step 3 is a hill-climb on drop count (`hillclimb`).

Two dependency-free Python 3 scripts ship under `shared/preserved-thinking-migration/` (credentials only for the probe's live modes, never printed). Run them prefixed with the skill base directory, from the user's project directory.

- `prefix_diff.py` - diffs consecutive request bodies in the parts the check compares, naming differences in the API's vocabulary; `--scan` greps a repository for the usual culprits.
- `drop_block_probe.py` - replays a captured conversation with the controls on and records what the API dropped and why, per turn and per conversation; `--self-test` is the three-request proof the check is running (Step 0.5) and exits non-zero when it is not.

## Severity tiers - one-off vs. recurring

**Tiers 0-2 are one-time fixes; tiers 3-4 keep costing**, so measure those before deciding. Rank by tier, then reasoning lost (Step 3). Per-pattern table: `shared/preserved-thinking-migration/causes.md`.

| Tier | Meaning | Causes | What to do |
|---|---|---|---|
| 0 | Fine - not an edit | `cache_control` markers; reordering `tools`; server-side threshold compaction/context editing; a retry; regenerate, rewind, restored checkpoint, branch; latest turn edited and resubmitted; a model switch (separate check) | Nothing; keep out of the report |
| 1 | Accidental | System prompt re-rendered with per-request content (date, counter, live state); SDK/domain-model round-trip drift | Remove the edit |
| 2 | Fixable | Tool set changed mid-conversation; same-name tool description/schema rebuilt; reminder injected then stripped; tail state re-rendered | Append-only recipe (Step 3): `tool_addition`/`tool_removal`, entry left in `tools`; same-name change only under `inline-tools-2026-09-15`, else freeze bytes or new name; append tail state |
| 3 | Recurring | Tail-kept/background compaction; rolling truncation; pinned document rewritten every turn | Measure and decide. Without `compact-2026-09-04` no append-only client-side form: `drop_block` from the swap, or strip kept thinking; prefer simple synchronous compaction. With the beta, append-only (Step 3) |
| 4 | Stop | Prefix surgery (snipping, redacting, pruning old tool results, removing content after a cache breakpoint); missing predecessor; unrecorded strip-and-retry | No workaround; stop doing it |

## Step 0: Scope, quality bar, baseline

Open `shared/preserved-thinking-migration/scope-and-capture.md` now; it holds this step and Step 1 in full.

**If the harness does not change earlier turns, the system prompt, or the tool list, even indirectly (a URL's bytes, an unpinned MCP tool list, a proxy), stop** - say plainly there is nothing to migrate. Same if Claude Code, claude.ai, Claude Managed Agents, or the Claude Agent SDK (with a stable system prompt) manages the history.

When a replayed block no longer matches and the check is enforced, the default is a **400 error**. `drop_block` is opt-in and is not a fix: dropped blocks aren't billed, but Claude re-creates reasoning it can no longer read, which can raise output tokens - a stopgap.

Establish three things, from the request/repository where they answer and from the user where they don't; state all three at the top of the report (baseline may read "pending Step 2"):

1. **Scope** - named files/directories, else every place building `system`, `tools`, or `messages` and every path touching them between requests (builder, compaction/truncation, injection, media, persistence/resume, restart/deploy, plugin/MCP, sub-agents, model switching). Distinct traffic classes are separate harnesses throughout. List capture shapes the target rejects before the check as pre-measurement conversions (detail file). Establish **platform** (betas share names but are taken differently; `shared/platform-availability.md` + platform docs) and **model**, and **whether production gets the 400 today**: every account on Fable/Mythos 5.2; by default on Mythos 5.1; on Fable 5.1/Opus 5.5/Sonnet 5.5/Haiku 5.5 unset might or might not 400 (Bedrock/Vertex: first use on/after August 31, 2026 gets it), one result promising nothing later; the field opts in. Confirm from production responses; Batches returns 200 either way.
2. **Quality bar** - the project's eval/tests/outcome checks. Fixes are behavior-preserving except replacing a compaction scheme and choosing to drop thinking at a boundary; those need the eval. If none exists, say so prominently and do not stop: the drop count itself measures, edit-removing fixes are safe to propose, and Step 3's minimal eval is the next step for the two that aren't.
3. **Baseline** - from Step 2's probe on one test slice, before any fix: share of conversations with at least one prefix break, and the turn each first breaks. Note the current eval score too (clean only if those runs got no 400s from this check).

## Step 0.5: Prove the mechanism is wired

Run the probe's self-test first (detail in `scope-and-capture.md`): mint a block, replay honestly (expect `input_transformations: []`), then with the first user message edited (expect one `thinking_dropped`, `prefix_binding_mismatch`; `--mode error` expects the 400). Three short billed requests - state cost, get approval first (as for every model-exercising run), test key only. No drop on the edited replay (`NOT WIRED`): stop - wrong model/platform, missing header, misspelled field, or a proxy dropping header/field. A drop on the honest replay: stop - the path already edits history, finding number one. Record both. Probe is first-party only; Bedrock/Vertex captures replay via the account's own client.

## Step 1: Find the edits

Evidence order: API diagnosis (Step 2), pair diff, then code. Full procedure and mandatory checklist: `scope-and-capture.md`. In brief:

- **1.1 Capture** exact wire bodies (HTTP layer/gateway egress, not app objects), send order, `thinking`/`signature`s verbatim; include compaction/truncation, mid-session tool connection, resume/restart where they exist. One `.jsonl` per conversation, 10-30 total = Step 2's slice. Body + beta header only, never credentials (in-body MCP token: test-scoped, rotate after). Captures can't be redacted: outside repo/ignored, never committed, delete when done. No capture yet? Adding it is the first diff.
- **1.2 Diff** consecutive pairs with `prefix_diff.py`. Read the verdict (`MATCH`/`MISMATCH`, `kind`/`pattern`/`changed_validated`) and attribution lines. `replayed thinking blocks: N` with N=0 proves nothing; a `CHAIN-BREAK` line is a break - kept thinking blocks must be a contiguous window of the original sequence. The diff ignores what the API ignores (listed in the detail file); its `pattern` is a guess, the API header in Step 2 is the authority.
- **1.3 Read the code.** `--scan` prints regex leads grouped by cause - leads, not findings; confirm each with the pair diff or API response. The scan is optional, the hand checklist in `scope-and-capture.md` is not: prompt assembly, tool declaration, history management, injection, modes, tools named in the prompt, persistence/resume, thinking handling, sessions.
- **1.4 Name each edit**: `pattern`, code site, traffic class, and **deliberate** (compaction the product relies on, user reset) vs. **accidental** (needless timestamp, plugin landing inline). Accidental edits are removed in Step 3; deliberate ones get their append-only form or are measured and decided. Read `shared/preserved-thinking-migration/causes.md` now if you have not, and check every candidate against its cause table and keep list before it enters the report.

## Step 2: Measure with `drop_block` on a test slice

Open `shared/preserved-thinking-migration/measurement.md` before replaying. The API's response is the only ground truth - the client diff can miss media bytes behind a URL and flag what the API tolerates.

- Every test request carries `anthropic-beta: thinking-binding-controls-2026-08-01` and sets `"thinking": {"type": "adaptive", "block_binding": {"prefix_mismatch_behavior": "drop_block"}}` explicitly. Field without header: 400, check did not run. Header without field: record-only (`thinking_mismatch_allowed`, nothing dropped - zero-risk production pass). Keep `system`/`tools`/`messages` exactly as captured; the probe touches only outside-prefix fields and prints each change.
- Read `input_transformations` (the contract): `thinking_dropped`/`thinking_mismatch_allowed`; reasons `prefix_binding_mismatch` (this workflow), `model_binding_mismatch` (routing), `organization_binding_mismatch`; dropped unbilled; absent without header. The diagnosis header, if present, is an unpublished hint - absence is not "no break". `/v1/messages/count_tokens` runs the same check free (`--count-tokens --mode error`), no `input_transformations`.
- Run order: `--dry-run`, free count-tokens pass, then paid `drop_block` replay (`--json`), `--mode error` if you want the 400 text. Nothing sends without `--yes`. Probe exits 0 clean / 1 inconclusive / 2 broke; diff exits 1 on mismatch or chain break. Replays bill every request (server-side tools can run again; probe caps `max_tokens` at 16 and sets `tool_choice: "none"` - never remove tools from a capture to the same end). Estimate from the slice at current fetched rates and get the user's approval once for the whole measurement budget before the first run. Use a key from the capture's organization; another org's replay is not diagnosed.
- **Count new dropped blocks per conversation, not entries per request** - a failed block refails on every replay. Key blocks by `signature` (redacted: `data`), not path. Report share of conversations with a first break, first-break turn, distinct dropped blocks.
- **Suspect the slice before the harness**: a slice replaying no thinking scores perfectly and proves nothing. Check replayed-thinking coverage every run, capture on the target model, and drive capture conversations with reasoning tasks or raised effort if production carries little thinking - low exposure is a finding, not a pass.
- With an eval, run the three-arm protocol (current / current+`drop_block` in the eval runner only / fixed+`drop_block`) on frozen inputs; target zero `prefix_binding_mismatch` and a score within noise of arm 1.
- Caveats that change the decision (full text in `measurement.md`): keep-tail/background compaction and same-name tool changes have no append-only form without `compact-2026-09-04` / `inline-tools-2026-09-15` - measure, choose, record; partner clouds run the check too; Batches never fails an item with the field unset; copying the field into production before fixes opts every breaking conversation into loss/failure at once - do not.

## Step 3: Fix one cause per diff, re-measure, keep or revert

Open `shared/preserved-thinking-migration/fix-recipes.md` before proposing fixes.

Work causes in order of **turns of reasoning lost** (sum `distinct_dropped_blocks` over conversations whose first break carried that pattern). When several causes hit one request, the unit is the **attribution line**, not the pattern: fix each line as its own diff and measure with the pair diff - the fix is right when that line disappears. Run the probe end-to-end only once the first-break pair is clean; an unchanged drop count after one correct fix does not mean revert it.

Each cause is its own diff, **proposed by default** (with the attribution line it clears and the measurement that will prove it) and **applied only when the user asks**; then re-measure on the same slice against the previous kept state, plus Arm 3 when the change is behavior-affecting. Keep a diff whose line goes to MATCH; a diff clearing its line but moving the eval is reverted and recorded; judge by the slice, never one conversation.

Accidental edits are removed. Deliberate ones take their append-only form (`fix-recipes.md`; pattern-to-recipe map in `shared/preserved-thinking-migration/causes.md`), under one principle: **the transcript is the source of truth, and everything the model needs later is added at the tail, never written into the head** - freeze the rendered prompt and stored tool array and replay those bytes; deliver changes, reminders, mode instructions, and tool additions/withdrawals as appended messages; size tool results/documents/images before first send, never after; persist and echo wire bytes, never rebuild history from a domain model; compact server-side or as simple compaction replaying nothing older than the summary; remove thinking only as a contiguous run and record every strip; keep conversations apart.

Where no append-only form exists on the available platform, the diff is the decision: measure with Arm 2, choose `"error"` or `"drop_block"` for production explicitly under the header, log `input_transformations`/400s, and record the cause as *measured and decided* with its cost.

The **production setting is its own diff, and the last one**: set `"error"` or, as a stopgap, `"drop_block"` explicitly (never leave unset - defaults differ by model/surface), only with the user's explicit approval and only after the slice shows zero new drops for fixed causes; never `"error"` in production while a measured-but-unfixed cause remains - `"error"` belongs in CI, replaying one multi-turn capture per traffic class. Alert on the first `prefix_binding_mismatch` per conversation, not the count. Before the report, check the run against "Failure modes to avoid" in `shared/preserved-thinking-migration/causes.md`.

## Step 4: Deliverables

1. **The break profile and plan** - Step 0 assumptions (scope, traffic classes, platform/model, enforcement, quality bar), Step 2 baseline (break share, first-break turn distribution, replayed-thinking coverage), and causes found - `pattern`, code site, deliberate or not, turns of reasoning cost - ranked by reasoning lost. Causes with no append-only form are *measured and decided*, with the setting chosen.
2. **The changes** - one diff per cause in proposed order, each tagged *applied and measured* (break share/first-break before-after; Arm 3 where an eval exists), *proposed* (expected effect), or *needs an eval*; plus the production setting as its own last explicitly approved diff, where it is set, the CI replay, and the alert. "No changes recommended" - thinking replayed on most turns, nothing dropped - is a successful outcome; say it plainly.

Report skeleton (keep section order and columns; rest flexible):

- **Scope / traffic classes / platform and model / enforcement status / quality bar**
- **Baseline** - conversations with a break (share), first-break turn (median and range), replayed-thinking coverage
- **Causes found** - `Pattern | Site (file:line) | Traffic class | Deliberate? | Conversations affected | First-break turn | Reasoning lost (turns)`, captioned "ranked by reasoning lost"
- **Changes** - one diff per cause, numbered, tagged as above, before/after break share
- **Causes measured and decided** - what was measured, cost of keeping it, setting chosen
- **Reasoning lost by routing** - `model_binding_mismatch` conversations/turns, routing decision recommended
- **Production setting, CI replay, alert**
- **Next step / approvals needed** - measurement budget, eval prerequisite, or "no changes recommended"

## Sources and live references

Snapshots above; these pages win where they differ:

- **Preserved thinking** (`https://platform.claude.com/docs/en/build-with-claude/preserved-thinking`), on model switches and non-Claude turns, and its `/prefix-checks` (check, field, `input_transformations`, result by model), `/fix-bound-to-a-different-conversation` (`#drop-block-cost`), `/change-tools-or-instructions` (`#saved-sessions`, `#tool-changes`, `#server-side-trimming-details`) pages.
- **Claude Fable 5.2 migration guide** (`https://platform.claude.com/docs/en/models/fable-5-2/migration-guide`): the every-account rule. The three-step check: `shared/model-migration.md` Breaking change 3.
- **Extended thinking** (`https://platform.claude.com/docs/en/build-with-claude/thinking#preserved-for-model`); **Tool search** (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`): `defer_loading`; **Mid-conversation system messages/tool changes** (`https://platform.claude.com/docs/en/build-with-claude/mid-conversation-system-messages`): `clear_at`, `tool_addition`/`tool_removal`, inline tools; **Compaction/context editing** (`https://platform.claude.com/docs/en/build-with-claude/compaction`): honoured shapes, on-demand compaction.
- Per-platform beta availability: `shared/platform-availability.md`.

## Detail Files

All under `shared/preserved-thinking-migration/`. Open with `muse.read` at the step named.

- `scope-and-capture.md` - Steps 0-1 in full: scope/enforcement matrix, self-test, capture and its handling, pair-diff semantics, mandatory code checklist, naming edits. Open at Step 0.
- `measurement.md` - Step 2 in full: request shape, response surfaces, probe runs/costs/logging, counting rule, slice validity, three-arm protocol, caveats. Open before any replay.
- `fix-recipes.md` - Step 3 in full: ranking, multi-cause attribution lines, every append-only recipe, no-form decisions, minimal eval, production setting. Open before proposing fixes.
- `causes.md` - model-switch summary, cause -> detection -> fix table, newer-beta forms, keep list, failure modes. Read by Step 1.4 at the latest; its own Detail Files section points to `model-switching.md`, `cause-table.md`, `append-only-betas.md`, and `failure-modes.md` in the same directory.
