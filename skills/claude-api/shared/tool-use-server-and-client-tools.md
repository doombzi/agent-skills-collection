# Server and Client Tool Detail

Detail for `tool-use-concepts.md`. Open when implementing code execution, web tools, mid-conversation tool changes, Agent Skills, MCP connector, computer/browser use, memory, or bash/text-editor tools.

## Server-Side Tools: Code Execution

The code execution tool lets Claude run code in a secure, sandboxed container. Unlike user-defined tools, server-side tools run on Anthropic's infrastructure - you don't execute anything client-side. Just include the tool definition and Claude handles the rest.

### Key Facts

- Runs in an isolated container (1 CPU, 5 GiB RAM, 5 GiB disk)
- No internet access (fully sandboxed)
- Python 3.11 with data science libraries pre-installed
- Containers persist for 30 days and can be reused across requests
- Free when used with web search/web fetch tools; otherwise $0.05/hour after 1,550 free hours/month per organization

### Tool Definition

The tool requires no schema - just declare it in the `tools` array:

```json
{
  "type": "code_execution_20260120",
  "name": "code_execution"
}
```

Claude automatically gains access to `bash_code_execution` (run shell commands) and `text_editor_code_execution` (create/view/edit files).

### Pre-installed Python Libraries

- **Data science**: pandas, numpy, scipy, scikit-learn, statsmodels
- **Visualization**: matplotlib, seaborn
- **File processing**: openpyxl, xlsxwriter, pillow, pypdf, pdfplumber, python-docx, python-pptx
- **Math**: sympy, mpmath
- **Utilities**: tqdm, python-dateutil, pytz, sqlite3

No other packages can be installed at runtime: the container has no internet access.

### Supported File Types for Upload

| Type   | Extensions                         |
| ------ | ---------------------------------- |
| Data   | CSV, Excel (.xlsx/.xls), JSON, XML |
| Images | JPEG, PNG, GIF, WebP               |
| Text   | .txt, .md, .py, .js, etc.          |

### Container Reuse

Reuse containers across requests to maintain state (files, and Python variables with programmatic tool calling). Extract `container.id` from a response and pass it to subsequent requests.

### Response Structure

The response contains interleaved text and tool result blocks:

- `text` - Claude's explanation
- `server_tool_use` - What Claude is doing
- `bash_code_execution_tool_result` - Code execution output (check `return_code` for success/failure)
- `code_execution_tool_result` - Code execution output, possible when another tool in the request lists code execution in its `allowed_callers` (as `web_search_20260209` and later do by default). An `encrypted_code_execution_result` inside it has `encrypted_stdout` instead of `stdout`
- `text_editor_code_execution_tool_result` - File operation results

> **Security:** Always sanitize filenames with `os.path.basename()` / `path.basename()` before writing downloaded files to disk to prevent path traversal attacks. Write files to a dedicated output directory.

---

## Server-Side Tools: Web Search and Web Fetch

Web search and web fetch let Claude search the web and retrieve page content. They run server-side - just include the tool definitions and Claude handles queries, fetching, and result processing automatically.

### Tool Definitions

```json
[
  { "type": "web_search_20260318", "name": "web_search" },
  { "type": "web_fetch_20260318", "name": "web_fetch" }
]
```

### Dynamic Filtering (Claude 4.6 and later models, Fable and Mythos included)

`web_search_20260209`, `web_fetch_20260209` and later versions support **dynamic filtering** - Claude writes and executes code to filter search results before they reach the context window, improving accuracy and token efficiency. Dynamic filtering is built into these tool versions and activates automatically; you do not need to separately declare the `code_execution` tool or pass any beta header. `web_fetch_20260309` and later also accept `use_cache: false` to bypass the fetch cache - use it only when the user asks for fresh content or the page changes quickly.

```json
{
  "tools": [
    { "type": "web_search_20260318", "name": "web_search" },
    { "type": "web_fetch_20260318", "name": "web_fetch" }
  ]
}
```

Without dynamic filtering, the previous `web_search_20250305` version is also available.

> **Note:** When your application also needs code execution for its own purposes (data analysis, file processing, visualization), include `code_execution_20260120` or later alongside web tools dated `_20260209` or later; the API rejects older code execution versions alongside them.

---

## Server-Side Tools: Programmatic Tool Calling

