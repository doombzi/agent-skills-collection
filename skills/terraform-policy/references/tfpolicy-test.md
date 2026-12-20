---
name: tfpolicy-test
description: Expert agent for testing Terraform policies. Helps write and debug `.policytest.hcl` files, design resource mocks (`attrs` / `prior_attrs`), reason about runner behavior, and verify policy correctness before promotion to enforcement.
license: MPL-2.0
metadata:
  copyright: Copyright IBM Corp. 2026
  version: "0.1.0"
---

# tfpolicy-test

Write and debug `.policytest.hcl` tests for an existing Terraform policy: resource/module/provider/data mocks, `expect_failure`/`skip`, operation-aware `attrs`/`prior_attrs`, `core::getresources()` companion mocks, and current `tfpolicy test` runner behavior.

Do not use for writing the policy itself, or for converting a Sentinel policy/test — start with [`tfpolicy-author`](tfpolicy-author.md), then return here for test-side refinements. Cross-cutting syntax and runtime limits live in [`verified-syntax.md`](verified-syntax.md); anything here in conflict with it defers to that file.

## Test file structure

```hcl
policytest {
  targets = ["policy-file-1.policy.hcl", "policy-file-2.policy.hcl"]
}

inputs {          # optional, top-level, plural; overrides policy input defaults for this file
  port = 90
}

resource "aws_s3_bucket" "passing_bucket" {
  attrs = { bucket = "my-secure-bucket", versioning = [{ enabled = true }] }
}

resource "aws_s3_bucket" "failing_bucket" {
  expect_failure = true
  attrs = { bucket = "my-insecure-bucket", versioning = [{ enabled = false }] }
}
```

- Always include an explicit `policytest { targets = [...] }` when multiple policies share a directory; without it the mock runs against every policy there, and `expect_failure = true` can pass for the wrong reason. Prefer one test file per policy file, descriptive case names, pass/fail grouped with comments.
- `required_providers` lives only in the target `.policy.hcl` (`policy { required_providers { ... } }`); there is no `policytest { required_providers }` block. On tfpolicy 0.3.0+, `tfpolicy test` reuses that declaration to resolve provider schemas.
- `inputs {}` is plural and top-level — `input {}` throws `Unsupported block type`. Each file carries its own overrides; omitted means policy defaults apply. Use a separate file per input scenario and comment which inputs it assumes. Live HCP enforcement overrides inputs only at policy-set level; `inputs {}` is test-time only.
- `expect_failure = true` is valid on `resource`, `module`, and `provider` mocks and applies to all policies evaluating that mock. It is never valid on `data {}` blocks (`Unsupported argument "expect_failure"`).
- Verify polarity against the policy `condition` before finalizing: an `expect_failure` case must make it `false` (else `Missing expected failure`), a pass case must make it `true` (else unexpected violation).

## Runner behavior that changes test design

- `tfpolicy test` evaluates only `condition`, never `error_message`. A policy with `error_message = "Failed: ${meta.address}"` passes all tests and crashes at runtime; only `terraform plan --policies=` evaluates `error_message`. Validate generated policies against a real plan, especially port-range/integer-arithmetic ones.
- Schema preflight (0.3.0+): before any test runs, provider/resource/data-source policy inputs and every `attrs`/`prior_attrs` value in every test file — including `skip = true` mocks — are checked against schemas from `required_providers`, as are `core::getdatasource()`/`core::getresources()` arguments. An unknown attribute or wrong type/shape (e.g. a block as a map instead of a list of maps) fails preflight with a diagnostic and no tests execute. Conforming fixtures run unchanged, and the exact preflighted values are what policies evaluate. Pre-0.3.0 caveats are in the runner detail file.
- All matching policies evaluate all matching mocks; tests run to completion; exit 0 if everything passes including expected failures, 1 on unexpected failures/errors.
- Omitted attributes: direct access to an attribute absent from the mock errors (`This object does not have an attribute named 'encrypted'`). Only unaccessed attributes may be omitted freely; accessed ones must be in the mock or read via `core::try()`. Confirm each `core::try(attr, default)` default matches intent — a wrong default silently passes non-compliant resources — and comment the expected omitted-vs-null behavior for boolean/enum attributes.

## Resource mocks

