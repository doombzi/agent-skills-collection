# Verified Syntax Detail — Policy Types, Inputs, Operations, and Testing

Detail for [`references/verified-syntax.md`](references/verified-syntax.md). Open when choosing a policy block type or target label, parameterizing with `input`, scoping with `operations`/`prior_attrs`, using time functions, declaring `required_providers`, or writing `.policytest.hcl` mocks. The main file wins on conflict. Comprehensive testing guidance is in `references/tfpolicy-test.md`; authoring examples in `references/tfpolicy-author.md`.

## Policy block types and targeting (Mistakes 8, 9, 11, 33)

The only valid top-level policy blocks are `resource_policy "<resource_type>" "<name>"`, `module_policy "<source_path>" "<name>"`, and `provider_policy "<provider_type>" "<name>"`. `data_policy` does not exist ("Blocks of type \"data_policy\" are not expected here"); data sources such as `aws_iam_policy_document` and `aws_caller_identity` are not evaluated via policy blocks. Enforce IAM document content on the consuming resource (`aws_iam_policy`, `aws_iam_role`, inline policy types) by parsing its policy attribute with `core::jsondecode`.

First-label targeting: resource type for `resource_policy` (`"aws_instance"`), full source path for `module_policy` (`"app.terraform.io/myorg/vpc/aws"` or `"*"` — substring targeting like `"vpc"` never matches), provider type for `provider_policy` (`"aws"`, not `"hashicorp/aws"`; `meta.source` inside holds e.g. `"registry.terraform.io/hashicorp/aws"`).

All three types support `locals {}`, `filter`, and multiple `enforce` blocks. The language server shows false errors for `locals` in `provider_policy` ("No declaration found for local.variable"); syntax is valid and runtime evaluation works — ignore them (Mistake 4).

Module inputs via `attrs.*` are not accessible yet (work in progress); `module_policy` can check `meta.source`, `meta.version`, and `meta.address` only (Mistake 8).

Block names are descriptive `snake_case` derived from the enforcement requirement, never kebab-case and never generic (`check`, `all_checks`, `policy`); the name reflects the requirement, not the resource type already in the first label. With multiple `enforce` blocks, one name describes the combined requirement. IAM four-type rules reuse the same name across all four blocks.

## Verified capabilities by type

- `resource_policy`: full `attrs.*` with nested dot access; `meta.provider_type`, `meta.tfe_workspace.tags`; `meta.tfe_stack.deployment_name`, `meta.tfe_stack.stack_name`, `meta.tfe_stack.deployment_group` (empty strings outside Stack evaluations on 0.3.x/0.4.x, `null` on 0.5.0+). `meta.address` is undefined in real plan evaluation (Mistake 19): using it in `filter`, `locals`, `condition`, or `error_message` throws `Error: Unsupported attribute` for every resource evaluated, including compliant ones. `tfpolicy test` silently passes this bug; only `terraform plan --policies=` catches it. Use static strings or a known attribute (`${attrs.bucket}`) in messages.
- `module_policy`: `meta.source`, `meta.version` (nullable on 0.5.0+), `meta.address`; `meta.tfe_stack.*` and `meta.tfe_workspace.tags` with the same version behavior as above. `prior_attrs` is a parse error on 0.5.0+; remove the reference.
- `provider_policy`: full `attrs.*` config; `meta.alias` and `meta.version` (both `null` when absent on 0.5.0+ — guard function and string-template uses with a conditional), `meta.source`; `meta.tfe_stack.*` and `meta.tfe_workspace.tags` as above. `prior_attrs` is a parse error on 0.5.0+; use `attrs`.

`meta.version` in `provider_policy` is the resolved provider version (e.g. `"6.50.0"`), not the constraint string from `required_providers` (e.g. `">= 4.0"`); no tfpolicy surface exposes the constraint string. A Sentinel `providers-require-version` check on `strings.has_prefix(p.version_constraint, ">")` is therefore non-convertible. The nearest equivalent enforces the resolved version range, and test mocks should use realistic resolved numbers, not constraint strings. Verified on tfpolicy 0.0.2-beta20260513.

```hcl
# On tfpolicy 0.5.0+, guard the ${meta.version} interpolation: meta.version is null when absent.
provider_policy "*" "provider_version_range" {
  enforce {
    condition     = core::semverconstraint(meta.version, ">= 4.0.0, < 5.0.0")
    error_message = "Provider version '${meta.version}' must satisfy '>= 4.0.0, < 5.0.0'. Pin the provider to a tested version range to prevent major version upgrades."
  }
}
```

## `policy.required_providers` and validation

A `.policy.hcl` file containing resource or provider policies must declare a top-level `policy { required_providers { ... } }` block; `tfpolicy validate` uses it to resolve provider schemas for schema-aware validation and fails when it is omitted. Starting in tfpolicy 0.3.0, `tfpolicy test` reuses the same declaration to validate provider, resource, and data-source policies plus arguments to `core::getdatasource()` and `core::getresources()`, checking mocked values — including `skip = true` resource mocks — against the lowest and highest matching provider versions before evaluation. `.policytest.hcl` declares no `required_providers` of its own; there is no `policytest { required_providers { ... } }` construct.

Validation is best effort for version ranges: schemas at the lower and upper bounds are evaluated. Wildcard targets such as `resource_policy "*"` are not schema-validated, since they may match multiple resource types.

## `input` blocks (Sentinel `param` equivalent)