With standard tool use, each tool call is a round trip: Claude calls, the result enters Claude's context, Claude reasons, then calls the next tool. Chained calls accumulate latency and tokens - most of that intermediate data is never needed again.

Programmatic tool calling lets Claude compose those calls into a script. The script runs in the code execution container; when it invokes a tool, the container pauses, the call executes, and the result returns to the running code (not to Claude's context). The script processes it with normal control flow. Only the final output returns to Claude. Use it when chaining many tool calls or when intermediate results are large and should be filtered before reaching the context window.

For full documentation, fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling`

---

## Server-Side Tools: Tool Search

The tool search tool lets Claude dynamically discover tools from large libraries without loading all definitions into the context window. Use it when you have many tools but only a few are relevant to any given request. Discovered tool schemas are appended to the request, not swapped in - this preserves the prompt cache (see `agent-design.md` §Caching for Agents).

For full documentation, fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool`

---

## Mid-conversation tool changes (Beta)

**Beta header `inline-tools-2026-09-15` (by value or by reference) or `mid-conversation-tool-changes-2026-07-01` (by reference; the only one on Bedrock Mantle and Vertex); Claude Opus 5, Claude Opus 5.5, Claude Opus 4.8, Claude Fable 5, Claude Fable 5.1, Claude Fable 5.2, Claude Mythos 5, Claude Mythos 5.1, Claude Mythos 5.2, Claude Sonnet 5.5, and Claude Haiku 5.5 - not Claude Sonnet 5 (availability: `shared/platform-availability.md`).** Normally `tools` is fixed for a conversation's lifetime - editing it changes the very front of the prompt prefix and invalidates the entire cache (see `prompt-caching.md` § Invalidation hierarchy). This feature lets you add and remove tools between turns while the cached prefix survives.

Both operations are content blocks on a `{"role": "system", ...}` message appended to `messages[]`. On the Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed) and Microsoft Foundry, `inline-tools-2026-09-15` covers these changes too, and a `tool_addition` can carry a full definition instead (below). These examples name a tool with a `tool_reference`:

```python
# Removal - must sit immediately before an assistant message, or last in messages.
{"role": "system", "content": [
    {"type": "tool_removal", "tool": {"type": "tool_reference", "name": "get_weather"}},
]}

# Addition - surfaces a tool declared up front with defer_loading.
{"role": "system", "content": [
    {"type": "tool_addition", "tool": {"type": "tool_reference", "name": "get_forecast"}},
]}
```

**A tool you add by reference must already be declared in `tools[]`, with `"defer_loading": True` if it starts hidden.** Deferred tools are known to the request but not loaded into the model's context until a `tool_addition` surfaces them:

```python
tools = [
    {"name": "get_weather", "description": "Get weather",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}}},
    {"name": "get_forecast", "description": "Get 5-day forecast",
     "input_schema": {"type": "object", "properties": {"city": {"type": "string"}}},
     "defer_loading": True},
]
```

**To change a tool's definition**, under `inline-tools-2026-09-15` (Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Microsoft Foundry) send a `tool_addition` whose `tool` is `{"type": "tool_definition", "definition": {...}}`: it replaces the earlier definition of that name from there on, and `tools[]` stays as first sent (`shared/preserved-thinking-migration/causes.md`). During the beta, the computer use and browser use tools can't be defined this way: declare those in `tools` and add them by reference. Without that beta, no block can change a tool under the same name: keep each tool's text frozen for the conversation and roll new text out in a new conversation. Editing the entry in `tools[]` restarts the cache and invalidates earlier thinking blocks: sending them back returns a 400 on every account on Claude Fable 5.2 and Claude Mythos 5.2, and possibly on other models that run the check (`shared/error-codes.md`).

> Warning: Earlier previews used a different beta header and different block shapes; both are deprecated. Use `inline-tools-2026-09-15` or `mid-conversation-tool-changes-2026-07-01` with `tool_addition` / `tool_removal`.

SDK typings lag these blocks - pass them as plain dicts in Python, or add a `@ts-expect-error` in TypeScript.

**Choosing between this and tool search:** tool search is for *discovery* - Claude finds what it needs from a large library on its own. Mid-conversation tool changes are for *control* - your application decides the tool set has changed (a mode switch, a resource that became available, a capability you want to revoke) and says so explicitly.

---

## Agent Skills (Messages API)

