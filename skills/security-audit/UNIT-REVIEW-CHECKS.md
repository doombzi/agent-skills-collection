# Unit review checks: detail

Detail for [UNIT-REVIEW.md](UNIT-REVIEW.md): unit failures, the dependency check and parsers, what a reviewer reports, the second check, variant search, and the chain step.

## Failures detail

The merge gives the reason for each unit without a usable review:

- `no output`: no reply was saved. Rerun the reviewer.
- `output is empty` or `run ended with an error`: a time limit, provider error, or the provider's safety classifier. Rerun once; if it fails again, use a longer time limit.
- `declined the task (refusal ...)`: the model or the provider's safety classifier refused. Rerun once; these refusals often do not repeat. If it refuses again, try another model of the same strength for that unit, or plan again with `--max-files 6` and review those units, and tell the user which units used another model.
- `every finding of the output fails the output contract`: the agent replied in another schema, often a specialist agent type with its own output format. Rerun with the generic agent type and step 2's prompt in `In an agent session` of UNIT-REVIEW.md.
- `cut off or not valid JSON`: an output limit or broken format. Rerun, with a smaller unit when it repeats. `delegate/run-agents.cjs` does not save such a reply; it retries the prompt, and the next run starts it again. To rerun a prompt whose reply file exists, move that file out of the replies directory and run the same command with `--only <name>`.

A report saying a large share of reviewers wrote almost nothing (`thin`) signals a small model, low reasoning effort, or a prompt that did not reach the reviewer: check the model and prompt, and run the audit again.

## Dependency check detail

1. **Advisories.** `node "$SKILL_DIR/deps/scan-deps.cjs" --repo . --out "$OUT/deps" --advisories --fetch-sources "$OUT/deps/src"` (add `--accept-symlinks` or `--skip-symlinks` when the user chose one for this audit). It reads every tracked lockfile and manifest (npm, pnpm, yarn, Bun, Go with the standard library, Cargo, Python, and the others `--help` lists) and asks OSV for the public packages' advisories. `--outdated` also lists direct dependencies behind their latest release: not a finding, but a major version behind can mean the locked line gets no security fixes. `--fetch-sources` unpacks each affected version's registry archive, for reading only.

   This is the audit's one step that sends data out: public packages' names and versions, to OSV and the registries. The script never sends a package an `.npmrc`, `.yarnrc`, or `.yarnrc.yml` maps to another registry, a Go module not on a public host or in `GOPRIVATE`, a crate not from crates.io, a Python package its lockfile names from another index or when the checkout names another index, or a name `--private` gives. Without `--yes` it prints the count and hosts and sends nothing: show that to the user, and run it with `--yes` when the user approves.
2. **Reachability.** `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/deps-check" --repo . --advisories "$OUT/deps/deps.json" --context "$OUT/deps/src"`. One prompt holds at most 10 package versions. By default the items are production dependencies' advisories (not dev dependencies') with severity `medium` or above, or no severity in the database; the script prints how many it left out and `items.json` records it. With no item, it writes no prompt and no agent runs. `--all-advisories` also takes dev dependencies' and low-severity advisories. Run the prompts' agents (`--read "$OUT/deps/src"`), merge as in cross-unit step 3 into its own directory, and second-check the new findings. An advisory becomes a finding only with a path from input a less-trusted party controls to the affected code; the others get `no-defect` with the reason or `unresolved` with the fact. For round 2 of advisories still `unresolved`, write the prompts with the same command plus `--unresolved <cross-unit.json of the reachability merge>`: they hold only those advisory items, with what round 1 found.

Without network or approval, say in the report that no dependency was checked. A lockfile the script cannot read (older Bun's binary `bun.lockb`, or a file with no locked version) is named in `deps.md`, and the final report lists it as a gap: `dependency check read no package from <lockfile>`.

## Dependency parsers detail

A dependency that parses untrusted data can give this repository a defect no unit reviewer sees: the unit reads the call, not the parser. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/dep-parsers" --repo . --dep-parsers "$OUT/deps/deps.json" --known <each cross-unit.json>` (add `--entry-groups <directory of the inventory replies>` when the entry-point pass ran) writes at most 3 prompts (`p001.md`, ...; `unit-review/dep-parser.md`, line `=== CROSS-UNIT DATA ===`). Each is for one locked public dependency that parses mail and MIME, XML, HTML, YAML, JSON5 or TOML, images, archives, PDF, regular expressions, URLs and paths, or a protocol or token format (the lists are in `deps/parsers.cjs`, one per ecosystem) and that a file or the text of a finding, lead, open condition, or entry point names. The agent reads the package functions this repository calls, for super-linear time on crafted input, unbounded allocation or recursion, missing limits, and behaviour this use assumes but the library does not guarantee. A finding is cited at the call in this repository.

The agent reads the package source when a `--context` directory holds it (the `--fetch-sources` directory of scan-deps). When it is not there, the script prints the scan-deps size and fetch commands: fetching is optional, so ask the user first. Without the source, the agent reads the use and a fact in the library is `unresolved`. Run one agent per prompt, merge into its own directory, and second-check the new findings.

## What a reviewer reports detail

Each reviewer makes two passes: the first follows input from entry points to the operations it reaches; the second starts from the controls the unit must have and looks for one that is absent, or that one path applies and another does not. No line of such code looks wrong, so looking only at present code does not find it.

A true statement about the code is not a finding when the attacker gains nothing. Drop a candidate when the documentation gives the duty to the caller or operator and no default or documented use breaks it; when only the operator, the configuration, or the calling application controls the input (configuration counts only when the deploying owner controls it, `unit-review/candidate-rules.md`); or when the attacker already gets the same result by a path the design gives.

A candidate whose missing control is in this repository and whose deciding fact is outside it (another service, a gateway, an identity provider, a consumer) is a conditional finding, with `holds_if` naming the outside fact (prompt part `CONDITIONAL` of `prompt-parts.md` has the rule and the severity). Reviewers, cross-unit agents, and the checker use it; the checker judges whether the fact is plausible and can refute it. The final report ranks it with the others, marks it `conditional` with `Holds if:`, and lists its fact for the owners with the finding id.

## Second-check verdicts

Before its verdict, the checker writes five short facts per finding: `input_controller` (who controls the input and how much the system trusts them), `before` (what that party can already do), `gain` (what the defect adds to `before`), `blast_radius` (`other-tenants`, `other-users` of one tenant, `own` data or account, or `none`), and `preconditions`. Severity follows from gain, blast radius, and preconditions, on `prompt-parts.md`'s severity scale. The verdict is one of:

- `confirmed`: exploitable now.
- `primitive`: a real weakness an attacker cannot exploit alone. The checker gives `would_need` (the other defect or condition) and `would_give` (the result with it). The chain step looks for a way to join primitives.
- `refuted`: a control stops it, the premise is wrong, or the gain is nothing. The checker cites the line.
- `not-security`: the behaviour is real but has no security effect.
- `unclear`: a deciding step cannot be read. The checker names the step.

## Second-check procedure

The check is two more merge runs with step 3's options (and the incremental audit's, when it is one), with one agent session per prompt between them:

