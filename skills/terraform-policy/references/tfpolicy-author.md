---
name: tfpolicy-author
description: Expert agent for authoring Terraform Policies — from natural-language requirements or Sentinel source. Covers the full workflow write new policies, convert existing Sentinel policies, parameterize with inputs, structure cross-resource checks, apply operation scoping, and produce remediation-focused error messages.
license: MPL-2.0
metadata:
  copyright: Copyright IBM Corp. 2026
  version: "0.2.0"
---

# tfpolicy-author

Write Terraform Policies (`.policy.hcl`) from a natural-language requirement or a Sentinel `.sentinel` source. Supersedes `sentinel-to-tfpolicy`; conversion knowledge is consolidated here. Use for enforcement rules ("block public RDS", "require encryption"), Sentinel conversion or library migration, new policy blocks, language features (`filter`, `locals`, `enforce`, `input`, `operations`, `prior_attrs`, `core::*`, comprehensions, versions, time/date), cross-resource policies, and "can tfpolicy express X?". Not for `.policytest.hcl` — use [`tfpolicy-test`](tfpolicy-test.md).

Defer to [`verified-syntax.md`](verified-syntax.md) on syntax/runtime disagreements.

## Policy types and structure

```hcl
resource_policy "<resource_type>" "<policy_name>" { }
module_policy   "<module_pattern>" "<policy_name>" { }
provider_policy "<provider_pattern>" "<policy_name>" { }
```

All three support `filter` (first), `locals` (per filtered item), and `enforce` blocks (all must pass). Beta language servers may falsely flag `locals` in `provider_policy`. `"*"` wildcards all resources/modules, or once per provider. Module targeting needs the full source; `"vpc"` substring does not match.

### Required `policy.required_providers` Block

Every `.policy.hcl` file containing resource or provider policies must declare a top-level `policy { required_providers { ... } }` block; `tfpolicy validate` resolves provider schemas from it and validation fails when it is omitted. Version-range validation is best effort, evaluated at the range bounds. Wildcard targets such as `resource_policy "*"` are not schema-validated. This block is distinct from `meta.version` in `provider_policy`, which exposes the resolved provider version during evaluation.

```hcl
policy {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 5.0.0, < 7.0.0" }  # adjust to deployment
  }
}
```

Run `tfpolicy validate` after authoring. Single-line boolean expressions (parser limitation), descriptive names (`scanning_config`, not `sc`), header comment with description, resources, compliance reference, scope, parameterization.

### Output structure

- **One block per resource type.** Combine checks on a type into one block with separate `locals` and multiple `enforce` blocks (independent diagnostics); never split into two blocks for the same type. Example in the cross-resource detail file.
- **Non-convertible checks are comments, not stubs.** Document as `# LIMITATION:` inside the existing block. A stub block (`condition = true`, `info_message`) is only for a policy with no convertible checks at all.
- **Per-resource enforcement.** Each resource is judged independently. Plan-level aggregation ("at least one compliant trail passes all") via top-level `core::getresources()` is wrong; the one exception is a count limit, where the global count is the rule.
- Cover all variations of a resource family (e.g. `aws_security_group`, `aws_security_group_rule`, `aws_vpc_security_group_ingress_rule`, `aws_default_security_group`), and use `filter` to skip inapplicable resources.
- `enforcement_level = "advisory"` marks advisory policies; explain enforcement-level trade-offs to the user.

## Attribute surfaces

