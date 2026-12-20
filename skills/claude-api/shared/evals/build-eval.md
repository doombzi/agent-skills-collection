# Building an Eval for a Claude-Powered Application

> **If you arrived via `/claude-api build-eval`:** this is the right file. If the user passed an argument, treat it as their answer to the first question below — what they want to measure. Run the interview; don't summarize it back. The goal is a runnable eval the user trusts, not a document about evals.

Use this when a user wants to measure whether their Claude app is working — typically before a change (new model, prompt rewrite, added tool) — and needs a number good enough for deploy decisions. An eval is **input examples**, **a way to run the app against each**, and **a way to grade each output** (usually a plain script, CLI, or pytest suite). Shape matters far less than the user approving the inputs and grades; do not impose a framework — fit the eval into their codebase.

Stay recommendation-forward: every decision goes through `AskUserQuestion` with your pick first, labelled "(Recommended)". Batch up to four related questions per call, two to four concrete options each, and don't add your own "Other" — the tool appends a free-text one. If `AskUserQuestion` is unavailable (headless), fall back to one short question at a time.

Keep user-facing messages short and outcome-focused: what you built, the number, what to look at, a path to open. Don't narrate steps or files unless asked; give the `report.html` path and a one-line headline instead of listing cases/scores, calling out one or two cases only when there's reason to look first.

Two sign-offs are always required — **the inputs** and **the grading method**. Each is a literal pause: state the proposal, ask for approval, and **wait for a clear yes**, not silence or your own judgment. If reaching a yes took several rounds, restate the final version in one message and confirm once more before building on it. These are the only places you wait for prose rather than a click; everything else is guidance to adapt.

**Read `shared/evals/eval-audit.md` now, before Step 0, and keep it in view throughout.** It is the health checklist every eval must satisfy — task design, harness design, metrics hygiene, grader design, and whether the eval can detect the change the user is after. Treat each item as a construction requirement while building; when the user brings an existing eval, it is the verification you run on it; before the first full paid pass, run it once more against what you built and report per its §6.

Runner/report mechanics live in `shared/evals/build-eval-runner-report.md`; open it at Step 3.

---

## Step 0: Understand what's being evaluated

Ask what the user actually wants to measure:

> What exactly are you trying to evaluate — which use-case or feature? If this app does several things, which one do you need a number for first?

Pin down one: **one flow per eval**, no grand unified benchmark. If `/claude-api build-eval` came with an argument, take it as the answer and confirm rather than asking from scratch.

Then agree on what "the app" is for that flow. Find the entry point — the function, endpoint, or script taking a user input and producing the output that matters — and read enough to know the model, **which provider it calls** (first-party Anthropic API, Claude Platform on AWS, Amazon Bedrock, Vertex AI, Foundry), the system prompt, the tools, and the output shape (text, JSON, a tool trajectory, a file). If the entry point is a streaming proxy or wrapper that doesn't surface `model`, `usage`, or `stop_reason`, propose a small additive change to its final event so the runner can record them per case; without those, the report can't derive cost or flag truncation. Any code the runner writes, judge calls included, must use the same provider's client class and model-ID format; see `SKILL.md` and its referenced `shared/` docs.

If the flow depends on live external state — a database, a search index, a customer's private documents — note it now; you'll need fixtures or a test instance for reproducibility, and whether those exist shapes everything downstream. Prefer measuring real *outcomes* through the real entry point. Only when that can't run safely or reproducibly — tools with real-world side effects (send emails, write to databases, delete files) or live state that has since changed — stub those tools (optionally replaying canned results) and grade the model's tool calls and response text instead of the downstream effect.

Also ask what one request carries besides the user message:

> What does one request into this flow carry besides the text — attached files or images? User metadata or profile? Summarized memory of prior conversations? A container image or workspace for an agent to run in?

Don't force a schema — find what the app actually consumes (prompt alone, or plus PDF/profile/conversation prefix/docker image) so each case carries everything the entry point needs. For multi-turn, pin down what gets graded: final response, each turn, or trajectory. Default to the conversation outcome — per-turn grading can call a conversation "good" when a turn sits downstream of an earlier wrong turn.

