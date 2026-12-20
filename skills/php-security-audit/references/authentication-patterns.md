<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication and Session Security Patterns

Authentication verifies that a user is who they claim to be. Weaknesses here are
OWASP A07:2021 (Identification and Authentication Failures). This reference states
the audit rules for password hashing, sessions, JWT, MFA, and login throttling;
full classes, framework examples, and tests are in the detail files at the end.

## Password Hashing

Always use `password_hash()` / `password_verify()`, never a raw hash. Vulnerable:
`md5($password)`, `sha1($password)`, `hash('sha256', $salt . $password)` (fast
hashes, crackable with rainbow tables/GPUs even salted), and `crypt()` with a weak
algorithm such as MD5-based `'$1$salt$'`.

```php
// Preferred: Argon2id (PHP 7.3+ with libargon2), resistant to side-channel
// and GPU attacks. Defaults: 65536 KiB (64 MiB), 4 iterations, 1 thread.
$hash = password_hash($password, PASSWORD_ARGON2ID, [
    'memory_cost' => PASSWORD_ARGON2_DEFAULT_MEMORY_COST,
    'time_cost'   => PASSWORD_ARGON2_DEFAULT_TIME_COST,
    'threads'     => PASSWORD_ARGON2_DEFAULT_THREADS,
]);

// Fallback: bcrypt, cost tuned to ~250ms on the server. Note the 72-byte
// input limit: longer passwords are silently truncated.
$hash = password_hash($password, PASSWORD_BCRYPT, ['cost' => 12]);

// Or PASSWORD_DEFAULT (currently bcrypt, may change) to let PHP choose.
$hash = password_hash($password, PASSWORD_DEFAULT);
```

On login, verify, then transparently upgrade an outdated hash:
`password_needs_rehash($storedHash, $preferredAlgorithm, $preferredOptions)`
returns true when algorithm or cost differ from the current configuration; if so,
re-hash the just-verified password and persist it. A codebase that calls
`password_verify` but never `password_needs_rehash` has no upgrade path — flag it.

### Timing-Safe Comparison

Never compare hashes or tokens with `==`, `===`, or `strcmp()` (timing leak;
`strcmp` also has type-juggling issues). Use constant-time `hash_equals()`:

```php
if (hash_equals($storedToken, $submittedToken)) { /* valid */ }

$expected = hash_hmac('sha256', $payload, $secretKey);
if (hash_equals($expected, $submittedSignature)) { /* valid */ }
```

## Session Security

Session fixation: an attacker presets a session ID, the victim authenticates
under it, and the attacker impersonates them with the known ID. Always call
`session_regenerate_id(true)` after any authentication state change — the `true`
deletes the old session data and is critical. Then store the authenticated user,
an `authenticated` flag, IP, user-agent, and `last_activity`.

On each request, validate: `authenticated === true`; IP unchanged (a change logs
the session out); idle time within 30 minutes (`time() - last_activity > 1800`
logs out), otherwise refresh `last_activity`.

Logout clears `$_SESSION`, expires the session cookie using its original
path/domain/secure/httponly/samesite parameters, and calls `session_destroy()`.

```ini
; php.ini — secure session configuration
session.use_cookies = 1
session.use_only_cookies = 1        ; no URL-based session IDs
session.use_trans_sid = 0
session.cookie_httponly = 1         ; no JavaScript access
session.cookie_secure = 1           ; HTTPS only
session.cookie_samesite = Lax       ; Strict is stronger, may break OAuth flows
session.sid_length = 48             ; at least 32 recommended
session.sid_bits_per_character = 6
session.gc_maxlifetime = 1800       ; 30 minutes server-side
session.cookie_lifetime = 0         ; deleted when the browser closes
session.use_strict_mode = 1         ; reject uninitialized session IDs
```

The same settings can be set with `ini_set()` before `session_start()` (see
implementation examples).

## JWT

Never trust the token's own `alg` header, never accept `"alg": "none"`, and never
allow mixed algorithm families (e.g. `['HS256', 'RS256', 'none']`): an attacker
switches RS256 to HS256 and signs with the public key as the HMAC secret
(algorithm confusion). Decoding the payload without verifying the signature is
the same failure. Pin the expected algorithm to the key:

```php
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

$decoded = JWT::decode($token, new Key($publicKey, 'RS256'));
```

Then validate the claims: `iss` and `aud` match the expected issuer/audience,
`exp` is present and not past (firebase/php-jwt checks it, verify anyway), and
`nbf`, if present, is not in the future.

Issued tokens carry `iss`, `sub`, `aud`, `iat`, `nbf`, `exp` (example TTL
3600s), and a unique `jti` (`bin2hex(random_bytes(16))`) so a token can be
revoked. Standard claims override any custom claims of the same name.

## Multi-Factor Authentication (TOTP)

TOTP (RFC 6238) is the common second factor; use a vetted library such as
spomky-labs/otphp or robthree/twofactorauth. Generate the secret with the user's
email as label and the application as issuer; the provisioning URI
(`otpauth://totp/...`) feeds the QR code. Store the secret encrypted, never log
it, and do not expose the raw secret in a response when a QR code is available.
Verify with a window of 1 (±30 seconds of clock drift).

