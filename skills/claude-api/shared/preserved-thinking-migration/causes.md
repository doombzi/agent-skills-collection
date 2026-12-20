# Preserved Thinking - Causes, Fixes, and the Keep List

> **Reference for `shared/preserved-thinking-migration.md`**, not a workflow: the lookups that guide uses - model-switch rules, the "Cause -> detection -> fix" table, the keep list, failure modes. Read when the guide sends you here (Step 1.4, 2, or 3). Long lookups are summarized here, kept in full in detail files beside this one ("Detail Files" at the end); open those before acting where it says to.

## Switching models mid-conversation

A harness routing one conversation to more than one model (cheaper model for easy turns, fallback, upgrade) meets a second check sharing the response with the prefix check. Full rules and per-model read-sets: `model-switching.md` here; the Preserved thinking page ("Sources and live references" in `shared/preserved-thinking-migration.md`) states the same rules.

- **The signature records the producing model** alongside the conversation record and the previous thinking block. On replay the API runs the *model check* first (does the current model read blocks from the producing model, or from a fixed set of others?) and only then the *prefix check* (is the conversation before the block unchanged?). The request's `model` field is not part of the record, so **a model switch by itself never fails the prefix check**.
- **A switch never fails the request** (observed 2026-09-03, Claude API, both modes): upgrade, downgrade, round trip, and downgrade-plus-edit all return 200. `"error"` makes *edits* loud, not switches - the model check has no error setting, so an unreadable block is dropped, not rejected, with no diagnosis header, reported (beta header on) as `{"type": "thinking_dropped", "reason": "model_binding_mismatch", "path": ...}`, unbilled, `messages` never edited.
- **Upgrade** (e.g. Opus 5 / Fable 5 blocks to Fable 5.1): nothing to do - kept, fed, billed, `input_transformations` `[]`; an older block has no record for the newer model to compare, so a pre-block edit doesn't invalidate it. **Downgrade** (Fable 5.1 to Opus 5 / Fable 5): reasoning lost for that request only. **Round trip**: nothing lost if history stays intact, incl. blocks minted after return; the older model drops exactly the newer blocks.
- **Which direction is an upgrade depends on the pair and platform.** Claude Opus 5.5, Sonnet 5.5, and Haiku 5.5 run the same prefix check as Claude Fable 5.1 but read different sets; Claude Fable 5.2 / Mythos 5.2 read blocks from every earlier model the detail file names, and no earlier model reads theirs. Never infer a read-set from tier or version - open `model-switching.md` before deciding routing. Note: on Fable/Mythos 5.2 the check is enforced for **every** account (unset = 400, no record-only mode); Sonnet 5.5 (`"between_tools"`) and Haiku 5.5 (`{"type": "disabled"}`) reject `block_binding` in those modes, so no `drop_block` there - append-only, or strip thinking from the edited turn on.
- **Account rules are not history edits.** Sonnet 5.5, Haiku 5.5, Fable 5.2, and Mythos 5.2 blocks work only in the producing (or a linked) account; another account's is dropped as `organization_binding_mismatch`, reported on the Claude API and Vertex AI (silent without the header; `prefix_mismatch_behavior` has no effect). Another account's block can also be left out if that account is not in good standing (Fable/Mythos, Opus 5/5.5, Sonnet/Haiku 5.5). Request succeeds; no workflow fix applies.
- **A downgrade can hide an edit for one request.** The model check runs first, so a switch down plus an edit reports only `model_binding_mismatch`, even in `"error"` mode; the edit surfaces on the next turn on the producing model as an ordinary prefix break. Scan and measure every turn of a mixed-model conversation.
- **Turns from a non-Claude model** appended as ordinary assistant messages (`text` and `tool_use`, no `thinking` blocks), with nothing earlier changed, do not invalidate earlier thinking.

**Changing a tool description breaks the check.** Tools compare as full definitions (name, description, `input_schema`); one description edit invalidates all earlier blocks (`tool_schema_changed`, same word for schema edits). Add/remove a plain tool: `tool_set_changed`. Reorder fine; unreferenced `defer_loading: true` outside the comparison. Freeze tool text; add/withdraw by reference, or append a `tool_addition` under `inline-tools-2026-09-15` (below).

**Two finding shapes; only the second is a harness bug** (detail in `model-switching.md`):

