<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security Reference (OWASP API Top 10 - 2025)

APIs expose business logic and sensitive data over HTTP. This reference gives, for
each OWASP API Security Top 10 (2025) category plus GraphQL and REST concerns, what
to detect and the fix to require. Full vulnerable/secure PHP examples for every
section are in [api-security-examples.md](api-security-examples.md) (see Detail Files).

## API1:2025 - Broken Object-Level Authorization (BOLA)

Most prevalent and impactful API vulnerability: an endpoint accepts a client-supplied
object identifier and does not verify the authenticated user may access that object.

Detect: `/api/v1/orders/{id}`-style endpoints without ownership checks; controllers
calling `find($id)` / `findOneBy(['id' => $id])` unscoped to the current user;
missing authorization middleware or voter/policy checks; sequential/predictable IDs
inviting enumeration.

Fix: scope the query itself (`findOneBy(['id' => $id, 'userId' => $user->getId()])`,
return 404 when absent), or gate with a Symfony voter (`denyAccessUnlessGranted('VIEW',
$order)`, voter allows VIEW/EDIT/DELETE only when `owner === user`) or a Laravel policy
(`$user->id === $order->user_id`, `$this->authorize('view', $order)`). Strongest:
a scoped repository that always filters by the current user (and throws if
unauthenticated), so no endpoint can forget the check.

## API2:2025 - Broken Authentication

APIs rely on tokens (JWT, API keys, OAuth2 bearer) rather than session cookies.
Weaknesses: missing expiration, weak generation, insecure storage, poor validation.

Detect: API keys in URL query parameters (they land in server/proxy logs, browser
history, referer headers — send `Authorization: Bearer …` instead); missing or
excessively long JWT `exp`; weak JWT secrets or the `none` algorithm; keys that never
expire and cannot be rotated; no brute-force protection on auth endpoints; tokens not
validated on every request.

Fix: short-lived access tokens (example: 900 s / 15 min; refresh 604800 s / 7 days)
with `iss`, `sub`, `iat`, `nbf`, `exp`, and a unique `jti` (`bin2hex(random_bytes(16))`)
for revocation; secret at least 256 bits from a secure random source; pin the
algorithm when decoding — firebase/php-jwt ≥6.0 does this via `new Key($secret,
'HS256')`, so `alg:none` forgery is not possible there, but older libraries or a plain
string key do not enforce it. Generate API keys with `bin2hex(random_bytes(32))`
(never `md5(uniqid())` or `base64_encode($userId . ':' . time())`) and store only
`hash('sha256', $apiKey)`.

## API3:2025 - Broken Object Property Level Authorization

Combines mass assignment (accepting all request-body fields) and excessive data
exposure (returning more than the client needs). Accept only known allowed fields;
return only fields the client is authorized to see.

Mass assignment — detect: looping request fields into setters (attacker sends
`{"role": "admin", "is_verified": true}`); Laravel models with no `$fillable`/`$guarded`
fed `User::create($request->all())` (`is_admin: true`). Fix: explicit allowlist
(e.g. `name`, `email`, `bio`) applied field by field, or Laravel
`protected $fillable = ['name', 'email', 'bio']` — `role`, `is_admin`,
`email_verified_at` never fillable.

Excessive exposure — detect: returning the whole model (`$user->toArray()` leaks
`password_hash`, `internal_notes`, `ssn`). Fix: a DTO exposing only intended fields
(e.g. readonly `id`, `name`, `email`, `createdAt` built `fromEntity()`), or Symfony
serialization groups (`user:read` vs `user:admin`; `internalNotes` admin-only;
`passwordHash` in no group, never serialized).

## API4:2025 - Unrestricted Resource Consumption

No limits on request rate, payload size, pagination, or query complexity allow
denial of service and resource exhaustion: large payloads, massive result sets,
request floods.

Detect: no rate-limiting middleware; pagination without a maximum page size
(`?limit=1000000` dumps the database); no request-body size limits; no GraphQL
depth/complexity limits; expensive operations (search, export, report generation)
unthrottled.

Fix: clamp pagination (example max 100, default 20, page ≥ 1; return
`data` plus `meta` page/limit/total/pages). Rate-limit per authenticated user ID,
falling back to IP; on excess return 429 with `Retry-After` and send
`X-RateLimit-Limit` / `X-RateLimit-Remaining` (example middleware: 60 per 60 s).
Symfony RateLimiter examples: fixed window 100/min for the API, sliding window
1000/hour for search (smoother distribution).

## API5:2025 - Broken Function-Level Authorization

Administrative or privileged endpoints reachable by regular users. APIs expose more
surface than web UIs: admin routes exist even where no UI element links to them.

Detect: `/api/admin/users` without an admin role check; per-method requirements not
enforced (GET fine, DELETE must be restricted — a combined GET/PUT/DELETE handler
with no check on DELETE); reliance on client-side role checks or UI hiding; missing
role/permission middleware on route groups.

