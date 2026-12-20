# Unit review coverage: detail

Detail for [UNIT-REVIEW.md](UNIT-REVIEW.md): the final report, planning and steps, the agent-session procedure, repeated coverage, incremental audits, the baseline in diff review, and the measurements behind the settings.

## Quick start detail

**Final report.** Run it after cross-unit round 1 and again after each later pass, so a session that ends early leaves a report naming the steps that did not run. In a session without a user, run only the passes `advise.cjs` listed. `node "$SKILL_DIR/unit-review/final-report.cjs" --out "$OUT"` joins every step's reports into `$OUT/FINAL-REPORT.md`, names a step whose script wrote no prompt as run with nothing to do, and keeps one finding per defect. It has four sections: findings (confirmed, unclear, or not checked; conditional findings marked), ranked by the second check's severity when there is one; primitives, with what each would need and give; facts for the owners; and findings the second check refuted or found not to be security defects, one line each with the reason. The header counts each and names the gaps, including code the checkout does not hold (plan.json `checkout`: a sparse checkout, Git LFS pointer files). A shallow clone is a note, not a gap: only the history lens reads history. Give the user that file. Exit status 3 means the report names gaps. For a second full audit, `--also` merges its directory into this report.

The audit is done when every unit has a review, the second check and cross-unit pass have run, and each other step `advise.cjs` listed has run or the report says why not.

## Steps detail

Run the steps from a checkout of the commit to audit. `SKILL_DIR` is the skill's directory; use a pinned copy, not a copy in the checkout under review. `OUT` holds the audit's files: use a directory outside the checkout, or one git ignores. The planner reads each checkout file git does not ignore, so a report left in the checkout is reviewed as a repository file by the next audit; it leaves out only its own `--out` directory and the `--baseline` file. A pipeline that keeps files only from the job directory works outside the checkout and copies `$OUT/report/` in when done (`unit-review/examples/`).

Plan output is `$OUT/plan/plan.json` and one packet per unit in `$OUT/plan/packets/`; a packet's file name is its unit id (`u001.md` for `u001`). `--scope <path>` (repeatable) audits part of the repository; `--exclude <path>` (repeatable) leaves a directory or file out. Give `advise.cjs` the same options for its estimate. `plan.json` records an excluded path as `!<path>` in `scope`. `plan.json` and `findings.json` record the scope, and every later pass keeps to it: each prompt names it, a pass merge drops a new finding at a file outside it (`out_of_scope` in `cross-unit.json`), and the final report counts those. Planner exit status 10: no packet written, no file left to review. Exit status 11: git tracks symbolic links; show the user the planner's list and rerun with the flag the user chooses, `--accept-symlinks` to follow them or `--skip-symlinks` to read none (SKILL.md, `Universal execution safety`). Exit status 2 is a usage or file error.

Review: make `$OUT/results` yourself; the planner does not. Give each packet to one agent as its whole prompt, with file read, file search, and content search tools on the checkout and nothing else: no shell, no write, no network, no other skills. Save its final reply in `$OUT/results/` under the unit id (`u001.json`, `.txt`, or `.md`). The merge reads the JSON object, text containing it, or an agent command line's JSON or stream-JSON output. Units are independent: run them in parallel as far as the rate limit allows.

Merge output is `findings.json`, `report.md`, and `baseline.json` in `$OUT/report/`. Exit status 0: all units merged. 3: at least one unit has no usable output; the others are merged, the report lists it under `Not reviewed`, and its files are not in the baseline. 2: bad arguments, plan, or baseline. A missing or malformed output is never read as "no findings".

Keep the baseline where the next audit and each merge request's pipeline can read it: a pipeline artifact or a cache entry of the default branch. It lists defects not corrected yet: do not put it in a public repository, and let only people who can read an open security report read it. `unit-review/examples/` has a GitLab CI job and a GitHub Actions workflow that run the audit on the default branch, keep the baseline, and give it to the next audit; diff review's examples (`diff-review/examples/`) have a step that gets it.

## Planner and report detail

