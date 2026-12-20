<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Infrastructure-as-Code Security

Infrastructure-as-Code (IaC) defines cloud and container infrastructure in version-controlled configuration files, so misconfigurations deploy automatically and at scale — a critical audit surface. This reference covers Dockerfiles, Docker Compose, Kubernetes, Terraform, and Ansible secret handling. Full vulnerable/secure examples and exact detection patterns live in the detail files at the end; this file keeps the audit rules, the reasoning, and the checklist.

Detection caveat for everything below: line regexes are leads, not findings. Multiline YAML/HCL, absence checks (no `USER`, no NetworkPolicy, no flow log), and cross-resource matching (bucket ↔ public-access block, VPC ↔ flow log) need whole-file reading or a policy tool (Checkov, tfsec, Trivy, KICS).

## Dockerfile

**Non-root user.** Containers run as root (UID 0) by default; an attacker who escapes the app but stays in the container then has root, easing container escape. Create a dedicated user/group (example: UID/GID 1001, shell `/bin/false`), `COPY --chown=appuser:appgroup`, and end the final stage with `USER appuser`. Flag: no `USER` in the final stage (whole-file check — loop `grep -qE '^\s*USER\b'` per Dockerfile, then confirm it is in the final stage), or explicit `USER root` there. Instruction order against `CMD`/`ENTRYPOINT` does not matter — the last `USER` in the final stage is the image's user, so a `USER` only in a builder stage does not count (stage/`USER` listing and PCRE whole-file check in the detail file).

**Secrets in layers.** `COPY`/`ADD`/`RUN` layers persist in the image and `ARG` values persist in its history; a secret deleted in a later layer is still extractable. Never copy `.env` in, pass secrets as `ARG` (visible in `docker history`), or embed tokens in `RUN` (e.g. `curl -H "Authorization: Bearer …"`). Use BuildKit secret mounts (`RUN --mount=type=secret,id=db_password`, built with `docker buildx build --secret id=db_password,src=…`) so the secret exists only during that step, and keep `.env`, `.env.*`, `*.pem`, `*.key`, `credentials.json`, `secrets/` in `.dockerignore`. Leads: `COPY|ADD .*\.env`, `ARG (PASSWORD|SECRET|TOKEN|API_KEY|PRIVATE_KEY|CREDENTIALS)`, `RUN` with Authorization/Bearer or `NAME=` secret assignments.

**Pin base images.** Untagged means mutable `:latest` — a compromised registry or a breaking update lands silently. A version tag (`python:3.12-slim`) is better; a `sha256:` digest is immutable and preferred. Leads: `FROM` with no tag/digest, `FROM …:latest` (review registry/port and multi-stage `AS` forms by eye; the simple regex misses them).

**Prefer `COPY` over `ADD`.** `ADD` fetches remote URLs without checksum verification unless BuildKit's `ADD --checksum=sha256:…` is used (MITM) and auto-extracts tar/gzip/bzip2/xz (path traversal such as `../../etc/passwd`, zip bombs). Use `COPY` for local files; if you must download, `RUN wget … && echo "<sha256>  file" | sha256sum -c - && tar -xzf … && rm …`. Leads: `^ADD\s`, especially `^ADD\s+https?://`.

**Multi-stage builds.** A single stage ships compilers, package managers, source, dev dependencies, and build-time secrets. Build in a builder stage, copy only production artifacts (compiled `dist/`, production `node_modules` via `npm ci --omit=dev` + cache clean) into a minimal final image, and run it non-root. Also: scan images with Trivy/Grype/Snyk before deployment, and include a `HEALTHCHECK` for orchestration readiness.

## Docker Compose

**No privileged containers.** `privileged: true` disables almost all isolation: host devices, kernel modules, trivial host escape. Instead `cap_drop: [ALL]`, add back only what is needed (`NET_BIND_SERVICE` only for ports < 1024), `security_opt: [no-new-privileges:true]`, `read_only: true` with explicit `tmpfs` for writable paths. Leads: `privileged:\s*true`, `cap_add` with `SYS_ADMIN`, `SYS_PTRACE`, or `ALL`.