Fix: server-side role checks on the route group (Symfony `#[IsGranted('ROLE_ADMIN')]`
on the admin controller, serializing with `admin:read`; per-method: VIEW voter for
GET, `ROLE_ADMIN` for DELETE returning 204) or Laravel
`Route::middleware(['auth:sanctum', 'role:admin'])->prefix('admin')`, with DELETE
simply absent from the regular-user group.

## API6:2025 - Unrestricted Access to Sensitive Business Flows

Registration, purchasing, coupon redemption, password reset can be abused by
automation even when each request is individually authorized. Protection needs the
business context, not just auth.

Detect: high-value endpoints without CAPTCHA or proof-of-work; coupon endpoints
without per-user limits; signup without email-verification throttling; checkout
without device fingerprinting or velocity checks; ticket/reservation systems open to
scalping bots.

Fix (coupon example): verify CAPTCHA, rate-limit attempts (5 per user per hour),
look up only active coupons, reject a second redemption by the same user, and enforce
the coupon's global `maxRedemptions` before applying the discount.

## API7:2025 - Server-Side Request Forgery (SSRF)

An endpoint accepts a URL/address from the client and requests it server-side without
validation — especially dangerous in cloud environments, where metadata endpoints
expose credentials. Full coverage (cloud metadata, DNS rebinding, redirect bypasses,
secure URL validation) is in [modern-attacks.md](modern-attacks.md).

API-specific patterns: webhook registration storing any `callback_url` (attacker
registers `http://169.254.169.254/latest/meta-data/`); avatar/image import doing
`file_get_contents($url)` on a client URL. Fix: validate before persisting/fetching
with an allowlist-based external-URL validator that blocks internal networks; reject
with 400 otherwise.

## API8:2025 - Security Misconfiguration

CORS errors, verbose errors, unnecessary HTTP methods, missing security headers,
debug mode in production.

CORS — detect: `Access-Control-Allow-Origin: *` with credentials (browsers reject
that pair, so in practice the bug is reflecting any `Origin` header back with
`Access-Control-Allow-Credentials: true`). Fix: explicit origin allowlist
(e.g. `https://app.example.com`, `https://admin.example.com`); only for listed
origins send allow-origin/credentials, allowed methods and headers
(`Authorization, Content-Type`), `Access-Control-Max-Age: 86400`; answer OPTIONS
with 204.

Errors — detect: responses containing exception message, stack trace, file path, or
last SQL query. Fix: log the exception server-side under a random correlation
`error_id`; in dev return message + trace + `error_id`, in production only a generic
message + `error_id`.

Methods — detect: catch-all routes accepting TRACE etc. Fix: explicit method lists
per route (`methods: ['GET', 'PUT']`); everything else gets 405.

Headers — JSON responses still need them (full reference:
[security-headers.md](security-headers.md)):

```
Content-Type: application/json; charset=utf-8
X-Content-Type-Options: nosniff
Cache-Control: no-store
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Frame-Options: DENY
```

## API9:2025 - Improper Inventory Management

Old versions, undocumented/shadow endpoints, debug endpoints, and deprecated routes
form a hidden attack surface.

Detect: `/api/v1/` and `/api/v2/` live simultaneously, older versions missing fixes
applied to newer ones; undocumented endpoints findable by brute-force or doc leaks;
`/api/debug`, `/api/test`, `/_profiler` in production (e.g. a phpinfo route, a test
login with hardcoded credentials); docs out of sync with real endpoints; staging/
sandbox sharing production data.

Fix: version-deprecation middleware — removed versions return 410 Gone with a
migration-guide link, deprecated versions get `Deprecation: true`, `Sunset`, and
`Link: <…>; rel="successor-version"` headers. Gate debug/test routes to the dev
environment only (e.g. register only when `APP_ENV === 'dev'`; Symfony `when()`
dev route files). Apply security middleware and patches to **all** active versions,
not just the latest — put auth/rate-limit/CORS on the whole `/api` group so v1, v2,
and future versions inherit them; differing RBAC or an un-backported SQL-injection
patch between versions is a finding.

## API10:2025 - Unsafe Consumption of APIs

Data from third-party APIs is untrusted input: the provider can be compromised,
return unexpected data, or be MITM'd if TLS is not enforced.

Detect: third-party responses used without validation/sanitization; TLS verification
disabled (`'verify' => false`); no timeouts on outbound calls; responses rendered
unescaped; deserialization without schema validation.

Fix (payment example): `verify => true`, `timeout => 10`, `connect_timeout => 5`;
reject non-200; decode with `JSON_THROW_ON_ERROR`; validate the schema before use —
status in an allowlist (`success`/`failed`/`pending`), transaction ID matching
`/^[a-zA-Z0-9_-]{10,64}$/`, charged amount numeric and equal to the order total —
instead of blindly storing `status`, `tx_id`, `charged`.

## GraphQL-Specific Security

One endpoint serving arbitrary query shapes amplifies several vectors above.

- **Introspection in production** reveals every type, field, mutation, and argument
  (`{ __schema { types { name fields { name } } } }`). Disable it in prod
  (webonyx/graphql-php: `DocumentValidator::addRule(new DisableIntrospection())`
  when `APP_ENV === 'prod'`).
