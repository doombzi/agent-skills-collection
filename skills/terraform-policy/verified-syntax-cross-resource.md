# Verified Syntax Detail — Cross-Resource Lookups and Coverage

Detail for [`references/verified-syntax.md`](references/verified-syntax.md). Open when a policy uses `core::getresources()`/`core::getdatasource()`, checks a companion/child resource, or must cover a family of resource types (S3 companions, IAM, security groups, ELB). The main file wins on conflict.

## `core::getresources(type, filter_map)`

- `filter_map` is required by the signature; omitting it errors "Not enough function arguments". `{}` matches everything; `{ attr = value }` is equality matching. Never pass `{}` or `null` inside a `resource_policy`: that fetches all resources of the type once per evaluated resource (O(N) for N resources) — Mistake 13.
- Returned attributes are top-level: `resource.name`, never `resource.attrs.name`. This differs from the current resource, where `attrs.name` is correct (Mistake 15).
- Unknown filter targets: when the target attribute on a candidate is unknown at plan time (e.g. `bucket = aws_s3_bucket.x.id` for a bucket created in the same plan), equality is unknown and the engine conservatively includes that candidate. The filter is not ignored; it cannot narrow past computed candidates. First-time-create cross-references are therefore unreliable; update plans against existing infrastructure, where target attributes are known, filter correctly. Verified on terraform 1.15.0-policy20261105 / tfpolicy 0.0.2-beta20260513 / tfpolicy-plugin 0.0.2-beta20260422. For testing, use literal values (`bucket = "my-bucket"`) instead of cross-resource references (Mistake 18). Comment apply-time policies: "This policy contains a cross-resource reference that will not resolve during plan time, but the policy will run successfully during apply time."

### Pattern A — top-level cache (constant filter, no `attrs.*` secondary filter)

Only when the filter value is a known constant and no secondary filtering inside `resource_policy` uses `attrs.*`. Example: a truly account-level resource with no per-parent link.

```hcl
locals {
  account_pab = core::getresources("aws_s3_account_public_access_block", {})
}
resource_policy "aws_s3_bucket" "account_block_required" {
  locals {
    pab               = core::length(local.account_pab) > 0 ? local.account_pab[0] : null
    block_public_acls = local.pab != null ? core::try(local.pab.block_public_acls, false) : false
  }
}
```

### Pattern B — inline per-resource filter (any `attrs.*` involvement)

When the filter value comes from `attrs.*` (`attrs.id`, `attrs.name`, `attrs.arn`) or any secondary filtering inside `resource_policy` is by `attrs.*`, call `core::getresources()` inline inside `resource_policy` with the specific filter. A top-level `{}` cache plus an HCL `attrs.*` for-loop filter is the anti-pattern, and so is a top-level lookup map indexed by an `attrs.*`-derived key — both are an `attrs.*` filter in disguise.

```hcl
# Correct: filter value derives from attrs.name, so the call is inline.
resource_policy "aws_dynamodb_table" "autoscaling_required" {
  locals {
    table_resource_id = "table/${attrs.name}"
    scaling_targets   = core::getresources("aws_appautoscaling_target", { resource_id = local.table_resource_id })
  }
}
# Wrong: locals { all_targets = core::getresources("aws_appautoscaling_target", {}) }
# then [for t in local.all_targets : t if t.resource_id == "table/${attrs.name}"]
```

DynamoDB autoscaling is always Pattern B. Pre-filtering at the top level by a constant `scalable_dimension` does not make it Pattern A, because the secondary `resource_id == "table/${attrs.name}"` filter is still `attrs.*`-derived. Use the inline `resource_id` call and apply the constant `scalable_dimension` check as a plain HCL filter after the inline fetch.

