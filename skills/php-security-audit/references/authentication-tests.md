<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication: Testing Patterns

Detail for `authentication-patterns.md`. PHPUnit examples for password hashing, session security, and rate limiting.

## Password Hashing Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class PasswordHashingTest extends TestCase
{
    public function testPasswordUsesArgon2idOrBcrypt(): void
    {
        $password = 'test-password-123';
        $hash = password_hash($password, PASSWORD_ARGON2ID);

        // Verify hash uses Argon2id
        self::assertStringStartsWith('$argon2id$', $hash);
        self::assertTrue(password_verify($password, $hash));
    }

    public function testPasswordNeedsRehashDetectsOutdatedAlgorithm(): void
    {
        $password = 'test-password-123';

        // Simulate a hash created with bcrypt (old algorithm)
        $bcryptHash = password_hash($password, PASSWORD_BCRYPT, ['cost' => 10]);

        // password_needs_rehash should return true when checking against Argon2id
        self::assertTrue(
            password_needs_rehash($bcryptHash, PASSWORD_ARGON2ID),
        );
    }

    public function testHashEqualsTimingSafe(): void
    {
        $expected = bin2hex(random_bytes(32));
        $correct = $expected;
        $incorrect = bin2hex(random_bytes(32));

        self::assertTrue(hash_equals($expected, $correct));
        self::assertFalse(hash_equals($expected, $incorrect));
    }
}
```

## Session Security Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class SessionSecurityTest extends TestCase
{
    public function testSessionRegeneratesIdAfterLogin(): void
    {
        // Simulate session
        $oldSessionId = session_create_id();

        // After login, session ID should change
        session_regenerate_id(true);
        $newSessionId = session_id();

        self::assertNotSame($oldSessionId, $newSessionId);
    }

    public function testSessionCookieConfiguration(): void
    {
        $params = session_get_cookie_params();

        self::assertTrue($params['httponly'], 'Session cookie must be httponly');
        self::assertTrue($params['secure'], 'Session cookie must be secure');
        self::assertContains(
            $params['samesite'],
            ['Lax', 'Strict'],
            'Session cookie must have SameSite attribute',
        );
    }
}
```

## Rate Limiting Tests

```php
<?php

declare(strict_types=1);

namespace Tests\Security;

use PHPUnit\Framework\TestCase;

final class RateLimitingTest extends TestCase
{
    public function testBlocksAfterMaxAttempts(): void
    {
        $cache = new ArrayCache();
        $logger = new NullLogger();
        $limiter = new AuthenticationRateLimiter($cache, $logger);

        $username = 'testuser';
        $ip = '192.168.1.1';

        // Record 5 failures (the per-user maximum)
        for ($i = 0; $i < 5; $i++) {
            $limiter->recordFailure($username, $ip);
        }

        // The next check should throw
        $this->expectException(TooManyAttemptsException::class);
        $limiter->checkLimits($username, $ip);
    }

    public function testClearsUserCounterOnSuccess(): void
    {
        $cache = new ArrayCache();
        $logger = new NullLogger();
        $limiter = new AuthenticationRateLimiter($cache, $logger);

        $username = 'testuser';
        $ip = '192.168.1.1';

        // Record 3 failures
        for ($i = 0; $i < 3; $i++) {
            $limiter->recordFailure($username, $ip);
        }

        // Successful login clears user counter
        $limiter->clearOnSuccess($username, $ip);

        // Should not throw -- user counter was reset
        $limiter->checkLimits($username, $ip);

        // This assertion passes if no exception was thrown
        self::assertTrue(true);
    }
}
```

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/authentication-patterns.md` — the audit rules these tests support. Open with `muse.read` for the rules, detection patterns, and remediation priority.
