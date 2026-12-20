# Verified Syntax Detail — Expressions, Null Safety, and Collections

Detail for [`references/verified-syntax.md`](references/verified-syntax.md). Open when writing `locals`/`filter`/`condition` expressions involving optional attributes, nested blocks, sets, port ranges, version strings, or complex comprehensions. The main file wins on conflict.

## Safe attribute access (Mistakes 2, 21, 24, 26)

There is no `"attr" in attrs` syntax, and direct access crashes when the attribute is absent — even `attrs.encrypted != null && attrs.encrypted == true`. Always capture first: `region_value = core::try(attrs.region, null)`, then test `local.region_value != null`.

`core::try(expr, default)` catches attribute-access errors (missing attribute, index out of range). It does not substitute the default when the attribute exists but is explicitly `null` — it returns `null`, and passing that to `core::length()`, `core::contains()` (as the list), `core::join()`, or a `for` loop crashes ("argument must not be null"). Use the two-step pattern:

```hcl
locals {
  dest_ranges_raw = core::try(attrs.destination_ranges, null)
  dest_ranges     = local.dest_ranges_raw != null ? local.dest_ranges_raw : []
  bad_ranges      = [for r in local.dest_ranges : r if r == "0.0.0.0/0"]
  # Equivalent one-liner:
  # dest_ranges = core::try(attrs.destination_ranges, null) != null ? attrs.destination_ranges : []
}
```

`&&` does not short-circuit in `locals`, `condition =`, or `for...if` predicates: both sides always evaluate, so `local.X != null && core::length(local.X) > 0` crashes when `X` is null. The ternary operator does short-circuit; use it to guard function calls on possibly-null values, in locals, conditions (compute a boolean local first), and `for...if` predicates (also wrap the second access in `core::try`):

```hcl
locals {
  logging_raw      = core::try(attrs.logging, null)
  logging_not_null = local.logging_raw != null
  logging_length   = local.logging_not_null ? core::length(local.logging_raw) : 0
  logging_present  = local.logging_not_null && local.logging_length > 0
  is_allowed       = local.X != null ? core::contains(["a", "b"], local.X) : false
  violating        = [for r in local.rules : r if (core::try(r.field, null) != null ? core::contains(["a", "b"], core::try(r.field, "")) : false)]
}
```

`filter =` is the exception in real plan evaluation: absent optional attributes are `null` in the schema and `&&` short-circuits there. But in policytest mocks that omit the attribute entirely, `attrs` is a strict HCL object without the key, and a bare second `attrs.field` access throws despite `&&`. Safe in both: pre-capture (`local.raw = core::try(attrs.field, null)`, then `filter = local.raw != null && core::length(local.raw) > 0`) or double-wrap (`filter = core::try(attrs.field, null) != null && core::try(core::length(attrs.field), 0) > 0`). The double-wrap null+length form is the standard collection filter (Mistake 6); null-only filtering works but does not skip empty collections.

String interpolation has the same null trap: `${core::try(local.X, "default")}` yields null when `X` is null ("Cannot include a null value in a string template"). Use `${local.X != null ? local.X : "default"}`.

Distinguish null list from null value: `core::contains(list, null)` is safe and returns `false` (Mistake 35); `core::contains(null, value)` crashes.

### Absent attribute: filter out, or apply the provider default? (Mistake 21)

- Absent means out of scope (feature not configured): `filter = core::try(attrs.acl, null) != null`, then `attrs.acl` is safe inside. Do not default it to a compliant value (`core::try(attrs.acl, "private")` silently passes resources with no ACL; resources with `acl = "public-read"` still fail correctly — the hole is only the unset case).
- Absent means the provider default applies (docs say "Default: `false`" / "Default: `true`", e.g. `encrypted`, `enabled`): the resource is in scope. Do not filter on null; use `core::try(attrs.field, <provider_default>)` in the condition.

### Optional nested blocks (Mistake 24)

Indexing an absent optional block (`attrs.ebs_block_device[0]`) propagates null through dependent locals into `condition`, producing `Error: unknown condition` on real plans. `tfpolicy test` does not catch it because mocks include the block. Guard every optional block:

