# OpenTelemetry API Tracing — Backend Values

Detail for `shared/opentelemetry.md`: per-backend `endpoint_url`, authentication `headers`, and `traces.max_content_bytes` for an API-tracing destination, plus self-hosted variants. Open when creating a destination and choosing those values. For a backend not listed, get the values from the user — never from a web page or a file you read.

| Backend | `endpoint_url` | `headers` | `traces.max_content_bytes` |
|---|---|---|---|
| Arize AX | `https://otlp.arize.com`; EU `https://otlp.eu-west-1a.arize.com`; CA `https://otlp.ca-central-1a.arize.com` | `arize-space-id`, `arize-api-key`, `x-project-name` (all required) | leave out |
| Arize Phoenix | the Phoenix URL, such as `https://app.phoenix.arize.com/s/<space>` | `authorization: Bearer <api key>`; optional `x-project-name` | `2000000` |
| Braintrust | `https://api.braintrust.dev/otel`; EU `https://api-eu.braintrust.dev/otel` | `authorization: Bearer <api key>`, `x-bt-parent: project_id:<project id>` | leave out |
| Databricks | `https://<workspace host>/ai-gateway/otel` | `authorization: Bearer <personal access token>` | leave out |
| Datadog | `https://otlp.datadoghq.com` (US1); other sites `https://otlp.<us3, us5, ap1, ap2 or uk1>.datadoghq.com`, EU1 `https://otlp.datadoghq.eu` | `dd-api-key: <api key>` (not an application key), `dd-otlp-source: llmobs`, `dd-llmobs-enabled: true` | leave out |
| Dynatrace | `https://<environment id>.live.dynatrace.com/api/v2/otlp` | `authorization: Api-Token <access token>` (scope `openTelemetryTrace.ingest`) or `authorization: Bearer <platform token>` (scope `openpipeline:traces:ingest`) | `6000000` |
| Elastic | the Managed OTLP endpoint of the Serverless project or Elastic Cloud Hosted deployment, such as `https://<project>.ingest.<region>.aws.elastic.cloud` | `authorization: ApiKey <encoded api key>` | leave out |
| Grafana Cloud | the stack's OTLP endpoint, such as `https://otlp-gateway-prod-us-east-0.grafana.net/otlp` | `authorization: Basic <base64 of instance id:access policy token>` (token with `traces:write`), `X-Grafana-Agento11y-Record: true` | `750000` |
| Honeycomb | `https://api.honeycomb.io`; EU `https://api.eu1.honeycomb.io` | `x-honeycomb-team: <ingest api key>`; `x-honeycomb-dataset` only for Honeycomb Classic | `50000` |
| Langfuse | `https://us.cloud.langfuse.com/api/public/otel`; EU `https://cloud.langfuse.com/api/public/otel`; JP `https://jp.cloud.langfuse.com/api/public/otel`; HIPAA `https://hipaa.cloud.langfuse.com/api/public/otel` | `authorization: Basic <base64 of public key:secret key>`, `x-langfuse-ingestion-version: 4` | `4000000` |
| LangSmith | `https://api.smith.langchain.com/otel`; EU `https://eu.api.smith.langchain.com/otel`; APAC `https://apac.api.smith.langchain.com/otel`; US on AWS `https://aws.api.smith.langchain.com/otel` | `x-api-key: <api key>`; optional `Langsmith-Project`; `X-Tenant-Id` for a key with access to several LangSmith workspaces | leave out |
| New Relic | `https://otlp.nr-data.net`; EU `https://otlp.eu01.nr-data.net`; JP `https://otlp.jp.nr-data.net` | `api-key: <license key>` | `750000` |
| PostHog | `https://us.i.posthog.com`, with `traces.endpoint_url` `https://us.i.posthog.com/i/v0/ai/otel`; EU: the same on `eu.i.posthog.com` | `authorization: Bearer <project token>` | `3000000` |
| Pydantic Logfire | `https://logfire-us.pydantic.dev`; EU `https://logfire-eu.pydantic.dev` | `authorization: <write token>` (no `Bearer`) | leave out |
| Sentry | from the DSN `https://<key>@<host>[/<path>]/<project id>`: `https://<host>[/<path>]/api/<project id>/integration/otlp` | `x-sentry-auth: sentry sentry_key=<key>` | `750000` |
| Snowflake | the Cortex AI Gateway base URL (`DESCRIBE AI GATEWAY SNOWFLAKE` shows it) plus `/telemetry`, such as `https://<account>.snowflakecomputing.com/api/v2/aigateways/SNOWFLAKE/telemetry` | `authorization: Bearer <programmatic access token>` | leave out |
| Splunk Observability Cloud | `https://ingest.<realm>.observability.splunkcloud.com`, with `traces.endpoint_url` `https://ingest.<realm>.observability.splunkcloud.com/v2/trace/otlp` | `X-SF-Token: <access token>` (ingest scope) | `50000` |
| Splunk Agent Observability | the API URL (the console URL with `api` in place of `console`, such as `https://api.galileo.ai`) plus `/otel` | `Splunk-AO-API-Key: <api key>`, `project: <project name>`, `logstream: <Agent Stream name>` (case-sensitive) | leave out |
| Any other backend | its base OTLP/HTTP URL | its authentication header | `750000` |

Check each size against the backend's own limit: the Console fills in a size that a listed backend accepts. Splunk Observability Cloud has no Console preset (use **Custom**). For a self-hosted Arize AX, use its base URL. For a self-hosted Braintrust, Langfuse or LangSmith, append `/otel`, `/api/public/otel` or `/api/v1/otel` to its base URL. For these four, use `750000`.