Use `input` blocks instead of hardcoded `locals` for values that vary per policy set — allowlists, blocklists, version constraints, limits, thresholds. Never claim Sentinel `param` cannot be replicated; `input` is the direct equivalent. Supported types: `string`, `number`, `bool`, `list(string)`, `list(number)`, `map(string)`. Overrides come from `.tfpolicy.metadata.json` at policy-set scope or per-evaluation overrides.

```hcl
input "allowed_providers" {
  type    = list(string)
  default = ["registry.terraform.io/hashicorp/aws"]
}
provider_policy "*" "providers_allowlist" {
  enforce {
    condition     = core::contains(input.allowed_providers, meta.source)
    error_message = "Provider '${meta.source}' not allowed. Permitted: ${core::join(", ", input.allowed_providers)}."
  }
}
```

## `operations` and `prior_attrs`

`operations = [...]` restricts when a policy fires; `prior_attrs` reads pre-change state on update/delete. tfpolicy 0.4.0+ adds `"no-op"`.

```hcl
resource_policy "tfe_workspace" "require_project" {
  operations = ["create", "update"] # never on destroy
  enforce {
    condition     = core::try(attrs.project_id, "") != ""
    error_message = "tfe_workspace must have project_id set."
  }
}
resource_policy "tfe_workspace" "deny_delete_without_tag" {
  operations = ["delete"] # prior_attrs requires operations limited to update and/or delete
  locals {
    prior_tag_names = core::try(prior_attrs.tag_names, [])
    had_delete_tag  = core::contains(local.prior_tag_names, "delete")
  }
  enforce {
    condition     = local.had_delete_tag
    error_message = "Add 'delete' tag before destroying a workspace."
  }
}
```

- `["create", "update"]` skips destroy and, on 0.4.0+, unchanged resources. On 0.3.x it equals Sentinel `rc.change.actions is not ["delete"]`; on 0.4.0+ omit `operations` to match that, since Sentinel `resource_changes` includes unchanged resources.
- `["delete"]` fires only on destroy; `prior_attrs` is the before-state.
- `["no-op"]` (0.4.0+) fires only on unchanged resources; `attrs` holds existing values and `prior_attrs` is unavailable.
- `prior_attrs` is available only when `operations` is limited to `"update"` and/or `"delete"`; never for `"create"` or `"no-op"`.
- Default with no `operations`: 0.4.0+ fires on create, update, and no-op for policies not referencing `prior_attrs` (those referencing it must set `operations` explicitly); 0.3.x fires on create and update. On 0.4.0+, set `["create", "update"]` to skip unchanged resources.
- `"delete"` cannot be listed with `"create"` or `"no-op"`. Replacements evaluate as separate delete and create operations, so split such policies into separate `resource_policy` blocks.
- On 0.4.0+, an attrs-only policy calling `core::getresources` that omits `no-op` loads with a warning; add `no-op` unless changes-only is intended.

## Time functions

`core::timestamp()`, `core::formatdate()`, and `core::parseint()` exist; never generate placeholder policies claiming time functions are unavailable. All times are UTC; express restricted windows in UTC.

- `core::timestamp()` — current UTC time, RFC3339 string.
- `core::formatdate(spec, timestamp)` — `"EEEE"` weekday name, `"HH"` hour 00-23, `"DD"` day, `"MM"` month, `"YYYY"` year.
- `core::timeadd(timestamp, duration)` — e.g. `"24h"`, `"-1h"`.
- `core::timecmp(ts1, ts2)` — compare timestamps.
- `core::parseint(string, base)` — e.g. `core::parseint("08", 10)` is `8`.

```hcl
input "restricted_weekdays_utc" {
  type    = list(string)
  default = ["Friday", "Saturday", "Sunday"]
}
resource_policy "tfe_workspace" "deny_apply_day_of_week" {
  locals {
    current_weekday = core::formatdate("EEEE", core::timestamp())
    is_restricted   = core::contains(input.restricted_weekdays_utc, local.current_weekday)
  }
  enforce {
    condition     = !local.is_restricted
    error_message = "Apply blocked on ${local.current_weekday} (UTC). Restricted days: ${core::join(", ", input.restricted_weekdays_utc)}."
  }
}
# Hour-of-day: current_hour = core::parseint(core::formatdate("HH", core::timestamp()), 10)
# with input restricted_hours_utc list(number), checked via core::contains.
```

## Testing constructs (Mistakes 22, 32)

Create `.policytest.hcl` files and run `tfpolicy test`; see `references/tfpolicy-test.md` for comprehensive guidance.

- `expect_failure = true` is valid only on `resource` test blocks, not `data` blocks ("unsupported argument").
- `inputs {}` is a top-level block in the `.policytest.hcl` file and overrides `input` defaults for every test case in that file. It is not valid inside `resource`, `data`, or `module` test blocks; different input values per resource require separate `.policytest.hcl` files.

```hcl
policytest {
  targets = ["my-policy.policy.hcl"]
}
inputs {
  resource_type = "aws_db_instance"
  source_type   = "db-instance"
}
resource "aws_db_instance" "pass_instance" {
  attrs = { /* ... */ }
}
```

- Module mocks take two labels — source and a mock name — matching the policy block's two-label signature. One label is a parse error, for both the mock and `module_policy` itself (the "Only 1 labels (source) are expected" message is misleading; two are required). Verified on tfpolicy 0.0.2-beta20260513.

```hcl
module "registry.terraform.io/hashicorp/consul/aws" "approved" {
  meta = {
    source  = "registry.terraform.io/hashicorp/consul/aws"
    version = "0.1.0"
    address = "module.consul"
  }
}
module_policy "*" "require_private_registry" { /* ... */ }
```
