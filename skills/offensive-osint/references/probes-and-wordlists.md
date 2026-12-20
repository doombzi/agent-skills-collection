# Probes & Wordlists

> Reference for the `offensive-osint` skill, §16 (originally part of the monolithic SKILL.md, refactored 2026-05-02). This file holds the probe lists used on almost every webapp. Longer catalogues live in the detail files listed at the end; section numbers (§16.x) are unchanged so cross-references elsewhere in the skill still resolve.

## How to use

On every alive webapp run, in order: Swagger/OpenAPI paths (§16.1), GraphQL paths + introspection (§16.2), missing-header audit (§16.4), always-on HTTP checks (§16.5), JS guess-paths (§16.9), then endpoint and internal-host extraction over every JS body (§16.10–16.11). Add SAML/SSO probes (§16.6–16.7) when the target has federated login.

Then, as the engagement narrows, open the matching detail file:

- **Ports / takeover (§16.3, §16.12):** 43-port severity table (SMB 445, Docker 2375, RDP 3389, Redis 6379, Elasticsearch 9200, MongoDB 27017 are CRITICAL; Shodan InternetDB `vulns[]` escalates a finding one tier) and 27 subdomain-takeover provider fingerprints — confirm with SubdomainX or Subzy/Subjack against a fresh fingerprint database.
- **Buckets / vendor / platform (§16.8, §16.16–16.20):** cloud-bucket permutations (listable bucket = CRITICAL `PUBLIC_CLOUD_BUCKET`, object-read only = HIGH), 24 edge-vendor fingerprint paths with KEV CVEs, cloud-native URL patterns, container/Kubernetes exposure (unauthenticated kubelet 10250 / etcd 2379 = CRITICAL), CI/CD exposure, and doc/wiki leak paths with dorks.
- **Curl one-liners (§16.13):** runnable curl for the always-on, SSO, SAML, bucket, and GraphQL probes, bulk `httpx` triage, and evidence saving with hashes. Read-only secret validators are in `secret-validators.md` (§23), not repeated here.
- **Email security (§16.14):** SPF/DMARC/DKIM/BIMI/MTA-STS/TLS-RPT/DNSSEC parsing, SaaS inference from SPF includes, MX, and DMARC `rua=` vendors, plus a PowerShell parallel. `p=none` DMARC = MEDIUM spoof-feasible; `p=reject` with strict alignment = no finding.
- **Origin discovery (§16.15):** DNS history, certificate SAN pivot, favicon-hash and JARM Shodan searches, auxiliary subdomains, and Host-header validation of a candidate origin IP.
- **WHOIS / DNS / archive / sweep (§16.21–16.24):** WHOIS/RDAP and historical pivots, TXT verification-token catalog (each token = a SaaS tenancy; `autodiscover.` in Microsoft ranges confirms M365 even behind Mimecast/Proofpoint), Wayback CDX queries including the legacy-extension pivot when `*.js` is empty, and the common-prefix subdomain sweep — passive CT enumeration misses 20–40% of high-value subdomains, so always pair it with the active prefix probe.

## Core probe lists

### 16.1 Swagger / OpenAPI discovery — 27 paths
Probe each path on every alive webapp. GET (or HEAD if rate-limited).

```
swagger.json
swagger.yaml
swagger/v1/swagger.json
swagger/v2/swagger.json
swagger-ui.html
swagger-ui/
swagger-resources
api-docs
api-docs.json
api/swagger
api/swagger.json
api/swagger-ui.html
api/v1/swagger.json
api/v2/swagger.json
api/v3/api-docs
v2/api-docs
v3/api-docs
openapi.json
openapi.yaml
openapi/v1
openapi/v3
docs
redoc
rapidoc
api/docs
api/documentation
.well-known/openapi
```

**Severity:**
- Reachable Swagger/OpenAPI spec without auth → **HIGH** `LEAKY_API_SPEC` (full endpoint enumeration leaks; often reveals undocumented internal APIs).
- Behind auth but accessible to any authenticated user → MEDIUM (still discloses internal API surface).

### 16.2 GraphQL discovery — 13 paths
```
graphql
graphiql
api/graphql
v1/graphql
v2/graphql
query
api/query
gql
altair
playground
subscriptions
graphql/console
api/v1/graphql
```

**Standard introspection POST body:**
```json
{
  "operationName": "IntrospectionQuery",
  "query": "query IntrospectionQuery { __schema { types { name kind fields { name type { name kind } } } queryType { name } mutationType { name } subscriptionType { name } } }"
}
```