A unit holds one directory's files. Small neighbour directories go into one unit and a large directory becomes more than one. The defaults are 12 files and 96,000 bytes per unit (`--max-files`, `--max-bytes`). `--budget` sets the tool calls the instructions allow a reviewer for files outside its unit (default 12). The planner uses the threat-model file at the first standard path that exists, else a tracked file with a threat-model name ([THREAT-MODEL.md](THREAT-MODEL.md)). `--threat-model <path>` names a file elsewhere and `--no-threat-model` plans without one. When a `paths:` entry of the threat model matches no checkout file, the planner's summary and the report name the entry: correct it in the file. `--instructions <file>` gives other reviewer instructions than `unit-review/instructions.md`. `--help` lists all options.

Files that are vendored, generated, minified, binary, tests, or documentation are not reviewed, and neither is a file that is not code or configuration. The path rules are diff review mode's ([DIFF-REVIEW.md](DIFF-REVIEW.md), `Limits`): a text file that steers a pipeline, an agent, or dependency installation is reviewed in both modes. A repository with many such files (a collection of agent instructions or prompts, for example) gets about one more unit per 12 of them: in a measurement on six repositories where this rule added files, the audit had a third more units and a third more session time, and found the known weaknesses as before. Use `--scope` when those files are not the audit's subject. `plan.json` gives the count and the first files for each reason.

The merge report lists findings by severity, and by confidence within each severity: read it from the top. A `low` finding with confidence below `high` has one line in the report, because its reviewer inferred a step or did not confirm the path. `--show-low medium` or `--show-low low` gives such a finding its whole description. `findings.json`, the baseline, and the SARIF file always hold every finding whole.

## Agent-session procedure

An agent running unit review in its own session is the driver. It reviews no code itself and adds no finding and no verdict of its own.