- **Depth/complexity**: nested `users → posts → comments → author → posts …` causes
  N+1 and exponential load. Enforce limits (example `QueryDepth(7)`,
  `QueryComplexity(200)` merged into the default validation rules).
- **Batching**: many operations in one HTTP request bypass per-request rate limits
  (e.g. thousands of login mutations). Cap batch size (example max 5; middleware
  reads the PSR-7 body and rewinds it before/after so downstream handlers still see
  it; invalid JSON → 400).
- **Field suggestions** leak the schema even with introspection off
  (`pasword` → "Did you mean 'password_hash'?"). Strip the "Did you mean …?" tail
  from error messages with a custom error formatter in production.
- **N+1 resolvers** (one query per parent record) become a DoS vector under crafted
  queries. Batch with the DataLoader/`Deferred` pattern: one `IN (…)` query grouped
  by parent ID, preserving order with empty arrays for missing parents.

## REST API Security

Versioning risk is covered under API9 above.

**Content-Type validation** prevents content-type confusion and parser surprises.
Detect handlers that parse the body with no check: PHP only fills `$_POST` for
`application/x-www-form-urlencoded` and `multipart/form-data`; JSON/XML need manual
or framework decoding, and a decoder that silently accepts `text/xml` can open XXE
or unexpected parser behavior. Fix: middleware on POST/PUT/PATCH allowing only
`application/json` (optionally `; charset=utf-8`), else 415 Unsupported Media Type.

**HATEOAS abuse**: response `_links` help attackers map the API, and links built from
request data (`getUri()`, `getSchemeAndHttpHost()`) point to an attacker's domain if
the Host header is spoofed. Fix: build links from a configured base URL
(`https://api.example.com`), and include action links (e.g. `cancel`) only when the
action is actually available for that resource.

## Prevention Checklist

Authentication and authorization:

- [ ] Authentication on every endpoint, deny-by-default; token validated every request
- [ ] Object-level authorization (BOLA) on every resource access; scoped repository queries
- [ ] Function-level role checks on admin/privileged endpoints, per HTTP method
- [ ] Access tokens ≤ 15 min, refresh-token rotation, revocation (blacklist or short expiry)
- [ ] Keys/tokens from a CSPRNG; API keys stored hashed, rotatable, expiring
- [ ] Tokens in the `Authorization` header, never URL query parameters
- [ ] JWT algorithm pinned on decode; `none` rejected

Input and output control:

- [ ] Allowlist of accepted request-body fields (no mass assignment)
- [ ] DTOs or serialization groups control response fields
- [ ] `Content-Type` validated; unexpected media types rejected with 415
- [ ] Maximum request-body size at web server and application level
- [ ] Third-party API responses validated/sanitized before use; TLS verification on outbound calls

Rate limiting and resource protection:

- [ ] Per-user and per-IP rate limits on all endpoints; stricter on auth/registration/password reset
- [ ] Maximum pagination size enforced (e.g. 100 per page)
- [ ] Timeouts on outbound HTTP requests
- [ ] GraphQL depth/complexity limits and batch-size limit

Security configuration:

- [ ] CORS explicit origin allowlist; never reflect arbitrary `Origin`
- [ ] Generic production errors; details logged server-side with correlation IDs
- [ ] HTTP methods restricted per endpoint; 405 for unsupported
- [ ] Security headers on API responses (`nosniff`, `Cache-Control: no-store`, HSTS)
- [ ] GraphQL introspection disabled and field suggestions suppressed in production
- [ ] Debug/test endpoints removed or environment-gated

API lifecycle and business logic:

- [ ] Inventory of all endpoints and versions; regular audit for shadow APIs
- [ ] Old versions deprecated with `Deprecation`/`Sunset`, removed after sunset (410)
- [ ] Security patches applied to all active versions; staging never shares production data
- [ ] CAPTCHA/proof-of-work on sensitive flows; per-user limits (coupons, account creation)
- [ ] Velocity checks on financial transactions; device fingerprinting/behavioral analysis for high-value operations
- [ ] Webhook/callback URLs validated against SSRF

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/api-security-examples.md` — every vulnerable/secure code example from
  this reference, in section order (BOLA voters/policies/scoped repository, JWT and
  API-key handling, mass-assignment/DTO/serialization groups, pagination and
  rate-limit middleware, admin route groups, coupon flow, SSRF webhook/avatar, CORS/
  error/method handling, version-deprecation middleware, third-party payment
  validation, GraphQL introspection/depth/batching/suggestions/DataLoader, REST
  versioning/Content-Type/HATEOAS). Open with `muse.read` when writing or reviewing
  a concrete fix.
- `~/workspace/custom-skills/php-security-audit/references/modern-attacks.md` — full SSRF coverage for API7 (cloud metadata, DNS
  rebinding, redirect bypasses, URL validation). Open with `muse.read` for any
  server-side fetch of a client-supplied URL.
- `~/workspace/custom-skills/php-security-audit/references/security-headers.md` — comprehensive security-header reference for
  API8. Open with `muse.read` when setting or auditing response headers.
