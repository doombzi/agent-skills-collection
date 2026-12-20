# Eager Input Streaming and Tool Runner Detail

Detail for `tool-use-concepts.md`. Open when implementing streaming tool inputs, runner approval/take-over, compaction hooks, or `pause_turn` resumption.

## Eager input streaming (default for streaming requests with client tools)

By default the API **buffers and validates each tool-input parameter** before it emits any `input_json_delta` for it. For a small `{"location": "Paris"}` that is invisible; for a tool that takes a file body, a code block, or a document, nothing arrives until the whole parameter is generated (a 20K-token parameter is a multi-minute silent gap on the stream). Setting `eager_input_streaming: true` on the tool turns off that buffering for that tool: fragments stream as they are generated, the first fragment arrives immediately, and the fragments are longer. The events are the same (`content_block_start` -> `input_json_delta` × N -> `content_block_stop`) - only the timing and the validation guarantee change.

**Default rule:** when a request is streamed (`client.messages.stream(...)`, `stream=True`, tool runner with streaming on) and defines user-defined tools, set `eager_input_streaming: true` on each of those tools. Do not set it on non-streaming requests (it is ignored), on server tools (`web_search`, `code_execution`, `mcp_toolset`, etc. - it is not a valid field there), or when the client has no way to handle invalid JSON.

```json
{
  "name": "write_file",
  "description": "Write text to a file",
  "eager_input_streaming": true,
  "input_schema": {
    "type": "object",
    "properties": {
      "path": {"type": "string"},
      "contents": {"type": "string", "description": "Full file contents"}
    },
    "required": ["path", "contents"]
  }
}
```

Tool runner: Python `@beta_tool(eager_input_streaming=True)` passes it through. TypeScript `betaZodTool()` and `betaTool()` take it as an option in `@anthropic-ai/sdk` 0.136.0 and later; on older versions use `const tool = { ...betaZodTool({...}), eager_input_streaming: true }`. Go/Java/Ruby/C#/PHP: the field is on the tool param type (`EagerInputStreaming`, `.eagerInputStreaming(true)`, `eager_input_streaming:`).

**What you give up, and how to handle it.** Without buffering the API does not validate or coerce the parameter, so the accumulated `partial_json` can be (a) cut off at `max_tokens` mid-parameter or (b) invalid JSON the model emitted. Both SDKs accumulate it with a *tolerant* partial-JSON parser, so malformed input often comes back as a silently truncated object (an unescaped inner quote ends the string early; trailing garbage is dropped) rather than an exception. Do not rely on an exception. Always:

1. **Validate the parsed input against the tool's schema before running the tool.** The typed runner helpers do this for you and never call `run` on input that fails: TS `betaZodTool` (Zod), Python `@beta_tool` on a function with typed parameters, Java's annotated classes, Go's struct tags, Ruby's `BaseTool`. The raw JSON-Schema helpers do **not** validate at runtime - TS `betaTool()` and PHP's `BetaRunnableTool` hand `run` whatever was parsed - so with those, validate inside `run` (or leave `eager_input_streaming` off for that tool). In a manual loop, validate yourself (`schema.safeParse(block.input)` in TS, a pydantic model or explicit type checks in Python) and treat a failure exactly like invalid JSON. A raw SSE / cURL client should `JSON.parse` the accumulated fragments strictly and then validate.
2. Run tools only when `stop_reason == "tool_use"`. Any other stop can cut a `tool_use` off mid-input, and a truncated input usually parses as a valid partial object, so this is what catches it. On `max_tokens`, retry with a higher `max_tokens`; on `model_context_window_exceeded`, shorten the conversation; on `refusal`, stop. On `pause_turn`, continue the turn without running any tools.
3. Still guard the exceptions the SDKs do raise for JSON they cannot parse at all: **Python** raises `ValueError` from the stream iterator (wrap the `with client.messages.stream(...)` block); **TypeScript** materializes the input at `content_block_stop`, so the error rejects whatever you are awaiting at that moment - the `for await (const event of stream)` loop if you iterate events, otherwise `await stream.finalMessage()` - so wrap the whole consumption of the stream (iteration and final read together), as the Python guidance wraps the whole `with` block; the **tool runners** surface the same error from their iteration (wrap the loop). Catch only that error - rethrow the SDK's typed API errors (`RateLimitError`, `AuthenticationError`, ...) so an auth or rate-limit failure is not mistaken for bad JSON - and cap retries.
4. When validation fails and you still hold the `tool_use` block (manual loop after `finalMessage()` / `get_final_message()`, raw SSE), do not run the tool; return the raw text to Claude as an error result so it can retry:

```json
{
  "type": "tool_result",
  "tool_use_id": "toolu_01...",
  "is_error": true,
  "content": "{\"INVALID_JSON\": \"<the unparseable input you received>\"}"
}
```

When the SDK raised before the block completed (Python stream, either tool runner), there is no `tool_use_id` to answer, so re-issue the request instead.

Build that wrapper with the JSON library (not string concatenation) so quotes in the bad input are escaped. With the buffered default the server would have delivered the same broken parameter as a single string value instead; eager mode moves that failure to the client, it does not create it.

**Availability:** Claude API, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Amazon Bedrock, Vertex AI, and Microsoft Foundry for all models (`shared/platform-availability.md`). Older Amazon Bedrock deployments (Opus 4.5 / 4.6, Sonnet 4.0 / 4.5, Haiku 4.5) have returned 400 on the field - drop it there if they do. Any proxy or gateway in front of the API may likewise reject it; if the user's code points at a custom `base_url`, leave it off unless they confirm the upstream is the real API.

---

## Tool Runner vs Manual Loop

**Tool Runner (Recommended over the manual loop):** The SDK's tool runner handles the agentic loop automatically - it calls the API, detects tool use requests, executes your tool functions, feeds results back to Claude, and repeats until Claude stops calling tools. Available in Python, TypeScript, Java, Go, Ruby, PHP, and C# SDKs (beta). The Python SDK also provides MCP conversion helpers (`anthropic.lib.tools.mcp`) to convert MCP tools, prompts, and resources for use with the tool runner - see `python/claude-api/tool-use.md` for details. **Default to the tool runner** for any custom-tool agent on the Messages API, unless it needs human-in-the-loop approval, custom logging or conditional execution (Manual Agentic Loop, below).

**The tool runner is not a black box.** Each iteration yields the assistant message *before* the tools run and lets you intervene, so many control needs are covered without hand-writing the loop:

- **Error interception** - inspect the tool result before it returns to Claude (`generate_tool_call_response()` / `generateToolResponse()`); stop early or handle it yourself.
- **Result modification** - mutate the tool result before it goes back (e.g. add `cache_control` for prompt caching, or transform the output).
- **Per-turn retries / param changes** - e.g. bump `max_tokens` and re-run a truncated turn; bound the whole loop with `max_iterations`.
- **Streaming and compaction** are both supported. For compaction, use server-side compaction (beta `compact-2026-01-12`, a `compact_20260112` edit in `context_management`), or compact when you choose with `compact_before_next_turn()` (`anthropic` 1.7.0 and later) / `compactBeforeNextTurn()` (`@anthropic-ai/sdk` 0.127.0 and later); these two need the beta `compact-2026-09-04` instead, and the Availability section of `https://platform.claude.com/docs/en/build-with-claude/compaction-on-demand` names its models and platforms. The runner's old client-side compaction option is gone from Python 1.0.0 and from the TypeScript and Ruby releases that send API version `2026-10-21`.
- **Human-in-the-loop approval / gating** - the exception: use the manual loop (below). If you stay on the runner, gate inside the tool's run function (return a "user declined" result instead of executing), which works in every SDK. In some SDKs you can also deny a call from the loop (a take-over): inspect the tool call in the yielded message, then send the assistant message and a `tool_result` for every call yourself. Limit the number of turns. **In Python and C# the function still runs after a take-over, and Go has no take-over**, so gate inside the function there (table below).

These hooks are SDK helper features, not separate API parameters. Each `{lang}/claude-api/tool-use.md` shows that SDK's approval gate; other helper names are in the per-language SDK repo listed in `shared/live-sources.md` -> *Claude API SDK Repositories*.