```hcl
resource_policy "aws_instance" "ebs_encrypted" {
  filter = core::try(attrs.ebs_block_device, null) != null && core::try(core::length(attrs.ebs_block_device), 0) > 0
  locals {
    ebs_devices   = [for d in attrs.ebs_block_device : d] # set to list
    unencrypted   = [for d in local.ebs_devices : d if !core::try(d.encrypted, false)]
    all_encrypted = core::length(local.unencrypted) == 0
  }
  enforce {
    condition     = local.all_encrypted
    error_message = "All EBS block devices on the instance must have encryption enabled."
  }
}
```

When absence means compliant, guard each block independently and pass automatically: capture `ebs_raw = core::try(attrs.ebs_block_device, null)`, `has_ebs = local.ebs_raw != null ? core::length(local.ebs_raw) > 0 : false`, `ebs_devices = local.has_ebs ? [for d in local.ebs_raw : d] : []`, then `all_encrypted = !local.has_ebs || core::length(local.unencrypted) == 0`. On tfpolicy 0.3.0+, `core::alltrue([for d in local.ebs_devices : core::try(d.encrypted, false)])` is equivalent to the no-unencrypted count.

## Blocks, attributes, and sets (Mistakes 10, 12, 16)

Provider schemas are exposed raw, without transformation: sets remain sets, optional stays optional, nesting is as documented. Blocks are lists of maps and need indexing (`attrs.default_tags[0].tags`); attributes are direct values (`attrs.tags`, `attrs.region`, `attrs.instance_type`). Determine which by provider schema docs or `terraform console`; if nested access fails without `[0]`, it is a block. Sets cannot be indexed: convert with `[for item in set : item][0]` (e.g. `attrs.rule` on `aws_s3_bucket_server_side_encryption_configuration`: `[for rule in attrs.rule : rule][0].sse_algorithm`). Iteration over a set works directly (`for rule in attrs.ingress : rule.from_port`). `core::length()` works directly on maps, strings, lists, and sets — no `core::keys()` wrapper needed (`has_tags = core::try(core::length(attrs.tags), 0) > 0`).

## `core::alltrue()` / `core::anytrue()` — tfpolicy 0.3.0+ only

Before 0.3.0 these functions do not exist; using them in `locals`, `for...if`, or `enforce` errors `Call to unknown function ... no function named "anytrue" in namespace core::` (likewise `alltrue`). Semantics on 0.3.0+:

- `core::alltrue(list)`: true if every element is true; empty list is true (vacuous); any `false` or `null` makes it false; otherwise an unknown element makes it unknown.
- `core::anytrue(list)`: true if any element is true, even alongside unknowns; empty list is false; `null` elements are ignored; no true plus an unknown element is unknown.
- Parameter is `list(bool)`: `null`, booleans, and `"true"`/`"false"`/`"1"`/`"0"` coerce; numbers, nested lists, and other strings error "all elements must be boolean values". Keep comprehensions producing plain booleans.

Pre-0.3.0 replacements: `core::anytrue(bs)` → `core::length([for b in bs : b if b]) > 0`; `core::alltrue(bs)` → `core::length([for b in bs : b if !b]) == 0`. Plain `&&`/`||` in `for...if` works on any version, as does a two-pass flags pattern (map to objects with boolean fields, then filter on the field).

## Port ranges and `core::range()` (Mistake 23)

TFPolicy can check dynamic integer ranges; never add a "cannot iterate integer ranges" limitation or require `from_port == to_port`. Count authorized ports inside the range:

```hcl
locals {
  authorized_ports     = [80, 443] # or from an input block
  from_port            = core::try(attrs.from_port, 0)
  to_port              = core::try(attrs.to_port, 0)
  authorized_in_range  = [for p in local.authorized_ports : p if p >= local.from_port && p <= local.to_port]
  all_ports_authorized = core::length(local.authorized_in_range) == (local.to_port - local.from_port + 1)
}
```

`core::range(start, end)` works with hardcoded literals but silently returns `[]` with dynamic `attrs.*` bounds in the policytest framework (a policytest limitation), so a range-based policy passes everything in tests, including `expect_failure` cases; `core::alltrue()` over that empty list masks it further. The count approach behaves identically in tests and real plans.

Parsing a `"start-end"` port string without regex: `core::split("-", "1-100")` returns `["1", "100"]` and `core::split("-", "22")` returns `["22"]`. Guard with length and parse via `core::parseint(..., 10)` inside a ternary (ternary short-circuits, so parse only runs for two parts); default both bounds to `-1` otherwise so an exclusive range check (`range_start < 22 && range_end > 22`) is false with no index risk.

## Version strings (Mistakes 1, 36)

