# Unit review passes: detail

Detail for [UNIT-REVIEW.md](UNIT-REVIEW.md): packet contents and the cross-unit, lifecycle, entry-point, and history passes.

## Parts

| File | Purpose |
|------|---------|
| `unit-review/plan-units.cjs` | Divides files into units; writes one packet per unit. No dependencies; runs no repository code. |
| `unit-review/instructions.md` | Reviewer rules, method, and output contract; starts each packet. |
| `unit-review/merge-units.cjs` | Checks reviewer output; writes findings, report, and baseline; for the second check, writes prompts and puts verdicts on findings. No dependencies. |
| `attack-classes.cjs` | Copies attack-class blocks into packets and prompts: ordinary classes from `ATTACK-CLASSES.md` for unit and diff reviewers, lifecycle blocks for the lifecycle pass. One source for every workflow. |
| `unit-review/final-report.cjs` | Joins every step's reports into one ranked report with the audit's gaps. No agents. |
| `FRAMEWORK-DEFAULTS.md`, `framework-defaults.cjs` | Known framework/server security defaults and the files and imports that detect their configuration. The planner puts a framework's section in the packet of a unit holding its configuration. |
| `unit-review/verify.md` | Second-check instructions; the merge puts them at the start of each checker prompt. |
| `prompt-parts.md` | Rules, scales, and output fields shared by prompts: role, read-only and data rules, severity and confidence scales, finding fields, and others. Scripts insert each part for `{{NAME}}` (`attack-classes.cjs` `withParts`), one source for reviewers, checkers, and pass agents. A test fails when a part's text also appears in another file. |
| `unit-review/chain.md` | Chain-step instructions. |
| `unit-review/cross-unit.cjs`, `unit-review/cross-unit.md` | Writes cross-unit prompts from merged findings and merges replies; the instructions start each prompt. No dependencies in the script. |
| [DELEGATION.md](DELEGATION.md), `delegate/run-agents.cjs` | Starting agents when subagents cannot be started, each agent's limits, and a reference script for one harness. |
| `unit-review/examples/` | GitLab CI job and GitHub Actions workflow that run this mode on the default branch and keep the baseline. |
| [THREAT-MODEL.md](THREAT-MODEL.md) | Format of the threat-model file in the reviewed repository. |

## Companion sections

Each unit packet holds the ordinary attack classes of `ATTACK-CLASSES.md` and up to 6 KB of companion class files (for example `WEB-PROTOCOL-AND-AUTH.md` or `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`). The planner chooses them from the words and paths of the unit's files, with no model: at most 2 files, and from each the core discipline, the 2 attack-class sections whose words the code uses most, and the validation rules. Over 6 KB, the lowest-scoring section leaves first. The packet says which sections it holds and why; `plan.json` lists them per unit (`units[].companions`). The packet also gets the `More attack classes` blocks of a chosen file and the `More to check` bullets of `ATTACK-CLASSES.md` when the code uses at least 2 words of the block: at most 2 from each file, at most 1.5 KB of the 6 KB for all of them. A unit with no signal gets no companion section. The signals are in the class files: `Signals:` and `Path signals:` under a companion file's title select the file, `Signals:` under an attack-class heading selects the section, and `Signals:` under a More block selects the block. `attack-classes.cjs` reads them and says how they match; a packet gets a section without its signal line.

A unit holding a known framework's or server's configuration (for example `superset_config.py` or a Django `settings.py`) also gets that framework's section from `FRAMEWORK-DEFAULTS.md`: the defaults to check where the configuration does not override them. The planner chooses with no model, within `FRAMEWORK_LIMITS` in `framework-defaults.cjs`; a section marked `Kind: supplement` (a build tool such as Vite) is added after the frameworks and does not take a framework's place. A diff packet gets companion and framework sections by the same rules, from the changed files at head. `plan.json` lists them per unit (`units[].frameworks`). The file holds the frameworks, the `Files:` and `Imports:` lines that detect each, and the defaults; its `Candidate rules` say how to cite a default.

When the repository has `.security-audit/context.md`, or the planner gets `--org-context <file>`, each packet also gets the topics of that file whose `Signals:` words the unit's code uses, at most 2 KB (SKILL.md, "Use the organisation context file"). `plan.json` names the file and its hash (`org_context`) and each unit's topics (`units[].org_context`). A new or changed file makes every unit of an incremental audit stale, as a changed threat model does. `cross-unit.cjs` takes the same option and selects topics by the words of each prompt's items.

## Cross-unit round 2 and dependency sources