1. **Write the prompts** by adding `--check-packets` to step 3's command:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --check-packets "$OUT/check" --check-severity low
   ```

   The merge writes its normal output and one prompt per 10 findings: `$OUT/check/check-001.md`, `check-002.md`, and so on. `--check-severity` is the lowest severity checked; its script default is `high` and a full audit gives `low`. A prompt holds `unit-review/verify.md`'s text (`--check-instructions <file>` gives other instructions), the findings with their report ids, and the repository's threat model. When no finding is to check, the merge writes no prompt, makes no directory, and the report says so.
2. **Run the checker.** Make `$OUT/check-results`. Give each prompt to one agent as its whole prompt, with a reviewer's tools and limits, and save its final reply under the prompt's name: `$OUT/check-results/check-001.json` (or `.txt`, or `.md`). Prompts are independent: run them in parallel.
3. **Merge with the verdicts**, using `--verdicts` in place of `--check-packets` and keeping step 1's other options:

   ```bash
   node "$SKILL_DIR/unit-review/merge-units.cjs" --plan "$OUT/plan/plan.json" --results "$OUT/results" \
     --out "$OUT/report" --repo . --sarif "$OUT/report/audit.sarif" --verdicts "$OUT/check-results" --check-severity low
   ```

   The report, `findings.json`, the baseline, and the SARIF file now hold each checked finding's verdict, reason, facts, and the checker's severity, with step 1's ids. Exit status is as in step 3. Give the same `--check-severity` as step 1: an output in `$OUT/check-results` with no prompt in this run is an error (exit status 2), so a verdict is not lost without a message.

Rules of the check:

- It is for every finding; each prompt holds 10.
- No verdict deletes a finding or changes the reviewer's severity: the checker is a model too and can refute a defect that is there, and two checkers do not always agree. A primitive leaves `report.md`'s main list for `Primitives`. A refuted or not-security finding leaves it for `Refuted and not security`, with one line and the reason: read the reason before closing it. `findings.json` and the baseline keep every finding. The final report ranks findings by the checker's severity.
- It finds no new defect.
- A missing or malformed reply changes no finding. The report names the prompt and counts findings without a verdict; rerun that prompt, then the check's merge.
- In an incremental audit, a carried-over finding keeps the last audit's verdict and is not checked again; a re-reviewed unit's finding gets a new check.
- The Safety rules of UNIT-REVIEW.md apply to the checker as to a reviewer.

## Variant search detail

After the other passes and their second checks, search for other places with the same root cause as each finding the second check confirmed at severity `medium` or above, and each unchecked `high` or `critical` finding: `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/variants" --repo . --variants --known <each cross-unit.json>` writes one prompt per finding (`unit-review/variant.md`, line `=== CROSS-UNIT DATA ===`). The second check's severity counts when it gives one. Prompts go to the highest severity first, then highest confidence, at most 10 per repository (`--max-variants`); `--variant-severity high` takes only high and critical. An unclear, primitive, refuted, or not-security finding gets no prompt. Run one agent per prompt, merge into its own directory, and second-check the new findings. When an earlier finding needs a variant search and no merged variant pass is in the audit directory, the final report names it as a gap with those ids and exits 3.

## Chain step detail

Two primitives can be one attack: one gives what the other needs. After the unit review's and the passes' second checks, `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/chains" --repo . --chains --known <each cross-unit.json>` writes one prompt (`c001.md`; `unit-review/chain.md`, line `=== CROSS-UNIT DATA ===`) only when the report and `--known` files hold 2 or more `primitive` findings. It lists the primitives with `would_need` and `would_give`, and the confirmed findings. The agent reports a chain only when each link is a real step with a file and line; a chain finding's `sources` are its links' ids. With fewer primitives no prompt is written and `items.json` gives the reason. Run one agent, merge as in cross-unit step 3 into its own directory, and second-check the new finding.

