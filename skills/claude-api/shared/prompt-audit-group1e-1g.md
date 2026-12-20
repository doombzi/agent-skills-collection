# Prompt Audit - Step 4, Groups 1e-1g: Prohibitions, Output Shaping, Code Ownership

Part of `shared/prompt-audit.md`. Open with `muse.read` at Step 4, before scanning. "Signals" are greppable starting points, not findings. Keep-list item 11 is in `shared/prompt-audit-report-diff-verify.md`.

#### 1e. Prohibition clusters - judge by provenance, not by whether the model "needs it"

A run of unconditional "never / don't / must not" lines is audited by asking, for each, **does it carry a stated reason or encode a real business/policy constraint?** - not "does the target model still need this guardrail?" (the latter question keeps everything, because nothing is *harmful* to say). Prohibitions that encode observable constraints (refund caps, data rules, compliance language, promises the business must not make) stay, ideally with their reason beside them. Prohibitions that merely describe an undesirable *output style* with no provenance - banned phrases, tic lists, "don't start with 'Certainly'" written against an older model's habits - are cruft: restate the desired style positively in one line, or attach the real reason if there is one. A surrounding cluster of legitimate reasoned prohibitions does not launder the no-provenance ones mixed into it; classify each line separately.

**One exception to "restate positively": frontend design direction on Claude Opus 5.5.** Asked for frontend work without direction, it falls back on a few default styles, and a general "avoid a generic AI look" mostly swaps one default for another - that vague line is the finding. A list that names the specific defaults to avoid (a cream background, italic accent words in headlines, numbered "01/02/03" section labels, monospace labels, pill-shaped buttons) is the form that works: keep it, and extend it from the styles the first result used instead. Propose rewriting the vague line into named patterns, never deleting the list.

#### 1f. Output-shaping choreography - one pattern, remove every limb

Fixed interim-update cadences ("after every third tool call, post a progress note"), numeric output ceilings ("under 120 words", "at most five bullets"), and cut-the-detail instructions are manifestations of the **same** over-constraint pattern, written for models that padded or rambled. They are removed *together*: a stated operational reason ("queue throughput", "supervisors skim") does not convert a numeric clamp into a keeper - re-express the goal as audience/outcome framing without the number ("replies are scan-able and answer only what was asked"), and keep any genuinely format-sensitive requirement as a format instruction, not a word count. Removing the cadence while keeping the ceilings leaves the pattern in place. The exception is the text keep-list item 11 protects on Claude Fable 5.2 and Claude Mythos 5.2.

#### 1g. Who owns the code - targeting Claude Fable 5.2 or Claude Mythos 5.2

Run this only on a prompt for an agent that edits code. These models act on what the prompt says about who owns the code. With nothing said, or with the code framed as someone else's, they tend to add to the existing structure, even repeating code. A line saying the code is the model's own often leads it to restructure as it works, and to make changes nobody asked for. So compare what the prompt and every file that loads with it say against what is wanted for the code the agent edits. That code may not be this repository. The sentence to add, called the ownership sentence here, and its measured costs are in `shared/model-migration.md` -> Migrating to Claude Fable 5.2 -> Behavioral shifts -> Say who owns the code: take them from there, not from memory.

The first row that fits applies.

| The prompt | What is wanted for the code the agent edits | Finding |
|---|---|---|
| Has the ownership sentence, or a line like it | The user owns the code and wants it changed as little as possible, and something besides a scope rule shows this | `remove` the line |
| Has the ownership sentence, or a line like it, and a rule limiting scope, such as "no drive-by refactors" | Anything else | `flag` both, quoted, as a conflict whose fix would weaken a prohibition: the model can still restructure with the rule in place, and keep-list item 11 keeps the sentence unless the row above fits. Say that the user decides which goes, by whether the structure should improve |
| Says nothing on ownership, or frames the code as someone else's | Instructions or notes show the agent adding repeated code where a restructure was wanted | `add` the ownership sentence, or `rewrite` the framing as that sentence, and give its cost in the finding. If a rule limiting scope is there too, `flag` the rule and the notes instead, as the same kind of conflict. Where the code really is someone else's, as in a customer's repository, leave it either way |
| Anything else | | Not a finding: leave it |

**Signals:** `(code|code ?base|repo\w*|project) is (yours|your own)|you own|owner (and|of)|maintainer of|someone else.s|(user|customer|client)s?.?s? (code|repo|project)|drive-by|(minimal|small|smallest)( possible)? (diff|change|edit)|(changes?|diffs?) (small|minimal)|only (change|touch) what|refactor`; in instructions and notes, `duplicat|repeated code|copy-paste`.