| Surface | Available in | Notes |
|---|---|---|
| `attrs.*` | resource / provider | Planned values (existing for `no-op`); provider config in `provider_policy`. Module inputs **not** accessible. Wrap optional fields in `core::try()` |
| `prior_attrs.*` | resource, operations update/delete only | Pre-change values; parse-rejected in provider/module policies (0.5.0+) |
| `meta.provider_type` | resource | e.g. `"aws"` |
| `meta.source` / `meta.version` / `meta.alias` | module/provider (alias: provider) | `meta.version` is resolved, for `core::semverconstraint()`. `meta.name`/`meta.type` unconfirmed — do not rely on them |
| `meta.tfe_workspace.tags["<name>"]` | all | Workspace routing; empty map for Stack/untagged |
| `meta.tfe_stack.deployment_name`/`stack_name`/`deployment_group` | all | Stack routing; `""` outside Stack on 0.3/0.4, `null` on 0.5.0+; mocks from 0.3.x |
| `meta.address` | module only | **UNDEFINED in `resource_policy`**; never in `error_message` (`tfpolicy test` won't catch it, a real plan will) |
| `input.<name>` | all | Overridable per policy set |

### Meta attributes nullable on 0.5.0+

From tfpolicy 0.5.0, absent `meta` attributes are `null`, not `""`: `meta.alias`, `meta.version` (provider and module), and the three `meta.tfe_stack.*` fields. `meta.tfe_workspace.tags` stays an empty map. `&&` does not short-circuit, so guard with a conditional before passing a nullable value to a function or string template; equality is null-safe.

```hcl
condition = meta.version != null ? core::semverconstraint(meta.version, ">= 2.0.0") : false
filter    = meta.alias == "secondary"
```

## Operation scoping and `prior_attrs`

`operations = ["create", "update"]` skips destroy. Delete-gate:

```hcl
resource_policy "tfe_workspace" "deny_delete_without_tag" {
  operations = ["delete"]  # prior_attrs requires operations limited to update and/or delete
  locals { prior_tag_names = core::try(prior_attrs.tag_names, []) }
  enforce {
    condition     = core::contains(local.prior_tag_names, "delete")
    error_message = "Add 'delete' tag before destroying the workspace."
  }
}
```

- Values `"create"`, `"update"`, `"delete"`, `"no-op"` (0.4.0+; unchanged, `attrs` = existing values); `meta.operation` reports the same. Create/update/no-op expose `attrs`, update/delete expose `prior_attrs`. Delete cannot combine with create/no-op (`["update", "delete"]` is valid); replacements are separate delete + create blocks.
- Omitted default: 0.4.0+ create/update/no-op (entire state, never destroy — so upgrading from 0.3.x can make a mandatory policy block on pre-existing resources); 0.3.x create/update. `prior_attrs` policies have no default; omitting `operations` is a hard error. `["create", "update"]` = changed only.
- `operations = []` (0.4.0+) is unconstrained, including delete where `attrs` is null; prefer omitting. Rejected with `prior_attrs`.
- **`core::getresources` warning (0.4.0+):** attrs-only policy omitting `no-op` warns it can miss pre-existing resources — add `no-op` unless changes-only is intended. No warning for `prior_attrs` policies (never add `no-op`; fails validation), lists with `delete`, or file-level `locals` calls, so top-level caching needs a deliberate `operations` choice, usually including `no-op`.

Goals (0.4.0+): every resource → omit `operations`; only touched → `["create", "update"]`; block changes → `["update"]` (`attrs` + `prior_attrs`); protect from deletion → `["delete"]` (`prior_attrs`).

## `input` blocks — parameterization

```hcl
input "allowed_instance_types" {
  type    = list(string)
  default = ["t3.micro", "t3.small"]
}
# then: condition = core::contains(input.allowed_instance_types, attrs.instance_type)
```

Policy sets override defaults without editing the file. `input` **only** for operator-tunable values (allowlists, blocklists, versions, thresholds, time windows). Invariant constants (fixed dangerous-ports list, required protocol) stay in `locals`/inline unless explicitly configurable.

## `core::` Functions — Common Idioms

All built-in functions need the `core::` prefix; bare `try()` / `anytrue()` fail with "Unknown function". `+` is numeric only — concatenate with interpolation (`"table/${local.table_name}"`), never `"table/" + local.table_name`.

**Null safety — two-step pattern, mandatory when an attribute may be explicitly `null`.** `core::try(attrs.field, default)` falls back only when access throws (key absent); an explicitly `null` attribute returns `null`. Then `core::length(null)` crashes and `null == false` is `null`, firing enforce unexpectedly. Single layer only — do not nest `core::try`. The rule applies at every nesting level, including `core::try(local.list[0].scalar_attr, ...)`. Direct existence tests crash too: `attrs.region != null` throws when `region` is absent; always `core::try()` first.

```hcl
field_raw = core::try(attrs.field, null)
field     = local.field_raw != null ? local.field_raw : []        # safe for length/contains/for
flag_raw  = core::try(attrs.flag, null)
flag      = local.flag_raw == null ? false : local.flag_raw       # safe for !flag, flag == false
filter    = core::try(attrs.field, null) != null && core::try(attrs.field, "") != ""  # exclude null and empty
```

Do not use `core::try()` defaults to mask missing values that should fail — use `filter` to scope instead.

- **Strings:** `core::contains` is lists only; substring is `core::contains_substring`. `core::startswith(string, prefix)` / `core::endswith` (full string first; prefer over regex). `core::regex(pattern, string)` throws on no match — `core::try(..., null) != null`. Also `core::split(separator, string)` + `core::parseint()`, `core::join`, `core::lower`.
- **Aggregates:** `core::length()` on string/list/set/map/tuple, never an object; `core::keys(map)`. `core::alltrue`/`core::anytrue` on 0.3.0+, filtered counts below (`length([for b in list : b if !b]) == 0` / `length([for b in list : b if b]) > 0`); empty/unknown/coercion in `verified-syntax.md`. Sets → lists before indexing: `[for item in set : item][0]`.
- **Range/time/JSON:** `core::range(limit[, upper[, step]])` upper-exclusive; dynamic `attrs.*` integers silently yield `[]` in policytest, so port ranges use counts (Mistake 23). `core::formatdate("EEEE", core::timestamp())` weekday UTC; `core::parseint(core::formatdate("HH", core::timestamp()), 10)` hour UTC. `core::jsondecode`/`core::jsonencode`; `json::unmarshal` does not exist.
- **Semver:** `core::semverconstraint(version, "~> 4.67.0")` supports `=`, `!=`, `>`, `>=`, `<`, `<=`, `~>`, comma-AND ranges. Prefer it over `core::split` + `core::parseint` for every version check — manual parsing fails silently on non-numeric suffixes and null/empty input. Wrap in `core::try(..., false)`. **Never place it in a `filter`** — even with `!= null` / `!= ""` guards in the same expression it is evaluated regardless of ordering and throws on malformed, null, or empty versions. Guard null/empty in `filter`; compute compliance in `locals`:

```hcl
filter = core::try(attrs.version, null) != null && core::try(attrs.version, "") != ""
locals {
  version      = core::try(attrs.version, "")
  is_old       = core::try(core::semverconstraint(local.version, "< 2.0"), false)
  is_compliant = !local.is_old || local.required_attr_set
}
```

**Nested blocks — object vs list.** Check the provider schema. List blocks index, length-guarded (`attrs.encryption_config[0].provider[0].key_arn`); object blocks access directly (`core::try(attrs.redirect.port, "")`). Never `core::length()` an object (crashes) or `for` over one (iterates scalar values; `core::try(r.sub_attr, "")` silently returns `""`). Match Sentinel mock shape (`{ ... }` object vs `[{ ... }]` list). Common `[0]` blocks: `versioning`, `server_side_encryption_configuration`, `metadata_options`, provider `default_tags`/`assume_role`/`endpoints`.

## Cross-resource lookups

Ask first: **what is the enforcement goal?**

| Goal | Anchor | Pattern |
|---|---|---|
| Every existing instance of `<child_type>` has correct attributes ("every `aws_lb_listener` uses HTTPS") | Child type | Direct child `resource_policy` |
| Every parent has at least one compliant child ("every S3 bucket has a `public_access_block` with all four flags") | **Parent** | Inline `core::getresources("child", {bucket = attrs.id})` inside the parent block (apply-time) |
| Parent has a companion identified by a known literal / stable attribute | Parent | Top-level `core::getresources("companion", {...})` cached in file `locals`, filtered inside the block (plan-time) |

Never anchor on the child for a presence goal: if the child is absent, the policy never fires and the parent passes silently. Parent-anchor means parent-**only** — no parallel standalone companion blocks alongside (they still miss childless parents and double-report). All companion checks live inside the parent block.

Companion-only types never standalone for presence: `aws_s3_bucket_public_access_block`, `aws_s3_bucket_acl`, `aws_s3_bucket_logging`, `aws_s3_bucket_server_side_encryption_configuration`, `aws_s3_bucket_policy` — anchor `aws_s3_bucket`, lookup `{ bucket = attrs.id }` (apply-time inline; `aws_s3_bucket_policy` content checks included, decoding the child's `policy` inside the parent). `aws_s3_bucket_versioning` anchors on `aws_s3_bucket` with plan-time top-level lookup filtered `v.bucket == attrs.bucket`. This generalizes: "every VPC has a flow log" anchors `aws_vpc` with `core::getresources("aws_flow_log", {vpc_id = attrs.id})`; "every LB has a compliant listener" anchors `aws_lb` with `{load_balancer_arn = attrs.arn}`. S3 children link on `attrs.id`, not `attrs.bucket` — the provider stores the bucket's `.id` in the child's `bucket`.

**Registry check — determines structure unconditionally.** Fetch `https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/{resource_name_without_aws_prefix}.html.markdown` for any child type. A `(Required)` argument referencing another resource by `.id`/`.arn`/`.name` makes it a dependent child: that argument is the linking attribute, the examples say whether to filter on `attrs.id`, `attrs.arn`, or `attrs.name`, and the referenced resource is the parent. `(Optional)` linking attributes (e.g. `event_bus_name`, defaulting to the default bus) still count. `aws_lb_listener` stands alone for its own attributes, inside `aws_lb` only for presence.

**Plan-time vs apply-time.** Top-level `core::getresources()` only for a known literal/existing-ID filter (runs once; build lookup maps for O(1) matching). A filter on the current resource's own attribute (`{bucket = attrs.id}`, `{event_bus_name = attrs.name}`) must be inline inside `resource_policy` — unresolved at plan for new resources, fully resolved at apply, and correct rather than a performance compromise. Fetching all children at top level with `{}` and filtering/map-indexing by `attrs.*` is the prohibited anti-pattern (`verified-syntax.md` Mistake 13); sole exception: companion-absence collect-then-filter (detail file). Comment apply-time policies: *"This policy contains a cross-resource reference that will not resolve during plan time, but the policy will run successfully during apply time."*

`core::getresources(type, filter_map)` requires the filter map (`{}` matches everything). Candidates whose filtered attribute is unknown at plan time are conservatively included regardless of the filter, so first-create plans with cross-references return every candidate; it is most reliable on update plans against existing infrastructure. Returned resources expose attributes at the top level (`role.name`), never `.attrs.name`. Avoid `core::getdatasource()` inside `resource_policy` — it calls provider APIs.

## IAM policy checks

IAM content rules ("no admin `*:*`", "no wildcard actions") must cover all four types — `aws_iam_policy`, `aws_iam_role_policy`, `aws_iam_user_policy`, `aws_iam_group_policy` — each with a `policy` JSON string decoded via `core::jsondecode(core::try(attrs.policy, "{}"))`. Checking only `aws_iam_policy` is bypassed with an inline role policy. Full repeated blocks are in the detail file.

`aws_iam_policy_document`: as a Terraform `data` block (the common case) there is no `data_policy` (`verified-syntax.md` Mistake 31) — enforce on the four consuming types. As a `resource` in `.policytest.hcl` mocks, or when Sentinel reads it via `tfstate/v2`, `resource_policy "aws_iam_policy_document"` is correct, targeting lowercase `statement`/`actions`. Decide from the Sentinel `import`.

## Error messages and comments

Static strings or safe interpolation (`"Instance type '${attrs.instance_type}' is not allowed."`); never `${meta.address}` in `resource_policy`. `error_message` for every enforceable violation; `info_message` only in non-convertible stubs where `condition = true`. Messages are remediation-focused; diagnostics already identify the resource, so do not reproduce Sentinel address lists.

- `# LIMITATION:` — cannot fully express the requirement; Sentinel logic omitted/approximated (Simplify or Not convertible). E.g. *"LIMITATION: The bucket policy IAM document check is non-convertible — tfpolicy does not expose reference metadata."*
- `# NOTE:` — complete enforcement, runtime caveat only (e.g. apply-time note above).

## Writing a new policy

1. **Clarify** targets, condition, operation scope, tunable values (→ `input`), message/interpolation. Ask, don't assume; show passing/failing samples; offer simplifications when inexpressible.
2. **Design** type, wildcard, `filter`, `locals`. Absence semantics decide the filter: absent = out of scope (no `acl` block) → `filter = core::try(attrs.field, null) != null`; absent = provider default (`encrypted` → AWS `false`, still in scope) → no null filter, evaluate `core::try(attrs.field, <provider_default>)`.
3. **Generate** with the `required_providers` scaffold, `core::try()` on optional attributes, single-line booleans, no `${meta.address}`; then `tfpolicy validate`. **Document** header, scope, parameterization in the file comment.

"Ensure all buckets have versioning" is a presence goal — anchor on the bucket and look the companion up; a standalone versioning block plus bucket `filter` passes buckets with neither (patterns file).

## Converting Sentinel

Mapping, labels (Perfect/Good/Simplify/Not convertible), tiers, and steps are in the conversion detail file. Load-bearing rules:

- The registry check determines structure regardless of whether Sentinel iterated parent or child; dependent children are reached only via `core::getresources()` inside the parent block.
- A cross-resource lookup on a newly-created ID is an apply-time **Good** conversion, not Simplify — inline filter plus the `# NOTE:` above.
- Reference metadata (`res.config.attribute["references"]`) and graph traversal do not convert. Partial dependence: convert the rest, label Simplify, document each omitted check. Never approximate references by matching serialized values across resources.
- Do not over-constrain ("at least one" stays ANY, `collection.reject(...) is empty` stays ALL), and treat Sentinel `[0]` indexing as a possible traversal shortcut rather than a first-item-only rule.

## Detail Files

- [`tfpolicy-author-sentinel-conversion.md`](tfpolicy-author-sentinel-conversion.md) — construct mapping, non-convertible patterns, quality labels, conversion steps. Open with `muse.read` when converting Sentinel.
- [`tfpolicy-author-cross-resource-and-iam.md`](tfpolicy-author-cross-resource-and-iam.md) — companion-absence exception, S3/IAM code, output-structure examples. Open with `muse.read` for presence exceptions or IAM rules.
- [`tfpolicy-author-patterns.md`](tfpolicy-author-patterns.md) — worked patterns (allowlist, tags, module/provider, companions, conversions). Open with `muse.read` for a concrete pattern.
- [`verified-syntax.md`](verified-syntax.md) — syntax/runtime source of truth. Open with `muse.read` on any such question.
- [`tfpolicy-test.md`](tfpolicy-test.md) — `.policytest.hcl` tests. Open with `muse.read` when testing, not authoring.
- [`../examples/README.md`](../examples/README.md) — side-by-side Sentinel + `.policy.hcl` examples. Open with `muse.read` for a comparable conversion.