**Severity:**
- Introspection returns schema without auth → **HIGH** `OPEN_GRAPHQL_API`.
- Field-suggestion enumeration possible (server returns "did you mean" for typo'd field names) → **MEDIUM** (re-derive partial schema even when introspection is disabled).
- `/graphql` accepts batched queries (`[...]` request body) → MEDIUM (rate-limit bypass surface; auth bypass via mixed batches).

UI markers (lower severity but still discoverable):
- HTML response contains `graphiql`, `playground`, `apollo studio`, `altair` → GraphiQL UI exposed (often shipped accidentally on prod).

### 16.4 Missing security headers — 6 findings
For every alive webapp, audit response headers. Each missing header below = one finding.

| Header | Severity (default) | Severity (sensitive path) | Notes |
|---|---|---|---|
| `Strict-Transport-Security` | MEDIUM | **HIGH** | Sensitive paths: `/login`, `/signin`, `/sso`, `/admin`, `/auth`. |
| `Content-Security-Policy` | MEDIUM | MEDIUM | XSS impact mitigation gone. |
| `X-Frame-Options` | LOW | LOW | Clickjacking. (CSP `frame-ancestors` is the modern replacement.) |
| `X-Content-Type-Options` | LOW | LOW | MIME-sniff XSS. |
| `Referrer-Policy` | INFO | INFO | Outbound link leakage. |
| `Permissions-Policy` | INFO | INFO | Feature-policy hardening. |

### 16.5 Always-on HTTP checks — 15 paths
Run these against every alive webapp regardless of Nuclei availability. Cheap; high signal.

| Path | Finding | Severity | Match logic |
|---|---|---|---|
| `/.git/config` | Exposed `.git` repo | **CRITICAL** | Body contains `[core]`, `[remote`, `repositoryformatversion` |
| `/.git/HEAD` | Exposed `.git/HEAD` | HIGH | Body matches `^ref:\s` |
| `/.env` | Exposed `.env` | **CRITICAL** | Multiline regex `^\s*[A-Z_][A-Z0-9_]*\s*=` |
| `/server-status` | Apache server-status | MEDIUM | Body contains `Apache Server Status` or matching title |
| `/server-info` | Apache mod_info | MEDIUM | Body contains `Apache Server Information` |
| `/.DS_Store` | Exposed `.DS_Store` | LOW | Byte signature `\x00\x00\x00\x01Bud1` |
| `/phpinfo.php` | phpinfo() leak | HIGH | Body contains `phpinfo()`, `PHP Version`, or matching title |
| `/info.php` | phpinfo() (alt path) | HIGH | Same as above |
| `/actuator/env` | Spring Boot `/actuator/env` | **CRITICAL** | Body contains `"propertySources"`, `systemProperties`, `systemEnvironment` |
| `/actuator/heapdump` | Spring Boot heapdump | **CRITICAL** | HPROF magic bytes / large binary download |
| `/_cat/indices` | Elasticsearch open | HIGH | Returns index list |
| `/script` | Jenkins script console | HIGH | Body contains `Jenkins`/`Script Console` |
| `/manager/html` | Tomcat Manager | HIGH | Body contains `Tomcat Web Application Manager` |
| `/wp-admin/install.php` | Orphaned WP install | LOW | Body contains `WordPress Installation` |
| `/.well-known/security.txt` | Disclosure policy info | INFO | Parse contact + policy fields |

Plus parse `/robots.txt` for `Disallow:` paths — those become the next-tier wordlist for that target.

### 16.6 SAML metadata — 5 paths
```
/saml/metadata
/FederationMetadata/2007-06/FederationMetadata.xml
/federationmetadata/2007-06/federationmetadata.xml
/simplesaml/saml2/idp/metadata.php
/auth/saml2/metadata
```

Reachable SAML metadata XML reveals: `EntityID`, signing certs (often pinned → cert-reuse pivot), `SingleSignOnService` URL, `NameIDFormat`. Mark as `MISCONFIG` (LOW severity unless metadata leaks internal hostnames or non-public certs, then MEDIUM).

### 16.7 SSO subdomain prefixes — 8 prefixes
Probe each against root domain + every sibling brand domain:
```
auth.{domain}
login.{domain}
sso.{domain}
idp.{domain}
iam.{domain}
identity.{domain}
accounts.{domain}
oauth.{domain}
```

Plus probe `/.well-known/openid-configuration` on every alive subdomain (regardless of prefix).

### 16.9 JS guess-paths for endpoint discovery
Probe these paths on every alive webapp (in addition to scraped `<script src=...>`):

```
/main.js
/app.js
/bundle.js
/runtime.js
/index.js
/vendor.js
/_next/static/_buildManifest.js
/_next/static/_ssgManifest.js
/static/js/main.js
/static/js/bundle.js
/assets/index.js
/static/js/main.<hash>.js                 # try hash discovery via 404 patterns
```

For every found JS, also try `<jsfile>.map` for sourcemap leaks (HIGH `INFO_DISCLOSURE`).

### 16.10 Endpoint extraction regex tiers
Three tiers, run in order on every JS body + every sourcesContent[] blob:

**Tier 1 — generic quoted paths:**
```regex
['"`](/[A-Za-z0-9_\-./{}\[\]?=&%:]+)['"`]
```
Match group: the path. High recall, lots of false positives — apply allowlist downstream.

**Tier 2 — API-ish paths (biased filter on tier 1):**
```regex
['"`](/(?:api|graphql|gql|v\d+|swagger|openapi|rest|services|internal|admin|auth|oauth|user|users|account|accounts|search|export|upload|file|files|download|webhook|hooks|callback|admin)/[A-Za-z0-9_\-./{}\[\]?=&%:]+)['"`]
```

**Tier 3 — fully-qualified URLs:**
```regex
\bhttps?://[A-Za-z0-9.\-]+\.[A-Za-z]{2,}(?::\d+)?[/A-Za-z0-9_\-./{}\[\]?=&%:#]*
```

Dedup on `(method, normalized-path-template)` where the template replaces `/123/` with `/{id}/` etc.

### 16.11 Internal-host leakage regexes
Run on every JS body + sourcesContent + APK strings + manifest:

**RFC1918:**
```regex
\b(?:10\.(?:\d{1,3}\.){2}\d{1,3}|172\.(?:1[6-9]|2\d|3[01])\.(?:\d{1,3})\.(?:\d{1,3})|192\.168\.(?:\d{1,3})\.(?:\d{1,3})|127\.(?:\d{1,3}\.){2}\d{1,3})\b
```

**Internal DNS suffixes:**
```regex
\b[A-Za-z0-9][A-Za-z0-9\-]{0,62}\.(?:internal|corp|lan|intranet|local|prod|staging|dev|qa|test)\b
```

**Kubernetes service DNS:**
```regex
\b[A-Za-z0-9\-]+\.[A-Za-z0-9\-]+\.svc(?:\.cluster\.local)?\b
```

Each match → MEDIUM `INFO_DISCLOSURE`. Aggregate per host: if many matches share the same internal subdomain, that's a recon seed for any future internal phase.

## Detail Files

- `~/workspace/custom-skills/offensive-osint/references/probes-ports-and-takeover.md` — §16.3 high-risk ports (43 services, severity + why it matters) and §16.12 subdomain-takeover fingerprints (27 providers). Open with `muse.read` when triaging Shodan/port results or checking dangling CNAMEs.
- `~/workspace/custom-skills/offensive-osint/references/probes-cloud-platform-vendor.md` — §16.8 cloud-bucket permutations and provider URL templates, §16.16 vendor product fingerprints, §16.17 cloud-native URL patterns, §16.18 container/Kubernetes exposure, §16.19 CI/CD exposure, §16.20 documentation/wiki leak paths and dorks. Open with `muse.read` for bucket enumeration or fingerprinting a perimeter/platform product.
- `~/workspace/custom-skills/offensive-osint/references/probes-curl-one-liners.md` — §16.13 copy-paste curl probes, bulk `httpx` triage, evidence saving. Open with `muse.read` when running the probes by hand.
- `~/workspace/custom-skills/offensive-osint/references/probes-email-security.md` — §16.14 SPF/DMARC/DKIM/BIMI/MTA-STS/TLS-RPT/DNSSEC audit, MX→IdP and DMARC-vendor tables, PowerShell parallel. Open with `muse.read` for spoof-feasibility or mail-tenancy inference.
- `~/workspace/custom-skills/offensive-osint/references/probes-origin-discovery.md` — §16.15 origin/CDN-bypass methods and CDN ranges/ASNs. Open with `muse.read` when the target sits behind a CDN.
- `~/workspace/custom-skills/offensive-osint/references/probes-dns-archive-subdomains.md` — §16.21 WHOIS/RDAP/historical, §16.22 DNS record and TXT-token catalog with autodiscover M365 confirmation, §16.23 Wayback CDX, §16.24 common-prefix subdomain sweep. Open with `muse.read` for domain/DNS enumeration or archive mining.
