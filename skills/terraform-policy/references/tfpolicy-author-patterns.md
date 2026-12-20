# tfpolicy patterns

Detail for [`tfpolicy-author.md`](tfpolicy-author.md). Open when a worked pattern is needed. Optional attributes go through `core::try()` (direct `attrs.x != null` crashes when the attribute is absent), boolean expressions stay on one line, nullable `meta.version` is guarded, and cross-resource filters derived from `attrs.*` are inline. [`verified-syntax.md`](verified-syntax.md) is the source of truth on disagreement. Every `.policy.hcl` file also needs the top-level `policy { required_providers { ... } }` block from the main file.

## 1. Required attribute / value match

```hcl
resource_policy "aws_s3_bucket" "require_encryption" {
  enforce {
    condition     = core::try(attrs.server_side_encryption_configuration, null) != null
    error_message = "S3 buckets must have encryption configured"
  }
}

resource_policy "aws_ebs_volume" "encryption" {
  locals { encrypted_raw = core::try(attrs.encrypted, null) }
  enforce {
    condition     = local.encrypted_raw == true
    error_message = "EBS volumes must be encrypted"
  }
}
```

## 2. Allowlist

```hcl
resource_policy "aws_instance" "instance_type" {
  locals {
    allowed_types = ["t3.micro", "t3.small", "t3.medium"]
    is_allowed    = core::contains(local.allowed_types, core::try(attrs.instance_type, ""))
  }
  enforce {
    condition     = local.is_allowed
    error_message = "Instance type ${core::try(attrs.instance_type, "")} not allowed. Use: ${core::join(", ", local.allowed_types)}"
  }
}
```

Operator-tunable allowlists belong in an `input` block instead of `locals` (main file).

## 3. Required tags

```hcl
resource_policy "*" "required_tags" {
  locals {
    tags_raw     = core::try(attrs.tags, null)
    tags         = local.tags_raw != null ? local.tags_raw : {}
    required     = ["Environment", "Owner", "CostCenter"]
    missing_tags = [for tag in local.required : tag if !core::contains(core::keys(local.tags), tag)]
  }
  enforce {
    condition     = core::length(local.missing_tags) == 0
    error_message = "Resources are missing required tags: ${core::join(", ", local.required)}"
  }
}
```

Wildcard targets are not schema-validated, so `core::try()` on `attrs.tags` is essential — not every resource type has tags.

## 4. Module source restriction

Exact allowlist with `core::contains()` (full-string only); namespace/prefix with `core::startswith()` or `core::regex()` (throws on no match — wrap in `core::try()`).

```hcl
module_policy "*" "approved_sources" {
  filter = meta.source != null
  locals {
    approved_sources = ["app.terraform.io/myorg/vpc/aws", "app.terraform.io/myorg/database/aws", "registry.terraform.io/hashicorp/vpc"]
    is_approved      = core::contains(local.approved_sources, meta.source)
    is_approved_ns   = core::try(core::regex("^app\\.terraform\\.io/myorg/", meta.source), null) != null
  }
  enforce {
    condition     = local.is_approved
    error_message = "Module source not approved: ${meta.source}. Must be one of the explicitly allowed modules."
  }
}
```

Enforce `local.is_approved_ns` instead of `local.is_approved` for namespace matching. Target a specific module by full source (`module_policy "app.terraform.io/myorg/vpc/aws"`); `"vpc"` substring targeting does not match. Module inputs (`attrs.*`) are not accessible; `meta.source` and `meta.version` are. Guard nullable `meta.version` (0.5.0+) before `core::semverconstraint` or interpolation:

```hcl
module_policy "app.terraform.io/myorg/vpc/aws" "vpc_version" {
  locals { meets_minimum = meta.version != null ? core::semverconstraint(meta.version, ">= 1.0.0") : false }
  enforce {
    condition     = local.meets_minimum
    error_message = "VPC module must be >= 1.0.0, got ${meta.version != null ? meta.version : "no version"}"
  }
}
```

