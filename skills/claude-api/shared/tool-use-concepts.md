# Tool Use Concepts

Language code is in the language folders; tool selection, agent context, and caching are in `agent-design.md`.

## User-Defined Tools

### Tool definition

Each tool needs a name, description, and JSON Schema for its inputs:

```json
{
  "name": "get_weather",
  "description": "Get current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {"type": "string", "description": "City and state, e.g., San Francisco, CA"},
      "unit": {"type": "string", "enum": ["celsius", "fahrenheit"], "description": "Temperature unit"}
    },
    "required": ["location"]
  }
}
```

Tool Runner (beta) generates schemas from signatures (Python), Zod (TypeScript), annotated classes (Java), `jsonschema` tags (Go), or `BaseTool` (Ruby). Raw JSON schema is for the manual approach (incl. PHP's `BetaRunnableTool`) or SDKs without runner support.

Best practices: specific names (`get_current_weather`, not `weather`); descriptions prescriptive about *when* to call, not just what it does ("Call this when the user asks about current prices") — trigger conditions measurably lift should-call rate on recent Opus models; describe each property; `enum` for fixed values; only truly required parameters in `required`; keep the set focused and test tool use.

`input_examples` on a tool definition shows how to call it (optional parameters, formats, nested inputs). Plain field, no beta header. Validate examples against `input_schema` yourself — the API usually 400s an invalid one, but not always (e.g. with `pattern`). Works on user-defined and Anthropic-defined client tools, not server tools or computer/browser toolsets. Costs ~100 prompt tokens for flat values, ~200 nested. https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools.md

### Eager input streaming

By default the API buffers and validates each tool-input parameter before emitting any `input_json_delta`; for a file body or document, nothing arrives until the whole parameter is generated (20K tokens = a multi-minute silent gap). `eager_input_streaming: true` streams fragments as generated — same events, only timing and the validation guarantee change.

**Default rule:** on a streamed request (`client.messages.stream(...)`, `stream=True`, streaming tool runner) with user-defined tools, set `eager_input_streaming: true` on each. Not on non-streaming requests (ignored), server tools (`web_search`, `code_execution`, `mcp_toolset` — invalid field there), or when the client cannot handle invalid JSON.

Without buffering, accumulated `partial_json` can be truncated at `max_tokens` or invalid, and the SDKs' tolerant parser often returns a silently truncated object instead of raising. Always validate parsed input against the schema before running the tool (typed runner helpers do; TS `betaTool()` and PHP's `BetaRunnableTool` do not — validate inside `run` or leave eager off), run tools only when `stop_reason == "tool_use"`, and guard SDK JSON errors while rethrowing typed API errors. Per-SDK syntax, exception points, and the `INVALID_JSON` error-result retry are in `tool-use-eager-streaming-and-runner.md`.

Available on Claude API, Platform on AWS, Google Cloud (Anthropic managed), Bedrock, Vertex AI, and Microsoft Foundry, all models (`shared/platform-availability.md`). Older Bedrock deployments (Opus 4.5/4.6, Sonnet 4.0/4.5, Haiku 4.5) have 400ed on it — drop it there, and behind a proxy/custom `base_url` unless the upstream is confirmed real.

### Tool choice

| Value | Behavior |
|---|---|
| `{"type": "auto"}` | Claude decides (default) |
| `{"type": "any"}` | Must use at least one tool |
| `{"type": "tool", "name": "..."}` | Must use the specified tool |
| `{"type": "none"}` | Cannot use tools |

Any value can add `"disable_parallel_tool_use": true` for at most one tool per response; by default Claude may request several at once.

**Claude Fable 5.2, Mythos 5.2, Fable 5.1, Mythos 5.1, Opus 5.5, and Sonnet 5.5 reject forced tool use:** `any`/`tool` return 400, on `count_tokens` and Batches too (Fable 5 and Opus 5 accept them). With `auto`, state the expectation in the prompt, check a call was made, and retry if not. `strict: true` keeps the schema-valid-arguments guarantee; structured outputs cover a forced call that only extracted JSON. `auto`/`none` are unaffected; `disable_parallel_tool_use` with `auto` still caps at one call; `any` + `strict` applies only where forced use is supported. See `shared/model-migration.md` → Migrating to Claude Fable 5.1.

### Tool Runner vs Manual Loop

**Tool Runner (recommended):** the SDK runs the loop — API call, execute your functions, feed results back, repeat until Claude stops calling tools. Beta in Python, TypeScript, Java, Go, Ruby, PHP, C#. Python has MCP conversion helpers (`anthropic.lib.tools.mcp`); see `python/claude-api/tool-use.md`. Default to it for custom-tool agents on the Messages API.

