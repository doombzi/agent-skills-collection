# Cost Optimization - Cutting Spend per Completed Task

> **If you arrived via `/claude-api cost-optimize`:** execute the steps below in order rather than summarizing this guide - presenting the profile, ranked plan, and findings IS part of the execution. Start at Step 0; finish with Step 4's cost profile and changes.

Optimize **cost per completed task, not per token**: a pricier model can be cheaper if it finishes sooner; a cheap failure bills tokens, retry, and downstream costs.

**Free wins** - prompt caching, input hygiene (including a prompt audit), loop hygiene, output hygiene, batch - lower pay without lowering quality; they go first, caching stays on permanently. **Tradeoffs** - budgets, effort, model, multi-model - exchange cost for intelligence and go last.

`prompt-audit` (`shared/prompt-audit.md`) covers the prompt surface alone; this pass runs it as a § 2.2 sub-lever. With an eval, levers become a hillclimb (Step 3). `latency-optimize` (`shared/latency-optimization.md`) is the sibling when time binds; batch/failure re-runs add latency, so report seconds beside dollars when both matter. Measured expectations are directional and per-model figures change per release (fetch gate: Step 0; fetched pages win). Preserved thinking governs history-edit validity (§ 2.1).

## Step 0: Establish scope, quality bar, and baseline

Establish three things from request/repository, else from the user. Interactive, not one-shot: missing context or real spend is worked through with the user. State all three atop the report (baseline may read "pending Step 1").

