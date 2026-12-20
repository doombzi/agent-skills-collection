# OpenTelemetry Span Reference

Detail for `shared/opentelemetry.md`: span names, kinds, status, attributes on every span, token usage attributes, and every span's parent and children. Open when reading a trace or summing tokens.

## Names, kinds, status

| Property | SDK spans | API spans |
|---|---|---|
| `service.name` | the application's `service.name` | `claude-platform` |
| Instrumentation scope | `com.anthropic.sdk.<language>` or `com.anthropic.sdk.cli`, plus `.<platform>` on a cloud platform's client | `com.anthropic.claude-platform` |
| Span kind | `CLIENT` for a request's span, `INTERNAL` otherwise | `SERVER` for a request's span, `INTERNAL` otherwise |

- **Request spans** are named after the API method: `anthropic.` plus the method's path, with dots and without `beta`. `client.beta.sessions.events.send()` -> `anthropic.sessions.events.send`; `client.models.list()` -> `anthropic.models.list`.
- **Tool spans** are a fixed prefix, a space, and the tool name: `anthropic.tool_use bash`.
- **Status:** `OK` - the step completed; `ERROR` - it failed; unset - the application cancelled it (closed a stream early, stopped a runner, sent `user.interrupt`). The SDK span of a stream that never completes, such as `anthropic.sessions.events.stream`, therefore has status unset or `ERROR`.

## Attributes on every span

| Attribute | SDK spans | API spans |
|---|---|---|
| `gen_ai.provider.name` | `anthropic`; `aws.bedrock` on the Amazon Bedrock clients (Mantle included); `gcp.vertex_ai` on the Vertex AI clients | `anthropic` |
| `anthropic.organization.id` | request spans only, from the `anthropic-organization-id` response header | the organization's ID |
| `anthropic.workspace.id` | request spans only, from the `anthropic-workspace-id` response header | the workspace the work runs in; absent on `anthropic.test` |
| `anthropic.request.id` | request spans only, from the `request-id` response header - the same value as on the API span | request spans only |

In a Managed Agents session, spans also have `anthropic.session.id` (absent on `anthropic.sessions.list`) and `gen_ai.conversation.id` (the session thread ID, unless the SDK's `conversation_id` option overrides it; absent on the API's request spans).

## Token usage attributes

On `anthropic.messages.create`, `anthropic.model_request`, `anthropic.compaction`, and `anthropic.session.outcome_evaluation` (the last has only the first two):

| Attribute | Meaning |
|---|---|
| `gen_ai.usage.input_tokens` | Input tokens, cache reads and writes **included** |
| `gen_ai.usage.output_tokens` | Output tokens |
| `gen_ai.usage.cache_write.input_tokens` | Tokens written to the prompt cache |
| `gen_ai.usage.cache_read.input_tokens` | Tokens read from the prompt cache |
| `anthropic.usage.cache_creation.ephemeral_5m_input_tokens` / `..._1h_input_tokens` | Tokens written to the 5-minute / 1-hour cache. Messages API spans only; on an SDK span of a stream, only those written before the first output token |

## Spans

