<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attack Patterns

SSRF, mass assignment, race conditions, JSON prototype pollution, and CodeQL
`js/xss-through-dom`. This file holds the patterns, bypasses, fixes, and
detection greps; full vulnerable/secure code for each section is in the detail
files listed at the end.

## SSRF (Server-Side Request Forgery)

SSRF induces the server to make HTTP requests to an attacker-chosen domain. In
cloud environments it reaches instance metadata services, internal APIs, and
private network resources, leaking IAM credentials, API tokens, and config.

### Cloud metadata targets

- AWS IMDSv1: `http://169.254.169.254/latest/meta-data/iam/security-credentials/`
- GCP: `http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token`
- Azure: `http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01`
- DigitalOcean: `http://169.254.169.254/metadata/v1/`

**IMDSv2 is not a fix by itself.** It requires a PUT to
`http://169.254.169.254/latest/api/token` with header
`X-aws-ec2-metadata-token-ttl-seconds: 21600`, then a GET with
`X-aws-ec2-metadata-token: <token>`. If the SSRF lets the attacker control the
HTTP method and headers (e.g. `CURLOPT_CUSTOMREQUEST` / `CURLOPT_HTTPHEADER`
from input), they can run both steps.

### DNS rebinding

Validating the resolved IP and then fetching by hostname is a TOCTOU race: the
attacker's DNS answers a public IP at validation, the TTL expires, and the
actual request re-resolves to `169.254.169.254`. Fix: resolve once, validate,
then pin that IP for the connection — cURL `CURLOPT_RESOLVE` with
`host:80:<ip>` and `host:443:<ip>`, redirects off, timeout set (10s in the
example). Validate *every* A/AAAA answer, not just the IPv4 result of
`gethostbyname()`, and reject private/reserved ranges
(`filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE) === false`).

### URL validation bypasses a blocklist misses

Blocklisting `localhost`, `127.0.0.1`, `::1`, `169.254.169.254` is bypassed by:

1. Decimal IP: `http://2130706433` = `127.0.0.1`
2. Octal IP: `http://0177.0.0.1`
3. Hex IP: `http://0x7f000001`
4. IPv6 shorthand: `http://[::1]`
5. IPv6-mapped IPv4: `http://[::ffff:127.0.0.1]`
6. URL encoding: `http://%31%32%37%2e%30%2e%30%2e%31`
7. Redirects: `http://attacker.com/redirect?to=http://169.254.169.254`
8. DNS pointing internal: `attacker.com` A record → `127.0.0.1`
9. Userinfo confusion: `http://expected.com@attacker.com`
10. Null bytes: `http://expected.com%00.attacker.com`

### Safe fetching: allowlist, don't blocklist

A safe fetcher (`SafeUrlFetcher` in the detail file) enforces all of: scheme
allowlist (`https` only, also `CURLOPT_PROTOCOLS`/`CURLOPT_REDIR_PROTOCOLS` =
`CURLPROTO_HTTPS`), exact host allowlist, rejection of URL credentials
(`user:pass@host`), resolved-IP check against private/reserved ranges,
redirects off (`CURLOPT_FOLLOWLOCATION` false / max 0), TLS verification on
(`CURLOPT_SSL_VERIFYPEER` true, `CURLOPT_SSL_VERIFYHOST` 2), and a timeout.
Pair it with IP pinning above — validating DNS and then fetching by hostname
leaves the rebinding window open.

Framework patterns, same allowlist rule:

- **Symfony**: wrap the client in `NoPrivateNetworkHttpClient`; it throws
  `TransportException` when the resolved IP is private.
- **Laravel**: check `parse_url($url, PHP_URL_HOST)` against an allowed-hosts
  constant, then `Http::timeout(10)->withOptions(['allow_redirects' => false])`.
- **TYPO3**: validate scheme + host against an allowlist before
  `RequestFactory->request($url, 'GET', ['timeout' => 10, 'allow_redirects' => false])`.

### Detection

Grep for dynamic-URL sinks: `file_get_contents($`, `curl_setopt.*CURLOPT_URL`,
`fopen($…https?:`, `new \SoapClient($`, `simplexml_load_file($`, `readfile($`,
`copy($…,`, `get_headers($`, `gethostbyname($`.

## Mass Assignment

Binding user input directly to object properties or database fields lets an
attacker set fields they should not reach: `is_admin`, `role`, `price`,
account balance. Vulnerable shapes: a `foreach ($data as $key => $value)`
loop guarded only by `property_exists()`, and
`array_merge($defaults, $_POST)` where POST overrides `role`/`isAdmin`.
Fix: an explicit field allowlist (`['name', 'email']`) copied field by field.