```hcl
# Correct inline examples
resource_policy "aws_emr_cluster" "check" {
  locals {
    matching = core::getresources("aws_emr_security_configuration", { name = attrs.security_configuration })
  }
}
resource_policy "aws_s3_bucket" "public_access_required" {
  locals {
    public_access_block     = core::getresources("aws_s3_bucket_public_access_block", { bucket = attrs.id })
    has_pab                 = core::length(local.public_access_block) > 0
    block_public_acls       = local.has_pab ? core::try(local.public_access_block[0].block_public_acls, false) : false
    block_public_policy     = local.has_pab ? core::try(local.public_access_block[0].block_public_policy, false) : false
    ignore_public_acls      = local.has_pab ? core::try(local.public_access_block[0].ignore_public_acls, false) : false
    restrict_public_buckets = local.has_pab ? core::try(local.public_access_block[0].restrict_public_buckets, false) : false
  }
  enforce {
    condition     = local.block_public_acls && local.block_public_policy && local.ignore_public_acls && local.restrict_public_buckets
    error_message = "S3 bucket must have all public access block settings enabled."
  }
}
```

### Dependent vs independent resources

All dependent child resources use the inline pattern, never the top-level `{}` cache: `aws_s3_bucket_public_access_block`, `aws_s3_bucket_acl`, `aws_s3_bucket_logging`, `aws_s3_bucket_server_side_encryption_configuration`, `aws_s3_bucket_policy`, `aws_appautoscaling_target`, `aws_appautoscaling_policy`, and any type with a `(Required)` or `(Optional)` argument referencing a parent.

Before writing a direct child `resource_policy` or a top-level cache, check the Terraform Registry docs for the child type: `https://raw.githubusercontent.com/hashicorp/terraform-provider-aws/main/website/docs/r/{resource_name_without_aws_prefix}.html.markdown`. Look for a `(Required)` argument referencing another resource ("Bucket to which to apply the ACL", "ARN of the load balancer") and usage examples assigning `aws_parent.name.id` or `.arn`.

