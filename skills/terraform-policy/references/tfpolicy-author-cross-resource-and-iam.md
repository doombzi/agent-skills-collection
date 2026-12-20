# Cross-resource and IAM detail

Detail for [`tfpolicy-author.md`](tfpolicy-author.md). Open for companion-presence exceptions, bucket-policy content checks, full IAM blocks, and output-structure examples. [`verified-syntax.md`](verified-syntax.md) is the source of truth on disagreement.

## Companion-absence exception: top-level collect-then-filter

When a companion must exist **and** carry a qualifying attribute, an inline filter false-negatives: absent companion or mismatched linking key returns `[]`, so `!has_companion || check_attr == "VALUE"` wrongly passes. Collect globally instead:

```hcl
locals {
  all_companions        = core::getresources("aws_companion_resource", {})
  qualifying_companions = [for c in local.all_companions : c if core::try(c.qualifying_attr, null) != null && core::try(c.qualifying_attr, "") != ""]
  companion_names       = [for c in local.qualifying_companions : core::try(c.linking_attr, "")]
  has_qualifying        = core::length(local.qualifying_companions) > 0
}

resource_policy "aws_parent_resource" "example" {
  filter = local.has_qualifying
  locals {
    parent_name  = core::try(attrs.name, "")
    is_linked    = core::length([for n in local.companion_names : n if n == local.parent_name]) > 0
    is_compliant = local.is_linked && core::try(attrs.check_attr, "") == "EXPECTED"
  }
  enforce {
    condition     = local.is_compliant
    error_message = "..."
  }
}
```

Outcomes: companion absent, or present without the qualifying attribute → `has_qualifying = false` → parent skipped. Wrong `linking_attr` → `is_linked = false` → violation. Correct link and `check_attr` → pass.

Filter scope: `filter = local.has_qualifying` matches a Sentinel that returns early when no qualifying companions exist. If Sentinel still evaluates parents when only non-qualifying companions exist (e.g. only ALB/NLB attachments), use `filter = core::length(local.all_companions) > 0`; unlinked parents then fail `is_linked && check_attr == VALUE` as intended.

Polarity is mandatory: positive `is_linked && check_attr == VALUE`. The negative `!is_linked || check_attr == VALUE` passes every unlinked parent — the opposite of the enforcement.

This is the one sanctioned top-level `{}` + membership pattern. It does not license fetching all children at top level and filtering by `attrs.*` as a general substitute for the inline filter (Mistake 13 in `verified-syntax.md`).

## S3 public access block (apply-time inline)

```hcl
# NOTE: This policy contains a cross-resource reference that will not resolve during plan time,
# but the policy will run successfully during apply time.
resource_policy "aws_s3_bucket" "s3_block_public_access" {
  locals {
    public_access_block     = core::getresources("aws_s3_bucket_public_access_block", { bucket = attrs.id })
    block_public_acls       = core::try(local.public_access_block[0].block_public_acls, false)
    block_public_policy     = core::try(local.public_access_block[0].block_public_policy, false)
    ignore_public_acls      = core::try(local.public_access_block[0].ignore_public_acls, false)
    restrict_public_buckets = core::try(local.public_access_block[0].restrict_public_buckets, false)
  }
  enforce {
    condition     = local.block_public_acls && local.block_public_policy && local.ignore_public_acls && local.restrict_public_buckets
    error_message = "S3 bucket does not have all public access block settings enabled."
  }
}
```

S3 children link on `attrs.id`, not `attrs.bucket`: the provider stores the bucket's `.id` in the child's `bucket` argument. Same for `aws_s3_bucket_acl`, `aws_s3_bucket_server_side_encryption_configuration`, `aws_s3_bucket_policy`.

## Bucket policy content check

Content alternative to a reference-metadata check. Label Simplify; the `# NOTE:` records that the outcome is similar, not identical.

```hcl
# NOTE: This policy contains a cross-resource reference that will not resolve during plan time,
# but the policy will run successfully during apply time.
resource_policy "aws_s3_bucket" "no_public_read_policy" {
  locals {
    bucket_policy       = core::getresources("aws_s3_bucket_policy", { bucket = attrs.id })
    policy_doc          = core::try(core::jsondecode(core::try(local.bucket_policy[0].policy, "{}")), { Statement = [] })
    statements_enriched = [for s in core::try(local.policy_doc.Statement, []) : { effect = core::lower(core::try(s.Effect, "Allow")), action = core::try(s.Action, []), principal_str = core::try(s.Principal, ""), principal_aws = core::try(core::try(s.Principal, {}).AWS, "") }]
    public_read_stmts   = [for s in local.statements_enriched : s if s.effect == "allow" && (core::contains(s.action, "s3:GetObject") || core::contains(s.action, "s3:*") || core::contains(s.action, "*")) && (s.principal_str == "*" || s.principal_aws == "*")]
  }
  enforce {
    condition     = core::length(local.public_read_stmts) == 0
    error_message = "S3 bucket policy must not grant public read access (Principal: * with s3:GetObject or s3:*)."
  }
}
```

## IAM content enforcement — all four types

Repeat this block for `aws_iam_policy` (standalone managed) and the inline `aws_iam_role_policy`, `aws_iam_user_policy`, `aws_iam_group_policy`, adjusting only the type and message noun. Locals are block-scoped, so each block is self-contained. Checking only `aws_iam_policy` is bypassed via an inline role/user/group policy.

```hcl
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
# aws_iam_role_policy  -> "IAM role inline policies must not grant ..."
# aws_iam_user_policy  -> "IAM user inline policies must not grant ..."
# aws_iam_group_policy -> "IAM group inline policies must not grant ..."
```

`aws_iam_policy_document`: as a Terraform `data` block there is no `data_policy` (Mistake 31) — enforce on the four consuming types above. As a `resource` in `.policytest.hcl` mocks, or when Sentinel reads it via `tfstate/v2`, `resource_policy "aws_iam_policy_document"` is correct and targets lowercase `statement`/`actions`. Decide from the Sentinel `import`: `tfstate/v2` reading the document → document policy; reading the consuming resource → the four types.

## Output structure examples

One block per resource type; combine checks with separate locals and multiple `enforce` blocks:

```hcl
resource_policy "aws_ecs_task_definition" "secure_networking" {
  filter = core::try(attrs.network_mode, "") == "host"
  locals {
    containers     = core::try(core::jsondecode(attrs.container_definitions), [])
    non_privileged = [for c in local.containers : c if core::try(c.privileged, false) != true]
    insecure_user  = [for c in local.containers : c if core::try(c.user, "") == "" || core::try(c.user, "") == "root"]
  }
  enforcement_level = "advisory"
  enforce {
    condition     = core::length(local.non_privileged) == core::length(local.containers)
    error_message = "ECS task definition containers must not run as privileged."
  }
  enforce {
    condition     = core::length(local.insecure_user) == 0
    error_message = "ECS task definition containers must define a non-root user."
  }
}
```

Never split that into `check_privileged` + `check_user` blocks. A non-convertible check is a `# LIMITATION:` comment inside the existing block, not a same-type stub; a stub (`condition = true`, `info_message`) is only for a policy with no convertible checks at all.

Per-resource, never plan-aggregated: each `aws_cloudtrail` is judged on its own `local.is_compliant`. The wrong shape collects `all_trails = core::getresources("aws_cloudtrail", {})`, computes `any_compliant`, and enforces that in every trail's block — one compliant trail passes all. The deliberate exception is a count limit (Pattern 9 in the patterns file), where the global count is the rule itself.