| Span | Source | Kind | Parent | Children |
|---|---|---|---|---|
| `anthropic.messages.create` | SDK and API | `CLIENT` / `SERVER` | SDK: the application's current span. API: the span in `traceparent` (the SDK span, when the SDK sent the request); none without the header | SDK: the API span. API: `anthropic.model_request`, tool spans, `anthropic.compaction` |
| `anthropic.messages.count_tokens` | SDK | `CLIENT` | the current span | none |
| `anthropic.messages.tool_runner` | SDK | `INTERNAL` | current span | each request's `anthropic.messages.create` and each tool span the runner runs |
| `anthropic.messages.batches.<method>` | SDK | `CLIENT` | the current span | none |
| `anthropic.test` | API (destination tests) | `INTERNAL` | none | none |
| `anthropic.model_request` | API (Messages and Managed Agents) | `INTERNAL` | `anthropic.messages.create`, or the `anthropic.session.turn` making the request | none |
| `anthropic.compaction` | API (Messages) | `INTERNAL` | `anthropic.messages.create` | none |
| `anthropic.tool_use <tool>` | API: a server tool (Messages) or an agent-toolset tool (Managed Agents). SDK environment worker in a self-hosted sandbox | `INTERNAL` | API: the request or turn span; for a tool called from code another tool runs (code execution), that tool's span. SDK: the current span (`anthropic.environment.work` in the environment worker) | API: tool spans for tools used from the code it runs. SDK: spans the tool's code starts |
| `anthropic.mcp_tool_use <tool>` | API: MCP connector / Managed Agents MCP tools. SDK: tools from an MCP helper that a tool runner runs | `INTERNAL` | API: as above. SDK: the current span (`anthropic.messages.tool_runner` in the Messages tool runner) | API: as above. SDK: spans the tool's code starts |
| `anthropic.custom_tool_use <tool>` | SDK only: a tool the application defines and a tool runner runs | `INTERNAL` | the current span (`anthropic.messages.tool_runner` in the Messages tool runner) | spans the tool's code starts |
| `anthropic.sessions.<method>` | SDK and API | `CLIENT` / `SERVER` | as `anthropic.messages.create` | SDK: the API span. API: none, except the three below |
| `anthropic.sessions.create` | SDK and API | `CLIENT` / `SERVER` | as above | API: the first turn's span, when the request has non-empty `initial_events` |
| `anthropic.sessions.events.send` | SDK and API | `CLIENT` / `SERVER` | as above | API: the turn span of each turn the events start |
| `anthropic.sessions.update` | SDK and API | `CLIENT` / `SERVER` | as above | API: the turn span of each turn that resumes because the request raises or removes the session budget |
| `anthropic.session.turn` | API (Managed Agents) | `INTERNAL` | the request span that started it (create, events.send, update); the calling agent's turn span for a turn on another thread; for a turn started by another thread's reply, the turn that produced the reply; otherwise none | `anthropic.model_request`, tool spans, other threads' turn spans, `anthropic.session.outcome_evaluation` |
| `anthropic.session.outcome_evaluation` | API (Managed Agents) | `INTERNAL` | the turn span that started the iteration | none |
| `anthropic.environment.work` | The `ant` CLI and the Python, TypeScript and Go SDKs (self-hosted sandbox) | `INTERNAL` | the current span when the worker or poller gets the work item; a root span in `ant beta:worker poll` | the worker's request spans and tool spans for that work item |
| `anthropic.<resources>.<method>` | SDK only: every other method that sends a request (`anthropic.models.list`, `anthropic.files.upload`, ...); each later page of a list is its own span | `CLIENT` | current span | none |

**The API emits no tool span when:** the application runs the tool (a custom tool - the SDK tool runner emits the span instead); the tool runs in a self-hosted sandbox (the SDK worker emits it); the agent uses a multiagent tool or the advisor tool; or the tool use was denied (by the `auto` permission policy or by a `user.tool_confirmation` event). The session tool runner exists only in the Python, TypeScript and Go SDKs. A turn starts when its thread enters `running` and ends when the thread leaves it. Requests the platform sends on a user's behalf (a message sent in the Console, a session a scheduled deployment starts) also get `anthropic.sessions.<method>` spans, each in a new trace. A fallback model serving a request doesn't add a second `anthropic.messages.create` span.

## Attributes of one span

To find the attributes of a particular span (request parameters on `anthropic.messages.create`, tool span fields, turn and outcome-evaluation attributes, the HTTP and URL attributes of SDK request spans), or how each content block type appears in `gen_ai.input.messages` and `gen_ai.output.messages`, fetch the Span reference page in `shared/live-sources.md` -> OpenTelemetry and look for that span.
