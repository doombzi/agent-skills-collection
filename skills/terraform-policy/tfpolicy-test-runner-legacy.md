# tfpolicy-test runner behavior and legacy versions

Detail for [`references/tfpolicy-test.md`](references/tfpolicy-test.md). Open for CI wiring, pre-0.3.0 caveats, or the full `core::range()` workaround. Current-version rules live in the main reference.

## CI usage

```bash
tfpolicy validate --policies=./policies
tfpolicy test --policies=./policies --tests=./tests
if [ $? -eq 0 ]; then echo "Passed"; else echo "Failed"; exit 1; fi
```

## Pre-0.3.0 schema-verification caveat (superseded on 0.3.0+)

Before 0.3.0, `tfpolicy validate --policies=...` acquired provider schemas and validated resource types against `policy.required_providers`, but `tfpolicy test` could still emit `Warning: Resource types not verified against provider schemas` even after a successful validate. That warning was a test-runner limitation, not necessarily a policy failure — mocks executed structurally without enforced resource-type verification — and it could produce a non-zero exit code even when every case showed `pass`. On those versions, never rely on `tfpolicy test` alone to catch misspelled or unknown resource types; run `tfpolicy validate` separately. On 0.3.0+ this is replaced by schema preflight in `tfpolicy test` itself (see main reference).

Also pre-0.3.0: meta-only `resource {}` fixtures were accepted but silently did nothing.

## `core::range()` workaround code

See `verified-syntax.md` Mistake 23 for the full pattern.

```hcl
# Wrong in policytest: range is [] because bounds are dynamic
locals {
  ports_in_range = core::range(core::try(attrs.from_port, 0), core::try(attrs.to_port, 0) + 1)
  all_authorized = core::alltrue([for p in local.ports_in_range : core::contains(local.authorized_ports, p)])
}

# Correct: count authorized ports inside the range; consistent in tests and real plans
locals {
  authorized_ports     = [80, 443]
  from_port            = core::try(attrs.from_port, 0)
  to_port              = core::try(attrs.to_port, 0)
  authorized_in_range  = [for p in local.authorized_ports : p if p >= local.from_port && p <= local.to_port]
  all_ports_authorized = core::length(local.authorized_in_range) == (local.to_port - local.from_port + 1)
}
```
