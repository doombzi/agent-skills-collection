# tfpolicy-test cross-resource patterns

Detail for [`references/tfpolicy-test.md`](references/tfpolicy-test.md). Open when a policy uses `core::getresources()`: companion mocks, file isolation, the S3 encryption pattern, and common skip/`expect_failure` mistakes. [`references/verified-syntax.md`](references/verified-syntax.md) wins on conflict.

## File isolation for no-match scenarios

The compliant-defaults scenario and the no-defaults scenario must be separate files, or the second silently matches the first's companion:

```hcl
# File 1: test-with-compliant-defaults.policytest.hcl
resource "aws_ec2_instance_metadata_defaults" "compliant_defaults" {
  skip  = true
  attrs = { http_tokens = "required" }
}
resource "aws_instance" "pass_with_defaults" {
  attrs = { instance_type = "t3.micro" }
}

# File 2: test-no-defaults.policytest.hcl — no defaults resource defined,
# so core::getresources() returns [] and the failure is real.
resource "aws_instance" "fail_no_defaults" {
  expect_failure = true
  attrs = { instance_type = "t3.micro" }
}
```

## S3 encryption companion pattern

Evaluate the resource that must exist (the bucket); look up the optional companion (encryption config) inline:

```hcl
resource_policy "aws_s3_bucket" "require_encryption" {
  locals {
    matching_configs = core::getresources(
      "aws_s3_bucket_server_side_encryption_configuration", { bucket = attrs.bucket })
  }
  enforce {
    condition     = core::try(local.matching_configs[0], null) != null
    error_message = "Bucket must have encryption config"
  }
}
```

```hcl
resource "aws_s3_bucket" "test" {          # evaluated: no skip
  attrs = { bucket = "test" }
}
resource "aws_s3_bucket_server_side_encryption_configuration" "config" {
  skip  = true                             # looked up, not evaluated
  attrs = { bucket = "test", rule = [{ /* ... */ }] } # rule is a list
}
```

In real configs the child usually references the parent `id`, so filter on `attrs.id` when that is what examples assign, and mock the companion's `bucket` with that same value.

## Two-check pattern: customer-managed KMS

Checking only the algorithm passes SSE-KMS with the AWS-managed `aws/s3` key; checking only the key ID passes AES256. Require both:

```hcl
locals {
  sse_algorithm = core::try(attrs.encryption[0].sse_algorithm, "")
  kms_key_id    = core::try(attrs.encryption[0].kms_master_key_id, "")
}
enforce {
  condition     = local.sse_algorithm == "aws:kms" && local.kms_key_id != ""
  error_message = "Must use customer-managed KMS. Found algorithm: '${local.sse_algorithm}', key specified: ${local.kms_key_id != ""}"
}
```

## Common mistakes

Wrong resource carries `skip`/`expect_failure` — match the policy's evaluation target:

```hcl
# Wrong: policy evaluates buckets, test skips them and expects failure on the config
resource "aws_s3_bucket" "test" { skip = true }
resource "aws_s3_bucket_server_side_encryption_configuration" "config" { expect_failure = true }

# Correct
resource "aws_s3_bucket" "test" { expect_failure = true }
resource "aws_s3_bucket_server_side_encryption_configuration" "config" { skip = true }
```

Objects instead of lists: `rule = { key = "value" }` is wrong; blocks are `rule = [{ key = "value" }]`.

## Observed size limit (two-policy approach)

With two policies (one for buckets, one for encryption configs), test files were observed failing at 5+ buckets. Workarounds: a single-policy lookup approach (6+ buckets in one file, no limit observed), or split across files at max 4 buckets each. Treat as an observed anecdote for that shape, not a general runner limit.