## 5. Provider version and configuration

```hcl
provider_policy "aws" "version_range" {
  locals {
    min_version = "4.0.0"
    max_version = "5.0.0"
    version_ok  = meta.version != null ? core::try(core::semverconstraint(meta.version, ">= ${local.min_version}, < ${local.max_version}"), false) : false
  }
  enforce {
    condition     = local.version_ok
    error_message = "AWS provider version ${meta.version != null ? meta.version : "unknown"} outside allowed range: >= ${local.min_version}, < ${local.max_version}"
  }
}

provider_policy "aws" "approved_regions" {
  locals {
    aws_region      = core::try(attrs.region, "")
    allowed_regions = ["us-east-1", "us-west-2", "eu-west-1"]
  }
  enforce {
    condition     = core::contains(local.allowed_regions, local.aws_region)
    error_message = "AWS provider must use approved region. Got: ${local.aws_region}"
  }
}
```

Provider blocks are lists: `attrs.default_tags[0].tags`, `attrs.assume_role[0].role_arn`, `attrs.endpoints[0].s3`. Guard with length before `[0]`:

```hcl
provider_policy "aws" "enforce_default_tags" {
  locals {
    default_tags     = core::try(attrs.default_tags, [])
    has_default_tags = core::length(local.default_tags) > 0
    tags             = local.has_default_tags ? core::try(local.default_tags[0].tags, {}) : {}
    required_tags    = ["Environment", "Owner", "CostCenter"]
    missing_required = [for tag in local.required_tags : tag if !core::contains(core::keys(local.tags), tag)]
  }
  enforce {
    condition     = local.has_default_tags
    error_message = "AWS provider must configure default_tags block"
  }
  enforce {
    condition     = core::length(local.missing_required) == 0
    error_message = "AWS provider default_tags must include: ${core::join(", ", local.required_tags)}"
  }
}

provider_policy "aws" "no_hardcoded_credentials" {
  locals {
    has_access_key = core::try(attrs.access_key, null) != null
    has_secret_key = core::try(attrs.secret_key, null) != null
  }
  enforce {
    condition     = !local.has_access_key && !local.has_secret_key
    error_message = "AWS provider must NOT use hardcoded credentials (access_key/secret_key). Use environment variables or IAM roles instead."
  }
}
```

Semver constraints: `=`, `!=`, `>`, `>=`, `<`, `<=`, `~> 4.67.0` (>= 4.67.0, < 4.68.0), `~> 4.0` (>= 4.0.0, < 5.0.0). Comma is AND (`">= 4.0.0, < 5.0.0"`, `">= 4.0.0, != 4.50.0"`); `||` between two `core::semverconstraint` calls is OR. Allowlist (guard `meta.version` for null first): `[for v in local.allowed_versions : core::try(core::semverconstraint(meta.version, "= ${v}"), false)]`, pass if any is true. Never put `core::semverconstraint` in a `filter` — see the main file.

## 6. Conditional enforcement

```hcl
resource_policy "aws_s3_bucket" "conditional_encryption" {
  locals {
    tags_raw       = core::try(attrs.tags, null)
    tags           = local.tags_raw != null ? local.tags_raw : {}
    is_production  = core::try(local.tags["Environment"], "") == "production"
    has_encryption = core::try(attrs.server_side_encryption_configuration, null) != null
  }
  enforce {
    condition     = !local.is_production || local.has_encryption
    error_message = "Production S3 buckets must have encryption enabled"
  }
}
```

## 7. Multiple checks, detailed errors

```hcl
resource_policy "aws_security_group" "security_checks" {
  locals {
    ingress_raw       = core::try(attrs.ingress, null)
    ingress           = local.ingress_raw != null ? local.ingress_raw : []
    ssh_from_internet = [for rule in local.ingress : rule if core::try(rule.from_port, 0) == 22 && core::contains(core::try(rule.cidr_blocks, []), "0.0.0.0/0")]
    description       = core::try(attrs.description, "")
  }
  enforce {
    condition     = core::length(local.ssh_from_internet) == 0
    error_message = "Security groups must not allow SSH from the internet (0.0.0.0/0)"
  }
  enforce {
    condition     = core::length(local.description) > 0
    error_message = "Security groups must have a description"
  }
}
```