- **Laravel**: `protected $guarded = []` makes everything fillable — dangerous.
  Prefer `protected $fillable = ['name', 'email', 'password']` (allowlist);
  `$guarded = ['id', 'is_admin', 'role']` (blocklist) is valid but less safe.
  Strongest: pass only `$request->validate([...])` output to `User::create()`.
- **Symfony**: the form type defines exactly the accepted fields
  (`->add('name', …)->add('email', …)`); fields not added cannot be submitted.
- **TYPO3 Extbase**: Fluid emits a hidden `__trustedProperties` field holding
  an HMAC-signed list of allowed form fields, verified before property
  mapping. Never `allowAllProperties()`; when dynamic mapping is needed use
  `allowProperties('name', 'email')` plus
  `skipProperties('role', 'isAdmin', 'deleted')`.

### TYPO3: the HMAC does not sign the `__identity` value (IDOR)

`__trustedProperties` signs the *names* of the form fields, not their values.
A form bound to a persisted object renders a hidden
`tx_<plugin>[booking][__identity]` field holding its uid; the property mapper
loads whatever object that uid names and applies the allowed properties to it.
Changing the value in the browser passes the HMAC check untouched, so the
trusted properties decide *which* fields may change, never *whose* object
changes. Ownership must be checked in the action, against the logged-in user:
compare the mapped object's owner uid with
`(int)$context->getPropertyFromAspect('frontend.user', 'id')`, reject `0` or a
mismatch, and **return** the redirect — since TYPO3 v12 a `redirect()` that is
not returned does not stop the action. A check in the *edit* action, which
renders the form only for the owner, does not protect the *update* action: the
attacker submits their own, validly signed form with a different uid.

### Detection

Grep: `protected $guarded = []`, `->allowAllProperties()`,
`array_merge.*$_POST` / `.*$_REQUEST`, `foreach.*$_POST.*property_exists`,
`extract($`, `->fill($request->all())`, `fromArray($_`. For the `__identity`
IDOR, list write actions (`function (update|delete|save)\w*Action\(`) and check
each for an ownership check on the mapped object.

## Race Conditions

Behavior depends on the sequence or timing of uncontrollable events: duplicate
transactions, inventory overselling, privilege escalation, file corruption.
The core shape is TOCTOU — check, gap, use — e.g. read balance, compare,
`updateBalance($balance - $amount)` while a concurrent request withdraws.

Fixes, in order of preference:

- **Atomic conditional update** (one statement, no gap):
  `UPDATE wallets SET balance = balance - :amount WHERE user_id = :userId AND balance >= :amount`
  inside a transaction; `rowCount() === 0` means insufficient funds.
- **Pessimistic locking**: `SELECT stock FROM products WHERE id = ? FOR UPDATE`
  in a transaction, then check and update before commit. Doctrine:
  `LockMode::PESSIMISTIC_WRITE` on `find()`, with `#[ORM\Version]` for
  optimistic locking.
- **Optimistic locking**: read `stock, version`; update
  `… SET stock = stock - ?, version = version + 1 WHERE id = ? AND version = ?`;
  `rowCount() === 0` means a concurrent write won — retry with fresh data
  (example: 3 attempts, `usleep(random_int(1000, 10000))` between), then throw
  a concurrency exception.
- **Filesystem**: `file_exists()` then `file_put_contents()` races; create
  atomically with `fopen($path, 'x')` (`O_EXCL`, fails if the file exists).
  For read-modify-write, open `'c+'`, `flock(LOCK_EX)`, transform, `ftruncate`,
  `rewind`, write, `fflush`, unlock, close.
- **File mutex** (single server): lock file `/tmp/mutex_<md5(name)>.lock`,
  poll `flock(LOCK_EX | LOCK_NB)` every 50ms until a deadline.
- **Redis distributed lock** (multi-server): `SET lock:<resource> <random
  16-byte hex token> NX PX <ttlMs>`; release only via a Lua compare-and-delete
  so only the token holder can unlock (simplified Redlock).

### Detection

Grep: `if.*file_exists.*file_put_contents`, SELECT without `FOR UPDATE` in a
write flow, read-then-write pairs (`getBalance.*updateBalance`),
`findBy.*->set.*->flush`, `unlink($…)`, `rename($…,$…`, `mkdir($…`.

## Prototype Pollution via JSON

Primarily a JavaScript vulnerability, but a PHP API is the vector when it
stores, forwards, or renders JSON that a JS frontend or Node.js backend later
consumes: unsanitized `__proto__`, `constructor`, or `prototype` keys pollute
`Object.prototype` downstream (e.g. `{"__proto__": {"isAdmin": true}}`).
PHP itself is unaffected.

