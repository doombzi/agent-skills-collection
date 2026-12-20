<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication: Implementation Examples

Detail for `authentication-patterns.md`. Full PHP classes for password verification/rehashing, sessions, JWT validation/issuance, TOTP/MFA enrollment, rate limiting, and account lockout. The main reference states the rules these implement.

## Password Verification and Rehashing

```php
<?php

declare(strict_types=1);

final class PasswordService
{
    private const string PREFERRED_ALGORITHM = PASSWORD_ARGON2ID;
    private const array PREFERRED_OPTIONS = [
        'memory_cost' => 65536,
        'time_cost' => 4,
        'threads' => 1,
    ];

    /**
     * Verify a password and rehash if the stored hash uses an outdated algorithm.
     *
     * password_needs_rehash() returns true when the algorithm or cost parameters
     * differ from what is currently configured, enabling transparent upgrades.
     */
    public function verify(string $password, string $storedHash): bool
    {
        if (!password_verify($password, $storedHash)) {
            return false;
        }

        // Transparently upgrade hash if algorithm or parameters changed
        if (password_needs_rehash($storedHash, self::PREFERRED_ALGORITHM, self::PREFERRED_OPTIONS)) {
            $newHash = password_hash($password, self::PREFERRED_ALGORITHM, self::PREFERRED_OPTIONS);
            $this->updateStoredHash($newHash);
        }

        return true;
    }

    private function updateStoredHash(string $newHash): void
    {
        // Persist the upgraded hash to the database
    }
}
```

---

