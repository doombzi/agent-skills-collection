# tfpolicy-test worked examples

Detail for [`references/tfpolicy-test.md`](references/tfpolicy-test.md). Open when writing a concrete mock: operation-aware, `inputs {}`, module/provider/data, filter, meta, or collection cases. Rules and caveats live in the main reference; [`references/verified-syntax.md`](references/verified-syntax.md) wins on conflict.

## Operation-aware mocks

Create/update, planned values only; the missing-attribute case omits `project_id` while keeping another attribute:

```hcl
# Policy: operations = ["create", "update"]
# condition = core::try(attrs.project_id, "") != ""
policytest { targets = ["workspace-require-project.policy.hcl"] }

resource "tfe_workspace" "with_project" {
  attrs = { project_id = "prj-123" }
}

resource "tfe_workspace" "missing_project" {
  expect_failure = true
  attrs          = { name = "no-project" } # project_id omitted
}
```

Update, reading both states (block version downgrades):

```hcl
policytest { targets = ["workspace-no-downgrade.policy.hcl"] }

resource "tfe_workspace" "upgrade_ok" {
  attrs       = { terraform_version = "1.10.0" }
  prior_attrs = { terraform_version = "1.9.0" }
}

resource "tfe_workspace" "downgrade_blocked" {
  expect_failure = true
  attrs          = { terraform_version = "1.5.0" }
  prior_attrs    = { terraform_version = "1.9.0" }
}
```

Delete gate, pre-change state only (`condition = core::contains(core::try(prior_attrs.tag_names, []), "delete")`):

```hcl
policytest { targets = ["workspace-deny-delete-without-tag.policy.hcl"] }

resource "tfe_workspace" "has_delete_tag" {
  prior_attrs = { tag_names = ["delete", "prod"] }
}

resource "tfe_workspace" "missing_delete_tag" {
  expect_failure = true
  prior_attrs    = { tag_names = ["prod"] }
}
```

No-op (0.4.0+; policy with `operations` omitted defaults to create/update/no-op, condition `attrs.enable_logging == true`):

```hcl
resource "aws_cloudtrail" "existing_trail" {
  meta  = { operation = "no-op" }
  attrs = { name = "existing-trail", s3_bucket_name = "my-bucket", enable_logging = true }
}

resource "aws_cloudtrail" "existing_trail_no_logging" {
  expect_failure = true
  meta           = { operation = "no-op" }
  attrs          = { name = "trail-without-logging", s3_bucket_name = "my-bucket", enable_logging = false }
}
```

## `inputs {}` overrides

Policy: `input "port" { type = number, default = 22 }`, fails ingress rules covering `input.port`. The same mock flips outcome under different inputs, hence one file per scenario:

```hcl
# File 1: default port 22 — 80-443 passes, 1-1024 fails
policytest { targets = ["test.policy.hcl"] }

resource "aws_security_group_rule" "pass_default_port" {
  attrs = { type = "ingress", from_port = 80, to_port = 443, protocol = "tcp" }
}
resource "aws_security_group_rule" "fail_default_port" {
  expect_failure = true
  attrs = { type = "ingress", from_port = 1, to_port = 1024, protocol = "tcp" }
}
```

```hcl
# File 2: custom port 90 — 80-443 now covers it and fails
policytest { targets = ["test.policy.hcl"] }
inputs { port = 90 }

resource "aws_security_group_rule" "fail_custom_port" {
  expect_failure = true
  attrs = { type = "ingress", from_port = 80, to_port = 443, protocol = "tcp" }
}
```

## Omitted attributes and `core::try()`

```hcl
resource_policy "aws_s3_bucket" "check" {
  locals { encryption = core::try(attrs.server_side_encryption_configuration, null) }
  enforce {
    condition     = local.encryption != null
    error_message = "Encryption required"
  }
}

resource "aws_s3_bucket" "no_encryption" {
  expect_failure = true
  attrs = { bucket = "my-bucket" } # encryption omitted, handled by core::try()
}

resource "aws_s3_bucket" "empty_encryption_rules" {
  expect_failure = true
  attrs = { bucket = "test-bucket", server_side_encryption_configuration = [] }
}
```