Defenses: recursively strip those three keys from decoded JSON before storing
or forwarding; better, validate against an explicit schema/DTO so only
expected keys survive — Symfony Serializer into a DTO with only declared
properties, or Laravel `$request->validate([...])` and use only the validated
array. A strict decoder also caps size (1 MB) and nesting depth (10,
`JSON_THROW_ON_ERROR`) against DoS and requires an array/object root.

### Detection

Grep: `json_decode.*true.*$_`, `json_decode.*getContent` without validation,
`echo.*json_encode($`, `JsonResponse($data)`, `response()->json($request`,
JSON embedded in `<script>` via `json_encode`.

## CodeQL `js/xss-through-dom` Remediation

The query tracks taint from DOM sources (`element.getAttribute()`,
`document.querySelector().dataset`) to DOM sinks (`script.src`,
`element.innerHTML`) — a common finding where `data-*` attributes configure
script loading or HTML content.

**A boolean validator does not break the taint chain.** `isSafeUrl(cfgPath)`
returning true/false leaves the original tainted value flowing into
`script.src = cfgPath`, and CodeQL still alerts — correctly, since whoever
controls the attribute still reaches the sink. **Return a new constructed
value instead**: parse with `new URL(url, window.location.origin)`, check
`parsed.origin === window.location.origin`, and return `parsed.href` (or
`null`). `parsed.href` is a new string from the `URL` constructor, which
normalizes and reconstructs the value, breaking the chain.

| DOM source | DOM sink | Fix |
|-----------|----------|-----|
| `el.getAttribute('data-src')` | `script.src` | Return `new URL(...).href` |
| `el.dataset.template` | `el.innerHTML` | `textContent` or a sanitizer (DOMPurify) |
| `el.getAttribute('data-url')` | `window.location` | Return `new URL(...).href` with origin check |
| `el.getAttribute('data-path')` | `fetch(...)` | Return `new URL(...).pathname` with allowlist |

Detection grep: `getAttribute(.*).*\.src\s*=`, `…\.href\s*=`,
`…innerHTML\s*=`, `\.dataset\..*\.src\s*=`, `\.dataset\..*innerHTML\s*=`.

## Remediation Priority

| Vulnerability | Severity | CVSS | Action | Timeline |
|--------------|----------|------|--------|----------|
| SSRF to cloud metadata | Critical | 9.0–9.8 | URL allowlist, block metadata IPs | Immediate |
| Mass assignment (admin fields) | High | 7.0–8.5 | fillable/allowlist, audit form handlers | 24 hours |
| Race condition (financial) | High | 7.0–8.0 | Database locking, atomic operations | 24 hours |
| SSRF to internal services | High | 7.0–8.5 | Block private ranges, `NoPrivateNetworkHttpClient` | 48 hours |
| DOM XSS via data attributes | Medium | 4.0–6.5 | Return new sanitized values, not booleans | 1 week |
| Race condition (non-financial) | Medium | 4.0–6.5 | File locking, optimistic concurrency | 1 week |
| JSON prototype pollution | Medium | 4.0–6.0 | Sanitize keys, DTOs/validation | 1 week |
| Mass assignment (non-critical fields) | Low | 2.0–4.0 | Explicit allowlists | 2 weeks |

## Detail Files

Full vulnerable/secure code examples; open with `muse.read` when writing or
reviewing the fix for that section:

- `~/workspace/custom-skills/php-security-audit/references/modern-attacks-ssrf-examples.md` — metadata/IMDSv2 chain, DNS-rebinding vs IP-pinned fetch, bypass list, `SafeUrlFetcher`, Symfony/Laravel/TYPO3 SSRF patterns, detection greps.
- `~/workspace/custom-skills/php-security-audit/references/modern-attacks-mass-assignment-examples.md` — PHP hydration/`array_merge`, Laravel fillable/guarded/validated, Symfony forms, TYPO3 trusted properties and the `__identity` IDOR ownership check, detection greps.
- `~/workspace/custom-skills/php-security-audit/references/modern-attacks-race-condition-examples.md` — wallet atomic update, inventory pessimistic/optimistic locking, Doctrine locking, filesystem races, `FileMutex`, Redis lock, detection greps.
- `~/workspace/custom-skills/php-security-audit/references/modern-attacks-json-and-dom-examples.md` — JSON sanitizers and `SecureJsonDecoder`, Symfony DTO / Laravel validation, CodeQL boolean-vs-sanitized-value patterns, detection greps.