```hcl
resource "resource_type" "test_name" {
  expect_failure = true   # optional
  skip           = true   # optional: in graph and getresources(), not evaluated
  attrs          = { /* planned values; blocks are lists of maps, assigned with = */ }
  prior_attrs    = { /* pre-change values, for update/delete */ }
}
```

- Non-empty state block (0.3.0+): every `resource {}` mock must declare non-empty `attrs` or `prior_attrs`. Both empty means no operation can be inferred: the case reports `skipped` with a warning, and `expect_failure` on it fails because a skip asserts nothing. Use `null` for "not set" (`attrs = { instance_type = null }`), and to test a missing attribute omit that attribute while keeping another one — never `attrs = {}`. `meta.operation` alone is not a substitute. This applies to `resource {}` only; `module {}`/`provider {}` meta-only mocks are unaffected. Upgrading old fixtures: add at least one attribute to state-less resource mocks.
- Operations: policies scope with `operations = ["create", "update", "delete", "no-op"]` (`"no-op"` needs 0.4.0+; omitted `operations` defaults to create/update/no-op). Mock shape — create: `attrs`; update: `attrs` + `prior_attrs`; delete: `prior_attrs`; no-op: `attrs` + explicit `meta = { operation = "no-op" }`. Inference from state blocks gives create/update/delete and never no-op, so an unmarked no-op mock is skipped by a `["no-op"]` policy: pass cases pass unevaluated, `expect_failure` cases report `Missing expected failure`. Represent replacement as separate create and delete policy blocks.
- Schema shape: consult provider docs — blocks are lists of maps (`rule = [{ ... }]`, policies read `attrs.rule[0]`), direct attributes are scalars.
- `skip = true` resources join the graph, can be referenced, and appear in `core::getresources()` results, but are not evaluated. Use only for referenced or looked-up resources; `skip` is a resource-mock attribute.
- References to other mocks (`resource_type.name.attrs.attribute`) work only within the same file.
- A resource not matching the policy `filter` is not evaluated and passes; test both matching and non-matching cases — except the `core::getresources()`-filter trap below.

Worked operation, filter, collection, and reference mocks are in the examples detail file.

## Mandatory edge cases

Every generated `.policytest.hcl` covers, for the checked attribute:

- **Missing attribute** — omitted entirely (most common real-world gap; crashes policies without `core::try()`). At least one `expect_failure = true` case must exercise this.
- **Empty collection / empty string** — `[]`, `{}`, or `""` where a non-empty value is expected; `""` must not read as compliant.
- **Boundary value** — exact threshold (port at limit, count at max).
- **Null attribute** — only when the decision rules below permit it, never unconditionally.

### Null decision rules

`core::try(attrs.field, default)` falls back only when the key is absent; an explicit `attrs.field = null` returns `null`, so null and omitted exercise different paths. For every attribute about to be set to `null`, at any nesting level or access point (including `core::try(local.list[0].attr, default)`):

- Two-step normalization (`raw = core::try(attrs.field, null)`, then `val = raw != null ? raw : []`): add a pass case with `null` to verify normalization.
- Explicit non-compliance check (`condition = val != null && val != ""`): add an `expect_failure = true` case with `null`.
- Single-step only (`val = core::try(attrs.field, [])`, no null guard): `null` is not normalized and crashes downstream (`for val in null`, `core::length(null)`). Do not add a null case; fix the policy to the two-step pattern.

Never add `fail_*_null` when the policy normalizes null to the safe default (`false`/`[]`) — that produces a test-caused `Missing expected failure`, not a policy bug.

## Cross-resource lookups (`core::getresources()`)

The lookup resolves against mocks in the same file, including `skip = true` and `expect_failure = true` ones; each file is an independent graph.

