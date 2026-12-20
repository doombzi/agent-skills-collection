# Model Migration Guide

> **If you arrived via `/claude-api migrate`:** this is the right file. Execute the steps below in order - do not summarize them back to the user. Start with Step 0 (confirm scope) before touching any file.

How to move existing code to newer Claude models. This file holds what every migration needs - scope, file classification, destination models, and a routing stub per target. Per-target detail (breaking changes, silent defaults, behavioral tuning, `[BLOCKS]` / `[TUNE]` checklists) lives in `shared/model-migration/`, listed at the end. Read Step 0 and Step 1, pick the destination, then read only the detail files on that target's layered path, in order - a later section replaces the earlier advice it names.

For the latest, authoritative version, fetch the per-model guide: the **Migration Guide** URL in `shared/live-sources.md` lists them, and the Claude Fable 5.2 / Mythos 5.2 guide is `https://platform.claude.com/docs/en/models/fable-5-2/migration-guide.md`. Fall back to the live docs whenever a launch or breaking change may have shifted the picture.

## Step 0: Confirm the migration scope

**Before any Write, Edit, or MultiEdit call, confirm the scope.** If the request does not explicitly name a single file, a specific directory, or an explicit file list, **ask first - do not start editing**. "Migrate my codebase", "move my project to X", "upgrade to Sonnet 4.6", and bare "migrate to Opus 4.7" all leave scope ambiguous; "my project", "everywhere", and "across the repo" say *what*, not *where*. Offer the common scopes as a single clarifying question and wait:

1. The entire working directory
2. A specific subdirectory (e.g. `src/`, `app/`, `services/billing/`)
3. A specific file or a list of files

Proceed without asking only when scope is unambiguous - an exact file, a specific directory, a file list, or an earlier answer to the scope question. If you cannot name precisely which files the change touches from the prompt alone, ask.

**Sizing the scope question (large repos).** Before asking, get a per-directory count so the user can pick concretely, and present the breakdown (e.g. *"Found 217 references across 3 directories: api/ (130), api-go/ (62), routing/ (25). Which to migrate?"*):

```sh
rg -l "<old-model-id>" --type-not md | cut -d/ -f1 | sort | uniq -c | sort -rn
```

Also confirm `git status` is clean before surveying - unexpected modifications mean a concurrent process; stop and investigate before proceeding.

**Replace whole IDs, not prefixes.** `claude-fable-5` is the start of `claude-fable-5-1` and `claude-fable-5-2`; `claude-mythos-5`, `claude-opus-5` and `claude-sonnet-5` are also the start of longer IDs. A plain find-and-replace of one of these four corrupts the longer IDs, including IDs already migrated. Search for these four only where no ID character follows, as in `rg 'claude-fable-5([^-0-9a-z]|$)'`, and use the same pattern in the count command above. That pattern also matches the character after the ID, so a replace must put that character back.

## Step 1: Classify each file

Not every file that contains the old model ID is a **caller** of the API. Classify each file before editing - the right action differs:

| # | Bucket | What it looks like | Action |
|---|---|---|---|
| 1 | **Calls the API/SDK** | `client.messages.create(model=...)`, `anthropic.Anthropic()`, request payloads | Swap the model ID **and** apply the target's breaking-change checklist from its detail file. |
| 2 | **Defines or serves the model** | Model registries, OpenAPI specs, routing/queue configs, model-policy enums, generated catalogs | The old entry **stays**. Ask whether to (a) add the new model alongside, (b) leave alone, or (c) retire the old model - never blind-replace. **If you can't ask, default to (a) and flag it** - replacing would de-register a model still in production. |
| 3 | **References the ID as an opaque string** | UI fallback constants, capability-gate substring checks, generic test fixtures, label parsers, env defaults | Usually swap and verify any parser/regex/substring match handles the new ID - after the sub-cases below. |
| 4 | **Suffixed variant ID** | `claude-<model>-<suffix>` like `-fast`, `-1024k`, `-200k`, `[1m]`, dated snapshots | Deployment/routing identifiers, not the public ID. **Do not assume a new-model equivalent exists.** Verify in the registry; if absent, leave and flag. **Exception: retired `-fast` strings** (e.g. `claude-opus-4-6-fast`) rewrite to Claude Opus 5.5 plus `speed="fast"` (see Fast Mode in `model-migration/opus-4-7.md`); a caller moving to Claude Fable 5.2 or Claude Mythos 5.2 keeps fast mode only where SKILL.md -> Fast Mode allows it. `claude-opus-5-5-fast` (Azure) and, where offered, `claude-fable-5-2-fast` / `claude-mythos-5-2-fast` (Anthropic) are current fast-mode models on Microsoft Foundry - leave them alone. |