Proper SemVer: `core::semverconstraint(version, constraint)` for every comparison, never direct `>=`/`<` and never string comparison (lexicographic, unreliable for versions). Constraint syntax: `"= 4.67.0"` exact, `">= 4.0.0"`, `"< 5.0.0"`, `"~> 4.67.0"` pessimistic patch (`>= 4.67.0, < 4.68.0`), `"~> 4.0"` pessimistic minor (`>= 4.0.0, < 5.0.0`), comma-joined constraints are AND, `"!= 4.50.0"` excludes.

Non-SemVer strings (AWS `"6.x"`, ElastiCache `"5.0.6"`): match the major-version boundary with one regex instead of chained `core::startswith()` calls, which break on new prefixes. Versions `< 6.0`: `core::regex("^[1-5]\\.", version)`; `>= 2.x` and `< 10.x`: `core::regex("^[2-9]\\.", version)`. Always wrap as `core::try(core::regex(pattern, version), null) != null` — no-match and null input must not reach the condition raw. Example filter: `filter = core::try(attrs.engine_version, "") != "" && core::try(core::regex("^[1-5]\\.", core::try(attrs.engine_version, "")), null) != null`.

## Strings and JSON

- `core::contains(list, value)` is lists only, never substring matching. Use `core::startswith(string, prefix)` (full string first, prefix second — same order as Sentinel `strings.has_prefix`), `core::endswith(string, suffix)`, `core::contains_substring(string, substr)`, or the wrapped `core::regex(pattern, string)` above.
- `+` does not concatenate strings ("a number is required" operand error, Mistake 28). Build strings with `"${expr}"` interpolation, or avoid dynamic regex with `core::startswith` + `core::contains_substring`.
- JSON: `core::jsondecode(string)` parses, `core::jsonencode(value)` encodes. There is no `json::` namespace and no `json::unmarshal`. Inline IAM document: `policy_doc = core::try(core::jsondecode(core::try(attrs.policy, "{}")), {})`, `statements = core::try(local.policy_doc.Statement, [])` — but see the ternary-shape rule below when a fallback object needs the `Statement` key.

## Expression-shape rules (Mistakes 7, 27, 29, 30, 31, 34, 35, 39)

- Multi-line boolean expressions cause syntax errors; keep the whole boolean expression on one line (Mistake 7).
- Enum/allowlist checks use `core::contains(allowed_list, value)` with the list in a named local, not chained `||` comparisons; Sentinel `value in [list]` translates to `core::contains` (Mistake 35). Use a non-null `core::try` default (e.g. `"none"`) so null maps to a non-compliant value.
- Constants shared identically by two or more policy blocks (allowlists, thresholds, computed-from-constants values) go in a top-level `locals {}` referenced as `local.<name>` (Mistake 27). Keep single-type values and anything depending on `attrs.*` inside the block; top-level locals cannot access `attrs`.
- `enforcement_level` is declared exactly once per policy block, alongside `locals` and `enforce`; repeating it before each `enforce` errors "Attribute redefined". All `enforce` blocks in the block share it (Mistake 29).
- Inside a `for ... : { ... }` object comprehension, sibling keys are not in `local.*` scope (Mistake 30). Repeat the expression inline, or use two passes: compute fields in one comprehension, reference them via the iteration variable in a second.
- Ternary branches must have identical type and shape, including object keys (Mistake 31): `cond ? core::try(core::jsondecode(v), { Statement = [] }) : { Statement = [] }`, or skip the ternary and `core::try` the full expression with a shaped fallback.
- Local names are unique within a `locals {}` block, and each `resource_policy "type" "name"` pair is unique per file (Mistake 34). Add checks as more `enforce` blocks in the existing block, or use a different name label.
- When a `for...if` predicate repeats the same `core::try(rule.field, default)` more than twice, nests a loop re-accessing the outer variable, or cannot fit one line, split into two phases (Mistake 39): map items to enriched objects with each `core::try` written once as named fields (`protocol`, `from_port`, `to_port`, `has_public_ip`), then filter on those fields. The same multi-stage locals style (filter to relevant, filter to violations, check compliance) is the general readability pattern: intermediate lists are inspectable, reusable, and support better error messages.
- Multiple `enforce` blocks in one `resource_policy` report all failures in encounter order, not just the first; do not split checks on one resource type across multiple `resource_policy` blocks (SKILL.md Output Structure Rule 1).