On 0.3.0+, `core::anytrue([for rule in local.ingress : core::try(rule.from_port, 0) == 22 && core::contains(core::try(rule.cidr_blocks, []), "0.0.0.0/0")])` is equivalent; below 0.3.0 use the filtered count. Cover the whole family where relevant: `aws_security_group`, `aws_security_group_rule`, `aws_vpc_security_group_ingress_rule`, `aws_default_security_group`.

## 8. Cross-resource: S3 encryption companion

`aws_s3_bucket_server_side_encryption_configuration` is a dependent child; the filter derives from `attrs.id`, so the lookup is inline (top-level cache is the Mistake 13 anti-pattern). `rule` and `apply_server_side_encryption_by_default` are sets — convert to lists before indexing.

```hcl
# NOTE: This policy contains a cross-resource reference that will not resolve
# during plan time, but the policy will run successfully during apply time.
resource_policy "aws_s3_bucket" "require_encryption_config" {
  locals {
    sse_configs     = core::getresources("aws_s3_bucket_server_side_encryption_configuration", { bucket = attrs.id })
    has_sse_config  = core::length(local.sse_configs) > 0
    sse_rules       = local.has_sse_config ? core::try([for r in local.sse_configs[0].rule : r], []) : []
    has_sse_rule    = core::length(local.sse_rules) > 0
    sse_apply_block = local.has_sse_rule ? core::try([for a in local.sse_rules[0].apply_server_side_encryption_by_default : a], []) : []
    has_apply_block = core::length(local.sse_apply_block) > 0
    sse_algorithm   = local.has_apply_block ? core::try(local.sse_apply_block[0].sse_algorithm, "") : ""
  }
  enforcement_level = "advisory"
  enforce {
    condition     = local.has_sse_config
    error_message = "S3 bucket must have an aws_s3_bucket_server_side_encryption_configuration resource."
  }
  enforce {
    condition     = local.sse_algorithm == "aws:kms"
    error_message = "S3 bucket encryption must use aws:kms (found: ${local.sse_algorithm != "" ? local.sse_algorithm : "(none configured)"})"
  }
}
```

## 9. Resource count limit

The one plan-level aggregation that is the rule itself. Every resource of the type fails when the count is exceeded; the top-level call runs once.

```hcl
locals {
  all_nat_gateways  = core::getresources("aws_nat_gateway", {})
  nat_gateway_count = core::length(local.all_nat_gateways)
  max_allowed       = 3
}

resource_policy "aws_nat_gateway" "limit_count" {
  enforce {
    condition     = local.nat_gateway_count <= local.max_allowed
    error_message = "Maximum ${local.max_allowed} NAT gateways allowed (found: ${local.nat_gateway_count})"
  }
}
```

## 10. Cross-resource attribute match

```hcl
# NOTE: This policy contains a cross-resource reference that will not resolve
# during plan time, but the policy will run successfully during apply time.
resource_policy "aws_subnet" "vpc_tag_match" {
  filter = core::try(attrs.vpc_id, null) != null
  locals {
    matching_vpcs  = core::getresources("aws_vpc", { id = attrs.vpc_id })
    vpc            = core::length(local.matching_vpcs) > 0 ? local.matching_vpcs[0] : null
    vpc_env_tag    = local.vpc != null ? core::try(local.vpc.tags["Environment"], "") : ""
    subnet_env_tag = core::try(attrs.tags["Environment"], "")
  }
  enforce {
    condition     = local.vpc_env_tag == local.subnet_env_tag
    error_message = "Subnet Environment tag (${local.subnet_env_tag}) must match VPC Environment tag (${local.vpc_env_tag})"
  }
}
```

Returned resources expose attributes at the top level (`role.name`), never `.attrs.name`.