1. **Routed to a model that cannot read the thinking.** Detection: `model_binding_mismatch` entries; probe prints `model_drops=N` / `model_drop_turns` apart from prefix breaks; `prefix_diff.py` prints `model_switch=A->B`, never a MISMATCH. Fix is routing, not history: send the same `messages` (thinking included) to every model, keep header and `block_binding` across the switch (`adaptive` wherever the check runs); pin to the producing model or accept the loss; report *reasoning lost by routing* beside prefix breaks.
2. **The switch triggers an edit** (ordinary prefix break): (a) thinking stripped / history rebuilt per model - stop stripping, the API leaves out what the current model cannot read; (b) a re-rendered prompt/tool list that *persists* past the switch - keep each model's text stable across its own turns, changes as appended `role: "system"` messages (a prompt that is a pure function of the model called is not a break, though the diff flags switch pairs); (c) a shape the target rejects - `thinking` config (validation 400 naming the field) or mid-conversation system messages / `tool_addition` / `tool_removal` / `clear_at` on an unlisted model (Claude Sonnet 5 named unsupported) - send shapes every routed model accepts.

## Cause -> detection -> fix

`pattern` is the word the diagnosis header and diff script both use. `cause-table.md` here adds per row what the harness did, the diff attribution line, and the `--scan` lead - open it when attributing or implementing. Caution: summary-plus-tail compaction reports `tail_kept`, `compaction_summary`, or `unknown`/`blocks_replaced` depending on how much was removed, so identify it by kind plus attribution lines, not one word. Fixes are Step 3's append-only forms.

