# Build-eval: runner, report, cost, and verification detail

Detail for `build-eval.md`. Open with `muse.read` when writing or adapting the runner, choosing/fixing the report builder, making artifacts visible, estimating cost, or verifying `report.html` before handover. The field reference is `report/SCHEMA.md` in this directory.

## Runner layout and reliability

Write output to `.claude/hillclimb/<flow>/baseline/` (hillclimb later adds `v1/`, `v2/`, … siblings) unless the user already has a layout they like — then keep it, provided each case carries the full transcript, `usage`, cost, and grade from the same model call.

- **Write each row as the case completes**, not in one batch at the end; a crash must not cost finished cases. Make resume idempotent at the **(case, rep)** key so restarting skips exactly what is written and never produces a duplicate-rep row whose score and transcript came from different calls.
- **Hard per-case wall-clock ceiling, independent of stream liveness.** A hung streaming connection can emit keepalives indefinitely, defeating any inactivity timer; only a total-time ceiling reclaims the slot. Fail the case as a timeout, not a zero. The timed-out call may keep running in the background — the ceiling reclaims the slot and stops further retries; it cannot abort the underlying request.
- **Jittered backoff on 429/overloaded, retries visible.** A zero-delay retry loop multiplies cost invisibly and can turn one transient 429 into a torn-down batch. Back off with jitter, cap attempts, record the retry count — attempts run vs. attempts scored should be visible in the data, not just the bill.
- **Explicit case-retry semantics.** Decide which attempt's grade, transcript, and usage land in the results. Default: score strict per attempt (a pass only on retry is a fail unless the user decides otherwise) and count every attempt in cost.
- **A failure class on every failed attempt** — refusal / harness-or-serving error / timeout / genuine failure — in `grade` or the row's `meta` for graded outcomes like refusals. Zeros with different causes need different handling and are indistinguishable in the score column.

### `errors.jsonl` sidecar

Attempts that fail before producing a scorable output (API error after retries, tool exception, wall-clock ceiling, grader crash, served-model mismatch) go one line per failed attempt in `errors.jsonl`, with failure class, retry count, and `model`/`usage` if the call completed. They never go in `results.jsonl`: a row at the `(case, rep)` key would make resume skip it forever and score plumbing as a model failure. The sidecar is append-only across resumes — a `(case, rep)` appears once per failed attempt, and a later success in `results.jsonl` supersedes its error rows. Count billed-but-failed usage in spend accounting. The report shows the error count per variant next to the case count.

## `results.jsonl` rows

One JSON object per case: `prompt_id`, `prompt` (full text), ordered `tags`, `stop_reason`, `status` (`ok`, or `truncated` when the response hit `max_tokens` — the report counts truncated rows and leaves them out of the means rather than scoring a clipped answer as wrong), `grade`, and the side-channel metrics the user picked.