Each iteration yields the assistant message *before* tools run, covering error interception, result modification (e.g. `cache_control`), per-turn retries (`max_iterations`), streaming, and compaction. No Zod/Pydantic required — `betaTool()`/`@beta_tool` accept raw JSON Schema. Iteration ends when Claude stops calling tools; most SDKs offer a one-shot variant (`until_done()` etc.). Hooks, compaction versions, and the take-over table: `tool-use-eager-streaming-and-runner.md`.

For human-in-the-loop approval use the manual loop, or gate inside the run function (return "user declined") — works in every SDK; loop take-over does not stop the function in Python/C# and Go has none. The runner auto-executes on request, so validate inputs and gate side effects (email, writes, payments) either way.

#### Manual Agentic Loop

Use for approval, custom logging, or conditional execution (https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner.md), or to own the whole loop: custom transport, request shapes the SDK cannot build, per-token streaming where the runner lacks it, avoiding the beta dependency, interleaving other work. Error interception and result modification do not require it.

Loop while `stop_reason == "tool_use"` — any other stop except `pause_turn` can cut a call off mid-input, so do not run it. Append the full `response.content`, and match each `tool_result` to its `tool_use_id`.

**`pause_turn` (server-side tools):** when the server-side loop hits its iteration limit, append the response unchanged as an assistant message and re-request; the server resumes automatically. Do not add "Continue." Keep every paused response — a later response can open with an earlier tool call's result, and a missing call 400s. Cap resumes. Python/TypeScript runners resume themselves from `anthropic` 1.1.0 / `@anthropic-ai/sdk` 0.121.0 (counting toward `max_iterations`); earlier releases return the paused turn as final with no error. Once a response has a `container`, send the last `container.id` on every later request (keep it even if a later response has none), or the resumed turn starts a new container and earlier files are gone; with Skills, `container={"id": <id>, "skills": [...]}`. https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons

### Handling tool results

Execute, return a `tool_result`, continue. On failure set `"is_error": true` with an informative message — Claude typically adapts or asks. Several calls in one response: handle all, return every result in a single `user` message.

## Server-Side Tools

Run on Anthropic's infrastructure. Availability: `shared/platform-availability.md`.

### Code execution

Isolated container: 1 CPU, 5 GiB RAM, 5 GiB disk, no internet, Python 3.11 with data-science libraries pre-installed (nothing else installable). Containers persist 30 days; reuse via `container.id`. Free with web search/fetch, else $0.05/hour after 1,550 free hours/month/org. Declare `{"type": "code_execution_20260120", "name": "code_execution"}`; Claude gains `bash_code_execution` and `text_editor_code_execution`. Check `return_code` on bash results; `code_execution_tool_result` can carry `encrypted_stdout`. Sanitize downloaded filenames with `basename()`. Libraries/upload types/blocks: `tool-use-server-and-client-tools.md`.

### Web search and web fetch

Declare `{"type": "web_search_20260318", "name": "web_search"}` and/or `{"type": "web_fetch_20260318", "name": "web_fetch"}`. Versions `_20260209`+ support **dynamic filtering** (Claude 4.6+, Fable/Mythos included): results are filtered in code before reaching context, automatically, no separate code-execution declaration or beta header. `web_fetch_20260309`+ accepts `use_cache: false` only for requested fresh content or fast-changing pages. `web_search_20250305` has no filtering. Own code execution alongside `_20260209`+ web tools must be `code_execution_20260120`+.

### Programmatic tool calling

Claude composes calls into a script in the code execution container; each tool call pauses the script, executes, and returns to the code — not Claude's context. Only final output returns to Claude. Use for chaining many calls or filtering large intermediates. https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling

### Tool search

Claude discovers tools from a large library without loading all definitions into context; use when many tools exist but few are relevant per request. Discovered schemas are appended, not swapped in, preserving the prompt cache (`agent-design.md` § Caching for Agents). https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool

### Mid-conversation tool changes (beta)

`tools` is normally fixed for a conversation — editing it invalidates the whole prompt cache. This adds/removes tools between turns while the cached prefix survives. Beta `inline-tools-2026-09-15` (by value or reference) or `mid-conversation-tool-changes-2026-07-01` (by reference; only one on Bedrock Mantle and Vertex). Models: Opus 5, 5.5, 4.8, Fable 5, 5.1, 5.2, Mythos 5, 5.1, 5.2, Sonnet 5.5, Haiku 5.5 — not Sonnet 5.