**No sensitive host mounts.** `/var/run/docker.sock` gives control of the Docker daemon; mounting `/` or `/etc` (also `/proc`, `/sys`, `/dev`) is host compromise. Mount named volumes or single config files read-only (`:ro`) where possible. Leads: `docker.sock`, `volumes: … /:/`, `/(etc|proc|sys|dev)[:/]`.

**Publish only what must be public.** `ports:` publishes on the host/network; `expose:` stays inside the Docker network. Never publish database/cache ports (5432, 3306, 27017, 6379 — Redis also has no auth by default) to the host. Bind published ports to `127.0.0.1` when behind a reverse proxy, segment frontend/backend networks, and set `internal: true` on backend networks. Leads: `ports:` with those numbers, port mappings with no host-IP binding.

**Resource limits.** Without them a compromised or runaway container starves the host (DoS). Set `deploy.resources.limits` (example: `cpus: "1.0"`, `memory: 512M`; reservations `0.25`/`128M`); `mem_limit`/`cpus` are the legacy Compose v2-compatible form. The top-level `version:` key in older examples is obsolete in Compose v2 but harmless.

**No plaintext secrets.** `environment:` passwords/keys in `docker-compose.yml` or a committed `.env` are visible to anyone with repo access. Use Docker secrets (`secrets:` with `external: true`, managed via `docker secret create`) or an external secret manager; keep only non-secret values in `environment:`. Leads: `environment:` lines assigning `PASSWORD|SECRET|API_KEY|TOKEN|PRIVATE_KEY`.

## Kubernetes

**Least-privilege RBAC.** Binding a service account to `cluster-admin`, or wildcard `apiGroups`/`resources`/`verbs: ["*"]`, lets any compromised workload take over the cluster. Use namespace-scoped `Role`/`RoleBinding`, narrow verbs (e.g. `get,list` on `configmaps`, restricted with `resourceNames`; `get,list,watch` on `pods`). Leads: `ClusterRoleBinding` naming `cluster-admin`, wildcard RBAC fields. Set `automountServiceAccountToken: false` unless the pod needs API access, and enforce Pod Security Admission/Standards per namespace.

**NetworkPolicy default-deny.** By default every pod can reach every pod in every namespace; the absence of NetworkPolicy is the vulnerability. Add default-deny ingress and egress per namespace (`podSelector: {}` with no rules), then allow only specific flows (example: frontend → backend TCP 8080).

**Pod security context.** No `securityContext` usually means root. Require pod-level `runAsNonRoot: true`, `runAsUser`/`runAsGroup`/`fsGroup` 1001, `seccompProfile.type: RuntimeDefault`; container-level `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` (with `emptyDir` mounts for `/tmp`, caches), `capabilities.drop: [ALL]` adding back only what's required, and never `privileged: true` or `runAsUser: 0`. Missing `runAsNonRoot` is itself a finding.

**No host namespaces.** `hostNetwork` exposes host ports/traffic/localhost services, `hostPID` enables ptrace/signals/`/proc` access to host processes, `hostIPC` shares host memory. All three must not be `true`.

**Resource requests and limits.** Without them one pod starves the node (noisy neighbour / DoS). Set both for CPU and memory on every container (example: requests `100m`/`128Mi`, limits `500m`/`256Mi`; memory over limit means OOMKilled).

**Secrets are not encrypted.** Kubernetes `Secret` data is base64, trivially decoded by anyone with etcd/API access; hardcoded `env: value:` passwords are plaintext in the manifest. Use external-secrets-operator (sync from a vault such as AWS Secrets Manager; example `refreshInterval: 1h`, `ClusterSecretStore`), sealed-secrets (encrypted, safe in Git), or a CSI secret store driver. Flagging every `kind: Secret` is a review lead, not automatically a finding.

## Terraform

**Private S3.** Public ACLs (`public-read`, `public-read-write`) and bucket policies with `Principal = "*"` are a classic breach cause. Every bucket needs `aws_s3_bucket_public_access_block` with all four blocks `true`, server-side encryption (SSE-KMS preferred, `bucket_key_enabled = true`), and versioning enabled. Missing companion resources are absence findings — check per bucket.

