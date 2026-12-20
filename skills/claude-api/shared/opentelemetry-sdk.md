# OpenTelemetry SDK Tracing — Setup Detail

Detail for `shared/opentelemetry.md`: checking the existing setup, install commands, tracer-provider registration, SDK configuration, streams, self-hosted sandboxes, and SDK troubleshooting. Open when setting up or debugging SDK tracing in code.

## 0. Check what the application already has

- An OpenTelemetry setup that already registers a tracer provider (`TracerProvider`, `NodeTracerProvider` or `@opentelemetry/sdk-node`, `SdkTracerProvider`, `sdktrace.NewTracerProvider` or `otel.SetTracerProvider`, `OpenTelemetry::SDK.configure`, `Sdk.CreateTracerProviderBuilder`, `Sdk::builder`, an auto-instrumentation launcher, or a vendor agent). If there is one, reuse it: skip installing the OpenTelemetry SDK and console exporter, don't register a second provider, and in C# add `com.anthropic.sdk.csharp*` to its sources. The Claude SDK uses the registered provider, so the SDK calls stay the same.
- An instrumentation package that patches the Claude SDK to trace its calls (an OpenTelemetry or vendor instrumentation for Anthropic). With one installed, each request would appear twice, so turn the SDK's own tracing off (its OpenTelemetry option, such as `open_telemetry=False` in Python, or `ANTHROPIC_OPEN_TELEMETRY=false` for the clients that read it; see "4. Configure the SDK"). Spans the application opens itself around Claude calls are not this case: leave SDK tracing on, and its spans nest under them as children and carry the trace context to the API.
- `OTEL_*` and `ANTHROPIC_OPEN_TELEMETRY*` variables in `.env` files, deployment manifests and Dockerfiles (such as `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, `OTEL_PROPAGATORS`). They show where spans already go and whether W3C trace context is propagated (API spans need it to join the trace).
- The installed Claude SDK version. Upgrade it to the latest release.

## 1. Install

Tracing is in the released SDKs for Python, TypeScript, C#, Go, Java, PHP and Ruby. Install or upgrade to the latest release:

| Language | Install or upgrade the Claude SDK |
|---|---|
| Python | `pip install --upgrade anthropic` |
| TypeScript | `npm install @anthropic-ai/sdk@latest` |
| C# | `dotnet add package Anthropic` |
| Go | `go get github.com/anthropics/anthropic-sdk-go/v2@latest` |
| Java | `com.anthropic:anthropic-java` at the latest version |
| PHP | `composer require "anthropic-ai/sdk" "guzzlehttp/guzzle:^7"` |
| Ruby | `bundle add anthropic` (or `bundle update anthropic` if the Gemfile already lists it) |

If the project is on an older major version of its SDK, the latest release is a new major version that sends API version `2026-10-21` (in Go it also has a new `/v2` import path), so follow `shared/api-version-migration.md` for that upgrade.

To export anything, the application also needs the OpenTelemetry **SDK** and an exporter, which the Claude SDK doesn't include:

| Language | OpenTelemetry SDK to add (console exporter for a first look) |
|---|---|
| Python | `pip install opentelemetry-sdk` |
| TypeScript | `npm install @opentelemetry/api @opentelemetry/sdk-trace-node` (add `@opentelemetry/core` for the raw-HTTP `traceparent` inject) |
| C# | `dotnet add package OpenTelemetry.Exporter.Console` |
| Go | `go get go.opentelemetry.io/otel/sdk go.opentelemetry.io/otel/exporters/stdout/stdouttrace` |
| Java | `io.opentelemetry:opentelemetry-sdk` and `io.opentelemetry:opentelemetry-exporter-logging` |
| PHP | `composer require open-telemetry/sdk` |
| Ruby | `bundle add opentelemetry-sdk` |

## 2. Register a tracer provider

The SDK uses the tracer provider the application registers globally, so the SDK calls themselves do not change. In C#, add the SDK's sources to the tracer provider: `AddSource("com.anthropic.sdk.csharp*")`. **Register the tracer provider before the first call that should be traced.** The per-language examples print each span to the console - use them to see spans before connecting a backend. One call produces one `anthropic.messages.create` span.

Code for each language: `{lang}/claude-api/opentelemetry.md` -> Register a tracer provider.

## 3. Send spans to a backend

Replace the console exporter with an OTLP exporter pointed at the backend, following the OpenTelemetry docs for the language (`https://opentelemetry.io/docs/languages/<python|js|dotnet|go|java|php|ruby>/`). Use a batching span processor in production; the simple processor in the console examples exports synchronously on every span.

## 4. Configure the SDK

Each top-level option that code sets on a client replaces the environment variables for everything it holds. Anything that option leaves out takes its default, not an environment variable's value. Which option that is depends on the language:

- Python, TypeScript, Ruby, PHP and C#: the whole OpenTelemetry option. Any value for it, even `false` or one that sets no fields, stops the client reading these variables.
- Go: each option function, such as `option.WithOpenTelemetryTracesContentMode()`.
- Java: the client reads the variables only when built with `fromEnv()`. `java/claude-api/opentelemetry.md` says how an option set in code combines with them.

| Option (Python / Ruby spelling) | Other languages | Environment variable | Default | Use it to |
|---|---|---|---|---|
| `traces.content_mode` | TS, Java, PHP: `traces.contentMode`; C#: `Traces.ContentMode`; Go: `option.WithOpenTelemetryTracesContentMode()` | `ANTHROPIC_OPEN_TELEMETRY_TRACES_CONTENT_MODE=content` | `metadata_only` | Include prompts and responses in spans |
| `traces.max_content_bytes` | TS, Java, PHP: `traces.maxContentBytes`; C#: `Traces.MaxContentBytes`; Go: `option.WithOpenTelemetryTracesMaxContentBytes()` | `ANTHROPIC_OPEN_TELEMETRY_TRACES_MAX_CONTENT_BYTES` | 0.75 MB | Change the per-span content limit |
| `conversation_id` | TS, Java, PHP: `conversationId`; C#: `ConversationId`; Go: `option.WithOpenTelemetryConversationID()` | - | none | Link several calls into one conversation; written to `gen_ai.conversation.id` in both content modes |
| `tracer_provider` | TS, Java, PHP: `tracerProvider`; C#: `AddSource("com.anthropic.sdk.csharp*")`; Go: `option.WithTracerProvider()` | - | the globally registered provider | Send the SDK's spans to a specific tracer provider |
| `open_telemetry` (set to false) | TS, Java, PHP: `openTelemetry`; C#: `OpenTelemetry`; Go: `option.WithoutOpenTelemetry()` | `ANTHROPIC_OPEN_TELEMETRY=false` | on | Turn spans off for one client, for example when another library already traces the SDK |

Code for each language: `{lang}/claude-api/opentelemetry.md` -> Configure the SDK.

The OpenTelemetry option of a client derived from another client **replaces** the parent's option; it does not merge with it.

## Tracing a stream

- The `anthropic.messages.create` span of a stream ends when the code has read the whole stream or closed it. **Close a stream you stop reading early**, or its span never ends.
- In content mode the span carries the model response only when the stream is read with the SDK's stream helper: `messages.stream()` (Go: `Messages.NewStreaming()`; Java: `messages().createStreaming()`; C#: `Messages.CreateStreaming()`; PHP: `messages->createStream()`).
- Spans started while reading a stream are **siblings** of the SDK span, not children. To group them with the request, start one span of your own around both the call and the read loop.

## Tracing a Managed Agents self-hosted sandbox

In a self-hosted sandbox (`shared/managed-agents-self-hosted-sandboxes.md`) the sandbox runs the tools, so the API emits no tool spans for them. The environment worker of the Python, TypeScript, or Go SDK emits them in its own process, together with the spans of its requests, under one `anthropic.environment.work` span per work item. To get them: do the SDK setup above **in the process that runs the worker**, and allow network traffic from the sandbox to the backend or OpenTelemetry Collector. The API reads the `traceparent` header of the worker's Sessions API requests, so each of those SDK spans contains the API span of its request.

## SDK troubleshooting

| Problem | Check |
|---|---|
| No spans from the SDK | The tracer provider is registered before the first call; the SDK is the latest release; `ANTHROPIC_OPEN_TELEMETRY` is not `false` |
| Java: spans don't reach the registered provider, or no trace context is sent to the API | Another dependency pins `opentelemetry-api` below 1.57.0 - upgrade it to 1.57.0 or later |
| SDK spans don't nest under your spans, or your tool's spans don't nest under its tool span | Call the SDK from inside one of your own spans. In Go, start a tool's spans from the `ctx` the tool runner passes to it. In TypeScript, call `provider.register()` (it installs the context manager) |
| Requests have no `traceparent` header | Register the W3C trace context propagator. The SDK writes headers with the application's propagator; Go, and Java or PHP built in code, register none by default |
| The span of a stream doesn't end or has no response | See "Tracing a stream" |
| Each request appears twice | The SDK span and the API span share a name - tell them apart by span kind (`CLIENT` vs `SERVER`) or `service.name`. If another library also instruments the SDK, turn one of the two off |