Blocks on a `{"role": "system", ...}` message appended to `messages[]`: `tool_removal` (immediately before an assistant message, or last) and `tool_addition`, by `tool_reference`. Added-by-reference tools must already be in `tools[]`, `"defer_loading": true` if initially hidden. Under `inline-tools-2026-09-15` (Claude API, Platform on AWS, Google Cloud Anthropic-managed, Foundry) `tool_addition` can carry a full `tool_definition` replacing that name, `tools[]` unchanged — except computer/browser use, added by reference. Without it, tool text is frozen per conversation; editing `tools[]` restarts the cache and invalidates thinking blocks (400 on Fable 5.2/Mythos 5.2, possibly others). Earlier previews are deprecated; SDK typings lag (plain dicts, `@ts-expect-error`). Tool search = *discovery*; this = *control*. Examples: `tool-use-server-and-client-tools.md`.

### Agent Skills (Messages API)

Task-specific instructions/files Claude loads when relevant (pre-built `pptx`, `xlsx`, `pdf`, `docx`). Enabled via `container` plus code execution — not Managed Agents, not `client.beta.*`. Per request: `client.messages.create(...)`, no beta header; `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}`; `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]`. Generated files live in the container; download by file ID via the Files API. List skills: `GET /v1/skills`, no beta header.

### MCP connector (beta)

Claude calls a remote MCP server from the Messages API; Anthropic connects server-side. Beta `mcp-client-2025-11-20` on `client.beta.messages.create(...)`. Required together: `mcp_servers` (`[{"type": "url", "url": ..., "name": ..., "authorization_token": <optional>}]`) and `tools` entry `{"type": "mcp_toolset", "mcp_server_name": ...}`. Names must match; every server needs exactly one toolset or validation fails. Optional: `default_config` (e.g. `{"enabled": false}` allowlist mode), `configs` per-tool overrides. Go constant: `anthropic.AnthropicBetaMCPClient2025_11_20` (`...2025_04_04` deprecated).

### Advisor (beta)

A lower-cost **executor** (top-level `model`) consults a higher-intelligence **advisor** (`model` in the tool definition) mid-generation. Declare `{"type": "advisor_20260301", "name": "advisor", "model": "claude-opus-4-8"}`; call via `client.beta.messages.create(...)`, `betas=["advisor-tool-2026-03-01"]`. Optional `max_uses`, `max_tokens`, `caching` (ephemeral `5m`/`1h`; omitted = uncached). The advisor must be at least as capable as the executor or the pairing 400s — check the pair table in `tool-use-advisor-and-structured-outputs.md`, especially Sonnet 5.5 and Fable/Mythos executors (narrow advisors; forced `tool_choice` rejected, so nudge from the prompt).

Switch on `advisor_tool_result.content` type: `advisor_result` (`text`), `advisor_redacted_result` (`encrypted_content` — Opus 5.5/5, Fable/Mythos 5.2/5.1/5, Sonnet 5.5, Haiku 5.5; replay only), or `advisor_tool_result_error`. Append full `response.content` next turn. Removal on a later turn is allowed (keep beta header) but not while a call is pending (400). Removing/changing `model`/`caching` invalidates history thinking where enforced (Fable 5.2/Mythos 5.2) unless `prefix_mismatch_behavior: "drop_block"` (beta `thinking-binding-controls-2026-08-01`) is set thereafter — set `caching` once, change advisor only in new conversations. Managed Agents: `multiagent` advisor member, no options (`shared/managed-agents-multiagent.md`).

## Client-Side Tools

Your application executes these: Claude returns `tool_use`, you act, you return `tool_result`. Anthropic hosts no environment for them.

### Computer Use

Claude drives a desktop your app provides (sandboxed VM/container, minimal privileges); Anthropic hosts/retains nothing. **Computer toolset**, GA, no beta header: `{"type": "computer_toolset_20260801"}`, **no `name`**, no dimensions, optional `configs` to disable members (all 17 on by default). Calls name the member with `"toolset_name": "computer"`; return one `tool_result` each echoing it (image only for `screenshot`/`zoom`, else `OK`). Coordinates are full-screenshot pixels, also after `zoom`. Models/platforms: `shared/live-sources.md`.

Legacy `computer_20251124` (beta `computer-use-2025-11-24`) still works where offered; forms cannot share a request. Opus 5.5/Sonnet 5.5: toolset only on Claude API/Google Cloud (legacy 400s, Bedrock accepts; Sonnet 5.5 accepts `computer_20250124` nowhere). Fable 5.2/Mythos 5.2 reject legacy except on Bedrock. Migration: `shared/model-migration.md` Breaking change 4 (test on Opus 5). https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md

### Browser use