- `tags[0]` is the primary grouping key (topic, task type, difficulty bucket — the cut the user cares about most) and becomes the section header in the eval table. Further `tags` render as chips next to the prompt in both eval and transcript views: put there any short label needed at a glance to make sense of a score (difficulty, source, user segment, language). Sidecar data (provenance IDs, raw annotator notes) goes in `meta`, carried through but never rendered.
- `grade` is a bool, a number, or a `{metric_id: number}` dict, with an optional `explanation: {metric_id: str}` sibling for judge rubrics. With more than one quality metric (e.g. precision/recall/specificity), `grade` **must** be the dict form, e.g. `{"precision": 1.0, "recall": 1.0, "specificity": 0.0}` — the adapter reads per-case scores from `grade` and nowhere else, so a bare bool/number alongside multiple declared metrics renders as dashes in every metric column.
- Declare metric ids and labels in `.claude/hillclimb/<flow>/_state.json` under `metrics` (full shape in `eval-hillclimb.md`) and populate every id on every case. **Order matters:** the headline metric (Summary tab, lite report, trajectory file, `--verify`) is the first `kind: "binary"` entry, else the first entry — list the metric that matters first, not a constant format-check. Keep each `label` ≤14 characters (the full viewer's legend truncates); put qualifiers, units, and definitions in `metrics.md`.
- Perf keys are read by exact name — `latency_s`, `tool_calls`, `web_searches`, `usage: {input_tokens, output_tokens, cache_read_input_tokens, cache_creation_input_tokens}` — and are the full viewer's default perf columns. If the runner did not track some, or the flow's meaningful fields differ, declare a `perf_fields` list in `_state.json` so the table shows what was measured instead of zeros.
- Record `model` from the response, not config. `cost_usd` is **derived** from each row's `model` × `usage` plus, when present, `judge_model` × `judge_usage` (otherwise up to half the real cost is invisible) — by the full viewer when on disk, otherwise by you when reporting, using Current Models prices in `../../SKILL.md`, cache writes at 1.25× input and cache reads at 0.1× input. The runner does not compute cost, so a model swap cannot carry a stale rate and a swap that did not take is visible. For models absent from the viewer's price table, add `prices: {model_id: {in, out}}` to `_state.json`.
- **Assert the served model:** fail the attempt loudly when a response's `model` differs from the requested one beyond documented alias→snapshot resolution — a silently substituted model (provider fallback, capacity reroute) invalidates the comparison. Silent fallback may not appear in response fields at all, so where the provider exposes usage/billing records, cross-check the aggregate against them.

## Traces

`traces/<id>_rep<k>.json`: the full conversation as a JSON list of `{role, content, thinking?, name?, attachments?}` turns, `role` one of `system | user | assistant | tool_call | tool_result`. Each tool call is its own `{role: "tool_call", name, content}` (content = args, pretty-printed), each tool result a `{role: "tool_result", content}`, and extended thinking goes in the optional `thinking` field on the assistant or tool_call turn it preceded:

```json
[
  {"role": "system", "content": "You are a helpful trading assistant."},
  {"role": "user", "content": "What's AAPL trading at?"},
  {"role": "tool_call", "name": "get_quote",
   "content": "{\n  \"symbol\": \"AAPL\"\n}",
   "thinking": "Need the current price."},
  {"role": "tool_result", "content": "{\"price\": 187.42}"},
  {"role": "assistant", "content": "AAPL is trading at $187.42."}
]
```

## Per-variant file contract

| file | scope | purpose | if missing |
|---|---|---|---|
| `results.jsonl` | every variant | per-case scores, perf, tags | no data |
| `traces/<id>_rep<k>.json` | every variant | per-case transcript | no click-through; can't audit behaviour |
| `change.md` | non-baseline | what changed and why; first non-heading line is the variant's one-line description | Harness Changes panel has no rationale |
| `change.patch` | non-baseline | unified diff of edited harness files, cut against the user's real source paths | no diff view in Harness Changes |
| `<name>.before.<ext>` + `<name>.<ext>` | non-baseline | before/after snapshot pair per edited file, in the variant dir | no cumulative vs-baseline diff |
| `summary.json` | optional | `{"description", "label", "target": "system_prompt"\|"skill"\|"tools"\|"code", "suspicious"}` | falls back to first line of `change.md` |

Variant directories must be named exactly `baseline` or `v<N>` — the builder silently ignores `v1-better-prompt`, `variant_a`, or anything else, so put the descriptive name in `change.md`'s first line. For a baseline-only eval, `results.jsonl` + `traces/` is the whole job; missing non-baseline files do not error, they leave the Harness Changes panel quietly empty once a `v1/` exists.

## Scaffold vs. existing runner

With no existing runner, **start from `report/runner-scaffold.mjs`** (in this directory): copy it into the user's repo and fill in `loadCases` / `runCase` / `gradeCase`. Its CLI (`--variant` / `--model` / `--reps` / `--timeout-s`), rep-aware filenames + resume, frozen-pairwise-reference handling, read-only `_state.json`, jittered backoff, per-case wall-clock ceiling, served-model assertion, harness-integrity gate, and failure sidecar are already hillclimb-shaped, so adding `v2` later is one flag, not a refactor. Run it with `node` or `bun`, whichever is on PATH.

The gate means the first run exits 2 until the user runs it once with `--approve-harness` (it records a sha of the runner, any lockfile beside it or in the directory it is run from, plus `_state.json.harness_paths`); that flag is the user's to pass, not yours. It is a change detector for the files it digests — it does not cover `node_modules/` or anything not listed in `harness_paths` — and when the hillclimb loop later allowlists the runner command for unattended rounds, that allowlist entry is the security boundary, not the sha.

If there is an existing runner, keep it but check it has those same properties before the loop starts. If neither `node` nor `bun` is installed (common in Python-only projects), do not ask the user to install one: write the runner in the project's language against the contract above and `report/SCHEMA.md`, preserving the scaffold's properties, including a harness-integrity gate (sha over the runner plus `_state.json.harness_paths`, refusing to run on mismatch until the user re-approves — that approval is theirs, never yours).

## Report builder

Do **not** hand-roll an HTML index. Two builders in `report/` read the same flow directory and write the same `trajectory/scores.tsv`:

- `build-report.mjs` — the full viewer: sortable per-case table with every metric and side-channel column, click-through transcripts with rendered tool calls and attachments, per-round diffs and trend charts. It is not extracted with this skill (nor is its `lib/`), so it is usually absent.
- `build-report-lite.mjs` — always extracted: a single static `report.html` with the per-variant summary, a sortable per-case table (primary metric per variant, split, tags, prompt), and a link to each trace file. No transcripts inlined, no charts.

Pick the full builder if `shared/evals/report/build-report.mjs` exists next to the lite one **in the extracted skill directory** (the "Base directory for this skill" shown when the skill loaded), else the lite one; run with `node` or `bun`. Only look there: never search the user's project for a `build-report.mjs`, never copy one into the project to run from, and do not run a file of that name that turned up anywhere but the skill directory — a builder is executed unattended every round under the user's standing approval, and the skill directory sits outside the project, where a write still goes through a permission prompt rather than landing silently in cwd. Script paths are relative to the skill's base directory while `.claude/hillclimb/<flow>/` is relative to the user's project, so spell out the base directory rather than `cd`-ing into it:

```bash
R="<base directory>/shared/evals/report"   # the "Base directory for this skill" shown when the skill loaded
B="$R/build-report.mjs"; [ -f "$B" ] || B="$R/build-report-lite.mjs"
node "$B" .claude/hillclimb/<flow>/
```

Show the user `report.html`, never the raw JSON. If neither `node` nor `bun` is installed, the deliverable is a markdown table (case, split, per-variant mean of the primary metric over status-ok reps — the same numbers `trajectory/scores.tsv` would hold) computed from `results.jsonl`, plus the trace file paths; still no hand-rolled HTML. If results land in a different shape, `report/SCHEMA.md` is the field reference; writing a custom adapter is a full-viewer feature. If the user asks for something the deliverable does not show (with the lite report: a chart, the diff on the page, a dashboard), build it as an extra page beside the deliverable, never in place of it, per `report/SCHEMA.md` §Pages beyond `report.html`; do not offer one unprompted.

## Make artifacts visible

If cases consume or produce artifacts — input PDFs/images, computer-use screenshots, generated HTML/SVG/plots, files the model wrote — the full viewer renders them if the runner fills the slot. The lite report renders none of this (it links the trace file; the user opens the `ref`'d paths directly), so keep every `ref` relative to the flow root either way.

- **One slot per artifact:** put the output in `Turn.attachments` once and let the viewer render it — do not also screenshot it into a separate file or rely on a fenced block in the response text. The viewer suppresses its inline-render toggle on any turn that already has attachments, so the structured slot is the single source.
- **Input artifacts** go on the `results.jsonl` row: `"attachments": [{"kind":"pdf","ref":"baseline/inputs/case_3.pdf","alt":"source doc"}]`, rendered above the first user turn.
- **Output artifacts** go on the trace turn that produced them: `{"role":"assistant","content":"...","attachments":[{"kind":"html","ref":"baseline/out/case_3.html"}]}` — write the file under the variant dir, `ref` relative to the flow root.
- Fenced ` ```html `, ` ```svg `, ` ```json ` blocks inside an assistant turn's `content` get a "> Render" toggle automatically.
- The full viewer handles `image`/`svg` inline, `html` in a sandboxed scrollable iframe, `pdf` via the browser's native viewer, `json`/`text` in a `<pre>`, anything else (`file`: docx, pptx, …) as a download chip, each with a Hide/Show toggle. Paths under ~2 MB are inlined into `report.html`; larger ones stay as download links.

## Cost estimate (only when asked, or given a budget)

Derive it **from the pilot's actual `usage`, and only from that** — historical-log surveys and dataset medians are routinely 2–4× off because they do not reflect the mode flags, cache state, agentic turn count, or retries the eval actually runs. Compute from the pilot rows:

- **Tokens per case** (input + output, plus judge input + output if model-graded), measured. Report the spread, not just the mean: `min / median / max` per case.
- **Dollars per full run:** tokens × per-token prices for the user's provider. The Current Models table in `../../SKILL.md` is first-party pricing; on Bedrock, Vertex, or another provider, ask the user for their rate card. Price every `usage` field: base input/output at the table rate, cache writes at **1.25× input**, cache reads at **0.1× input**.
- **Wall-clock per full run:** `(pilot wall-clock) × (N cases / M pilot cases)`. Never estimate from intuition.

Show the math — the formula is what makes the assumption inspectable:

> Pilot: M cases, median ~Xin / ~Xout tokens (range Xlo-Xhi). At <model> prices ($A/MTok in, $B/MTok out, cache-read 0.1×): ~ $C/case (range $Clo-$Chi). Full run = N cases × R reps × $C ~ **$Y** (range $Ylo-$Yhi), ~Z minutes.

Ask whether that is acceptable. If not, offer the levers: a cheaper judge model, more aggressive caching, or **trimming to the discriminating cases** — from the pilot, rank cases by signal (cross-rep score variance, distance from median, judge disagreement) and keep the top K; cases that always pass or always fail tell you nothing round-to-round. If you trim, the loop runs on those K every round and the **full** set runs once on baseline and once on the winner at the end to confirm — two different populations, never mixed in the same comparison. **The case and rep counts in the approved formula are what you run** — re-present if either changes. After the full run, replace the projected cost with the measured one wherever you wrote it down.

## Verify `report.html` before handover

Open it yourself first; this verification catches render bugs and is not narrated to the user.

- **Lite report:** the header's variant and case counts, and every per-variant column showing numbers rather than blanks (a blank column means `grade` is not the `{metric_id: number}` dict form, or every rep had a non-ok `status`).
- **Full viewer:**
  - Header variant count matches expectation — baseline plus one variant showing "1 variant" means a directory was named something other than `baseline` / `v<N>` and got silently skipped; rename and rebuild.
  - Summary chart y-axis ticks are short readable numbers (a tick like `6.838607594936709` means a missing formatter), and any lower-is-better metric (latency, cost, error rate) reads as such; a chart or colour scale implying higher-is-better for such a metric makes the first impression backwards.
  - With more than one variant, click each non-baseline row in the Summary table: every diff drawer should show a diff and a rationale; an empty drawer means that variant's `change.md` / `change.patch` are missing.
  - In Transcripts, click into at least two examples: system prompt as a collapsible card, distinct user/assistant bubbles, tool calls and results as their own cards — not raw JSON in a text bubble. One giant blob, missing turns, or literal `{"type": "tool_use", ...}` means the trace writer emits the wrong format; fix per the trace shape above and rebuild (`build-report.mjs <flow> --check` runs the trace lint without rendering).
  - In the Eval table, click a passing and a failing case: every declared metric column shows a number, not a dash (dashes mean `grade` is not the dict form). Every perf column carries a non-trivial value — a column of `$0.000` or `0` means the runner did not emit that field.
  - The metric panel above the table reads cleanly without explanation; a cryptic metric id needs a `label`.

Fix any of these in `_state.json` / the runner's `grade` output and rebuild.

## Make it durable (commit options)

The eval is only useful if the user can rerun it — next model, next quarter's traffic, next prompt rewrite. Count files and bytes under `.claude/hillclimb/<flow>/` (with and without `traces/`) plus the runner and input files wherever they live, then ask via `AskUserQuestion`:

- **Commit the eval (Recommended)** — runner, inputs, grader, and `.claude/hillclimb/<flow>/` minus `traces/`. Quote the actual count: "N files, ~X MB". Add `**/traces/`, `report.html`, `state.json`, and `trajectory/` to `.gitignore` so derived and bulk output stays out.
- **Commit the eval and transcripts** — same plus `traces/`. Quote "M files, ~Y MB". Only worth it if the transcripts themselves are evidence the user wants in the repo.
- **Don't commit** — this was a one-off; they don't plan to rerun it.

Whichever they pick, do it: stage, write the `.gitignore` lines, commit with a message naming the flow and the baseline score. The lite report builder ships with this skill, not the user's repo — a teammate regenerates `report.html` by running any `/claude-api` command (which extracts `shared/evals/report/build-report-lite.mjs` with the guides) and then the builder command above. If the user wants the eval fully self-contained, copy `shared/evals/report/build-report-lite.mjs` (15 KB, no dependencies) into the committed eval directory; offer the full viewer's `{build-report.mjs,lib/}` (~1 MB) only when it is on disk.