| Tier | `pattern` (and `kind`) | Fix |
|---|---|---|
| 1 | `system_rerendered` (`system_changed`) | Render once, store bytes with conversation, replay; per-session facts in first turn; changes as appended `role: "system"` messages |
| 2 | `tool_set_changed` (`tools_changed`) | Declare the full set at start; late tool only `defer_loading: true` (safe unreferenced), announced by `tool_addition` in an appended system message; never append a regular tool or remove one - withdraw via `tool_removal`, definition left in place |
| 2 | `tool_schema_changed` (`tools_changed`) | Freeze tool text, replay as sent; same-name change needs a new name, or a `tool_addition` under `inline-tools-2026-09-15` |
| 1-2 | `system_and_tools_changed` (`multiple`) | Replay stored prompt/tools across restarts and switches; only boundaries: new conversation, user reset, request after full compaction |
| 1 | `first_message_rewritten` (`blocks_modified` / `blocks_removed`) | Announce opening context once and freeze it; later changes as an appended delta message (a file others can edit goes in a `tool_result` block) |
| 3 | `rolling_truncation` (`blocks_removed`) | Without `compact-2026-09-04` no client-side form keeps thinking (with it, summarize, don't only drop): server-side compaction/context editing, simple compaction, or recorded strip / `drop_block` - measured |
| 3 | `tail_kept` (`blocks_removed`) | Same; retained thinking unverifiable without `compact-2026-09-04` - `drop_block` from compaction on, or recorded strip, never mid tool-round |
| 3 | `compaction_summary` (`blocks_replaced`) | Same; or simple compaction (replay nothing older than the summary); or on-demand compaction under `compact-2026-09-04` |
| 4 | `tool_results_rewritten` (`blocks_modified`) | Bound before first send; clear later via context editing (`clear_tool_uses_20250919`); client prune only at a declared boundary, pure function of history |
| 1 | `tool_use_rewritten` (`blocks_modified`) | Echo `tool_use.input` exactly as received; normalize a copy for execution only |
| 1 | `reserialized` (`blocks_modified`) | Persist and replay the wire JSON; never rebuild messages from domain objects |
| 2 | `reminder_stripped` / `history_block_stripped` / `block_inserted` | Turn-scoped system message (`clear_at: "next_user_message"`) after tool results, copies left in place; without beta, text block after `tool_result`s, left in place |
| 2 | `system_block_rerendered` / `system_blocks_stripped` | Persist mid-conversation `role: "system"` messages with the transcript and replay verbatim |
| 3 | `media_stripped` (`blocks_removed` / `blocks_modified`) | Downscale at ingestion; images inside the producing tool's `tool_result` for context editing; unavoidable cap strips deterministically to cap-minus-headroom; `file_id` only for drifting bytes |
| 1 | `image_url_resigned` / `media_content_changed` | Bytes compared, not URL (rotated URL, same bytes: fine); cross-turn content via `file_id`/base64 from first request - switching source is an edit |
| 4 | `predecessor_missing` / `predecessor_reordered` (`pattern=not_applicable`) | Replayed thinking a contiguous window (front/back, never middle); forced strip deterministic and recorded; watch serializers dropping unknown/empty `thinking`, parsers losing `signature_delta` |
| 3 | `unknown` with `blocks_removed` / `blocks_replaced` | Read the attribution lines; the truncation or compaction fix above |
| - | `foreign_prefix` (`unrelated`) | A block from another conversation: fix the session keying |
| - | (no pattern) | A drop or 400 where nothing sent differs and digests match is not a harness bug; report the request id to Anthropic |
| 4 | `thinking_modified` (separate 400, "cannot be modified") | Store and replay thinking blocks byte for byte |
| 0 | `model_binding_mismatch` (model check; no `pattern`, no header) | Not a history edit: same `messages` to every model, field and header kept, routing decided - pin to the producing model or accept the loss; report as reasoning lost by routing |
| 1-2 | `system_rerendered` / `tool_set_changed` / `tool_schema_changed` / `predecessor_missing`, triggered by a switch | That pattern's row: per-model prompt/tool text stable across its own turns, changes as appended `role: "system"` messages, never strip thinking on a switch |

MCP connector: a changing tool list is an edit for Fable 5.2 blocks, not Fable 5.1 / Opus 5.5. Test the integration or pin the list (`https://platform.claude.com/docs/en/agents-and-tools/mcp-connector.md`).

## Append-only forms under newer betas

Two newer betas add append-only forms for shapes the table marks as having none without them. Full procedures: `append-only-betas.md` here - open before implementing. Where a beta is unavailable, measure and decide, freeze and replay.

- **On-demand compaction (`compact-2026-09-04`, `"compaction": {"type": "summarize"}`)** for background/keep-tail compaction, kept thinking staying valid: Claude API, Claude Platform on AWS, Google Cloud, Microsoft Foundry; treat as unavailable on Amazon Bedrock (beta listed, this form not). Send exactly an already-sent request's `messages`, same model/`system`/`tools`/`thinking`, header on it and every carrying request; response is one signed `compaction` block (or 200, empty `content`, summarizer's `stop_reason` if no summary). Adopt by dropping exactly the summarized messages, block first as its own `assistant` message; appended turns keep verifying. Re-declare system text/tool changes from inside the summarized range (they stop applying unless the block carries `tool_changes`) after the new user turn, never between block and kept turns. Kept thinking verifies only if the reader can read it, every compaction since ran on a preserved-thinking model, and `system`/non-deferred tools are unchanged - compact the whole conversation first to change those.
- **Defining tools in a message (`inline-tools-2026-09-15`)** for new and same-name-changed tools: Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry (by-reference `mid-conversation-tool-changes-2026-07-01` also `bedrock-mantle` and Vertex AI). Keep `tools` as first sent; append a `role: "system"` `tool_addition` with `{"type": "tool_definition", "definition": {...}}` full entry (identical = no-op, retry-safe) or `tool_removal` by reference; the header covers both. Keep >=1 non-deferred tool in `tools`; computer/browser use tools can't be defined in a message. MCP servers: add `mcp-client-2026-09-15`, echo back leading `mcp_tool_listing` blocks.

## Keep list - what never to flag

The scan and the diff will tempt you to report things the check does not care about. These stay out of the report (or go in a "checked, fine" line):

- Reordering tools in the `tools` array without changing them - compared as a name-keyed set.
- Adding a `defer_loading: true` tool that nothing has referenced yet.
- Adding, moving, or removing `cache_control` markers anywhere.
- Changing `model`, `max_tokens`, `temperature` and other sampling parameters, `tool_choice`, `metadata`, `stop_sequences`, `stream`, `service_tier`, `output_config` (including effort), or the `thinking` configuration itself - none is part of the compared prefix today (a model change triggers the separate model check, reported as `model_binding_mismatch`, not this one). Request headers are not part of it either, except that a beta which makes the API inject a tool server-side (code execution, the web-search fallback) changes the tool set with an identical body.
- String content versus a single text block of the same text; leading or trailing whitespace of a text block; whitespace-only text blocks; JSON key order; `1` versus `1.0`.
- A rotated or re-signed URL for an image or document that serves the same bytes.
- Removing thinking blocks from the start of the history (oldest first), from the end, or all of them - allowed, and the docs' "Leave out thinking" section documents all three. The kept blocks must stay an unbroken run of the original sequence; it costs the reasoning, not the validity of the kept blocks. An assistant turn whose `tool_use` still awaits its `tool_result` should keep its thinking (that section asks for that). Two things are not on this list: removing a block from the middle, which invalidates every block after it, and putting a removed block back, which invalidates the blocks produced while it was gone.
- Anything the API itself adds or rewrites server-side (server-side compaction, context editing, thinking clearing, its own injected text) - the check runs on the request as you sent it.
- Mid-conversation `role: "system"` messages and cleared turn-scoped messages that are left in place and replayed verbatim.