**Bucket 3 sub-cases - before swapping a string reference, check:**

- **Capability gate** (e.g. `if 'opus-4-6' in model_id:`) -> **add the new ID alongside**, don't replace, unless no old-model traffic will hit the gate. Partial matches catch longer IDs (`'claude-opus-5'` matches `claude-opus-5-5`), so compare the whole ID after stripping anything up to and including `anthropic.`.
- **Registry-assert test** (e.g. `assert "claude-X" in supported_models`) -> **add an assertion for the new model alongside; keep the old one.** Heuristic: multiple model versions in a list = registry test; one model compared only to itself = generic fixture.
- **Frozen / generated snapshot** -> **regenerate**, don't hand-edit.
- **Coupled to a definer** (shared `conftest` seed list, billing-tier / rate-limit-group enum, generated SKU/pricing catalog) -> **verify the definer has a new-model entry first.** If not, add a seed entry reusing the nearest tier as a placeholder; if you can't confidently do that, ask. **Do not skip the test** - swapping without populating the definer fails at runtime.

In tests, breaking parameters are usually absent; scan anyway, expect mostly clean results. **Find flagged sync points first:** grep for the repo's convention (`MODEL LAUNCH`, `KEEP IN SYNC`, `@model-update`) before the broad model-ID grep.

## Explain every change you make

For each edit, tell the user what changed and why, tied to the specific API or behavioral change - as you work, not just at the end. For **system-prompt edits**: quote before/after, state the motivating behavioral shift, and separate **optional tuning** from code edits **required to avoid a 400**. Never present an optional prompt change as mandatory; offer several as a list the user can accept or decline item-by-item.

## Before You Migrate

1. **Confirm the target model ID.** Use only the exact strings from `shared/models.md` - do not append date suffixes to aliases (`claude-opus-4-6`, not `claude-opus-4-6-20251101`). Guessing an ID will 404. The per-target detail files state their ID as authoritative; write it exactly.
2. **Check which features the code uses:** `budget_tokens` thinking; assistant-turn prefills; top-level `output_format`; `max_tokens > ~16000` (must stream on any model; streaming ceiling 128K except Haiku 4.5 at 64K); beta headers `effort-2025-11-24`, `fine-grained-tool-streaming-2025-05-14`, `interleaved-thinking-2025-05-14` (GA on 4.6 - remove and drop `client.beta.messages.create` to `client.messages.create`); no `effort` set when leaving Sonnet 4.5 (4.6 defaults to `high`); `CRITICAL` / `MUST` / `If in doubt, use X` prompt language (overtriggers on 4.6 and later); from 3.x / 4.0 / 4.1 also sampling params, tool versions, `refusal` and `model_context_window_exceeded` stop reasons, trailing-newline tool params. Detail: `model-migration/sdk-syntax-and-4-6.md`.
3. **Check the platform.** Amazon Bedrock (Mantle) IDs carry an `anthropic.` prefix and skip some features; Claude Fable 5.2 / Claude Mythos 5.2 are not on that endpoint. Claude Platform on AWS uses bare first-party IDs with nothing skipped. Tables and skip lists: `model-migration/sdk-syntax-and-4-6.md` -> Amazon Bedrock model IDs / Claude Platform on AWS.
4. **Test on a single request first.** Run one call against the new model, inspect the response, then roll out. Changing the model string invalidates the existing prompt cache; the first request writes it fresh.

## Destination Models (recommended targets)

Default to the latest Opus (Claude Opus 5.5) for the caller's tier unless they explicitly chose otherwise. Sonnet target: Claude Sonnet 5.5 (`claude-sonnet-5-5`). Haiku target: Claude Haiku 5.5 (`claude-haiku-5-5`). Fable target, only for a caller who asks for Fable or the most capable model: Claude Fable 5.2 (`claude-fable-5-2`). Migrations layer: apply each intervening section in order up to the target.