Claude drives a browser your app runs (Python/TypeScript SDK toolset class, beta, runner-compatible). Opus 4.8+, Sonnet 5+, Haiku 5.5, Fable/Mythos; not Managed Agents. Declare `{"type": "browser_toolset_20260801"}`, no `name`/beta header. Calls name the member with `"toolset_name": "browser"`; run in order, one `tool_result` each echoing it — answer every call or the next request is rejected. On failure, `is_error: true` for that call, stop, later calls `is_error: true` with exactly `Not executed: an earlier action in this turn failed.` `javascript_exec`/`file_upload`/`read_console`/`read_network` off by default; enable via `configs` only if implemented and needed (`javascript_exec`: full page privileges, credential-free sessions only). https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool.md

### Memory

Persistent files across conversations in a directory you control (`/memories`): `view`, `create`, `str_replace`, `insert`, `delete`, `rename`. Python/TypeScript/Java SDK helpers exist. Never store secrets; mind PII (GDPR/CCPA). Reference implementations have no access control — per-user directories and auth in multi-user systems. https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md

### Bash and text editor

Anthropic-defined, schema-less: declare `type` + `name` only, **no `input_schema`**, and never a custom tool named `"bash"`. Client-executed, API stateless — your app maintains session/filesystem in a sandbox you host.

Bash: `{"type": "bash_20250124", "name": "bash"}`. Input is `{"command": ...}` or `{"restart": true}` (check restart first; else run and return stdout+stderr). **Commands are untrusted model output:** isolate (container/VM/restricted user), allowlist executables, reject shell operators (`&&`, `|`, `;`, `` ` ``, `$()`), timeouts/limits, log everything; a blocklist is not sufficient. Per-SDK declarations: `tool-use-server-and-client-tools.md`.

Text editor: `{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}`, optional `max_characters`. Commands: `view` (`path`, optional `view_range`), `create` (`path`, `file_text`; back up existing first), `str_replace` (`path`, `old_str`, `new_str`; exactly one match), `insert` (`path`, `insert_line`, `insert_text`; 0 = beginning). **Security — `path` is untrusted:** resolve canonically and verify it stays under a fixed project root (reject `..`, symlinks, outside absolute paths, `%2e%2e%2f`); never open the raw path. Errors for both tools: `tool_result` with `is_error: true`.

## Context editing

Prunes stale tool results and thinking blocks from long transcripts — removed, not summarized (that is compaction). Beta `context-management-2025-06-27` on `client.beta.messages.*`; `context_management.edits` with `clear_tool_uses_20250919` (optional `clear_tool_inputs: true`) or `clear_thinking_20251015`. Not compaction (`compact_20260112`, beta `compact-2026-01-12`). https://platform.claude.com/docs/en/build-with-claude/context-editing

## Structured Outputs

Constrain output to a JSON schema — not a separate tool. **JSON outputs** (`output_config.format`) shape the response; **strict tool use** (`strict: true`) guarantees valid tool parameters. Supported: Fable/Mythos 5, 5.1, 5.2; Opus 5.5, 5, 4.8, 4.7, 4.6, 4.5; Sonnet 5.5, 5, 4.6; Haiku 5.5, 4.5. In CMEK organizations, unavailable for Fable/Mythos — omit `strict`/`output_config.format`, validate in code.

Prefer `client.messages.parse()` (auto-validates). With `create()`, `output_config: {format: {...}}` is canonical; `output_format` is a convenience some SDK methods accept. Supported schema: basic types, `enum`, `const`, `anyOf`, `allOf`, `$ref`/`$def`, common string formats; `additionalProperties: false` required on all objects. Unsupported: recursive schemas, numeric/string constraints (`minimum`, `minLength`, ...), complex array constraints, other `additionalProperties`. Python/TypeScript SDKs strip unsupported constraints and validate them client-side. Full lists: `tool-use-advisor-and-structured-outputs.md`.

New schemas compile once, then cache 24 hours. `refusal` output may not match the schema; `max_tokens` output may be incomplete (raise `max_tokens`). Incompatible with citations (400) and prefilling; works with Batches, streaming, token counting, extended thinking.

Overview: https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview

## Detail Files

- `~/workspace/custom-skills/claude-api/shared/tool-use-eager-streaming-and-runner.md` — eager streaming in full, runner hooks/compaction, take-over table, `pause_turn` code. Open with `muse.read` for streaming inputs, runner approval, or `pause_turn`.
- `~/workspace/custom-skills/claude-api/shared/tool-use-server-and-client-tools.md` — code-execution libraries/blocks, mid-conversation/Skills/MCP examples, computer/browser/memory/bash/text-editor detail. Open with `muse.read` when implementing those tools.
- `~/workspace/custom-skills/claude-api/shared/tool-use-advisor-and-structured-outputs.md` — advisor pair/payload/error tables and structured-output schema lists. Open with `muse.read` when pairing advisors or checking schema limits.