Agent Skills package task-specific instructions and files that Claude loads when relevant (e.g., the Anthropic pre-built `pptx`, `xlsx`, `pdf`, `docx` skills). On the **Messages API**, skills are enabled via the `container` parameter alongside the code-execution tool - this is **not** the Managed Agents surface and does **not** use `client.beta.agents` / `sessions` / `environments`. Availability: see `shared/platform-availability.md`.

Required on each request:

1. `client.messages.create(...)` - no beta header.
2. `container={"skills": [{"type": "anthropic", "skill_id": "<id>", "version": "latest"}]}` - the skills list selects which skills are available inside the execution container.
3. `tools=[{"type": "code_execution_20260521", "name": "code_execution"}]` - skills execute via code execution in the container.

```python
response = client.messages.create(
    model="claude-opus-5-5", max_tokens=16000,
    container={"skills": [{"type": "anthropic", "skill_id": "pptx", "version": "latest"}]},
    tools=[{"type": "code_execution_20260521", "name": "code_execution"}],
    messages=[{"role": "user", "content": "Create a 3-slide presentation on X"}],
)
```

Generated files (`.pptx`, `.xlsx`, ...) are written inside the container; the response carries a file ID for each. Download by passing that ID to the Files API (`client.files.download(file_id)` / `GET /v1/files/{id}/content`).

List available skills via `GET /v1/skills` (no beta header).

---

## MCP Connector (Beta)

The MCP connector lets Claude call tools hosted on a remote MCP server directly from the Messages API - Anthropic makes the MCP connection server-side. Requires beta flag `mcp-client-2025-11-20` on `client.beta.messages.create(...)`. Availability: see `shared/platform-availability.md`.

**Two parameters are required together:**

- `mcp_servers` - array of server connection definitions: `[{"type": "url", "url": "<server URL>", "name": "<server-name>", "authorization_token": "<optional>"}]`
- `tools` - must include an `mcp_toolset` entry that references the server by name: `[{"type": "mcp_toolset", "mcp_server_name": "<server-name>"}]`

The `mcp_server_name` in the toolset must match a `name` in `mcp_servers`. Omitting the `mcp_toolset` entry is rejected as a validation error - every server in `mcp_servers` must be referenced by exactly one toolset.

```python
client.beta.messages.create(
    model="claude-opus-5-5", max_tokens=1024,
    betas=["mcp-client-2025-11-20"],
    mcp_servers=[{"type": "url", "url": "https://example/sse", "name": "example-mcp"}],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "example-mcp"}],
    messages=[...],
)
```

Go uses the typed constant `anthropic.AnthropicBetaMCPClient2025_11_20`; the older `...2025_04_04` constant is deprecated.

Optional toolset fields: `default_config` (defaults for all tools, e.g. `{"enabled": false}` for allowlist mode) and `configs` (per-tool overrides keyed by tool name).

---

## Tool Use Examples

Add `input_examples` to a tool definition to show Claude how to call it: when to include optional parameters, which formats to use, how to structure nested inputs. It is a plain field on the normal `tools` entry, so it needs no beta header and no beta namespace.

```json
{
  "name": "get_weather",
  "description": "Get the current weather for a location",
  "input_schema": {
    "type": "object",
    "properties": {"location": {"type": "string"}, "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]}},
    "required": ["location"]
  },
  "input_examples": [{"location": "San Francisco, CA", "unit": "fahrenheit"}, {"location": "New York, NY"}]
}
```

Validate each example against `input_schema` yourself: the API usually returns a 400 for an invalid one, but not always (for example, it may not check when the schema uses `pattern`). Examples work on user-defined tools and Anthropic-defined client tools, but not on server tools or the computer use and browser use toolsets. They add to prompt tokens: about 100 for an example with a few flat values, about 200 for one with nested objects.

For full documentation, fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools.md`

---

## Client-Side Tools: Computer Use

Computer use lets Claude interact with a desktop environment (screenshots, mouse, keyboard). It is a client-side tool - your application provides the environment and executes the actions Claude requests; Anthropic processes the screenshots and action requests in real time but does not host the environment or retain the data.

Computer use requires a sandboxed computing environment, such as a dedicated virtual machine or container with minimal privileges (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool#security-considerations`).