## 11. Sentinel conversions: DMS SSL (Perfect), Elasticsearch HTTPS (Good)

```hcl
resource_policy "aws_dms_endpoint" "require_ssl_mode" {
  locals {
    ssl_mode        = core::try(attrs.ssl_mode, "")
    valid_ssl_modes = ["require", "verify-ca", "verify-full"]
  }
  enforce {
    condition     = core::contains(local.valid_ssl_modes, local.ssl_mode)
    error_message = "DMS endpoints must set ssl_mode to one of: require, verify-ca, verify-full"
  }
}
```

Perfect because: single type, direct planned-attribute check, no cross-resource or reference metadata, `collection.reject()` becomes one condition. Source: HashiCorp PCI DSS `dms-endpoints-should-use-ssl.sentinel`.

```hcl
resource_policy "aws_elasticsearch_domain" "https_required" {
  locals {
    endpoint_options         = core::try(attrs.domain_endpoint_options, [])
    endpoint_options_present = core::length(local.endpoint_options) > 0
    enforce_https            = local.endpoint_options_present ? core::try(local.endpoint_options[0].enforce_https, false) : false
    tls_security_policy      = local.endpoint_options_present ? core::try(local.endpoint_options[0].tls_security_policy, "") : ""
  }
  enforce {
    condition     = local.endpoint_options_present
    error_message = "Elasticsearch domains must define domain_endpoint_options"
  }
  enforce {
    condition     = local.enforce_https == true
    error_message = "Elasticsearch domains must set domain_endpoint_options.enforce_https = true"
  }
  enforce {
    condition     = local.tls_security_policy == "Policy-Min-TLS-1-2-PFS-2023-10"
    error_message = "Elasticsearch domains must use tls_security_policy 'Policy-Min-TLS-1-2-PFS-2023-10'"
  }
}
```

Good, not Perfect: Sentinel helper functions and nested map lookups become direct block access with `core::try()`; intent preserved, structure idiomatic rather than one-to-one. Source: PCI DSS `elasticsearch-https-required.sentinel`.

## 12. EventBridge bus must have attached policy

Anchor on the parent bus and look the child up inline by `attrs.name`. Do not fetch all `aws_cloudwatch_event_bus_policy` at top level and build a name map — filtering a top-level `{}` result by `attrs.*` is the prohibited Mistake 13 anti-pattern, however tidy it looks. `event_bus_name` is `(Optional)` in the schema (defaults to the default bus) but is still the linking attribute.

```hcl
# NOTE: This policy contains a cross-resource reference that will not resolve
# during plan time, but the policy will run successfully during apply time.
resource_policy "aws_cloudwatch_event_bus" "require_attached_policy" {
  locals {
    attached_policies  = core::getresources("aws_cloudwatch_event_bus_policy", { event_bus_name = attrs.name })
    has_attached_policy = core::length(local.attached_policies) > 0
  }
  enforce {
    condition     = local.has_attached_policy
    error_message = "EventBridge buses must have a matching aws_cloudwatch_event_bus_policy resource"
  }
}
```

Quality: Good as an apply-time value lookup. It is not reference metadata — matching is by resolved `event_bus_name`, so a policy attached through an unresolved reference on first creation resolves at apply, not plan. Source: PCI DSS `eventbridge-custom-event-bus-should-have-attached-policy.sentinel`.

## 13. S3 versioning — presence vs existing-resource check

"Ensure all S3 buckets have versioning enabled" is a presence goal, so anchor on `aws_s3_bucket` and look the companion up; a standalone `aws_s3_bucket_versioning` block plus `filter = attrs.versioning != null` on the bucket silently passes buckets with neither. Status values: inline `attrs.versioning[0].enabled == true`; companion `attrs.versioning_configuration[0].status == "Enabled"`. Versioning links by bucket name (`v.bucket == attrs.bucket`), so it is the plan-time top-level pattern in the main file's companion table; when in doubt, verify the linking attribute in the provider docs before choosing inline vs top-level.