0. **Advise** (`node "$SKILL_DIR/advise.cjs" --repo <checkout>`) and get the user's answers before planning.
1. **Plan** into a new `OUT` outside the repository. The planner's printed line and the packet names are all the driver needs. Do not read a packet, `plan.json`, `unit-review/instructions.md`, or `unit-review/verify.md`: each packet holds its instructions, and their text only fills the session's context.
2. **Start one sub-agent per packet.** First tell the user how many agents, the model, and the estimate in Reviewer settings, and start them when the user approves ([DELEGATION.md](DELEGATION.md)). Use the generic agent type, or the restricted packet reader where [DELEGATION.md](DELEGATION.md) specifies one; never an agent with a different output schema or a smaller model. Set each sub-agent's model (the session's, unless the user names another) and effort, check them in the harness's session data after the first group, and give the merge the same `--model` and `--effort`. Run [DELEGATION.md](DELEGATION.md)'s self-test (`The limits of each agent`) with the same agent type and stop when a limit does not hold or `run-agents.cjs --self-test` says `tool isolation unverified`. In a session without a user, set no timer or wake-up: wait for the agents to end. Use a subagent kind that can read and search files and cannot change them when the harness has one; on OMP, use the [native reviewer setup](DELEGATION.md#native-omp-reviewers). When subagents cannot be started, tell the user why and how to continue as [DELEGATION.md](DELEGATION.md) says; do not review a unit yourself, and do not select another model unless the user names one. The packet goes as a file, not prompt text, or the driver pays for its text again as output. Do not change a packet. Start groups of at most 10 (four on OMP), one group in parallel, and the next group when each reply of the group is saved. The fixed prompt text is step 2 of `In an agent session` in UNIT-REVIEW.md.
3. **Save each reply** to `$OUT/results/` at once, once, unchanged ([DELEGATION.md](DELEGATION.md), `Save a reply unchanged`), writing only a reply whose text is in the session's context at that time. That file is then final: no correction, second copy, invalid marker, or restart of its unit. Only the merge decides a result is unusable, and it names the unit. If the session shortened its context, its summary can be older than the last turn and wrongly say replies were lost or unwritten: the directory is correct, not the summary. List `$OUT/results/` and continue with packets that have no result file; restart only a unit with no result file and no sub-agent in work, or one the merge names.
4. **Merge** as one command with no other command on its line; its printed line gives the finding and not-reviewed counts. When units are not reviewed, restart each unit named under `Not reviewed`, save its reply, and merge again.
5. **Later passes** in Quick start order. Tell the user the cross-unit prompt count first: it is a second approval.
6. **Report** the summary and the final report's path, with the cross-unit result.

Run the second check the same way: one sub-agent per prompt, step 2's prompt with `=== FINDINGS TO CHECK ===` as the line, each reply written to `$OUT/check-results/` once and unchanged.

Each reply passes through the driver's context twice, when it arrives and when it is written, so some tens of units can fill that context; saving each group at once keeps results correct. For a large repository, divide with `--scope`, exclude parts with no security code, or start one agent process per packet from a script or pipeline.

## Second unit pass detail

`node "$SKILL_DIR/advise.cjs" --repo . --second-pass "$OUT/report/findings.json" --plan "$OUT/plan/plan.json"` prints the third of the units the first pass left most open (leads, open conditions, findings with an inferred step) or that hold the most session, token, grant, or factor code, as `--only` options. Give all units for a full second pass. Run one new reviewer per packet and save replies in `$OUT/results-2/`, never `$OUT/results/`. Merge with both directories: `--results "$OUT/results" --results "$OUT/results-2"`.

Two findings that are one defect are kept once, with the higher severity and the other titles under `also`. They are one defect when they are in the same file and their lines are near (not when their categories differ, or when each has a confirmed second check of its own), or their titles have the same words, or they have the same `category`, near lines, and most title words in common (`sameDefect` in `merge-units.cjs` has the limits). A pass merge and the final report join findings by the same rule. A ranked-third pass costs about a third of a full pass. Run the second pass before the second check and the cross-unit pass, so they read the merged results.

## Repeated runs detail

Run each audit into its own output directory, then merge with the final report:

```bash
OUT=<first output dir>     # the first audit, as in Quick start
OUT2=<second output dir>   # the second audit: every step again, with OUT=$OUT2
node "$SKILL_DIR/unit-review/final-report.cjs" --out "$OUT" --also "$OUT2" --repo .
```

Give `--also` once per other run. Run 1 is `--out`; run 2 and later are the `--also` directories in order. The script builds each run's report, joins them, and writes `FINAL-REPORT.md` and `final.json` in `--out`. It only reads the `--also` directories. Run it again without `--also` for run 1's report alone.

The merged report shows one finding per defect, joined by `sameDefect`, with the higher-ranked record kept, the other ids under `Also reported as`, and each record's run and verdict (`Runs:`). A finding one run confirmed and another refuted stays in the findings; it is refuted only when every run that has it refuted it. Primitives are joined the same way, with one owner fact per text, or per file and claim. The header has one line per run (directory, commit, model, skill, steps) and `Found by: all runs N, only one run M`; different audited commits get a warning and a gap; each run's gaps carry its number.

## Incremental audit rules

Give the last baseline to both scripts. `BASELINE` is the last audit's `baseline.json`. Use a new `OUT`, or remove the last audit's results from it.

```bash
node "$SKILL_DIR/unit-review/plan-units.cjs" --repo . --out "$OUT/plan" --baseline "$BASELINE" --stale-only
node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
  --out "$OUT/report" --repo . --baseline "$BASELINE"
```

- The scope is the scope of the audit that wrote the baseline. A change outside it makes no unit stale; diff review reads such a change. To change the scope, give `--scope` again (`--scope .` is the repository); files entering the scope are then in stale units.
- Planner exit status 10 with `--stale-only` means every unit is current and no review is necessary. Run the merge all the same; it needs no results then, carries all findings over, and writes a baseline for the new commit.
- A unit is current when the baseline holds every file of it with the same content. With `--stale-only` the planner writes packets only for the other units, and the merge carries current units' findings over with their ids.
- A threat-model change makes every unit stale: the next audit reads everything again.
- A re-reviewed unit's packet lists the last audit's findings in its files. The reviewer reads the code as it is now. A finding still present keeps its id and the report marks it "also in the last audit". A last-audit finding no reviewer reported again is listed under `Not reported again`; that list is not proof of a fix: read the change before closing an entry.
- A failed unit is not in the baseline, so the next incremental audit reads it again.
- The report holds each carried-over finding whole, marked "carried over". Its leads and reviewer notes are only the units this audit reviewed: the baseline does not hold them. Keep each audit's report when the leads are of use.

Without `--stale-only` the planner packets every unit and still marks which are current; use that for a scheduled complete audit that keeps the ids, and run one on a schedule, since a fix in another unit can leave a finding standing.

## Incremental audit detail and measurements

In a measurement on 87 repositories, the commit after the last audit fixed a known defect. The incremental audit read 13% of the units and used 16% to 20% of a complete audit's tokens. The last audit had reported the defect in 69 repositories. After the fix, the incremental report no longer stated it in 59 of them (86%). In 8, the changed unit's reviewer still reported a defect at that place; in the 6 cases read, the fix was incomplete or the reviewer described a second defect in the same code. In 2 (3%), the finding stayed because it was in a unit the commit did not change: reported in one file, fixed in another unit's file. Only an audit without `--stale-only` reads such a unit again, so run one on a schedule.

In a second measurement on 45 repositories, the commit added a file with a known defect. The incremental audit read 9% of the units. It reported the defect as often as a complete audit (78% against 80%) and as diff review of the same commit (76%). It took about 1.6 times diff review's session time and 12% of a complete audit's, and gave more findings (4.0 against 2.4), because a unit reviewer reports on the whole unit, not only the change. These numbers come from stored replies of complete audits: the unit packets had the same bytes.

## Baseline in diff review command

```bash
node "$SKILL_DIR/diff-review/build-packet.cjs" --base "$TARGET_REF" --head HEAD \
  --baseline "$BASELINE" --out "$OUT/review-packet.md" --meta "$OUT/review-meta.json"
```

`TARGET_REF` is the branch or commit the change merges into ([DIFF-REVIEW.md](DIFF-REVIEW.md) gives the steps). The packet lists the audit's findings in the change's files under `Known findings`. When the audit did not read a file the change edits (outside its scope, or its unit failed), no finding is known for that file and the gate's comment says how many such files the change has. The reviewer does not re-report a candidate with the same root cause; it names the id in its reply's `known` list. It does report the finding when the change makes the defect worse. The gate accepts an id only when the packet listed it, shows accepted ids in a closed section of the comment, and never blocks on them. The gate's comment names each known finding the reviewer saw again: id, place, severity, and title. Give the baseline to diff review only where everyone who can read the merge request may read those files' open findings.

## Baseline in diff review detail

A baseline is not necessary, and an old one is safe to use. When the pipeline cannot get the file, it runs the builder without `--baseline`: the review runs the same way and can report a defect that was already there. The builder finds baseline entries by the changed files' paths and does not compare commits, so a baseline older than the change's base still gives its findings. A defect that entered the target branch after that audit is not known, and an entry's line number can differ at head.

The baseline is input data for both modes. The scripts limit and escape its text, and the reviewer instructions say the code decides, not the entry.

## Reviewer settings measurements

In a measurement on 50 repositories with the same packets, a smaller model found the known defect in 32% of repositories and a stronger model in 76%.

In the same measurement, low effort took about a third of the time, found fewer known defects (60% against 76%), and had more findings refuted by a second check. The smaller model lost more: 14% against 32%. Lower the effort only for a model on which the findings were measured to stay.

For unit time limits: in a measurement of about 1,100 units at the default reasoning effort, half the sessions ended in less than 3 minutes, 99 of 100 in less than 9 minutes, and the longest took less than 15 minutes.

## Limits detail

Each reviewer reads its unit completely and other files only with a small tool budget. A defect needing knowledge of a distant part of the system is found only when the threat model states the invariant or a reviewer writes a lead for the other file. Leads are listed in the report and are not confirmed until the cross-unit pass resolves them. A lead within 3 lines of an audit finding is not listed: the finding is the answer. Read the other leads: when a second reviewer followed an audit's leads in a measurement of this mode, about one lead in four gave a defect. With a scope, a lead can name a file outside the scope: no unit reads that file.

The gate of diff review mode checks that a `known` id is one the packet listed. It cannot check that the candidate and the entry have the same root cause: that is an instruction to the reviewer. Read the closed section of the comment when a change touches code with known findings.

