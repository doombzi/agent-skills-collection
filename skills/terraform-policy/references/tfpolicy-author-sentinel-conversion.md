# Sentinel → Terraform Policy conversion detail

Detail for [`tfpolicy-author.md`](tfpolicy-author.md). Open when converting a `.sentinel` source. [`verified-syntax.md`](verified-syntax.md) is the source of truth if this file disagrees with it.

## Construct mapping

| Sentinel | Terraform Policy |
|---|---|
| `import "tfplan/v2"` | Native policy context — no import needed |
| `tfplan.resource_changes` loops | Usually one `resource_policy` per resource type; split multi-type rules when needed |
| `filter tfplan.resource_changes` | Resource type in the declaration plus optional `filter` for attribute preconditions |
| `as address, rc` | `attrs.*`, `meta.provider_type`. `meta.address` is UNDEFINED in `resource_policy` — do not use it |
| `rc.change.after.<attr>` | `attrs.<attr>` |
| `rc.change.before.<attr>` | `prior_attrs.<attr>`, only when `operations` is limited to `"update"` and/or `"delete"` |
| `rc.change.actions is ["delete"]` | `operations = ["delete"]` |
| `rc.change.actions is not ["delete"]` | 0.4.0+: omit `operations` (default create/update/no-op; Sentinel `resource_changes` also includes unchanged). 0.3.x: `operations = ["create", "update"]` plus a `# LIMITATION:` that unchanged resources are not evaluated |
| `contains "create" or is ["update"]` | `operations = ["create", "update"]` |
| `param allowed_list default [...]` | `input "allowed_list"` with `type = list(string)` and the same default |
| `time.now.weekday_name` | `core::formatdate("EEEE", core::timestamp())` (UTC) |
| `time.now.hour` | `core::parseint(core::formatdate("HH", core::timestamp()), 10)` (UTC) |
| `strings.has_prefix(s, p)` | `core::startswith(s, p)` — full string first, prefix second. But `meta.version` in `provider_policy` is the resolved version (e.g. `"6.50.0"`), not the constraint string: Sentinel checks on `p.version_constraint` are non-convertible; use `core::semverconstraint(meta.version, ...)` |
| `strings.has_suffix(s, suffix)` | `core::endswith(s, suffix)` |
| `rc.provider_name` | `meta.provider_type` |
| `all`/`any` expressions | `core::alltrue(list)` / `core::anytrue(list)` on 0.3.0+. Below 0.3.0: `core::length([for x in list : x if !x]) == 0` (all) and `core::length([for x in list : x if x]) > 0` (any) |
| `else` clause | Multiple `enforce` blocks |
| `maps.get(obj, key, default)` | `core::try(obj.key, default)` — then apply the explicit-null two-step if the value may be `null` |
| `collection.reject(items, predicate)` | `[for item in items : item if !<predicate>]` |
| `collection.reject(items, predicate) is empty` | ALL condition — every element satisfies the predicate. Never convert to ANY (`length([for item in items : item if <predicate>]) > 0`); that inverts semantics. Use `non_compliant = [for item in items : item if !<predicate>]` and `condition = core::length(local.non_compliant) == 0`. Example: `collection.reject(log_opts, func(o) { o.enabled and o.log_type is "AUDIT_LOGS" }) is empty` → `non_compliant = [for o in local.log_opts : o if !(core::try(o.enabled, false) && core::try(o.log_type, "") == "AUDIT_LOGS")]`, `condition = core::length(local.log_opts) > 0 && core::length(local.non_compliant) == 0`. Match the Sentinel default in `core::try(attr, <same_default>)` |
| `collection.filter(items, predicate)` | `[for item in items : item if <predicate>]` |
| `strings.split(sep, str)` | `core::split(separator, string)`, e.g. `core::split("-", "80-443")` → `["80", "443"]`. For version ranges prefer `core::semverconstraint()` |

Do not reproduce Sentinel `summary {}` or `print()` address-listing. tfpolicy diagnostics already identify the failing resource; write remediation-focused messages.

## Convertible, with care

- Time rules are UTC — document that assumption in policy comments.
- Integer port ranges: filter `authorized_ports` to those in `[from_port, to_port]` and compare the count to `to_port - from_port + 1`. Do not use `core::range()` with dynamic `attrs.*` values (see `verified-syntax.md` Mistake 23).
- `tfconfig/v2` reference counts: each reference is stored twice in `.references` (`resource.name` and `resource.name.id`). When simplifying to `core::length(attrs.attribute)`, halve the threshold: `references > 2` → `core::length(attrs.attribute) >= 2`.

## Plan time vs apply time

| Scenario | Enforcement | Quality |
|---|---|---|
| Single-resource attribute checks | Plan | Perfect / Good |
| Cross-resource lookup, filter is a known literal or existing ID | Plan | Good |
| Cross-resource lookup, filter is a newly-created ID (`bucket = attrs.id`) | Apply | Good |
| Reference metadata / graph traversal (`res.config.attribute["references"]`) | Not convertible | — |

For a newly-created-ID filter: inline `core::getresources()` inside `resource_policy`, add to the conversion report *"This policy contains a cross-resource reference that will not resolve during plan time, but the policy will run successfully during apply time."* Do not label it Simplify or Not convertible. The registry check in the main file determines structure regardless of whether Sentinel iterated parent or child; dependent children never get a standalone block.