- Companion mocks must carry the linking attribute with the exact value equal to the parent's `attrs.<linking_attr>`; mock names do not affect matching. Give companions `skip = true` so they are visible but not evaluated standalone.
- Test match and no-match explicitly: companion absent or non-matching returns `[]`; verify the policy treats that as intended (non-compliant if a companion is required, compliant if optional).
- Isolate conflicting scenarios: a case needing zero/no-compliant lookup results must be in its own file, away from any scenario defining that type, or it silently matches the other scenario's companion.
- Top-level filter trap: if the policy `filter` is itself `core::getresources()`-based (e.g. `filter = core::length(local.all_companions) > 0`, or `filter = local.has_qualifying` with qualifying companions present), declaring any companion makes every parent in the file evaluated, and an unlinked parent fails. Never include a "pass because not linked" case in a file with companions; use linked + correct attr → pass and linked + wrong attr → fail.
- Put `skip`/`expect_failure` on the resource the policy evaluates, not the looked-up companion. For dependent children, the policy should call `core::getresources()` inline with the specific per-parent filter (not a top-level `{}` cache filtered by an `attrs.*` value), and returned attributes are top-level, not under `.attrs` — see `verified-syntax.md`.

Patterns, the S3/KMS examples, and common mistakes are in the cross-resource detail file.

## Module, provider, and data mocks

| Policy type | Test block | Available |
|---|---|---|
| `resource_policy` | `resource "type" "name" { attrs = {...} }` | `attrs.*`; `meta.provider_type` real plans only |
| `module_policy` | `module "source" "name" { meta = {...} }` | `meta.source`, `meta.address`, `meta.version` |
| `provider_policy` | `provider "type" "name" { meta = {...} }` | `meta.source`, `meta.version` |
| data source | `data "type" "name" { attrs = {...} }` | `attrs.*`, no `expect_failure` |

Modules and providers use `meta` only, no `attrs`. Provider type goes in the block declaration, not `meta`. Guard version checks against null (`meta.version != null ? core::semverconstraint(meta.version, ">= 4.0.0") : false`; on 0.5.0+ an unspecified provider version is `null` and `&&` does not short-circuit). Examples are in the examples detail file.

## Meta in mocks vs real plans

- `meta.provider_type`: undefined in mocks, available (e.g. `"aws"`) in real plans. Wrap in `core::try()` and validate with a real plan; mock tests cannot fully cover it.
- `meta.type`, `meta.address`: undefined in both.
- `meta.tfe_stack.deployment_name` / `stack_name` / `deployment_group` and `meta.tfe_workspace.tags`: mockable on 0.3.x+ for resource, provider, and module policies. Stack fields are empty outside Stack evaluations on 0.3.x/0.4.x and `null` on 0.5.0+ (guard `!= null`; in mocks set `null` explicitly to simulate a workspace, since an omitted key is missing, not `null`). Workspace tags are empty for Stacks or untagged workspaces.
- `terraform.workspace` is unavailable. Traversal roots: `input`, `local`, `attrs`, `meta`. Workarounds for environment logic: resource tags, separate policy sets per environment, CI/CD enforcement by workspace name.

## Known limitation: `core::range()` in policytest

`core::range(start, end)` with bounds from mocked `attrs.*` integers silently returns `[]` in policytest (literals work), so a range-based port policy passes everything including `expect_failure` cases; `core::alltrue()`/`anytrue()` (0.3.x+) do not fix it and `alltrue` over `[]` masks it. Use the count approach instead: count authorized ports inside `[from_port, to_port]` and require equality with `to_port - from_port + 1` — consistent in tests and real plans. Full code in the runner detail file; see also `verified-syntax.md` Mistake 23.

## Detail Files

- [`../tfpolicy-test-examples.md`](../tfpolicy-test-examples.md) — worked mocks: operation-aware create/update/delete/no-op, `inputs {}` scenarios, omitted attributes, schema shape/collections/references/skip/filter, meta mocks, module/provider/data examples, file organization. Open when writing a concrete test file.
- [`../tfpolicy-test-cross-resource.md`](../tfpolicy-test-cross-resource.md) — `core::getresources()` file-isolation example, S3 encryption companion and customer-managed-KMS two-check patterns, skip/`expect_failure` mistakes, observed two-policy size limit. Open when the policy looks up companion resources.
- [`../tfpolicy-test-runner-legacy.md`](../tfpolicy-test-runner-legacy.md) — CI wiring, pre-0.3.0 schema-warning and meta-only-fixture caveats, full `core::range()` workaround code. Open for older tfpolicy versions or runner/CI questions.
- [`verified-syntax.md`](verified-syntax.md) — verified policy syntax, function names, runtime limitations; wins on any conflict with this file.
- [`tfpolicy-author.md`](tfpolicy-author.md) — writing the policy under test and Sentinel conversion.