Enrollment is two-step: store the secret as **pending**, and activate MFA only
after the user proves they can generate a valid code. Then issue backup codes
(example: 10 codes of 8 hex characters from `random_bytes(4)`), store them
hashed (e.g. bcrypt), and display them once, never again.

## Rate Limiting and Account Lockout

Check limits **before** attempting authentication, by both IP and username:
the IP limit stops one address brute-forcing many accounts, the username limit
stops a distributed attack on one account. Example thresholds: 20 attempts per
IP per 15 minutes, 5 per user (lowercased) with a 30-minute lockout; log each
breach and return a retry-after. Record failures against both counters; on
success clear only the user counter, never the IP counter.

Layer a progressive database lockout on top (`failed_login_attempts`,
`last_failed_login`, `locked_until`): 3 failures → 1 minute, 5 → 5 minutes,
10 → 30 minutes, 20 → 24 hours. Log each lock; reset the counter and
`locked_until` on success.

## Frameworks

Use the framework's built-in hashing, throttling, and authorization rather than
hand-rolling: TYPO3 (Argon2id by default since v9, auth-service chain,
`loginRateLimit` 5 per 15 minutes since v11), Symfony (`algorithm: auto`,
`login_throttling`, Passport authenticators, voters), Laravel (`argon2id`
hashing driver, `RateLimiter`, gates/policies). Full examples are in the
frameworks detail file below.

## Detection Patterns

```bash
# Insecure password hashing; missing rehash support
grep -rn "md5(\$.*pass\|sha1(\$.*pass" --include="*.php" src/ Classes/
grep -rn "hash('md5'\|hash('sha1'\|hash('sha256'.*\$.*pass" --include="*.php" src/ Classes/
grep -rn 'crypt(\$' --include="*.php" src/ Classes/
grep -rn "password_verify" --include="*.php" src/ Classes/
grep -rn "password_needs_rehash" --include="*.php" src/ Classes/

# Sessions: session_start without session_regenerate_id after login
grep -rn "session_start" --include="*.php" src/ Classes/
grep -rn "session_regenerate_id" --include="*.php" src/ Classes/
grep -rn "session.cookie_httponly.*0\|session.cookie_httponly.*Off" --include="*.ini" .
grep -rn "session.cookie_secure.*0\|session.cookie_secure.*Off" --include="*.ini" .
grep -rn "session.use_only_cookies.*0\|session.use_trans_sid.*1" --include="*.ini" .

# Timing-unsafe comparison; hash_equals should be present instead
grep -rn "===.*\$.*token\|===.*\$.*hash\|===.*\$.*hmac" --include="*.php" src/ Classes/
grep -rn "strcmp.*token\|strcmp.*hash" --include="*.php" src/ Classes/
grep -rn "hash_equals" --include="*.php" src/ Classes/

# JWT: algorithm pinning via new Key(...), no 'none', no mixed families
grep -rn "JWT::decode\|new Key(" --include="*.php" src/ Classes/
grep -rn "'none'" --include="*.php" src/ Classes/ | grep -i jwt
grep -rn "alg.*HS256.*RS256\|alg.*none" --include="*.php" src/ Classes/

# Missing MFA
grep -rn "totp\|two.factor\|2fa\|mfa\|otp" -i --include="*.php" src/ Classes/
grep -rn "OTPHP\|TwoFactor\|GoogleAuthenticator" --include="*.php" src/ Classes/
```

### SAML Login CSRF (Unsolicited Responses)

```bash
grep -rn "processResponse(\|->isValid(" --include="*.php" src/ Classes/
grep -rn "getLastRequestID\|->login(" --include="*.php" src/ Classes/
grep -rn "rejectUnsolicitedResponsesWithInResponseTo" --include="*.php" src/ Classes/ config/ Configuration/
```

**Finding:** the Assertion Consumer Service calls php-saml `processResponse()`
or `Response::isValid()` with no request ID, so any response validly signed by
the IdP logs the browser in. An attacker with their own IdP account posts their
response from the victim's browser, and the victim works in the attacker's
account (login CSRF, CWE-352). Assertion-replay protection does not prevent
this; each response is fresh.