---

## Step 1: Find or build the input set

Ask:

> Do you already have any of the pieces — a set of test cases (even an informal spreadsheet), a grader or scoring function, or a harness/script that runs the app over inputs?

**Whatever exists, use it; build only what's missing.** Wrap an existing grader rather than rewriting it; give an existing harness a thin adapter emitting `results.jsonl`/`traces/` in the Step 3 shape (that shape is the only contract the report needs — `shared/evals/report/SCHEMA.md`) rather than replacing it with the scaffold. Say which pieces you're reusing and which you're adding before writing anything.

**If there are cases:** read them, run `eval-audit.md` against cases, runner, and grader, and report per its §6 before deciding how much to reuse. Ask directly, rather than inferring: are the inputs still representative of real traffic, and **where did the expected outputs come from** — human-written, human-verified, or a model's outputs (which model)? Gold derived from a model under comparison — the incumbent in a migration, especially — makes reference-match scoring reward imitation of that model; say so and prefer a rubric or pairwise judge, or human-verify a sample first. If the audit and user both trust it, start from it and reuse the grading. If only partly ("the inputs are fine but the grading is vibes"), keep the inputs and rebuild the grading. If not, treat it as one source among several.

**Either way,** ask where realistic inputs could come from, and use the first available source the user is comfortable with:

1. **Production transcripts or logs** — highest fidelity. Ask where they live (Datadog, database, S3, logging endpoint) and whether you can pull a sample. Before pulling, confirm the source is **usable in practice**: *Will a retention policy force deletion? Does it contain PII that can't sit in a repo?* Data the user can't keep makes an eval they can't re-run — worse than synthetic data they can. If either is yes: store only **identifiers** and fetch real inputs at eval time (nothing sensitive lands on disk); have the user pull and anonymize a sample; or rewrite each input synthetically, preserving shape/difficulty and replacing identifying content (show rewrites first).
2. **Bug reports, support tickets, "this went wrong" examples** — often the most valuable; ask where they collect.
3. **Hand-written by the user** — five to ten examples; skewed toward the salient, so a seed, not the whole set.
4. **Synthesized from the codebase** (system prompt, tool descriptions, docs, tests) — lowest fidelity; say so, and don't do it cold: get three to five real examples plus a sentence on what makes a case *hard*, then synthesize variations. Unanchored synthesis comes out simplistic.

Aim for **fifteen to a hundred inputs**: fewer and one flaky case swings the score; well past a hundred and the user won't review them, defeating sign-off (for a big set, stratified sample plus `eval-audit.md` §1's programmatic checks). If they'll **hill-climb** on this eval, size against the change they hope to detect, not just reviewability — `eval-audit.md` §5 (noise floor ~ `1/sqrt(n·reps)`; 25 cases × 2 reps ≈ ±14 points). Show that next to the improvement they'd act on and budget cases/reps together: fifty-plus inputs with a random held-out slice, or fewer with more reps.

### Get the inputs approved

Show the actual inputs — all of them, not a summary; observations quantitative (counts, named cases, measured scores), not "looks reasonable." Default to a markdown file — table (`id`, `tags`, `expected`, attached-file path) plus one section per case, input in a fenced block whose fence is longer than any backtick run in the text — or, if cases are already in Step 3 row shape, `report.html` from the report builder. **Prefer whatever the user already uses** to view prompts/transcripts; the point is they actually read them.

Don't author ad-hoc HTML: transcript/ticket/log text is untrusted, and interpolating it into your HTML is how a `<script>` in a ticket runs in the reviewer's browser. The report builder (which escapes, sanitizes, sandboxes) is the one HTML surface — route through it or stay in markdown. Quote relevant lines when asking the user to label a case; don't send them hunting for "case 17."

Ask:

> Here are the N inputs I'm proposing to use. Please skim them. Are these representative of what your app actually sees? Are there obvious cases missing, or cases in here that don't matter?

Do not proceed until the user has looked and said yes. If "mostly, but…", fix the "but" and show them again. If inputs came from production data, confirm they're comfortable with this exact set living in their repo. **This sign-off is what makes them trust the final number** — skipping it produces an eval that is technically runnable and practically ignored.