Most `unresolved` items name a fact in another repository, an uninstalled dependency, or a deployed setting. When the user names or approves a directory holding it (a context repository or a dependency's source), write the prompts again as in round 1 (with `--plan`), adding `--unresolved "$OUT/report/cross-unit.json" --context <dir> --max-items 10 --out "$OUT/cross-unit-r2"`. The prompts hold only the unresolved items, each with the fact round 1 named. Run the agents with `--read <dir>` and merge into another directory, for example `$OUT/report/r2`.

Dependency source is optional for round 2: a package can be large and consume an agent's budget. Fetch only packages that decide an item on a critical route: an entry point that authenticates or authorizes a caller, or reads or writes another principal's data. The round-1 merge with `--deps`, or `cross-unit.cjs --report ... --unresolved "$OUT/report/cross-unit.json" --dep-sources "$OUT/deps/deps.json" --out "$OUT/dep-sources"`, selects them with no model and no network:

- It matches each unresolved item's text (`decides`, `claim`, `reason`) against `deps.json`'s locked packages: exact names, scoped names (`@scope/pkg`), Go module paths (also as the start of a package path), Maven `group:artifact`, `name@version`, and names after `node_modules/`. A name with no scope and no separator (`-`, `_`, `.`, `/`, `:`) can be an English word (`jose`, `bindings`, `signature`): it counts only where the text writes it as a package, in code quotes, with a version, after `node_modules/`, in an import, require, or `use name::` path, on a manifest line (`name==1.2`, `name = "1.2"`), or next to a word such as `package`, `library`, `module`, or `SDK`.
- It recommends at most 5 public packages named by an item on a critical route, with the items each would decide and its archive size (`size unknown` until the size command ran).
- It prints two `deps/scan-deps.cjs` commands: one with `--sizes` that asks the registry for sizes (for npm the unpacked size in version metadata, else the archive length) and downloads nothing, and one with `--fetch-sources <dir> --fetch-package <name>` that unpacks registry archives with no install script. Ask the user to approve the fetch, with the sizes, before running it. Each command writes to its own `--out`, so `deps/deps.json` keeps its advisories. Run `--dep-sources` again with the size command's `deps.json` to see the sizes in the list.

A package the user does not approve stays unresolved; its items go to the owners.

## Lifecycle pass

A state one flow ends and another still accepts, a check one path makes and another path to the same result does not, and a state made for one context that completes a flow for another need every flow on one state; round-1 agents spend most of their budget on their items. The lifecycle pass gives each state family its own agent:

1. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/lifecycle-map" --repo . --lifecycle-inventory` writes one prompt, `l000.md` (`unit-review/lifecycle-inventory.md`). One agent maps the states that grant something and the flows that create, use, end, and copy them. The line is `=== LIFECYCLE DATA ===`.
2. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/lifecycle" --repo . --lifecycle-states <reply of l000> --known "$OUT/report/cross-unit.json"` (one `--known` per earlier `cross-unit.json`) writes one prompt per family (`s001.md`, `s002.md`, ...), up to 25 (`unit-review/lifecycle-flow.md`). Each prompt holds the family and the lifecycle blocks of the attack-class files, copied at each run from `WEB-PROTOCOL-AND-AUTH.md`, `DATA-ISOLATION-AND-LIFECYCLE.md`, and `ATTACK-CLASSES.md` (the list is `LIFECYCLE_CLASSES` in `cross-unit.cjs`; a test fails when a block is renamed). The pass adds no class of its own: it applies those classes to every flow of one state, which a unit reviewer cannot reach. Run one agent per prompt, with the same line.
3. Merge as in cross-unit step 3, with `--packets "$OUT/lifecycle"` and its own output directory, for example `$OUT/report/lifecycle`, and second-check its new findings.

## Entry-point pass detail

A unit reviewer compares a handler with siblings in its own unit. A route lacking its peers' check in other units, or a whole group lacking the same check, needs the map of every entry point.

1. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/entry-map" --repo . --entry-inventory` writes one prompt per 15 units (`e001.md`, ...; `unit-review/entry-inventory.md`). Each agent lists its part's entry points, their kind, and the controls on each path, each with the enforcing line. The line is `=== ENTRY DATA ===`.
2. The same script with `--out "$OUT/entry" --entry-groups <directory of the inventory replies> --known <each earlier cross-unit.json>` groups entry points by kind and marks outliers: a control more than half the peers have and one lacks, a control a third or fewer have, and a `form` outlier. It reads only the directory's replies: `run-agents.json`, `run-agents.log`, and `raw/` from `delegate/run-agents.cjs` are not replies. It writes one prompt per group with an outlier or a state change, up to 25 (`unit-review/entry-group.md`), with the ordinary attack classes. Run one agent per prompt, with the same line, merge into its own directory as in cross-unit step 3, and second-check the new findings.

**One input, two readers.** The inventory also records, per entry point, the request field the authorization decision reads (path, host, header, parameter) and each component on the path that reads the same field, with the form it reads: raw, decoded, cleaned or normalised, case-folded, or first or last of repeated values. Router and proxy configuration files (a Caddy JSON file or Caddyfile, nginx, Envoy, an ingress, an API gateway's route files) are components. An entry point whose authorization reads the field in another form than the router or upstream is a `form` outlier, in a group of any size: the decision is about one object and the request reaches another. `advise.cjs` counts such configuration files' routes, so a gateway whose routes are in configuration gets this pass.

## History lens and stated invariants

A defect the owners fixed once often has a sibling the fix did not reach. `node "$SKILL_DIR/unit-review/cross-unit.cjs" --report "$OUT/report/findings.json" --plan "$OUT/plan/plan.json" --out "$OUT/history" --repo . --history --known <each cross-unit.json>` reads the checkout's git history and takes up to 15 commits whose message names a security fix, each with its changed files and the first 20 lines of the change. They become history items (`H-`), 5 per prompt, in up to 3 prompts (`h001.md`, ...; `unit-review/variant.md`, line `=== CROSS-UNIT DATA ===`). Each agent searches for the same root cause elsewhere and for an incomplete fix. Merge into its own directory and second-check the new findings. A checkout without history (a one-commit snapshot, or a shallow clone: reason `shallow clone`), or with no such commit, gets no prompt: `items.json` gives the reason and the final report names the lens as run with nothing to do. A dependency version update is not a seed: the dependency check covers it.

Repository documents often state the security properties code must keep: `SECURITY.md`, threat-model files, `docs/` and design records, `AGENTS.md` and `CLAUDE.md`, and README security sections. Cross-unit round 1 (with `--repo`) takes up to 30 such statements (4 KB): sentences with `must`, `never`, `always`, `only`, `invariant`, or `guarantee` that name a security term. Each becomes an item (`I-`) asking the agent to check the property on every path. The items are divided among round 1's prompts, so they add no agent. An item round 1 leaves unresolved goes to round 2 with the others.