| SDK | Take over from the loop | Does that stop the function? |
|---|---|---|
| TypeScript | `runner.pushMessages({ role: "assistant", content: message.content }, { role: "user", content: toolResults })` | Yes, if you push a `tool_result` for every call. If you push only the assistant turn, the tools still run |
| Java | `runner.setNextParams(...)` | Yes |
| PHP | `$runner->pushMessages(['role' => 'assistant', 'content' => $message->content], ['role' => 'user', 'content' => $toolResults])` | Yes, if you push a `tool_result` for every call. If you push only the assistant turn, the tools still run |
| Ruby | `runner.feed_messages({ role: "assistant", content: message.content }, { role: "user", content: tool_results })` inside `each_message` | Yes, but `max_iterations` doesn't count those turns, so count them yourself |
| Python | `runner.append_messages(message, tool_results)` | No: the function runs; leaving the loop (`break`) stops it, but the call stays pending, so call `runner.close()` before you leave |
| C# | `runner.PushMessages(...)` | No: gate in `Run` and return a "user declined" result |
| Go | None: `AppendMessages` doesn't take over | No: gate in the tool's handler |

**Don't drop to a manual loop because of these misconceptions:**

- The tool runner does not require Zod/Pydantic - `betaTool()` (TS) and `@beta_tool` (Python) accept raw JSON Schema; other SDKs use plain structs/maps/classes.
- The runner makes detecting the final turn *easier*, not harder - iteration ends when Claude stops calling tools, and the last yielded message is the final response. Most SDKs also offer a one-shot variant (`runner.until_done()` / `runner.runUntilDone()` / `RunToCompletion()`).

**Manual Agentic Loop:** Use this for human-in-the-loop approval, custom logging, or conditional execution, as the tool runner page recommends (`https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner.md`). Also reach for it when you want to own the *entire* loop - you need control the runner does not expose (e.g., a custom transport, request shapes the SDK cannot build, per-token streaming on SDKs whose runner does not support it), you'd rather not take the beta dependency, or your control flow doesn't fit the runner's per-turn hooks (e.g. interleaving unrelated work mid-loop). Error interception and result modification don't require it - the tool runner covers those (above). Loop while `stop_reason == "tool_use"` (any other stop except `pause_turn`, below, can cut a tool call off: don't run it), always append the full `response.content` to preserve tool_use blocks, and ensure each `tool_result` includes the matching `tool_use_id`.

**Stop reasons for server-side tools:** When using server-side tools (code execution, web search, etc.), the API runs a server-side sampling loop. If this loop reaches its iteration limit, the response will have `stop_reason: "pause_turn"`. To continue, append the response to `messages` as a new assistant message, unchanged, and make another API request - the server will resume where it left off. Keep every paused response: a later response can open with the result of a tool call from an earlier one, and the API returns a 400 if that tool call is missing. Do NOT add an extra user message like "Continue." - the API detects the trailing `server_tool_use` block and knows to resume automatically.

```python
# Put this block right after every request, before other stop_reason checks
for _ in range(5):  # cap the resumes to prevent infinite loops
    if response.stop_reason != "pause_turn":
        break
    messages.append({"role": "assistant", "content": response.content})
    # Make another API request - server resumes automatically
    # (once a response has a container, also pass container=<last container.id>)
    response = client.messages.create(
        model="claude-opus-5-5", max_tokens=16000, messages=messages, tools=tools
    )
if response.stop_reason == "pause_turn":
    raise RuntimeError("giving up: turn still paused after 5 resumes")
```

**Note:** the Python and TypeScript tool runners resume `pause_turn` by themselves from `anthropic` 1.1.0 and `@anthropic-ai/sdk` 0.121.0, and each resume counts toward `max_iterations`. Earlier releases end the runner on a paused turn and return it as the final message, with no error; handle `pause_turn` in a manual loop there. See each language's `tool-use.md`.

If your loop already handles `pause_turn` by appending the response and sending the request again, as the Python, TypeScript, C#, Go and PHP loops in `{lang}/claude-api/tool-use.md` do, you don't need the block above, but still cap its resumes. In a manual loop, once a response has a `container` (code execution, including the web tools' dynamic filtering), send the last `container.id` you received as `container` on every later request. A later response may have no `container`: keep the ID you have. Without it, the resumed turn runs in a new container and files written before the pause are gone. With Skills, send `container={"id": <id>, "skills": [...]}`. For the full guide, see: `https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons`

> **Security:** The tool runner executes your tool functions automatically whenever Claude requests them. For tools with side effects (sending emails, modifying databases, financial transactions), validate inputs and gate destructive operations behind human approval. Use the manual loop for this, and gate inline before calling the function. If you already use the tool runner, gate as described under Tool Runner vs Manual Loop.