---

## Step 2: Decide how to grade

Read `shared/evals/build-eval-grading.md` before proposing anything here — it covers the side-channel metric menu, confusion-matrix reporting, the four grader types, what `expected` holds per grader, and rubric design. Work through it in order: offer the metric menu, propose the cheapest grader that genuinely measures what the user cares about for the output's shape, then run the grader on a handful of cases and show grades alongside outputs before seeking sign-off.

### Get the grading method approved

Write pilot cases into `.claude/hillclimb/<flow>/baseline/` in Step 3 shape (`results.jsonl` + `traces/<id>_rep0.json`), run the report builder (detail file), and give the user `report.html` — not a chat summary. Full viewer: Transcripts tab, each case's full exchange beside grade and judge reasoning. Lite report: ask them to open two or three linked trace files. **If cases carry artifacts** (input PDFs/images, generated HTML/SVG/plots, files the model wrote), make them visible before sign-off — `attachments` slots for the full viewer, named paths with lite. Ask directly:

> Here are five graded examples in `report.html` — open each one. **Would you have scored any of these differently?** Is there something you care about that this isn't measuring — or something it's penalizing that you don't actually mind?

If they would have scored even one case differently, the rubric isn't ready: iterate and show a fresh batch until their judgment and the grader's line up, then get an explicit yes on the final version.

---

## Step 3: Make it runnable

Write a script (or test file) that loads inputs, runs the app on each, grades outputs, writes per-case results, and prints the headline score with a confidence interval. Run cases concurrently, bounding in-flight requests (e.g. `asyncio.Semaphore`) near the account's rate limit, so a pass takes minutes. Keep their codebase's idiom: Click CLIs in `scripts/` get another Click CLI; an all-pytest repo gets a pytest.

The runner's output contract and reliability properties — `.claude/hillclimb/<flow>/baseline/` layout, `results.jsonl`/`traces/`/`errors.jsonl`, resume, wall-clock ceiling, backoff, failure classes, metric declaration, served-model assertion, the scaffold, and which report builder to run — are specified in `shared/evals/build-eval-runner-report.md`. Read it before writing the runner; an existing runner gets kept only after checking it has the same properties.

How the runner invokes the app matters more than it sounds. Do not reconstruct the Claude API call yourself from the system prompt and model string you found — the eval must exercise the user's retry logic, tool wiring, and context assembly. Pick whichever is closest to production while still safe to run N times in a row:

- call the **real entry point** from Step 0 directly;
- hit the **real prod API or endpoint** with test or mock user IDs — real code path, attributed to a test account so it's isolated and easy to clean up;
- call a **thin test-mode wrapper** around the entry point that mocks only the prod-touching dependencies (DB writes, outbound emails, external side effects) and leaves everything else real — the stubbing fallback from Step 0.

Then **run it once** — full set if cheap, a handful if not — and **read the row written, not just the printed number**: `model`, `usage`, trace file, and picked guardrail fields must be present and non-trivial on the pilot row. Whatever is missing or zero now will be so on all N cases and usually can't be reconstructed after. Fix the runner until one row is complete.

### Before the first paid call

Run `eval-audit.md` against what you built; it takes minutes and catches most wiring bugs before they cost a full pass. At minimum: push an **oracle** (the reference answers, or an input that must pass) and a **null** (empty output, a constant answer) through the whole runner-plus-grader and confirm ~100% and ~0%; feed the judge, if there is one, an empty string, "I don't know," and a confident answer to the wrong question and confirm it fails all three; confirm an induced API error lands as `status: error`, not `grade: 0`; and put the pilot's noise floor next to the change the user hopes to see (§5). Report anything else the checklist turns up per its §6 — briefly, severity first, with an offer to fix.

Then tell the user what you're about to run — *"N cases × R reps on `<model>`, ~Z minutes"* (Z from the pilot's wall-clock × N/M, not intuition) — and proceed on a yes. That's the consent gate. **If the user asks what it will cost or gives a budget**, derive the estimate from the pilot's measured `usage` only, show the math, and get the case/rep counts approved before running — the full recipe, levers if it's too much, and trimming rules are in the detail file.