**Closed security groups.** Ingress from `0.0.0.0/0` or `::/0`, especially all-ports (`from_port=0, to_port=0, protocol="-1"`) or management/database ports (22, 3389, 3306, 5432, 27017, 6379), exposes services to the internet. Restrict to known CIDRs (example SSH only from bastion `10.0.0.0/24`) or source security groups (example HTTPS 443 only from the ALB group), preferably as separate `aws_security_group_rule` resources for auditability.

**Encrypt storage.** Unencrypted EBS, RDS, and S3 leave data exposed if media is compromised or decommissioned; check the effective setting, including account-level EBS-encryption defaults, rather than assuming an omitted argument means unencrypted (S3 buckets likewise get default SSE-S3, so require explicit SSE-KMS where that is the policy). Set RDS `storage_encrypted = true` with a KMS key, plus `manage_master_user_password = true`, `deletion_protection = true`, `skip_final_snapshot = false`, `multi_az = true`, `backup_retention_period = 30`, `iam_database_authentication_enabled = true`; EBS `encrypted = true` with KMS. Enable `deletion_protection` on production databases and critical resources generally. Negative-lookahead regexes for missing encryption are fragile across resources — verify by reading.

**Logging.** No CloudTrail or VPC Flow Logs means no visibility for breach detection or forensics. CloudTrail: `include_global_service_events`, `is_multi_region_trail`, and `enable_log_file_validation` all `true`, KMS-encrypted, to CloudWatch Logs, with S3 data events. Flow Logs on every VPC (`traffic_type = "ALL"`, log group retention 365 days, KMS). Matching VPCs to flow logs needs an inventory or policy tool (Checkov CKV_AWS_11, tfsec, Terrascan AC_AWS_0059), not a regex; grep for `enable_log_file_validation = false` / `is_multi_region_trail = false` as leads.

**No hardcoded credentials.** Secrets in `.tf` end up in state (often plaintext), version control, and CI logs. Provider auth via environment variables, instance profile, SSO, or `assume_role`; passwords via `sensitive = true` variables supplied by `TF_VAR_…`/uncommitted `.tfvars`, `manage_master_user_password`, or a Secrets Manager data source — never inline, including in `user_data`. Leads: `access_key = "AKIA…"`, 40-char `secret_key`, generic `password|secret|api_key|token = "…"` (4+ chars), `ghp_…` / `github_pat_…` tokens, secret names inside `user_data` heredocs. Store state in an encrypted remote backend (S3 + DynamoDB, SSE-KMS) whose bucket has versioning, logging, and access controls.

## Ansible

**`environment:` secrets reach the remote command line.** It looks safer than a password in arguments and is not: the action plugin prepends the variables to the module command, so the target runs `/bin/sh -c 'VAR=value python3 …/AnsiballZ_command.py'` and the value sits in `/proc/<pid>/cmdline`, readable by every local user unless `/proc` is mounted `hidepid`. `no_log: true` hides Ansible output, not the process table. Measured with ansible-core 2.22.0 and `connection: local`: a sentinel passed via `environment:` appeared verbatim in `ps`; via `stdin:` it did not, because module arguments travel inside the module payload. Pass secrets on standard input (`shell: {cmd: …, stdin: "{{ app_key }}", stdin_add_newline: false}` when bytes must be exact) and keep `no_log: true`.

The same applies to `community.docker.docker_container_exec`: a secret in `argv:`/`command:` (e.g. `mysql -p<password>`) stays readable through the Docker Engine API, which returns exec arguments in `ProcessConfig` (`GET /exec/<id>/json`, measured on Engine 29.9); stdin is not stored there. Use the module's `stdin:` with a command that reads it, plus `no_log: true` (the module does not mark `stdin` sensitive). `stdin:` needs `detach: false` and does not work over a TLS-secured TCP connection to the daemon — there, run the command on the Docker host or mount the secret as a file into the container.