## Schema shape, collections, cross-references, skip, filter

```hcl
resource "aws_instance" "test" {
  attrs = {
    instance_type = "t2.micro"
    default_tags  = [{ tags = { Environment = "Production" } }]
  }
}

resource "aws_security_group" "multiple_rules" {
  attrs = {
    ingress = [
      { from_port = 22, to_port = 22, protocol = "tcp", cidr_blocks = ["10.0.0.0/8"] },
      { from_port = 443, to_port = 443, protocol = "tcp", cidr_blocks = ["0.0.0.0/0"] },
    ]
  }
}
```

Same-file reference:

```hcl
resource "aws_security_group" "app_sg" {
  attrs = { name = "app-security-group" }
}
resource "aws_instance" "app_server" {
  attrs = { vpc_security_group_ids = [aws_security_group.app_sg.attrs.name] }
}
```

Referenced `skip = true` resource:

```hcl
resource "aws_ebs_volume" "available_for_reference" {
  skip  = true
  attrs = { volume_id = "vol-12345" }
}
resource "aws_instance" "server" {
  attrs = { ebs_block_device = [{ volume_id = aws_ebs_volume.available_for_reference.attrs.volume_id }] }
}
```

Filtered-out resource (passes unevaluated):

```hcl
# Policy filter = attrs.bucket_prefix == "secure-"
resource "aws_s3_bucket" "filtered_out" {
  attrs = { bucket_prefix = "public-", versioning = [{ enabled = false }] }
}
```

## Meta mocks

Stack-scoped exclusion mock:

```hcl
resource "null_resource" "excluded_deployment" {
  attrs = { triggers = null }
  meta = {
    tfe_stack = {
      deployment_name  = "excluded-deployment"
      stack_name       = "payments"
      deployment_group = "nonprod"
    }
  }
}
```

## Module, provider, and data mocks

```hcl
module "registry.terraform.io/hashicorp/aws" "approved" {
  meta = { source = "registry.terraform.io/hashicorp/aws", address = "module.database", version = "1.0.0" }
}
module "registry.terraform.io/acme-corp/database" "unauthorized" {
  expect_failure = true
  meta = { source = "registry.terraform.io/acme-corp/database", address = "module.db", version = "2.0.0" }
}
```

Module policies check `meta.source` (allowlist via `core::contains`, often `filter = meta.source != null`), `meta.address`, and `meta.version` (guard null: `meta.version != null ? core::semverconstraint(meta.version, ">= 4.0.0") : false`).

```hcl
provider "aws" "official" {
  meta = { source = "registry.terraform.io/hashicorp/aws" }
}
provider "aws" "unofficial" {
  expect_failure = true
  meta = { source = "registry.terraform.io/acme-corp/aws" }
}
```

Provider patterns: official source only (`meta.source == "registry.terraform.io/hashicorp/aws"`), version constraints via `core::semverconstraint(meta.version, ">= 4.0.0, < 6.0.0")` with the null guard above, one `provider_policy` per allowed type.

Data mock:

```hcl
data "aws_ami" "ubuntu" {
  attrs = { id = "ami-12345", name = "ubuntu-20.04" }
}
# Policy: condition = attrs.ami == data.aws_ami.ubuntu.attrs.id
```

## File organization

One test file per policy file, descriptive case names (`encrypted_volume_passes`, not `test1`), passing/failing grouped with comments, complex references documented:

```
policies/
├── cis-4.1-deny-public-ssh.policy.hcl
├── cis-4.1-deny-public-ssh.policytest.hcl
├── cis-4.2-deny-public-rdp.policy.hcl
└── cis-4.2-deny-public-rdp.policytest.hcl
```
