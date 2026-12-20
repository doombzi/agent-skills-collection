<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Authentication: Framework-Specific Solutions

Detail for `authentication-patterns.md`. TYPO3, Symfony, and Laravel authentication, authorization, session, and rate-limiting examples.

## TYPO3

```php
<?php

declare(strict_types=1);

// TYPO3 Authentication Service
// TYPO3 uses a chain of authentication services evaluated in order of priority.

use TYPO3\CMS\Core\Authentication\AuthenticationService;

final class CustomAuthenticationService extends AuthenticationService
{
    /**
     * Authenticate a frontend or backend user.
     *
     * Return values:
     *   >= 200: User authenticated (stop further services)
     *   >= 100: User not authenticated, try next service
     *     > 0:  User authenticated (continue checking other services)
     *    <= 0:  Authentication failed (stop)
     */
    public function authUser(array $user): int
    {
        // SECURE: Use TYPO3's built-in password hashing (Argon2id by default since v9)
        $passwordHashFactory = \TYPO3\CMS\Core\Utility\GeneralUtility::makeInstance(
            \TYPO3\CMS\Core\Crypto\PasswordHashing\PasswordHashFactory::class,
        );
        $hashInstance = $passwordHashFactory->getDefaultHashInstance('FE');

        if (!$hashInstance->checkPassword($this->login['uident_text'], $user['password'])) {
            return -1; // Authentication failed
        }

        // Check if password needs rehashing (algorithm upgrade)
        if (!$hashInstance->isValidSaltedPW($user['password'])) {
            $newHash = $hashInstance->getHashedPassword($this->login['uident_text']);
            // Update stored hash -- TYPO3 handles this automatically in core
        }

        return 200; // Authenticated
    }
}

// Accessing the current backend user
// $GLOBALS['BE_USER'] is the BackendUserAuthentication instance
// Always check authentication state before accessing protected resources
if ($GLOBALS['BE_USER']->isAdmin()) {
    // Admin-only operations
}

// Check specific permissions
if ($GLOBALS['BE_USER']->check('tables_modify', 'tx_myext_domain_model_record')) {
    // User has permission to modify this table
}

// TYPO3 session handling
// TYPO3 manages sessions internally. Use the session API:
$sessionManager = \TYPO3\CMS\Core\Utility\GeneralUtility::makeInstance(
    \TYPO3\CMS\Core\Session\SessionManager::class,
);

// Frontend user sessions
$frontendSession = $GLOBALS['TSFE']->fe_user;
$frontendSession->setAndSaveSessionData('mykey', 'myvalue');
$value = $frontendSession->getSessionData('mykey');

// TYPO3 rate limiting (since v11)
// Configure in $GLOBALS['TYPO3_CONF_VARS']['BE']['loginRateLimit'] and
// $GLOBALS['TYPO3_CONF_VARS']['FE']['loginRateLimit']
// Default: 5 attempts per 15 minutes
```

## Symfony

```php
<?php

declare(strict_types=1);

// Symfony Security Component

// security.yaml configuration
// The Symfony security component provides firewalls, authenticators, and voters.

/*
# config/packages/security.yaml
security:
    password_hashers:
        App\Entity\User:
            algorithm: auto  # Uses Argon2id if available, bcrypt as fallback

    firewalls:
        main:
            lazy: true
            provider: app_user_provider
            custom_authenticator: App\Security\LoginFormAuthenticator
            login_throttling:
                max_attempts: 5
                interval: '15 minutes'
            logout:
                path: app_logout
            remember_me:
                secret: '%kernel.secret%'
                secure: true
                httponly: true
                samesite: lax

    access_control:
        - { path: ^/admin, roles: ROLE_ADMIN }
        - { path: ^/profile, roles: ROLE_USER }
*/

// Custom Authenticator (Symfony 6+)
use Symfony\Component\Security\Http\Authenticator\AbstractLoginFormAuthenticator;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\CsrfTokenBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\RememberMeBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Badge\UserBadge;
use Symfony\Component\Security\Http\Authenticator\Passport\Credentials\PasswordCredentials;
use Symfony\Component\Security\Http\Authenticator\Passport\Passport;

final class LoginFormAuthenticator extends AbstractLoginFormAuthenticator
{
    public function authenticate(Request $request): Passport
    {
        $email = $request->getPayload()->getString('email');
        $password = $request->getPayload()->getString('password');
        $csrfToken = $request->getPayload()->getString('_csrf_token');

        return new Passport(
            new UserBadge($email),
            new PasswordCredentials($password),
            [
                new CsrfTokenBadge('authenticate', $csrfToken),
                new RememberMeBadge(),
            ],
        );
    }

    protected function getLoginUrl(Request $request): string
    {
        return $this->urlGenerator->generate('app_login');
    }
}

// Voter for fine-grained authorization
use Symfony\Component\Security\Core\Authorization\Voter\Voter;

final class DocumentVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return in_array($attribute, ['VIEW', 'EDIT', 'DELETE'], true)
            && $subject instanceof Document;
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();
        if (!$user instanceof User) {
            return false;
        }

        /** @var Document $document */
        $document = $subject;

        return match ($attribute) {
            'VIEW' => $this->canView($document, $user),
            'EDIT' => $this->canEdit($document, $user),
            'DELETE' => $this->canDelete($document, $user),
            default => false,
        };
    }

    private function canView(Document $document, User $user): bool
    {
        return $document->isPublic() || $document->getOwner() === $user;
    }

    private function canEdit(Document $document, User $user): bool
    {
        return $document->getOwner() === $user;
    }

    private function canDelete(Document $document, User $user): bool
    {
        return $document->getOwner() === $user || in_array('ROLE_ADMIN', $user->getRoles(), true);
    }
}
```

## Laravel

```php
<?php

declare(strict_types=1);

// Laravel Authentication

// config/hashing.php
/*
return [
    'driver' => 'argon2id',  // Use Argon2id
    'argon' => [
        'memory' => 65536,
        'threads' => 1,
        'time' => 4,
    ],
];
*/

// Rate limiting in RouteServiceProvider or bootstrap/app.php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

// Define rate limiter
RateLimiter::for('login', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip() . '|' . $request->input('email'));
});

// Apply to route
// Route::post('/login', [AuthController::class, 'login'])->middleware('throttle:login');

// Gate and Policy authorization
use Illuminate\Support\Facades\Gate;

// Define gate
Gate::define('update-document', function (User $user, Document $document): bool {
    return $user->id === $document->user_id;
});

// Policy method
final class DocumentPolicy
{
    public function update(User $user, Document $document): bool
    {
        return $user->id === $document->user_id;
    }

    public function delete(User $user, Document $document): bool
    {
        return $user->id === $document->user_id || $user->isAdmin();
    }
}

// Usage in controller
// $this->authorize('update', $document);
```

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/authentication-patterns.md` — the audit rules these framework examples support. Open with `muse.read` for the rules, detection patterns, and remediation priority.