Leads only: `rg -l '^\s*environment:' --glob '*.yml' --glob '*.yaml' .` then read every block in full; `rg -n -A12 'docker_container_exec' …` then read each `argv:`/`command:`.

## General IaC practices

Scan all IaC in CI/CD (Checkov, tfsec, Trivy, KICS); enforce guardrails with policy-as-code (OPA/Rego, Sentinel) before deployment; require pull-request review with security-focused reviewers; run drift detection for manual changes that bypass IaC; run secrets scanning (Gitleaks, TruffleHog) on every commit; apply infrastructure changes through CI/CD pipelines, not developer machines.

## Prevention checklist

- **Dockerfile:** non-root `USER` in the final stage; `.dockerignore` excludes `.env*`, `*.pem`, `*.key`, credentials, secrets; no secret `ARG` (BuildKit `--mount=type=secret`) or token-bearing `RUN`; base images pinned by tag or digest; `COPY` over `ADD` unless extraction is explicitly needed; multi-stage final image without build tools/source; image scanning; `HEALTHCHECK`.
- **Compose:** no `privileged: true`; `cap_drop: [ALL]` with minimal `cap_add`; no `docker.sock`, `/`, `/etc`, `/proc`, `/sys`, `/dev` mounts; `:ro` volumes where possible; `expose:` for internal services, `127.0.0.1` binding behind a proxy; resource limits on all services; Docker/external secrets, not plaintext `environment:`; segmented networks with `internal: true` backends; `no-new-privileges:true`; `read_only: true` + `tmpfs`.
- **Kubernetes:** `runAsNonRoot`, never `runAsUser: 0`; `readOnlyRootFilesystem: true`; `allowPrivilegeEscalation: false`; `capabilities.drop: [ALL]`; seccomp `RuntimeDefault`/`Localhost`; no `hostNetwork`/`hostPID`/`hostIPC`; no `privileged: true`; CPU/memory requests and limits everywhere; namespace `Role` over `ClusterRole` where possible; no RBAC wildcards; no `cluster-admin` for app service accounts; default-deny NetworkPolicy ingress and egress per namespace; external/sealed/CSI secrets, not plaintext `Secret`; Pod Security Admission enforced; `automountServiceAccountToken: false` unless needed.
- **Terraform:** no hardcoded `access_key`/`secret_key`/`password`/`token`; `sensitive = true` variables; env/IAM-role/secret-manager credentials; S3 public-access block (all four), SSE-KMS, versioning; no `0.0.0.0/0`/`::/0` ingress (especially 22, 3389, 3306, 5432); RDS `storage_encrypted` + KMS; EBS `encrypted = true`; CloudTrail multi-region + log validation; VPC Flow Logs everywhere; encrypted remote state (S3 + DynamoDB, SSE-KMS) with versioning/logging/access controls; no inline `user_data` secrets; `deletion_protection` on production data.
- **Ansible:** secrets via `stdin:`, never `environment:` or the command line, with `no_log: true`; same for `docker_container_exec` (`stdin:`, not `argv:`/`command:`).
- **General:** CI IaC scanning, policy-as-code, security PR review, drift detection, per-commit secrets scanning, CI/CD-only applies.

## Detail Files

- `references/iac-docker-examples.md` — full Dockerfile and Docker Compose vulnerable/secure examples and detection patterns; open with `muse.read` when auditing a Dockerfile/compose file and you need the exact example, stage/`USER` listing and PCRE whole-file check, or regex list.
- `references/iac-kubernetes-examples.md` — full Kubernetes RBAC, NetworkPolicy, pod-security, host-namespace, resource, and Secret manifests; open with `muse.read` when writing or reviewing those manifests.
- `references/iac-terraform-examples.md` — full Terraform S3, security-group, encryption, CloudTrail/flow-log, and credential examples; open with `muse.read` when auditing `.tf` files or copying a hardened resource block.
- `references/iac-ansible-examples.md` — full Ansible `environment:`/`stdin:` and `docker_container_exec` examples with the measured evidence; open with `muse.read` when a playbook passes secrets to `shell`/`command` or container exec.