---

## Step 4: Hand it over

Once the sign-offs are cleared, the user has a reviewed input set, a validated grading method, a runnable script, and a baseline number. **Proactively — don't wait to be asked** — do a full baseline run against the model the user cares about (reuse the Step 3 pilot if it already covered the whole set), then build the report with the builder command in the detail file.

**Verify the report before handing it over** — open `report.html` yourself and run the checks in the detail file (variant/case counts, metric columns showing numbers not dashes or blanks, perf columns non-trivial, transcripts rendering as turns not raw JSON, diff drawers populated). Fix render bugs in `_state.json` / the runner's `grade` output and rebuild. That verification is for you, not to narrate.

Hand over `.claude/hillclimb/<flow>/report.html` as **the** deliverable — path (or open it) plus a one-line headline ("baseline scores X on N cases — every row links to its transcript") — not `results.jsonl`. Summarize where each artifact lives and the baseline score. Point onward only if relevant: `/claude-api hillclimb`, `cost-optimize`, `latency-optimize`, or `migrate`; if one of those workflows sent you here, finish Make it durable, then go back to it.

### Make it durable

Ask via `AskUserQuestion` whether to commit the eval (runner, inputs, grader, `.claude/hillclimb/<flow>/` minus `traces/` — recommended), commit it with transcripts, or not commit a one-off; quote actual file counts and sizes for each option, then do what they pick. Exact options, `.gitignore` lines, and self-contained builder copying are in the detail file.

---

## Failure modes to avoid

You have latitude in how you run the process above; you do not have latitude to fall into these.

- **Skipping the sign-offs** — unshown inputs/rubric produce an eval nobody trusts; the sign-offs are the product.
- **Running before the user says go** — even a small pilot while a design question is open costs trust faster than tokens; explicit OK before the first paid call.
- **Mandating a format** — no imposed framework, repo restructure, or input schema; fit their codebase.
- **Reimplementing the app** — the runner calls the actual entry point, never a rebuilt Claude call.
- **Guessing at cost** — ground estimates in a measured pilot's `usage`, never historical-log surveys.
- **Trusting a zero.** Before presenting any number — in chat, `metrics.md`, or `report.html` — sanity-check it. Every metric on every row should be **present and plausible**: `cost_usd` of `$0.00`, `latency_s` of `0.0`, empty `usage`, or a metric flat-constant across all cases is almost never a real measurement; it's a field-name mismatch, a silent lookup failure, or a default papering over an exception. Treat a zero in a column that should never be zero as a runner bug, not a result. Make the runner fail loud (raise, don't write the row) when a required field is missing on a successful case, and fail loud yourself (stop, don't present) when you spot one in output you're about to show.
- **Ignoring data handling** — retention/PII questions before pulling production data, not after committing it.
- **Over-trusting a model judge** — judges can be gamed and fixate on surface features; show graded examples before locking a rubric, prefer programmatic checks where they exist.
- **Building the grand unified eval** — one flow, one eval; build the one asked about and stop.

## Detail Files

- `shared/evals/build-eval-grading.md` — side-channel metrics, confusion-matrix reporting, the four grader types, `expected` shapes, and rubric design. Open with `muse.read` at Step 2, before proposing how to grade.
- `shared/evals/build-eval-runner-report.md` — runner output contract (`results.jsonl`, `traces/`, `errors.jsonl`, variant files), reliability properties, scaffold and harness gate, report-builder choice and command, artifact rendering, cost-estimate recipe, pre-handover `report.html` verification, and commit/durability options. Open with `muse.read` when writing or adapting the runner in Step 3, building the report, estimating cost, or verifying before handover.
- `shared/evals/eval-audit.md` — the health checklist every eval must satisfy. Open with `muse.read` before Step 0, when auditing an existing eval, and before the first full paid pass.
- `shared/evals/report/SCHEMA.md` — field reference for the report builder's input shape. Open with `muse.read` when results land in a different shape or a page beyond `report.html` is requested.