| If you're on... | Migrate to | Layered path |
|---|---|---|
| Claude Mythos Preview (`claude-mythos-preview`) | `claude-mythos-5-2` (verified orgs) or `claude-fable-5-2` (GA) | Same tokenizer family; both Fable 5.1 sections (remove `thinking` config and prefill), then Fable 5.2 |
| Claude Fable 5.1 / Claude Mythos 5.1 | `claude-fable-5-2` / `claude-mythos-5-2` | Fable 5.2 only. Lower price ($8 / $40 vs $10 / $50); four breaking changes |
| Claude Fable 5 / Claude Mythos 5 | `claude-fable-5-2` / `claude-mythos-5-2` | Fable 5.1 from Fable 5, then Fable 5.2 |
| An Opus model, user asks for Fable / most capable | `claude-fable-5-2` | Costs more than Opus; Fable 5.2 -> Coming from an Opus model overrides the Opus rows and the rename table |
| Claude Opus 5 (`claude-opus-5`) | `claude-opus-5-5` | Opus 5.5 only. Lower price ($4 / $20 vs $5 / $25); four breaking changes |
| Opus 4.8 | `claude-opus-5-5` | Claude Opus 5, then Opus 5.5 (replaces Opus 5's thinking-disabled route and `computer_20251124`) |
| Opus 4.7 | `claude-opus-5-5` | Opus 4.8 re-tuning, then Claude Opus 5, then Opus 5.5 |
| Opus 4.6 | `claude-opus-5-5` | Opus 4.7 breaking changes, 4.8, Claude Opus 5, Opus 5.5 |
| Opus 4.0 / 4.1 / 4.5 / Opus 3 | `claude-opus-5-5` | 4.6 -> 4.7 -> 4.8 -> Claude Opus 5 -> Opus 5.5 in order |
| Claude Sonnet 5 (`claude-sonnet-5`) | `claude-sonnet-5-5` | Sonnet 5.5 only. Same prices/tokenizer; five breaking changes |
| Sonnet 4.6 | `claude-sonnet-5-5` | Claude Sonnet 5, then Sonnet 5.5 (replaces its thinking-disabled route, Bedrock forced `tool_choice`, `computer_20251124`, effort advice) |
| Sonnet 4.0 / 4.5 / 3.7 / 3.5 | `claude-sonnet-5-5` | Sonnet 4.6 changes, then Claude Sonnet 5, then Sonnet 5.5 |
| Claude Haiku 4.5 (`claude-haiku-4-5`) | `claude-haiku-5-5` | Haiku 5.5 only. 1M context / 128K output, adaptive thinking with `effort`; five breaking changes, newer tokenizer |
| Haiku 3 / 3.5 | `claude-haiku-5-5` | 3.x changes (in the 4.6 detail file), then Haiku 5.5 |

Older aliases (`claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`, ...) are still active and can be pinned - see `shared/models.md`. The old-string -> new-string rename table is in `model-migration/sdk-syntax-and-4-6.md` -> Model-ID Rename Quick Reference.

## Retired and Deprecated Models

Dates cover the Claude API, Claude Platform on AWS, Anthropic-managed Google Cloud, and Microsoft Foundry; Bedrock and Google-managed models set their own schedules. Retired models return 404 on the Claude API - update immediately. Where the public deprecations page names an older replacement (Opus 4.8 / Haiku 4.5), use it only if the user asks.

- -> `claude-opus-5-5`: `claude-opus-4-1-20250805` (Aug 5, 2026), `claude-opus-4-20250514` (Jun 15, 2026), `claude-3-opus-20240229` (Jan 5, 2026), `claude-2.1` / `claude-2.0` (Jul 21, 2025)
- -> `claude-sonnet-5-5`: `claude-sonnet-4-5-20250929` (Nov 30, 2026), `claude-sonnet-4-20250514` (Jun 15, 2026), `claude-3-7-sonnet-20250219` (Feb 19, 2026), `claude-3-5-sonnet-20241022` and `claude-3-5-sonnet-20240620` (Oct 28, 2025), `claude-3-sonnet-20240229` (Jul 21, 2025)
- -> `claude-haiku-5-5`: `claude-3-haiku-20240307` (Apr 20, 2026), `claude-3-5-haiku-20241022` (Feb 19, 2026)
- Retiring soon: `claude-opus-4-5-20251101` (Jan 22, 2027) -> `claude-opus-5-5`; `claude-mythos-preview` (TBA) -> `claude-mythos-5-2` or `claude-fable-5-2`

## Per-Target Sections

Thinking-off rules, forced tool choice, preserved-thinking readers, effort defaults, and fallback availability differ per model from Claude Sonnet 5 / Fable 5.1 onward - never generalize one model's rule to another. For a standing audit of dated prompt text, read `shared/prompt-audit.md`.

### Breaking Changes by Source Model (4.6 family)

Sonnet 4.5 -> 4.6 effort default (`high`); `budget_tokens` deprecated for adaptive thinking (transitional escape hatch); prefills 400 on Opus/Sonnet 4.6, replacement per purpose; stream above ~16K `max_tokens`; `output_format` -> `output_config.format`; beta headers to remove; 3.x extras; prompt-behavior changes (dial back `CRITICAL: YOU MUST`); per-SDK tables; rename table; Bedrock / Claude Platform on AWS IDs; Migration Checklist. Full text: `model-migration/sdk-syntax-and-4-6.md`.

### Migrating to Opus 4.7

`budget_tokens` and sampling parameters 400; adaptive thinking off by default; `thinking.display` defaults to `"omitted"`; token counting shifts (re-baseline, no blanket multiplier); Task Budgets beta; high-resolution vision; Fast Mode and retired `-fast` strings; behavioral shifts (literal following, verbosity by complexity, fewer tools/subagents, design house style, code-review severity filters). Opus 4.7 Migration Checklist in `model-migration/opus-4-7.md`.

### Migrating to Opus 4.8

No new breaking changes over 4.7 - the model-ID swap plus prompt re-tuning (more narration, warmer voice, asks more often, conservative tool/subagent/memory triggering). New: mid-session system prompts. Opus 4.8 Migration Checklist in `model-migration/opus-4-8.md`.

### Migrating to Claude Opus 5

Thinking on by default (revisit tight `max_tokens`); disabling thinking capped at `high` effort, with tool-calls-as-text and thinking-tag-leak failure modes when disabled; safeguard refusals - check `stop_reason` before `content`, opt into `fallbacks: "default"`; mid-conversation tool changes; delete verification scaffolding, add conciseness and scope discipline, cap subagent delegation. Claude Opus 5 Migration Checklist in `model-migration/opus-5.md`; refusal semantics in `model-migration/fable-5-1-refusals.md`.

### Migrating to Claude Sonnet 5

Adaptive thinking on by default; `budget_tokens` and non-default sampling parameters 400 (Bedrock forced `tool_choice` needs thinking disabled); `thinking.display` defaults to `"omitted"`; new tokenizer (~30% more tokens); `xhigh` effort for coding/agentic; high-resolution vision. Claude Sonnet 5 Migration Checklist in `model-migration/sonnet-5.md`.

### Migrating to Claude Fable 5.1

Always-on thinking, raw chain of thought never returned, `refusal` handling with fallbacks, 30-day data retention, long-turn behavioral shifts. Apply this **and** the from-Claude-Fable-5 section - the first checklist predates three breaking changes. Claude Fable 5.1 Migration Checklist in `model-migration/fable-5-1.md`; refusals in `model-migration/fable-5-1-refusals.md`.

### Migrating to Claude Fable 5.1 from Claude Fable 5

Forced `tool_choice` 400s; "preserved thinking" - thinking blocks bound to the producing model and conversation, with the history-editing check and append-only replacements; per-message effort; append-only per-turn reminders; `display: "updates"` progress updates; cheaper cache reads. Checklist in `model-migration/fable-5-1-from-fable-5-features.md`; breaking changes in `model-migration/fable-5-1-from-fable-5-breaking.md`.

### Migrating to Claude Opus 5.5

Thinking can't be disabled; forced `tool_choice` 400s; preserved thinking; computer use via the toolset on the Claude API and Google Cloud; progress updates as thinking blocks; default effort `medium`; broader classifiers. Claude Opus 5.5 Migration Checklist in `model-migration/opus-5-5.md`.

### Migrating to Claude Sonnet 5.5

`disabled` thinking 400s - `between_tools` instead; forced `tool_choice` 400s; preserved thinking; computer use via the toolset on the Claude API and Google Cloud; fewer advisor pairings; progress updates as thinking blocks; recalibrated effort (default still `high`); five refusal categories. Claude Sonnet 5.5 Migration Checklist in `model-migration/sonnet-5-5.md`.

### Migrating to Claude Haiku 5.5

`budget_tokens` 400s - adaptive thinking only, on by default (`disabled` still allowed at `low`-`high`); non-default sampling parameters 400; prefill 400; computer use via the toolset on the Claude API and Google Cloud; preserved thinking's history-editing check; newer tokenizer; account-bound thinking blocks; `effort` default `medium`; safeguard refusals with no server-side fallback; 1M context / 128K output. Claude Haiku 5.5 Migration Checklist in `model-migration/haiku-5-5.md`.

### Migrating to Claude Fable 5.2

History-editing check on every account; models released earlier can't read its thinking blocks; `computer_20251124` rejected outside Amazon Bedrock; advisor must be Claude Fable 5.2 / Claude Mythos 5.2; lower price; effort starts at `high`, re-run the sweep. Layered on both Claude Fable 5.1 sections. Claude Fable 5.2 Migration Checklist in `model-migration/fable-5-2.md`.

### Verify the Migration / Ground the migration with an eval

Assert the response model as a whole ID (prefix collisions: Opus 5 vs 5.5, Sonnet 5 vs 5.5; strip an 8-digit date suffix for Fable/Mythos); check capability deltas via the Models API where available. A spot-check does not verify behavior - for a reported regression, build a regression eval instead of tuning by feel. Full text: `model-migration/verify-and-eval.md`.

## Detail Files

Open with `muse.read` only the files on the target's layered path:

- `shared/model-migration/sdk-syntax-and-4-6.md` - per-SDK syntax tables, 4.6 breaking changes, beta headers, 3.x extras, prompt-behavior changes, rename table, Bedrock / Claude Platform on AWS IDs, 4.6 checklist. Open for any pre-4.7 source, any SDK translation, or any Bedrock file.
- `shared/model-migration/opus-4-7.md` - Opus 4.7 section and checklist. Open when the path crosses 4.7, or for Fast Mode / retired `-fast` strings.
- `shared/model-migration/opus-4-8.md` - Opus 4.8 section and checklist. Open when the path crosses 4.8.
- `shared/model-migration/opus-5.md` - Claude Opus 5 section and checklist. Open when the path crosses Claude Opus 5.
- `shared/model-migration/sonnet-5.md` - Claude Sonnet 5 section and checklist. Open when the path crosses Claude Sonnet 5.
- `shared/model-migration/fable-5-1.md` - Claude Fable 5.1 / Mythos 5.1 section and checklist. Open for any Fable/Mythos target.
- `shared/model-migration/fable-5-1-refusals.md` - `refusal` stop reason, fallbacks, fallback credit. Open for Fable/Mythos targets and for Claude Opus 5 refusal handling.
- `shared/model-migration/fable-5-1-from-fable-5-breaking.md` - forced tool choice and preserved thinking. Open for any Fable/Mythos 5.1 or 5.2 target.
- `shared/model-migration/fable-5-1-from-fable-5-features.md` - new features, behavioral shifts, from-Fable-5 checklist. Open for any Fable/Mythos 5.1 or 5.2 target.
- `shared/model-migration/opus-5-5.md` - Claude Opus 5.5 section and checklist. Open for the default Opus target.
- `shared/model-migration/sonnet-5-5.md` - Claude Sonnet 5.5 section and checklist. Open for the Sonnet target.
- `shared/model-migration/haiku-5-5.md` - Claude Haiku 5.5 section and checklist. Open for the Haiku target.
- `shared/model-migration/fable-5-2.md` - Claude Fable 5.2 / Mythos 5.2 section and checklist. Open for the Fable target, after the Fable 5.1 files.
- `shared/model-migration/verify-and-eval.md` - Verify the Migration and Ground the migration with an eval. Open after edits, and when a behavioral regression is reported.