## Session Regeneration

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// No session regeneration after login -- enables session fixation
function login(string $username, string $password): bool
{
    if ($this->authenticate($username, $password)) {
        $_SESSION['user'] = $username;
        $_SESSION['authenticated'] = true;
        return true;
    }
    return false;
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Regenerate session ID after authentication state changes
final class SessionAuthenticator
{
    public function login(string $username, string $password): bool
    {
        if (!$this->authenticate($username, $password)) {
            return false;
        }

        // Regenerate session ID and delete old session file
        // The `true` parameter is critical: it destroys the old session data
        session_regenerate_id(true);

        $_SESSION['user'] = $username;
        $_SESSION['authenticated'] = true;
        $_SESSION['ip'] = $_SERVER['REMOTE_ADDR'];
        $_SESSION['user_agent'] = $_SERVER['HTTP_USER_AGENT'];
        $_SESSION['last_activity'] = time();

        return true;
    }

    public function logout(): void
    {
        $_SESSION = [];

        if (ini_get('session.use_cookies')) {
            $params = session_get_cookie_params();
            setcookie(
                session_name(),
                '',
                [
                    'expires' => time() - 42000,
                    'path' => $params['path'],
                    'domain' => $params['domain'],
                    'secure' => $params['secure'],
                    'httponly' => $params['httponly'],
                    'samesite' => $params['samesite'],
                ],
            );
        }

        session_destroy();
    }

    public function validateSession(): bool
    {
        if (!isset($_SESSION['authenticated']) || $_SESSION['authenticated'] !== true) {
            return false;
        }

        // Detect session hijacking via IP change
        if ($_SESSION['ip'] !== $_SERVER['REMOTE_ADDR']) {
            $this->logout();
            return false;
        }

        // Enforce idle timeout (30 minutes)
        if (time() - $_SESSION['last_activity'] > 1800) {
            $this->logout();
            return false;
        }

        $_SESSION['last_activity'] = time();
        return true;
    }

    private function authenticate(string $username, string $password): bool
    {
        // Implementation depends on user storage backend
        return false;
    }
}
```

---

## Session Configuration

The `php.ini` settings are in the main reference; the same settings set programmatically:

```php
<?php

declare(strict_types=1);

// SECURE: Set session configuration programmatically before session_start()
function configureSecureSession(): void
{
    ini_set('session.use_strict_mode', '1');
    ini_set('session.cookie_httponly', '1');
    ini_set('session.cookie_secure', '1');
    ini_set('session.cookie_samesite', 'Lax');
    ini_set('session.use_only_cookies', '1');
    ini_set('session.use_trans_sid', '0');

    session_start();
}
```

---

## JWT Best Practices

### Algorithm Validation

```php
<?php

declare(strict_types=1);

// VULNERABLE - DO NOT USE
// Accepting "alg": "none" allows bypassing signature verification entirely
$payload = json_decode(base64_decode(explode('.', $token)[1]), true);

// VULNERABLE - DO NOT USE
// Not validating the algorithm allows algorithm confusion attacks
// An attacker can switch from RS256 to HS256, using the public key as HMAC secret
$decoded = JWT::decode($token, $key, ['HS256', 'RS256', 'none']);

// VULNERABLE - DO NOT USE
// Using the "alg" header from the token itself to determine verification method
$header = json_decode(base64_decode(explode('.', $token)[0]), true);
$algorithm = $header['alg']; // Attacker-controlled!
```

```php
<?php

declare(strict_types=1);

use Firebase\JWT\JWT;
use Firebase\JWT\Key;

// SECURE: Always specify the expected algorithm explicitly
// The Key object binds algorithm to key material, preventing confusion attacks
$decoded = JWT::decode($token, new Key($publicKey, 'RS256'));

// SECURE: Validate all critical claims
final class JwtValidator
{
    public function __construct(
        private readonly string $publicKey,
        private readonly string $expectedIssuer,
        private readonly string $expectedAudience,
    ) {}

    public function validate(string $token): object
    {
        // Explicitly set the allowed algorithm -- never trust the token header
        $decoded = JWT::decode($token, new Key($this->publicKey, 'RS256'));

        // Validate issuer claim
        if (!isset($decoded->iss) || $decoded->iss !== $this->expectedIssuer) {
            throw new \UnexpectedValueException('Invalid issuer');
        }

        // Validate audience claim
        if (!isset($decoded->aud) || $decoded->aud !== $this->expectedAudience) {
            throw new \UnexpectedValueException('Invalid audience');
        }

        // Validate expiration (firebase/php-jwt checks exp automatically, but verify)
        if (!isset($decoded->exp) || $decoded->exp < time()) {
            throw new \UnexpectedValueException('Token expired');
        }

        // Validate not-before claim
        if (isset($decoded->nbf) && $decoded->nbf > time()) {
            throw new \UnexpectedValueException('Token not yet valid');
        }

        return $decoded;
    }
}
```

### JWT Token Creation

```php
<?php

declare(strict_types=1);

// SECURE: Creating a JWT with all recommended claims
final class JwtIssuer
{
    public function __construct(
        private readonly string $privateKey,
        private readonly string $issuer,
        private readonly int $ttlSeconds = 3600,
    ) {}

    public function issue(string $subject, string $audience, array $customClaims = []): string
    {
        $now = time();

        $payload = array_merge($customClaims, [
            'iss' => $this->issuer,           // Issuer
            'sub' => $subject,                 // Subject (user identifier)
            'aud' => $audience,                // Audience
            'iat' => $now,                     // Issued at
            'nbf' => $now,                     // Not before
            'exp' => $now + $this->ttlSeconds, // Expiration
            'jti' => bin2hex(random_bytes(16)), // Unique token ID (for revocation)
        ]);

        return JWT::encode($payload, $this->privateKey, 'RS256');
    }
}
```

---

## Multi-Factor Authentication (MFA/TOTP)

### TOTP Implementation

```php
<?php

declare(strict_types=1);

// SECURE: TOTP implementation using a well-vetted library
// Recommended: spomky-labs/otphp or robthree/twofactorauth

use OTPHP\TOTP;

final class TwoFactorService
{
    /**
     * Generate a new TOTP secret for a user during MFA enrollment.
     */
    public function generateSecret(string $userEmail): TOTP
    {
        $totp = TOTP::generate();
        $totp->setLabel($userEmail);
        $totp->setIssuer('MyApplication');

        // The provisioning URI is used to generate the QR code
        // Example: otpauth://totp/MyApplication:user@example.com?secret=...&issuer=MyApplication
        // Store $totp->getSecret() encrypted in the database -- do NOT log it
        return $totp;
    }

    /**
     * Verify a TOTP code submitted by the user.
     *
     * The window parameter allows a tolerance of +/- 1 time step (30 seconds)
     * to account for clock drift.
     */
    public function verify(string $secret, string $submittedCode): bool
    {
        $totp = TOTP::createFromSecret($secret);

        // Verify with a window of 1 (allows +/- 30 seconds drift)
        return $totp->verify($submittedCode, null, 1);
    }

    /**
     * Generate backup codes for account recovery.
     * Store hashed, never in plaintext.
     */
    public function generateBackupCodes(int $count = 10): array
    {
        $codes = [];
        for ($i = 0; $i < $count; $i++) {
            $codes[] = strtoupper(bin2hex(random_bytes(4))); // 8-character hex codes
        }
        return $codes;
    }
}
```

### MFA Enrollment Flow Security

```php
<?php

declare(strict_types=1);

// SECURE: MFA enrollment with verification before activation
final class MfaEnrollmentController
{
    public function startEnrollment(Request $request): Response
    {
        $user = $this->getAuthenticatedUser($request);

        // Generate secret and store as PENDING (not yet active)
        $totp = $this->twoFactorService->generateSecret($user->getEmail());
        $this->userRepository->storePendingMfaSecret(
            $user->getId(),
            $totp->getSecret(),
        );

        return new Response([
            'qr_uri' => $totp->getProvisioningUri(),
            // Never expose the raw secret in the response if QR code is available
        ]);
    }

    public function confirmEnrollment(Request $request): Response
    {
        $user = $this->getAuthenticatedUser($request);
        $code = $request->get('code');

        $pendingSecret = $this->userRepository->getPendingMfaSecret($user->getId());

        // User must prove they can generate a valid code before MFA is activated
        if (!$this->twoFactorService->verify($pendingSecret, $code)) {
            return new Response(['error' => 'Invalid code'], 400);
        }

        // Activate MFA -- move secret from pending to active
        $this->userRepository->activateMfa($user->getId());

        // Generate and display backup codes (one-time display)
        $backupCodes = $this->twoFactorService->generateBackupCodes();
        $this->userRepository->storeHashedBackupCodes(
            $user->getId(),
            array_map(static fn(string $code): string => password_hash($code, PASSWORD_BCRYPT), $backupCodes),
        );

        return new Response([
            'backup_codes' => $backupCodes, // Display once, never again
        ]);
    }
}
```

---

## Rate Limiting on Authentication Endpoints

```php
<?php

declare(strict_types=1);

// SECURE: Rate limiting to prevent brute-force and credential stuffing attacks
final class AuthenticationRateLimiter
{
    private const int MAX_ATTEMPTS_PER_IP = 20;
    private const int MAX_ATTEMPTS_PER_USER = 5;
    private const int DECAY_MINUTES = 15;
    private const int LOCKOUT_MINUTES = 30;

    public function __construct(
        private readonly CacheInterface $cache,
        private readonly LoggerInterface $logger,
    ) {}

    /**
     * Check rate limits BEFORE attempting authentication.
     * Rate limit by both IP address and username to prevent:
     * - Single IP brute-forcing multiple accounts (IP limit)
     * - Distributed brute-force against single account (username limit)
     */
    public function checkLimits(string $username, string $ipAddress): void
    {
        $ipKey = 'auth_rate_ip:' . $ipAddress;
        $userKey = 'auth_rate_user:' . strtolower($username);

        $ipAttempts = (int) $this->cache->get($ipKey, 0);
        $userAttempts = (int) $this->cache->get($userKey, 0);

        if ($ipAttempts >= self::MAX_ATTEMPTS_PER_IP) {
            $this->logger->warning('IP rate limit exceeded', [
                'ip' => $ipAddress,
                'attempts' => $ipAttempts,
            ]);
            throw new TooManyAttemptsException(
                'Too many login attempts. Please try again later.',
                self::DECAY_MINUTES * 60,
            );
        }

        if ($userAttempts >= self::MAX_ATTEMPTS_PER_USER) {
            $this->logger->warning('Account rate limit exceeded', [
                'username' => $username,
                'ip' => $ipAddress,
                'attempts' => $userAttempts,
            ]);
            throw new TooManyAttemptsException(
                'Account temporarily locked. Please try again later.',
                self::LOCKOUT_MINUTES * 60,
            );
        }
    }

    public function recordFailure(string $username, string $ipAddress): void
    {
        $ipKey = 'auth_rate_ip:' . $ipAddress;
        $userKey = 'auth_rate_user:' . strtolower($username);

        $this->incrementWithExpiry($ipKey, self::DECAY_MINUTES * 60);
        $this->incrementWithExpiry($userKey, self::LOCKOUT_MINUTES * 60);
    }

    public function clearOnSuccess(string $username, string $ipAddress): void
    {
        $userKey = 'auth_rate_user:' . strtolower($username);
        $this->cache->delete($userKey);
        // Note: Do NOT clear IP counter on success -- prevents IP-based brute force
    }

    private function incrementWithExpiry(string $key, int $ttlSeconds): void
    {
        $current = (int) $this->cache->get($key, 0);
        $this->cache->set($key, $current + 1, $ttlSeconds);
    }
}
```

### Account Lockout Patterns

```php
<?php

declare(strict_types=1);

// SECURE: Progressive lockout with exponential backoff
final class AccountLockoutService
{
    /**
     * Lockout durations in seconds, indexed by failure count threshold.
     * After 3 failures: 1 minute, after 5: 5 minutes, after 10: 30 minutes, after 20: 24 hours.
     */
    private const array LOCKOUT_SCHEDULE = [
        3 => 60,
        5 => 300,
        10 => 1800,
        20 => 86400,
    ];

    public function __construct(
        private readonly Connection $db,
        private readonly LoggerInterface $logger,
    ) {}

    public function recordFailedAttempt(string $userId): void
    {
        $this->db->executeStatement(
            'UPDATE users SET failed_login_attempts = failed_login_attempts + 1, '
            . 'last_failed_login = NOW() WHERE id = ?',
            [$userId],
        );

        $attempts = $this->getFailedAttempts($userId);
        $lockoutDuration = $this->calculateLockoutDuration($attempts);

        if ($lockoutDuration > 0) {
            $lockedUntil = new \DateTimeImmutable("+{$lockoutDuration} seconds");
            $this->db->executeStatement(
                'UPDATE users SET locked_until = ? WHERE id = ?',
                [$lockedUntil->format('Y-m-d H:i:s'), $userId],
            );

            $this->logger->warning('Account locked due to failed attempts', [
                'user_id' => $userId,
                'attempts' => $attempts,
                'locked_until' => $lockedUntil->format('c'),
            ]);
        }
    }

    public function isLocked(string $userId): bool
    {
        $lockedUntil = $this->db->fetchOne(
            'SELECT locked_until FROM users WHERE id = ?',
            [$userId],
        );

        if ($lockedUntil === null || $lockedUntil === false) {
            return false;
        }

        return new \DateTimeImmutable($lockedUntil) > new \DateTimeImmutable();
    }

    public function resetOnSuccess(string $userId): void
    {
        $this->db->executeStatement(
            'UPDATE users SET failed_login_attempts = 0, locked_until = NULL WHERE id = ?',
            [$userId],
        );
    }

    private function calculateLockoutDuration(int $attempts): int
    {
        $duration = 0;
        foreach (self::LOCKOUT_SCHEDULE as $threshold => $seconds) {
            if ($attempts >= $threshold) {
                $duration = $seconds;
            }
        }
        return $duration;
    }

    private function getFailedAttempts(string $userId): int
    {
        return (int) $this->db->fetchOne(
            'SELECT failed_login_attempts FROM users WHERE id = ?',
            [$userId],
        );
    }
}
```

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/authentication-patterns.md` — the audit rules these examples implement. Open with `muse.read` for the rules, detection patterns, and remediation priority.