**Expected:** after `login()` with `$stay = true` the SP stores
`Auth::getLastRequestID()` for this browser and passes it to
`processResponse($id)` / `isValid($id)`, which then also rejects a response
without `InResponseTo`. `strict` is `true`: without strict mode php-saml skips
the `InResponseTo` comparison even when it receives the request ID.
`security.rejectUnsolicitedResponsesWithInResponseTo` is on; it only rejects a
response with `InResponseTo` when no ID was passed, so it binds nothing alone.
IdP-initiated login (no `InResponseTo`) is an explicit opt-in, and the opt-in is
no mitigation: no request ID binds an unsolicited response to the browser, so
login CSRF stays open for every settings record that enables it. Report enabled
IdP-initiated login as a finding unless the owner accepted that risk in writing.
The IdP's POST to the ACS is cross-site, so a session cookie with
`SameSite=Lax` (TYPO3 FE default; BE is `Strict`) is not sent with it: the ID
needs its own cookie with `SameSite=None; Secure; HttpOnly`, HMAC-signed and
valid for minutes. Over HTTPS the cookie name carries the `__Host-` prefix: a
signed value is not bound to the browser, so an attacker who can set cookies
for the host (a sibling subdomain with `Domain=`, or plain HTTP without HSTS)
could otherwise plant the cookie of their own login. Where IdP-initiated login
is switched on and the IdP signs only the assertion, the outer `InResponseTo`
can be deleted, and php-saml then skips the
`SubjectConfirmationData/@InResponseTo` comparison: read that attribute too and
treat it like an outer one. Reference fix:
[lufox-digital/t3x-nr-saml-auth#136](https://github.com/lufox-digital/t3x-nr-saml-auth/pull/136).

## Remediation Priority

| Severity | Finding | Timeline |
|----------|---------|----------|
| Critical | MD5/SHA1 password hashing | Immediate |
| Critical | Missing session regeneration after login | Immediate |
| Critical | JWT algorithm confusion vulnerability | Immediate |
| High | No rate limiting on authentication endpoints | 24 hours |
| High | Missing account lockout | 24 hours |
| High | Timing-unsafe token comparison | 48 hours |
| Medium | No password rehashing on algorithm upgrade | 1 week |
| Medium | Insecure session cookie configuration | 1 week |
| Medium | Missing MFA support | 2 weeks |
| Low | No idle session timeout | 2 weeks |

## Fixes That Change Which Identity Reads

A frequent fix for broken access control moves a read from a privileged service account to the signed-in user's own credentials, so that the directory or database enforces what the user may see. The fix closes the leak and opens two new sets of behaviour. A review of such a fix covers both, besides the question whether any data still leaks.

**The new failure outcomes.** The read can now fail for reasons the service account never hit. Give each one its own response:

| Outcome of the read under the user's credentials | Response |
|---|---|
| The backend rejects the credentials (password changed or expired, account locked) | End the session; an API answers 401, a browser page redirects to the login page |
| The backend accepts the credentials but denies this read (LDAP `insufficientAccessRights`, or `noSuchObject` where the access rules hide the entry; SQL `permission denied`) | Answer 403 or show the object as not visible; keep the session |
| The backend is unreachable or times out | Answer 503 and keep the session; the next request can succeed |
| The read succeeds with an empty result (a denied search can also arrive this way) | Render the empty state; do not treat it as a failure |

Tell the outcomes apart by the backend's error code, not by the fact that the read failed. A handler that maps the first and third outcome to one response either logs users out during an outage or keeps a dead session alive; one that ends the session on a denied read logs users out whenever they open something they may not see. A handler that treats an empty result as an error shows an error page instead of the empty state.

Reading as the user on every request usually means the application keeps the user's password server-side, for example in the session store. That is a new copy of a secret: review where it is stored, who can read it, and when it is deleted.

**Every copy of the result.** List each place the old read's result was kept: an in-process cache, a per-user snapshot, a rendered-page cache, an ETag. For each copy, check four things:

- Its key cannot be produced by another user. Take the identity part of the key from the authenticated session, never from request data. Encode the other parts without ambiguity, for example as a length-prefixed or JSON-encoded list of every (name, value) pair in request order. Sort the pairs only where the endpoint's result does not depend on their order; reordered requests then share a key.
- A write by the user updates the copy the next request reads, not only the copy of the current request.
- A write applied to a stale copy stays correct: adding a member who is already present, or removing one who is already gone, is a no-op.
- Entries the service account wrote before the fix deployed cannot be served afterwards: flush the store on deploy, or change the key format so old entries never match.

Logout, the session end in the first table row, and a password change made through the application clear the copies keyed to that user. A change made outside the application, directly in the directory, reaches the copies only when they expire: state their lifetime in the release notes.

## Related References

- `owasp-top10.md` — A07:2021 Identification and Authentication Failures
- `api-key-encryption.md` — secure key storage patterns
- `security-logging.md` — logging authentication events
- PHP password hashing: https://www.php.net/manual/en/function.password-hash.php
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Session Management Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/authentication-implementation-examples.md` — full PHP classes: password verification/rehashing, session login/logout/validation and programmatic configuration, JWT validation/issuance, TOTP and MFA enrollment, rate limiter, account lockout. Open with `muse.read` when implementing or reviewing a concrete class against the rules above.
- `~/workspace/custom-skills/php-security-audit/references/authentication-frameworks.md` — TYPO3, Symfony, and Laravel authentication/authorization/session/throttling examples. Open with `muse.read` when the audited code uses one of those frameworks.
- `~/workspace/custom-skills/php-security-audit/references/authentication-tests.md` — PHPUnit examples for password hashing, session cookie/regeneration, and rate limiting. Open with `muse.read` when writing or checking tests for these controls.