1. **Scope.** Named files/directories, else every Claude API call site. Note distinct traffic classes (interactive vs nightly): profile, ranking, and validation run per class; never blend "cost per task" across classes. **Establish the platform** too (first-party, Claude Platform on AWS, Claude Models on Google Cloud (Anthropic managed), Bedrock, Vertex, Foundry) - availability filters the levers.
2. **Quality bar.** Find the eval/tests/outcome checks. None: say so prominently (savings can't be told from regressions), propose free wins anyway, mark every tradeoff "needs an eval before applying," ask what check the user can provide. An eval validates only its traffic class; manual review gates free wins, never a tradeoff.
3. **Baseline cost per task**, cheapest honest number first:
   - **History, free:** Step 1 reports (dollars from them, per-task denominator from user/app logs) or logged `usage` rolled up per task - regular input, cache writes (1.25x 5-minute, 2x 1-hour), cache reads (model-varying fraction), output, each at its fetched rate.
   - **Baseline run, paid:** eval or representative replay, rolled up the same way. State expected cost from Step 1 token estimates and live pricing ("estimated - pending Step 1" is acceptable first) and **get approval before running**. Declined: estimate from code/Console bill, labeled an estimate.

**Fetch before you size.** Before any dollar amount, multiplier, or published figure enters the report or code, fetch **Pricing** and **Cost Optimization** from `shared/live-sources.md` in one turn. If a shortlisted lever edits history, `system`, or `tools` (§§ 2.2, 2.3, model switch), also fetch Preserved thinking (URL in § 2.1) before proposing its diff. Record pages fetched and dates; cite each figure's page. Remembered rates are not a source. Fetch failure: say so, and use the fallbacks in `shared/cost-optimization-profiling.md` (also baseline rollup, bill sanity-check, token counting).

## Step 1: Profile where the tokens go

**Measure (preferred).** With a **Usage and Cost Analytics API** credential (depends on org/platform: `shared/admin-api.md` -> Usage and Cost Analytics; individual accounts have none), pull real numbers - report reads consume no tokens. Read that section first (date limits, paging, empty results). Query shapes and platform caveats are in `shared/cost-optimization-profiling.md` - open it before querying. The profile gives cache hit rate, batch share, input/output balance, and concentration by model/key/workspace. **Check it matches the audited code**: org-wide reports and shared keys blend projects and make per-project reads, including post-cutover confirmation, unattributable; narrow/reconcile per the profiling detail. Effort follows the scope's spend, not the org blend.

**Estimate from code** without reports, and for structural facts regardless. Defaults/support/availability change per release - read SKILL.md -> Thinking & Effort, `shared/models.md`, `shared/platform-availability.md`, or the Models API; never assume. The checklist (prefix, reference, tools, loop, workflows, media, output, model/effort defaults, cache meters, latency, premium parameters, refusals) is in the profiling detail.

**Ask for app usage logs first.** A representative day of logged `response.usage` turns hit rate, split, and thinking spend (`thinking_tokens`; sum `usage.iterations`) into measurements at zero cost and decides the ranking tier. No logging: adding it is a free-win diff. Cache-hit estimation without usage data is in the profiling detail.

### Rank the levers

Quote size by data tier - estimates must not look like measurements:

| Data | Ceiling quoted as |
|---|---|
| Usage/cost reports | **Dollar range**, labeled `measured` |
| Usage logs or reported bill only | **% of current bill**, dollars only as "(~ $Y at your reported $X/mo)" - the % is the claim |
| Neither | **Relative buckets** (largest/medium/small), no figures |

Drop platform-unsupported levers before sizing (`shared/platform-availability.md`; 1P doesn't carry over), listed skipped with reason. Ceiling arithmetic: profiling detail. Overlapping ceilings are mutually exclusive - compute, rank, deflate for overlap, never sum past the bill. Present with evidence, labeled by savings ceiling not application order, and say where it stops: small/unrepayable ceilings earn no eval cycle; most levers won't fit. Empty shortlist ("nothing here is worth changing") is success. Expectations are planning numbers; Step 3 measurements are results.

## Step 2: Work the levers in order

Free wins apply directly only when edits were asked for (bare invocation: propose). Tradeoffs (2.6+) are presented with measured quality cost and applied only on explicit acceptance - never trade accuracy silently. Every model run spends real money: approval each time with expected cost, or once as a Step 3 budget. Multipliers below are current as of writing - confirm on the Pricing page before sizing; the model-varying cache-read rate is not quoted.

### 2.1 Prompt caching - first, and it stays on

Agentic turns resend the growing conversation, so cost grows roughly with the square of turn count; caching reprices the cached prefix to a small fraction of base input. Largest lever on every model/benchmark Anthropic measured - several-fold off agent loops at high hit rates. **Read `shared/prompt-caching.md` and follow it**; don't improvise `cache_control`.

- **Explicit static-prefix breakpoint** when many independent conversations share it or layers change at different rates (automatic caching amortizes only within one conversation); robust shape is explicit static plus automatic tail.
- **1-hour TTL** when waiting on humans: 2x writes vs 1.25x pays only via misses prevented, loses past hour gaps. Judge by start-to-start gap distribution; `max_tokens: 0` keep-alive can beat it for shorter pauses.
- **Keep `system`/`tools` fixed, `messages` append-only.** Mid-task changes restart the cache and, on preserved-thinking models, invalidate earlier reasoning (invalid edits rejected by default where enforced). Breaker list, append-only forms (mid-conversation system message, `tool_addition`/`tool_removal`, `clear_at`, per-message effort where accepted), in-flight handling: `shared/cost-optimization-free-wins.md` § 2.1. Which models run the check: Preserved thinking page (`https://platform.claude.com/docs/en/build-with-claude/preserved-thinking/prefix-checks.md`), never this guide. Make wanted model/effort changes where cache already breaks: first request after compaction, or between conversations.
- **Verify from usage, not code**, after every prompt change: warmed cache reads dominate input, creation ~one turn. Unique payload/batch misses aren't breakers. Diagnostics/probe/minimum prefix: free-wins detail.

### 2.2 Input tokens - progressive disclosure

Send what's needed; fetch the rest. Skip-whens: free-wins § 2.2.

- Reference document in every prompt -> tool/skill on demand. Tool recaps in system prompt -> delete.
- Heavy tool schemas -> tool search with `defer_loading` (pays past ~10K schema tokens).
- Images/PDFs -> downscale (1280×720 caps ~1,200 tokens). Tables/artifacts -> Files API + code execution. Fetched pages -> dynamic filtering. Duplicate search passages -> print once, tagged, keep citation label. Irrelevant chain intermediates -> programmatic tool calling (24% fewer input tokens, higher score). Dump tools -> narrow accessors with `limit`/`fields`/`date_range`. Unbounded input -> `count_tokens` gate.
- **Prompt text** -> run `prompt-audit` here; its report/diff fold into the deliverables. Skip if small and recently audited. Unaudited old-model prompts cost noticeably more per ticket on a newer model at equal accuracy (support-desk evaluation).

Caveat: smaller prefix ≠ cheaper task - deferral can cost discovery turns; validate on the eval. `system`/`tools` edits go to new conversations only where possible, else report in-flight cost; up-front `defer_loading` stays valid.

### 2.3 Agent-loop hygiene

Deep bulky loops only (free-wins § 2.3).

- **Context editing is a window tool, not savings** - clearing rewrites the cache and measured cost more than it saved. Trigger high, clear in large batches (`clear_at_least`). Server-side clearing/compaction are the preserved-thinking-safe trims; client-side is an edit.
- **Compaction** pays only in long sessions (~a third off the long measured run, nothing short); prefer on-demand where offered. Custom `instructions` replaces the default summary prompt; summarization bills under `usage.iterations`.
- **Client-side pruning** at phase boundaries invalidates later thinking on preserved-thinking models, no workaround: size results before carrying them, clear server-side.
- **Subagents** absorb bulky self-contained steps, return one line, maybe cheaper model; skip if the decider needs intermediates. Fresh prefix, no shared cache.

### 2.4 Output tokens

- **`max_tokens` is a backstop, not a knob**: unseen by the model; tight caps cut attempts without improving cost per solved task. 64,000 for agentic work (model maximum where cut-off is costly; an Effort-page value for the model replaces it), stream large responses, `stop_reason: max_tokens` = failed attempt.
- Shorten visible output via exact shape plus example; shorten reasoning via effort (§ 2.6), not `max_tokens` or unchecked thinking-off (some models 400 on disabled/budgeted `thinking`).
- Stop-sequence sentinel (e.g. `<CANNOT_REVIEW>`) for content-aware early exit.

### 2.5 Batch processing

50% off **every token including cache reads/writes**; second-largest free lever for unattended work. Async within 24 hours (expiry, not SLA); user-facing stays synchronous. Single-shot, no tool loop; flattening by pre-fetching ran ~half interactive cost in the cookbook but changes reasoning, and concurrent cache hits are best-effort. Not for Managed Agents sessions (**Batch Processing** URL in `shared/live-sources.md`).

### 2.6 Effort and budgets - the first tradeoffs

Sweep on the eval, one change at a time. Mechanics and curves: `shared/cost-optimization-tradeoffs.md` § 2.6.

- **Sweep effort before the model**, only levels accepted with the `thinking` sent (whole SKILL.md -> Thinking & Effort row). Separate session per level; cells identical except `output_config.effort`; include a known hard case; stub/scratch mutating tools. Read flat/steep/mixed; a task or two is noise - repeat trials. Re-sweep after migration/prompt/workload change, from the new default. Expect research/knowledge curves nearly flat (`low` a few points for a third to a half off; `medium` ≈ `high` accuracy, noticeably cheaper) and long coding trading a few points per step down, highest settings buying little for a large multiple.
- **Re-run failures at higher effort** given a failure signal: all-low plus failures-high held/beat all-high pass rate at a little over half the cost (coding runs); price checker and doubled failure wall-clock.
- **Vary effort between user turns** on a mixed curve via per-message effort (keeps prefix); the hard-turn decider's cost and mistakes count.
- **Tell the model that time matters, and show it the elapsed time** when wall-clock matters: sooner, cheaper, small score cost. Append the clock after the newest user message, never rewrite `system`.
- **Task budgets**: start at p99 unbudgeted per-task spend, test up/down, verify adherence (advisory). Set once, first request; mid-task change breaks cache. Availability (beta, not all models): SKILL.md -> Task Budgets.
- Damage caps, not savings: Managed Agents session budget, workspace spend limit.

### 2.7 Model selection - last, deliberately

It sets the intelligence ceiling - except in the eval hillclimb (`shared/evals/cost-hillclimb.md` walks model x effort early; without an eval, a stronger-model-at-lower-effort win is invisible). Detail: tradeoffs § 2.7.

- **Upgrade before step-down** if a generation or two behind: often the new model at lower effort, not guaranteed (Fable 5.2 default cost more per solved task than 5.1 on one coding benchmark; cheaper but lower-scored on one research benchmark). Measure; it's a migration (`migrate`, prompt audit, effort re-sweep).
- **Price per completed task on your traffic**, incl. larger model at reduced effort; token lists don't predict ranking. Starting point: Cost Optimization page; rates: Pricing. Smallest model: high-volume checkable work only.
- **Price the tail**: compare on the hardest tenth; failed cheap tasks decide the bill (two of twenty problems = 43% of spend on one research run).
- **Step down one notch**: effort sweep first; `low` passes -> drop a tier, confirm target supports parameters/`thinking` sent, reset to its default effort, re-sweep. No cheaper tier: lever exhausted, say so. Switch between conversations only.
- **Two models, two measured shapes** (validate as architecture): **advisor** (cheap executor + frontier consult; needs wide gap, consult rate surviving lower effort, cheap gating - benchmark vs more executor effort first) and **orchestrator** (frontier plans, cheap workers take bulk; needs many independent pieces - single dependent chain, coordinator alone at lower effort won every measured case).

## Step 3: Apply, measure, keep or revert - one lever at a time

Ranking decides inclusion/eval budget; **apply in § 2 order**, one diff per lever, re-running its traffic class's eval: pass rate and cost per task vs the previous kept configuration (baseline for the first lever). Saving money while giving back accuracy: revert, record why. Uncovered path: free win measured on cost only (say so), tradeoff stays a proposal.

- **Measurement budget once** (total runs/cost - a sweep is configs × trials), not per run. Shadow-running live traffic ~doubles production spend: separate approval.
- **Never decide on a one-case swing.** ~50 cases × ≥5 trials/configuration is the cutover bar; smaller evals work per-lever with repeated trials. Caching validation needs a warm cache: sequential, measure from second request.
- **No outcome check:** free wins cost-only (or proposals), tradeoffs proposals with published expectations, manual spot-check gates free wins only. Offer a cost-only effort matrix (outputs side by side) for the user to judge. State the mode; invent no grader. Adding `response.usage` logging is a free-win diff.
- **Minimal eval** (recipe in tradeoffs detail): ~20-30 frozen real requests, cheapest judgment (golden/rubric/checker; model judge only if nothing cheaper), runner reporting pass rate + cost per task, approved before running. `/claude-api build-eval` for fuller.
- Decide locally on eval evidence; shadow the winner pre-cutover, keep the eval running, confirm savings in reports after cutover where attributable (read rules in tradeoffs detail). Plot score vs cost per task; cut over on the Pareto frontier.

## Workload shape -> lever

| Cost is in | Reach for | Watch out |
|---|---|---|
| Same prompt/tools re-billed | Caching; explicit breakpoint; 1h TTL/keep-alive (§ 2.1) | Dynamic content above breakpoint; healthy cache needs nothing; 1h ≠ hours apart |
| Reference doc every prompt | Tool/skill retrieval | Most calls need most of it; eval misses on fetched rules |
| Heavy tool schemas | Tool search, `defer_loading` | Under ~10K schema tokens |
| Images/PDFs/files | Downscale; Files API + code execution | Nothing to extract/compute |
| Unbounded user input | `count_tokens` gate | |
| Bulky long-loop results | Server editing/compaction; gated prune (§ 2.3) | Short loops; edits break cache |
| Self-contained bulky step | Subagent | Decider needs intermediates |
| Long visible responses | Shape + example; backstop; sentinel | |
| Thinking/tool calls, eval headroom | Lower effort; newer model; drop tier (§§ 2.6-2.7) | Capability trade, one notch vs eval |
| Routine + few hard | Advisor | No cheap consult gate |
| Nobody waiting | Batch, flatten if needed | User waiting; flattening changes reasoning |

## Step 4: Deliverables

1. **Cost profile and plan**: Step 0 assumptions, Step 1 profile, chosen levers with measured expectations, skipped levers and why. Caption the shortlist "ranked by savings ceiling, not application order."
2. **Changes**: one diff per lever - applied/measured (expected vs measured cost per task, pass rate held?) where runs were approved; proposals with expected savings and published quality cost otherwise. Nothing cleared the floor: "no changes recommended," said plainly - a successful outcome.

**Report skeleton:** Scope/quality/baseline/platform/pages fetched with dates · Token profile · Ranked shortlist (`Lever | Type | Savings ceiling | Data source`, ceiling in the supported unit tier, captioned by ceiling not application order) · Proposed changes in § 2 order, tagged *applied and measured* / *proposed* / *needs an eval* · Levers skipped and why (incl. platform) · Next step/approvals (budget ask; eval prerequisite - `/claude-api build-eval`, Step 3, or `/claude-api hillclimb` goal "Cut cost per request"; or no changes).

## Sources and live references

- **Optimizing for cost and intelligence**, **Pricing**, **Usage and Cost Analytics API**: URLs in `shared/live-sources.md` (first two fetched in Step 0; never remembered rates).
- Cookbook **Cost optimization on the Claude API** (`https://platform.claude.com/cookbook/cost-optimization-cost-optimization`): runnable worked example; fetch it and the analytics docs when full write-ups/schemas are needed.
- **Preserved thinking** (§ 2.1 URL): required for any history/`system`/`tools` lever.

## Detail Files

- `shared/cost-optimization-profiling.md` - fetch-failure rate derivation, analytics queries/caveats, code-estimate checklist, usage-log/cache-hit estimation, ceiling arithmetic. Open with `muse.read` on a Step 0 fetch failure and in Step 1 before querying, estimating, or sizing.
- `shared/cost-optimization-free-wins.md` - §§ 2.1-2.5 in full: breakers, append-only forms, preserved-thinking costs, verification/probe, input skip-whens, loop/output/batch. Open with `muse.read` when designing or auditing a free-win diff.
- `shared/cost-optimization-tradeoffs.md` - §§ 2.6-2.7 and Step 3 in full: sweep mechanics/curves, budget/model/advisor/orchestrator detail, validation bars, minimal eval, cutover reads. Open with `muse.read` when sweeping, pricing a model change, or validating a cutover.