**Two request shapes.** The current one is the **computer toolset** - GA, no beta header (models and platforms: the Computer Use row in `shared/live-sources.md`): one `tools` entry `{"type": "computer_toolset_20260801"}` with **no `name`** and no display dimensions, plus an optional `configs` map to turn member tools off (`{"zoom": {"enabled": false}}`; all 17 members, `zoom` included, are on by default). Claude's calls are `tool_use` blocks whose `name` is the member (`screenshot`, `left_click`, `type`, `zoom`, ...) carrying `"toolset_name": "computer"`, often several per turn; return one `tool_result` per call in the next `user` message, **each echoing `"toolset_name": "computer"`** (only `screenshot` / `zoom` need an image; `OK` suffices for the rest). Coordinates are in the pixel space of the full screenshots you return, also after a `zoom`, and screenshots must already fit the model's image limits. The earlier `computer_20251124` tool (beta `computer-use-2025-11-24`, a `name: "computer"` entry with `display_width_px` / `display_height_px`, actions in `input.action`) keeps working on the models and platforms that offer it, and the two forms can't share a request. **Claude Opus 5.5 accepts only the toolset on the Claude API and Google Cloud**: `computer_20251124` returns a 400 there, and Amazon Bedrock still accepts it (`shared/model-migration.md` -> Migrating to Claude Opus 5.5 -> Breaking change 4 has the request and agent-loop changes; test them on Claude Opus 5, which accepts both). **Claude Sonnet 5.5 accepts only the toolset on the Claude API and Google Cloud** (`computer_20251124` returns a 400 there; Amazon Bedrock still accepts it, and no platform accepts `computer_20250124`) - see `shared/model-migration.md` -> Migrating to Claude Sonnet 5.5 -> Breaking change 4.

**Claude Fable 5.2 and Claude Mythos 5.2 reject `computer_20251124` everywhere except Amazon Bedrock, and `computer_20250124` everywhere.** Wherever computer use is offered, including Claude Platform on AWS for Claude Fable 5.2, they take the toolset.

For full documentation (member reference, batch actions, scaling, the `computer_20251124` migration steps), fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md`

---

## Client-Side Tools: Browser Use

The browser use tool lets Claude drive a browser your application runs. In Python and TypeScript, start with the SDK's browser toolset class (beta), which the tool runner can drive: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md`. The rest of this section is for handling the calls yourself. The tool runs on Claude Opus 4.8 and later, Sonnet 5 and later, Haiku 5.5, and Fable and Mythos models, and isn't available in Managed Agents. It is one `tools` entry, `{"type": "browser_toolset_20260801"}`, with **no `name`** and no beta header. Claude calls the toolset's member tools (`navigate`, `read_page`, `left_click`, `type`, `screenshot`, ...), often several per turn. Each call is a `tool_use` block whose `name` is the member tool, with `"toolset_name": "browser"` and only that tool's parameters in `input`. Run them in order and return one `tool_result` per call in the next `user` message, **each echoing `"toolset_name": "browser"`**; answer every call, or the next request is rejected. If a call fails, return `is_error: true` with a description for that block, stop there, and answer every later call in the turn with `is_error: true` and the exact text `Not executed: an earlier action in this turn failed.`

`javascript_exec`, `file_upload`, `read_console` and `read_network` are off by default. Turn one on with `configs`, as in `{"type": "browser_toolset_20260801", "configs": {"javascript_exec": {"enabled": true}}}`, only when your executor implements it and the task needs it. `javascript_exec` runs with the page's full privileges, so use it only in sessions that hold no credentials.

For full documentation (member reference, batch actions, targets and coordinates, tab state), fetch:

- URL: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool.md`

---

## Context Editing

Context editing clears stale tool results and thinking blocks from the transcript as a long-running agent accumulates turns. Unlike compaction (which summarizes), context editing prunes - the cleared content is removed, not replaced. Use it when old tool outputs are no longer relevant and you want to keep the transcript lean without losing the conversation structure.

**Beta.** Use `client.beta.messages.*` with beta `context-management-2025-06-27`. Configure via `context_management.edits` with a strategy type of `clear_tool_uses_20250919` (clear old tool results; optional `clear_tool_inputs: true` also clears the tool_use params) or `clear_thinking_20251015` (clear thinking blocks). These are **not** the compaction types - `compact_20260112` with beta `compact-2026-01-12` is the separate compaction feature.

For full documentation, fetch:

- URL: `https://platform.claude.com/docs/en/build-with-claude/context-editing`