## Cannot convert — explain the alternative

1. Mocking/testing infrastructure (`import "tfconfig-functions"`) — use `.policytest.hcl` ([`tfpolicy-test.md`](tfpolicy-test.md)).
2. Custom Sentinel imports — limited plugin support; HTTP plugins or native functions if available.
3. Sentinel simulator / built-in tests — `.policytest.hcl`.
4. Cross-workspace data — tfpolicy evaluates one plan; use `meta.tfe_workspace.tags` or external plugins.
5. `print()` / debug — none; concise `error_message` / `info_message` only.
6. Stateful logic across evaluations — policies are stateless; external systems via plugins.
7. `rc.change.before` outside update/delete — no pre-state on create.
8. Reference metadata (`res.config.attribute["references"]`, `res.config.to`) — tfpolicy does not expose which resource a value points to. If Sentinel uses the resolved value, convert with a value-based `core::getresources()` filter instead.
9. Data source content by address — `core::getdatasource()` requires filter attributes, cannot query by address.
10. Complex graph traversal by reference (e.g. subnets referencing this VPC) — only resolved values exist. Traversal by resolved value (`bucket = attrs.id`) converts as an apply-time policy.

Partial reference dependence does not sink the whole policy: convert the remaining checks, label **Simplify**, and document each skipped check as *"This check was omitted — tfpolicy does not expose reference metadata (`res.config.attribute["references"]`)."* Label **Not convertible** only when the core logic is wholly reference-dependent with no convertible remainder.

Never approximate a reference check by matching serialized values across resources (e.g. `attrs.policy == doc.json` over all `aws_iam_policy_document` outputs). That false-negatives when the referenced resource is deployed and absent from the plan, and enforces value equality instead of structural reference. When the only check is reference metadata, emit a stub:

```hcl
# <policy_name> — Non-Convertible (Reference Metadata)
resource_policy "<resource_type>" "<policy_name>_stub" {
  enforce {
    condition    = true
    info_message = "Automated enforcement not available: this policy requires reference metadata inspection which tfpolicy does not support. Manual compliance review required."
  }
}
```

Exception — bucket policy content: inspecting a bucket's own policy is not cross-resource value matching. Anchor on `aws_s3_bucket`, fetch `aws_s3_bucket_policy` via `{ bucket = attrs.id }`, decode its `policy`. Label Simplify (reference-path check omitted) with a `# NOTE:` that the content check achieves a similar outcome. Full code in [`tfpolicy-author-cross-resource-and-iam.md`](tfpolicy-author-cross-resource-and-iam.md).

## Quality labels and strategy

- **Perfect** — same intent and behavior, no known semantic gap.
- **Good** — important outcome preserved in idiomatic tfpolicy, not one-to-one.
- **Simplify** — only part reproducible; document missing checks explicitly.
- **Not convertible** — tfpolicy lacks the runtime data or language features for a safe translation.

| Tier | Pattern | Examples | Approach |
|---|---|---|---|
| Easy | Single resource, direct attribute | EBS encryption, RDS public access, ECS container insights, EKS audit logging, Lambda runtime, CloudTrail logging | Direct 1:1 |
| Good | Cross-resource value lookup | S3 + public-access-block, S3 + versioning, EventBridge + resource policy | Inline `core::getresources()`; apply-time if filter is a new ID |
| Simplify | Partial reference dependence | EC2 IMDSv2, security group coverage | Explicit configuration only; document unchecked parts; prefer known literals |
| Avoid | `before` outside update/delete, reference metadata, data source by address, graph traversal, mutable external state, `strings.split()` version decomposition | — | Redesign or non-convertible |

## Conversion steps

1. **Parse.** Imports (tfplan/tfconfig/tfstate/custom), filter and resource selection, main and sub-rules, enforcement level. Ask: which resources, which attributes, before/after dependence, cross-resource dependence, data sources, reference metadata or graph traversal? Run the registry check to identify dependent children and parents; confirm the parent from Sentinel's `violations`. Children are reached only via `core::getresources()` inside the parent block and violations report on the parent, whichever type Sentinel iterated and whether the check is missing-child or misconfigured-child.
2. **Assess.** Check non-convertible patterns; assign a quality label.
3. **Map.** In order: resource scope, attribute access and null handling, collection helpers → comprehensions, compound logic → `locals` + multiple `enforce`.
4. **Generate.** Follow the main file, including the cross-resource decision table and companion-anchor rules.
5. **Document.** Quality label, test success rate if tests were written, limitations/simplifications, behavioral differences, references.

Two intent traps in Step 1:

- Do not over-constrain. "At least one item satisfies X" is `core::length([for item in local.items : item if <condition>]) > 0`, not "every item satisfies X" (`length([for item in local.items : item if !<condition>]) == 0`), unless Sentinel explicitly enforces ALL.
- Distinguish intent from implementation detail. `origins[0]` may be a traversal shortcut, not "only check the first". Ask: is the index repeated inside a filter loop? Do name/comments say "all"? Would checking only `[0]` leave a security gap? Is the block structurally singleton (`max_items = 1`)? If any of the first three is yes and the fourth no, iterate all items and record: *"Sentinel source accesses `collection[0]`; interpreted as checking all items to preserve full enforcement intent."*