## Failure modes to avoid

Full notes: `failure-modes.md` in this directory. Check a run against this list before reporting it.

- **Slice that never replays thinking** - replayed-thinking count before drop count, every run. **Counting entries, not breaks** - report conversations, first break, its turn. **Header over body** - header is best-effort/unpublished, `input_transformations` is the contract. **Header-only run as enforcement test** - it records `thinking_mismatch_allowed`, drops nothing; set the field to measure enforcement. **Misspelling the field** - only `block_binding.prefix_mismatch_behavior`. **Capture from app objects** - capture at HTTP layer. **Replaying another org's conversation** - drops, no diagnosis; use the producing org's key. **Bundling fixes** - one cause per diff, re-measured.
- **Prescribing a compaction rewrite as if required** - without `compact-2026-09-04`, measure the scheme the product has, choose `error` or `drop_block`, record the decision.
- **Setting `drop_block` and calling it done** - requests succeed but the edit remains; re-created reasoning can cost output tokens every turn, cache invalidates from the first dropped block. Measure/stopgap only (incl. after your own summary); count entries per session, fix the edit, eval before relying on it (Step 2.4).
- **Resending the refused body / fixing a session per request** - retry once with header + `"drop_block"`, store the choice with the session; where unsendable, or after removing secret/personal/injected text, strip the named block and every later `thinking`/`redacted_thinking` block for good (all of them if history has `role: "system"` messages or same-role runs).
- **A library, proxy, or gateway that rewrites what it forwards** - forward `anthropic-beta` and `thinking.block_binding` unchanged, return `input_transformations`, leave `role: "system"` messages where the caller put them, turn tool use off with `tool_choice: {"type": "none"}` never by removing `tools`, and log any catch-strip-retry instead of hiding the 400.
- **A beta name that never arrives** - acceptance/sending differ by platform: Bedrock InvokeModel reads body `anthropic_beta`, not a header; several betas comma-separated in one header (Google Cloud reads only one). Without `thinking-binding-controls-2026-08-01`, no `input_transformations`, drops silent - not evidence of a clean history.
- **Relaying the user's words as a system message on Claude Sonnet 5.5 or Claude Haiku 5.5** - they can treat a system message right after a tool result as untrusted and ignore it; append the words as a `text` block after the last `tool_result`, harness notices in a separate system message after that user message.
- **An unrecorded strip** - stripping after a 400 without making it deterministic and recorded re-sends the refused blocks and fails every turn.
- **Leaving the value unset / assuming no error today means none tomorrow** - defaults differ by model/surface; except Fable/Mythos 5.2 and Mythos 5.1, unset might or might not 400 on any later request (Bedrock/Vertex: accounts/projects first using Claude there on/after August 31, 2026). Set it; monitor entries/400s.
- **Mistaking the model check for this one** - `model_binding_mismatch` after a switch is expected and unbilled; only `prefix_binding_mismatch` is a harness finding.

## Detail Files

All in this directory (`shared/preserved-thinking-migration/`), beside this file. Open with `muse.read`.

- `model-switching.md` - per-model read-sets/directions, account and good-standing rules, switch finding shapes in full. Open before routing a switching conversation, or on `model_binding_mismatch` / `organization_binding_mismatch`.
- `cause-table.md` - every `pattern` with cause, diff line, `--scan` lead, unabridged fix. Open when attributing from `prefix_diff.py`/`--scan`, or a one-line fix isn't enough.
- `append-only-betas.md` - on-demand compaction and inline-tools procedures, platforms, adoption/re-declaration, MCP listings. Open before implementing either.
- `failure-modes.md` - failure modes in full: production `drop_block`, hand-stripping, gateway duties, beta sending. Open before reporting, setting `drop_block`, or shipping a forwarder.