- Dependent child + goal is detecting a missing child: anchor on the parent, inline `core::getresources("child", { linking_attr = attrs.id })` (or `attrs.arn` if examples assign `.arn`; the linking attribute name comes from the required argument, e.g. `bucket`).
- Goal is checking the child's own properties and the child can exist independently (absence is not itself a violation): write `resource_policy "child_type"` directly.
- No linking attribute in either direction (neither type references the other's `.id`/`.arn`/`.name`): truly independent. Each type gets its own `resource_policy`. Never use `core::getresources()` inside another `resource_policy` for independent resources, and never a top-level `{}` cache to implement cross-resource fallback between them. Example of a link: `aws_emr_cluster` sets `security_configuration = aws_emr_security_configuration.x.name`. Example of none: `aws_instance` and `aws_ec2_instance_metadata_defaults` reference each other in neither direction.

Sentinel fallback between independent resources ("if A lacks X, check independent B for Y") cannot be expressed. Convert as: (1) `filter` on A to skip instances where X is absent, (2) enforce Y on B in its own block, (3) document with a `# LIMITATION:` comment. Never fetch B at the top level and use it inside A's locals, whatever the filter.

```hcl
# Correct conversion for aws_instance + aws_ec2_instance_metadata_defaults
resource_policy "aws_instance" "imdsv2" {
  filter = core::try(attrs.metadata_options, null) != null && core::try(core::length(attrs.metadata_options), 0) > 0
  locals {
    http_tokens = core::try([for m in attrs.metadata_options : m][0].http_tokens, "")
  }
  enforcement_level = "advisory"
  enforce {
    condition     = local.http_tokens == "required"
    error_message = "..."
  }
}
resource_policy "aws_ec2_instance_metadata_defaults" "imdsv2" {
  locals { http_tokens = core::try(attrs.http_tokens, "") }
  enforcement_level = "advisory"
  enforce {
    condition     = local.http_tokens == "required"
    error_message = "..."
  }
}
```

### Length guards on `core::getresources()` results (Mistake 17)

In a `condition =` expression, `core::try(list[0].attr, default)` without a length guard is acceptable; `core::try` catches the out-of-range error. In `locals` with `core::getresources()` results, always guard explicitly — `has_X = core::length(local.X) > 0`, then `local.has_X ? ... : default` for each `[0]`, guarding each nesting level. This is the established S3 child-resource pattern and keeps "no child found" explicit instead of silently swallowed by `core::try`.

```hcl
locals {
  sse_configs     = core::getresources("aws_s3_bucket_server_side_encryption_configuration", { bucket = attrs.id })
  has_sse_config  = core::length(local.sse_configs) > 0
  sse_rules       = local.has_sse_config ? core::try([for r in local.sse_configs[0].rule : r], []) : []
  has_sse_rule    = core::length(local.sse_rules) > 0
  sse_apply_block = local.has_sse_rule ? core::try([for a in local.sse_rules[0].apply_server_side_encryption_by_default : a], []) : []
  has_apply_block = core::length(local.sse_apply_block) > 0
  sse_algorithm   = local.has_apply_block ? core::try(local.sse_apply_block[0].sse_algorithm, "") : ""
}
```

## `core::getdatasource()` (Mistake 14)

Never call it inside `resource_policy`: it makes real, uncached provider API calls once per resource. Cache in top-level `locals`: `account_id = core::getdatasource("aws_caller_identity", {})`.

## Anchor on the parent, not the optional companion (Mistake 37)

If the parent can exist without the companion, anchoring on the companion lets parent resources with no companion silently pass. Anchor on the parent; a missing companion yields `false` defaults and is caught. The Sentinel source pattern does not matter, and a requirement phrased "every `aws_s3_bucket_public_access_block` must have X" must be reframed as "every `aws_s3_bucket` must have a companion with X; missing is a violation" before writing HCL.

S3 companions checked via `resource_policy "aws_s3_bucket"` with inline `{ bucket = attrs.id }`: `aws_s3_bucket_public_access_block`, `aws_s3_bucket_logging`, `aws_s3_bucket_server_side_encryption_configuration`. `aws_s3_bucket_acl` also anchors on the parent when enforcing every bucket has a compliant ACL; direct `resource_policy "aws_s3_bucket_acl"` only for checking existing ACLs' own values. Stated exception: `aws_s3_bucket_versioning` is plan-time via top-level `core::getresources` filtered by `v.bucket == attrs.bucket`.

## Resource-family coverage

Security groups — all 4 types (Mistake 20): `aws_security_group` (inline ingress/egress, `rule.cidr_blocks`), `aws_security_group_rule` (standalone, `attrs.cidr_blocks`, `attrs.type`), `aws_vpc_security_group_ingress_rule` (modern VPC API; `attrs.cidr_ipv4`/`attrs.cidr_ipv6` strings, not `cidr_blocks` lists), `aws_default_security_group` (same inline structure as `aws_security_group`).

ELB listeners — all 3 types: `aws_elb` (Classic; cross-resource via `aws_load_balancer_policy` + `aws_load_balancer_listener_policy`, listeners use `attrs.listener[*].lb_protocol`), `aws_lb_listener` and its alias `aws_alb_listener` (ALB/NLB; `ssl_policy` is a direct attribute; filter `core::contains(["HTTPS", "TLS"], core::try(attrs.protocol, ""))`, then check `core::try(attrs.ssl_policy, "")` against the allowed list).

IAM content rules — all 4 types (Mistake 38), each fully self-contained (`attrs` exists only inside a policy block, not top-level locals), same block name (e.g. `no_admin_privileges`), each parsing `attrs.policy` (JSON string) with `core::jsondecode`:

```hcl
# Repeat this block for aws_iam_policy, aws_iam_role_policy,
# aws_iam_user_policy, aws_iam_group_policy (adjust error_message).
resource_policy "aws_iam_policy" "no_admin_privileges" {
  locals {
    statements  = core::try(core::jsondecode(core::try(attrs.policy, "{}")).Statement, [])
    admin_stmts = [for s in local.statements : s if core::lower(core::try(s.Effect, "Allow")) == "allow" && core::contains(core::try(s.Action, []), "*") && core::contains(core::try(s.Resource, []), "*")]
  }
  enforce {
    condition     = core::length(local.admin_stmts) == 0
    error_message = "IAM policies must not grant full admin privileges (*:* on *)."
  }
}
```

`aws_iam_policy_document` is a data source; there is no `data_policy` block (Mistake 33). Do not write `resource_policy "aws_iam_policy_document"` for IAM content — use the four types above.
