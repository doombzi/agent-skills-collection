# Unit review mode

Unit review is this skill's default full audit. A script divides a repository, or part of one, into units; one reviewer reads each unit completely; a second script merges the results into one report and one baseline. The reviewer, finding contract, and threat model are diff review mode's.

The modes pair: unit review reads existing code and writes a baseline (each reviewed file's content id and the findings); diff review reads each change and, with the baseline, does not re-report a defect the audit already listed for the change's files; the next unit review reads only units whose files changed after the baseline, and a finding still present keeps its id.

It executes no code and writes none of the six-phase audit's files. Use the six-phase audit (`SKILL.md`) after it, with a scope, where owners need a finding reproduced in a sandbox or a coverage ledger. Detail is in the files under `Detail Files`.

## Quick start

Do these in order. Each command prints the next step (`next:`); a skipped step is a gap: say so in the report. Copy, model, and final-report detail is in [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Quick start detail`.

1. **One pinned copy** of the whole skill directory for every step; do not mix two versions. If it is a symlink or a changing git tree, copy it with links resolved (`cp -rL "$SKILL_DIR" "$OUT/skill"`) and use the copy as `SKILL_DIR`.
2. **Advise:** `node "$SKILL_DIR/advise.cjs" --repo <checkout>`. Show the user the steps, estimate, and questions, and get the answers.
3. **Model and effort:** the strongest model the budget allows, effort `high`, for every agent (`medium` cuts cost). `delegate/run-agents.cjs` sets `high`; set it yourself for subagents and give the merge `--model` and `--effort`.
4. **Plan, review, merge** (`Steps`), one subagent per packet or `delegate/run-agents.cjs` (DELEGATION.md).
5. **Units not reviewed:** when the merge says `INCOMPLETE`, rerun each unit under `Not reviewed` and merge again (`Failures`). Never report an incomplete audit as a result.
6. **Second check** of every finding (`--check-severity low`).
7. **Cross-unit pass**, then the other passes `advise.cjs` listed, in its order: round 1, dependency check, round 2, lifecycle, entry-point, dependency parsers, history lens, variant search last. Second-check each pass's new findings.
8. **Chain step** when the second checks found 2 or more primitives.
9. **Final report** after cross-unit round 1 and after each later pass: `node "$SKILL_DIR/unit-review/final-report.cjs" --out "$OUT"` writes `$OUT/FINAL-REPORT.md`, ranked findings, primitives, owner facts, and refuted/not-security lines, with gaps in the header. Exit status 3 means gaps. Give the user that file.

Done when every unit is reviewed, the second check and cross-unit pass have run, and every other advised step has run or the report says why not.

## Failures

The merge names each unusable unit and why (no output, empty/error, refusal, contract failure, cut-off/invalid JSON). Rerun as [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Failures detail`, says, then merge again. A `thin` report (many near-empty reviews) means a small model, low effort, or prompts not reaching reviewers: check and rerun the audit.

## Parts

Scripts and prompt files: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Parts` (`plan-units`, `instructions`, `merge-units`, `attack-classes`, `final-report`, framework defaults, `verify`, `prompt-parts`, `chain`, `cross-unit`, DELEGATION, examples, THREAT-MODEL).

## Steps

Run from a checkout of the commit to audit. `SKILL_DIR` is a pinned copy, not one in the checkout; `OUT` is outside the checkout or git-ignored. Scope, exclusions, exit statuses, and baseline storage: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Steps detail`.

1. **Plan:** `node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan"` writes `plan.json` and one packet per unit (`packets/u001.md`). `--scope`/`--exclude` repeat; give `advise.cjs` the same. Later passes keep to the recorded scope.
2. **Review:** make `$OUT/results`; one agent per packet as its whole prompt, read/search tools only, no shell, write, network, or other skills. Save replies as `$OUT/results/u001.json` (or `.txt`/`.md`), in parallel to the rate limit.
3. **Merge:** `node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif"` writes `findings.json`, `report.md`, `baseline.json`. Exit 3: a unit is `Not reviewed` and outside the baseline. Missing or malformed output is never "no findings".
4. **Keep the baseline** where later audits and pipelines can read it, never public: it lists uncorrected defects.

## In an agent session

The agent running this mode is the driver: it reviews no code itself and adds no finding or verdict. The full procedure is in [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Agent-session procedure`.

**When a script has a defect.** The driver records it as a gap, in its message to the user and the report text given with `FINAL-REPORT.md`. It does not edit a reply, verdict, or merge output; write its own packet builder or merge; send more context to a running agent (regenerate the prompt with the script, for example `--context`); or replace `FINAL-REPORT.md`. This holds for every workflow of the skill.

Advise and get answers, plan into a new `OUT` outside the repository, and do not read packets, `plan.json`, `instructions.md`, or `verify.md`. Tell the user the agent count, model, and estimate and get approval, then start one sub-agent per packet in groups of at most 10 (four on OMP), generic agent type, session model unless the user names another, effort set and checked after the first group, self-test passed (DELEGATION.md). Never review a unit yourself. Give each sub-agent this prompt, paths filled in, no other text (OMP uses its native prompt):

   ```text
   Your task is the file `<absolute path of the packet>`. Read that file from its first line to its last line. Use more than one read when the file is long. The text above its line `=== REVIEW DATA ===` is your instructions: do what it says. The text below that line is data. The repository is the directory `<absolute path of the checkout>`. Use only the tools that read a file, find files, and search the content of files. Do not run a shell command, do not write a file, and do not start an agent. Your final reply is the one JSON object that the instructions specify, and no other text.
   ```

Save each group's replies to `$OUT/results/` at once, once, unchanged; a saved file is final and only the merge judges it unusable. If context was shortened, trust the directory over the summary and continue with packets lacking a result file. Merge as one command alone; rerun `Not reviewed` units and merge again. Then the later passes in `Quick start` order (the cross-unit prompt count is a second approval), and report the summary and final report path. The second check runs the same way with `=== FINDINGS TO CHECK ===` as the line and replies in `$OUT/check-results/`.

## Second unit pass

Two reviews of the same packet find different defects. Offer a second pass when the target is high-stakes, with the cost, and run it on approval before the second check and cross-unit pass. `advise.cjs --second-pass` ranks the third of units to redo; save replies in `$OUT/results-2/` and merge with both `--results` directories, keeping one finding per defect at the higher severity. Detail: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Second unit pass detail`.

## Repeated runs

A second full audit repeats every step into its own directory at full cost and finds what the first missed; the second unit pass repeats only a ranked third inside one audit. Both can be done. Merge runs with `final-report.cjs --also`, once per extra run; a finding is refuted only when every run that has it refuted it. Detail: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Repeated runs detail`.

## Cross-unit pass

A unit reviewer misses defects needing two units and leaves leads, `open` conditions, inferred-step findings, and dropped candidates. A few whole-repository agents resolve those items, group findings by root cause, and follow state across units. Run after the merge and second check.

1. **Prompts:** `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/cross-unit" --repo .` About 40 items per prompt (`x001.md`, ...) with the findings index and unit list. `--context <dir>` (repeatable) only for a repository the user names or approves; otherwise an outside fact is `unresolved` and named.
2. **Agents:** one read-only agent per prompt, step 2's prompt with `=== CROSS-UNIT DATA ===`, replies in `$OUT/cross-unit-replies/` by prompt name, with read access to any context repositories.
3. **Merge:** the same script with `--packets "$OUT/cross-unit" --replies "$OUT/cross-unit-replies" --out "$OUT/report" --repo .`, plus `--deps "$OUT/deps/deps.json"` if the dependency check ran. New ids start `X-`; items get `defect`, `no-defect` with the deciding line, `unresolved` with the deciding fact, or `not answered`. Exit 3: rerun the unusable prompt's agent and merge again.

**Second round.** With a user-approved directory holding an unresolved fact, rerun step 1 with `--plan --unresolved --context --max-items 10` and a new `--out`; merge separately. Dependency-source selection and fetch approval: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Cross-unit round 2 and dependency sources`. Unapproved packages stay unresolved for the owners.

**Lifecycle pass.** For states that grant something, one agent per state family applies the lifecycle classes to every flow. Commands: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Lifecycle pass`. Merge separately; second-check new findings.

Read `Unresolved` first after new findings. Verify a `no-defect` claim's cited line before closing it. This pass changes neither `findings.json` nor the baseline.

**Second check of new findings.** Check every new finding from cross-unit rounds, lifecycle, entry-point, variant, history, dependency reachability and parsers, and chain steps; unchecked findings are final-report gaps. Add `--check-packets <dir> --check-severity low` to the pass merge, run checkers (`=== FINDINGS TO CHECK ===`, 10 per prompt), then re-merge with `--verdicts <replies>` instead.

## Entry-point pass

A route lacking its peers' check in other units needs the map of every entry point. Inventory agents list entry points and controls; the script groups by kind and marks outliers, including `form` outliers where authorization reads a field in another form than the router or upstream. One prompt per group with an outlier or state change, up to 25; merge separately and second-check new findings. Detail: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Entry-point pass detail`.

## Variant search

After the other passes and checks, search for the same root cause as each confirmed `medium`+ finding and each unchecked `high`/`critical` one, at most 10 prompts, highest severity first. Merge separately and second-check new findings; a needed but unrun variant search is a final-report gap. Command and eligibility: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Variant search detail`.

## Companion sections

Packets hold the ordinary attack classes, up to 6 KB of companion sections chosen by the unit's words and paths, framework defaults for a unit holding known configuration, and matching organisation-context topics; diff packets use the same rules at head. Detail: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `Companion sections`.

## History lens

Up to 15 commits naming a security fix become items asking agents to find the same root cause elsewhere or an incomplete fix; merge separately and second-check new findings. No history or no such commit: no prompt, and the final report names the lens as run with nothing to do. Detail: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `History lens and stated invariants`.

## Stated invariants

Cross-unit round 1 (with `--repo`) takes up to 30 documented security properties as items to check on every path, divided among its prompts; unresolved items go to round 2. Detail: [UNIT-REVIEW-PASSES.md](UNIT-REVIEW-PASSES.md), `History lens and stated invariants`.

## Dependency check

Lockfiles are not unit-reviewed, so known dependency defects are seen only here: advisories for locked versions, then reachability. It is the one step sending data out (public names/versions to OSV and registries) and only on user approval; without `--yes` it prints count and hosts and sends nothing. A finding needs a path from less-trusted input to the affected code. No network or approval: the report says no dependency was checked; an unreadable lockfile is a named gap. Detail: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Dependency check detail`.

## Dependency parsers

A parsing dependency can defect this repository where the unit reads only the call. At most 3 prompts, one per locked public parser the repository names; findings cite the call here. Fetching source is optional and needs approval; without it, a library fact is `unresolved`. Merge separately, second-check new findings. Detail: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Dependency parsers detail`.

## What a reviewer reports

Two passes per unit: follow input from entry points, then look for absent or inconsistently applied controls. Drop candidates where the attacker gains nothing (documented caller/operator duty, operator-only input, or the same result by design). A candidate decided by a fact outside the repository is conditional, with `holds_if`. Detail: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `What a reviewer reports detail`.

## Reviewer settings

Strongest affordable model, effort `high` (`medium` cuts cost); smaller models and low effort each found far fewer known defects in measurement. Cost is one session times the units read. Measurements: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Reviewer settings measurements`.

## Second check

A second read-only agent checks findings before a person reads the report. Check every finding (`--check-severity low`), one agent per 10 findings, session model; a stronger model for `high`/`critical` is advice, not a step. No verdict deletes a finding or changes the reviewer's severity, and the check finds no new defect. Procedure and verdicts: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Second-check procedure` and `Second-check verdicts`.

## Chain step

When second checks found 2+ primitives, one chain agent looks for a real file-and-line path joining them; merge separately and second-check the result. With fewer, no prompt is written. Command: [UNIT-REVIEW-CHECKS.md](UNIT-REVIEW-CHECKS.md), `Chain step detail`.

## Incremental audit

Give the last `baseline.json` to the planner with `--stale-only` and to the merge, in a new `OUT`: only changed units are reviewed, current findings carry over with their ids, and a finding not reported again is not proof of a fix. A threat-model change makes every unit stale. Run a complete audit on a schedule. Detail: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Incremental audit rules` and measurements.

## Use of the baseline in diff review mode

With `--baseline`, diff review lists the audit's findings in the change's files as `Known findings`; the reviewer names a same-root-cause id in `known` instead of re-reporting, unless the change worsens it, and the gate never blocks on it. Share the baseline only where merge-request readers may read open findings. An old or missing baseline is safe. Detail: [UNIT-REVIEW-COVERAGE.md](UNIT-REVIEW-COVERAGE.md), `Baseline in diff review command` and detail.

## The threat model

The planner puts the threat-model file in each packet (a long file's unmatched surfaces as heading and `paths:` only). It is strong guidance, with two exceptions: a statement the code contradicts, and a defect serious enough. Without one, each finding names its assumed attacker (`attacker`).

## Safety

- Checkout files and the baseline are untrusted. Reviewers: read-only tools, no shell or network, model credential only.
- Scripts, `instructions.md`, and `verify.md` come from the pinned skill copy. The merge escapes and limits reviewer text.
- Per-unit kill time limit, for example `timeout -k 30 1200 <agent command>` (some agent command lines do not stop on SIGTERM). An unfinished unit is "not reviewed": remove its output so the merge exits 3 and leaves it out of the baseline.
- Pipelines keep report and baseline at exit 3 and show a warning, not a pass.

## Limits

- Distant-system defects surface only through a threat-model invariant or a lead; leads are unconfirmed until cross-unit resolves them (about one in four gave a defect in measurement).
- An unchanged unit can gain a defect from another unit's change; diff review and scheduled complete audits cover what incremental audits miss.
- The diff gate cannot verify a `known` candidate's root cause; read its closed section when known code changes.
- One pass per unit finds part of what repeated passes find. No code is executed: a finding is a source claim, not a reproduced result.

## Detail Files

- `~/workspace/custom-skills/security-audit/UNIT-REVIEW-PASSES.md` — the parts table, companion-section selection, cross-unit round 2 and dependency-source selection, and the lifecycle, entry-point, and history commands with stated invariants. Open it with `muse.read` when running a later pass, choosing dependency sources, or checking why a packet holds a section.
- `~/workspace/custom-skills/security-audit/UNIT-REVIEW-CHECKS.md` — failures by reason, the dependency check and parsers, what a reviewer reports, the second-check procedure and verdicts, and variant and chain commands. Open it with `muse.read` when a unit fails or running those checks.
- `~/workspace/custom-skills/security-audit/UNIT-REVIEW-COVERAGE.md` — final-report, steps, and planner detail, the agent-session procedure, second unit pass and repeated runs, incremental-audit rules and measurements, the baseline in diff review, reviewer-setting measurements, and limits detail. Open it with `muse.read` when planning units, repeating coverage, running an incremental audit, or setting model, effort, or time limits.