---

## Client-Side Tools: Memory

The memory tool enables Claude to store and retrieve information across conversations through a memory file directory. Claude can create, read, update, and delete files that persist between sessions.

### Key Facts

- Client-side tool - you control storage via your implementation
- Supports commands: `view`, `create`, `str_replace`, `insert`, `delete`, `rename`
- Operates on files in a `/memories` directory
- The Python, TypeScript, and Java SDKs provide helper classes/functions for implementing the memory backend

> **Security:** Never store API keys, passwords, tokens, or other secrets in memory files. Be cautious with personally identifiable information (PII) - check data privacy regulations (GDPR, CCPA) before persisting user data. The reference implementations have no built-in access control; in multi-user systems, implement per-user memory directories and authentication in your tool handlers.

For full implementation examples, fetch:

- Docs: `https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool.md`

---

## Client-Side Tools: Bash and Text Editor

The bash and text editor tools are **Anthropic-defined, schema-less** tools. Declare them by `type` and `name` only - the input schema is built into the model and cannot be modified. **Do not pass an `input_schema`**, and do not define a custom tool that happens to be named `"bash"` - that creates a user-defined tool without the built-in behavior.

Both are **client-executed**: Claude returns a `tool_use` block, your code performs the action locally, and you send back a `tool_result`. The API is stateless; your application maintains the shell session or filesystem between turns.

Anthropic hosts no sandbox for client-side tools. Any sandbox is yours to host, such as a container or a virtual machine for the bash tool (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool#security`).

### Bash tool declaration

```json
{"type": "bash_20250124", "name": "bash"}
```

| Language | Declaration |
|---|---|
| Python / TypeScript / Ruby / cURL | plain object `{"type": "bash_20250124", "name": "bash"}` |
| Go | `anthropic.ToolUnionParam{OfBashTool20250124: &anthropic.ToolBash20250124Param{}}` |
| Java | `.addTool(ToolBash20250124.builder().build())` from `com.anthropic.models.messages` |
| C# | `Tools = [new ToolBash20250124()]` from `Anthropic.Models.Messages` |
| PHP | `tools: [new \Anthropic\Messages\ToolBash20250124()]` |

Claude's `tool_use.input` contains either `{"command": "<string>"}` or `{"restart": true}`. Check for `restart` first (reset the session, return a confirmation string); otherwise run `command` and return combined stdout + stderr.

> **Security - commands are untrusted model output.** Run in an isolated environment (container, VM, or restricted user); apply an **allowlist** of permitted executables and reject shell operators (`&&`, `|`, `;`, `` ` ``, `$()`); set timeouts and resource limits; log every command. A blocklist is not sufficient.

### Text editor tool declaration

```json
{"type": "text_editor_20250728", "name": "str_replace_based_edit_tool"}
```

Optional field: `max_characters` to cap `view` output. Java exposes a typed `ToolTextEditor20250728` builder (`com.anthropic.models.messages`); other statically-typed SDKs follow the same naming pattern - see the Anthropic-Defined Tools section in `{lang}/claude-api/tool-use.md` for the exact class.

> **Security - `path` is untrusted model output. Confine every file operation to a fixed project root.** Before executing any command, resolve the model-supplied `path` to its canonical form and verify it remains within your project root; reject the request if it escapes (`..`, symlinks, absolute paths outside the root, URL-encoded traversal like `%2e%2e%2f`). Use your language's built-in path utilities (e.g., Python `pathlib.Path.resolve()` then check `.is_relative_to(root)`). Never call `open()` / `writeFile` / `unlink` directly on the raw `path` value.

`tool_use.input.command` is one of:

| `command` | Other inputs | Action |
|---|---|---|
| `view` | `path`, optional `view_range` | Return file contents or directory listing |
| `create` | `path`, `file_text` | Create/overwrite file with `file_text`. Create a backup if the file already exists. |
| `str_replace` | `path`, `old_str`, `new_str` | Replace exactly one occurrence; error if 0 or >1 matches |
| `insert` | `path`, `insert_line`, `insert_text` | Insert `insert_text` after line `insert_line` (0 = beginning of file) |

For both tools, on error return `{"type": "tool_result", "tool_use_id": "...", "content": "<error text>", "is_error": true}` so Claude can recover.
