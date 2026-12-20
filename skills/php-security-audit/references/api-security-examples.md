<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# API Security — Code Examples (detail for api-security.md)

Full vulnerable/secure PHP (and GraphQL/JSON) examples for each section of
[api-security.md](api-security.md), in the same order. Open this when writing or
reviewing a fix; the main reference holds the detection patterns and rules.

## API1:2025 - Broken Object-Level Authorization (BOLA)

```php
<?php

declare(strict_types=1);

// VULNERABLE: Direct object reference without authorization
// Any authenticated user can access any order by changing the ID
class OrderController
{
    public function show(int $id): JsonResponse
    {
        $order = $this->orderRepository->find($id);

        if ($order === null) {
            return new JsonResponse(['error' => 'Not found'], 404);
        }

        return new JsonResponse($order->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Scoped query - only retrieves orders belonging to the authenticated user
class OrderController
{
    public function show(int $id, Request $request): JsonResponse
    {
        $user = $request->getAttribute('authenticated_user');

        $order = $this->orderRepository->findOneBy([
            'id' => $id,
            'userId' => $user->getId(),
        ]);

        if ($order === null) {
            return new JsonResponse(['error' => 'Not found'], 404);
        }

        return new JsonResponse($order->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Authorization voter pattern (Symfony)
class OrderController extends AbstractController
{
    #[Route('/api/orders/{id}', methods: ['GET'])]
    public function show(Order $order): JsonResponse
    {
        $this->denyAccessUnlessGranted('VIEW', $order);

        return $this->json($order, context: ['groups' => 'order:read']);
    }
}

// Corresponding voter
class OrderVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return $subject instanceof Order && in_array($attribute, ['VIEW', 'EDIT', 'DELETE'], true);
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token): bool
    {
        $user = $token->getUser();

        return match ($attribute) {
            'VIEW', 'EDIT', 'DELETE' => $subject->getOwner() === $user,
            default => false,
        };
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel policy pattern
class OrderPolicy
{
    public function view(User $user, Order $order): bool
    {
        return $user->id === $order->user_id;
    }

    public function update(User $user, Order $order): bool
    {
        return $user->id === $order->user_id;
    }
}

// Controller using the policy
class OrderController extends Controller
{
    public function show(Order $order): JsonResponse
    {
        $this->authorize('view', $order);

        return response()->json($order);
    }
}
```

## API1:2025 - Broken Object-Level Authorization (BOLA) › Scoped Queries Pattern

```php
<?php

declare(strict_types=1);

// SECURE: Repository that always scopes queries to the current user
final class ScopedOrderRepository
{
    public function __construct(
        private readonly EntityManagerInterface $em,
        private readonly Security $security,
    ) {}

    public function find(int $id): ?Order
    {
        $user = $this->security->getUser()
            ?? throw new AccessDeniedException('Authentication required');

        return $this->em->getRepository(Order::class)->findOneBy([
            'id' => $id,
            'owner' => $user,
        ]);
    }

    /**
     * @return Order[]
     */
    public function findAll(): array
    {
        $user = $this->security->getUser()
            ?? throw new AccessDeniedException('Authentication required');

        return $this->em->getRepository(Order::class)->findBy([
            'owner' => $user,
        ]);
    }
}
```

## API2:2025 - Broken Authentication

```php
<?php

declare(strict_types=1);

// VULNERABLE: API key in URL query parameter - appears in access logs, browser history, referer headers
// GET /api/data?api_key=sk_live_abc123
$apiKey = $_GET['api_key'] ?? '';
```

```php
<?php

declare(strict_types=1);

// SECURE: API key in Authorization header
// Authorization: Bearer sk_live_abc123
$authHeader = $_SERVER['HTTP_AUTHORIZATION'] ?? '';
$apiKey = '';
if (str_starts_with($authHeader, 'Bearer ')) {
    $apiKey = substr($authHeader, 7);
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: JWT with no expiration, weak secret, and (on older firebase/php-jwt <6.0)
// no algorithm enforcement. On modern firebase/php-jwt (>=6.0) the Key object
// pins the algorithm, so the primary issues here are the missing `exp` claim
// and the guessable secret.
use Firebase\JWT\JWT;

$payload = [
    'sub' => $user->getId(),
    'name' => $user->getName(),
    // No 'exp' claim — token never expires.
];
$token = JWT::encode($payload, 'secret123', 'HS256'); // Short, guessable secret

// Decoding. On firebase/php-jwt >=6.0 the Key object pins the algorithm
// (so "alg:none" forgery is not possible). On older libraries or when the
// second argument is just a string, the algorithm is not enforced and an
// attacker can forge tokens by setting `"alg": "none"` in the header.
```

```php
<?php

declare(strict_types=1);

// SECURE: JWT with proper expiration, strong secret, algorithm enforcement
use Firebase\JWT\JWT;
use Firebase\JWT\Key;

final class TokenService
{
    private const int ACCESS_TOKEN_TTL = 900;    // 15 minutes
    private const int REFRESH_TOKEN_TTL = 604800; // 7 days

    public function __construct(
        private readonly string $secretKey, // At least 256 bits from secure random source
    ) {}

    public function createAccessToken(User $user): string
    {
        $now = time();

        return JWT::encode([
            'iss' => 'https://api.example.com',
            'sub' => $user->getId(),
            'iat' => $now,
            'nbf' => $now,
            'exp' => $now + self::ACCESS_TOKEN_TTL,
            'jti' => bin2hex(random_bytes(16)), // Unique token ID for revocation
        ], $this->secretKey, 'HS256');
    }

    public function validateToken(string $token): object
    {
        // Explicitly specify allowed algorithms to prevent "none" algorithm attack
        return JWT::decode($token, new Key($this->secretKey, 'HS256'));
    }
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: Weak API key generation
$apiKey = md5(uniqid()); // Predictable, only 128 bits of entropy from poor source
$apiKey = base64_encode($userId . ':' . time()); // Trivially guessable

// SECURE: Cryptographically strong API key generation
$apiKey = bin2hex(random_bytes(32)); // 256 bits of cryptographic randomness
$hashedKey = hash('sha256', $apiKey); // Store only the hash in the database
```

## API3:2025 - Broken Object Property Level Authorization › Mass Assignment

```php
<?php

declare(strict_types=1);

// VULNERABLE: Mass assignment - accepting all request fields directly
class UserController
{
    public function update(Request $request, int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        // Attacker can send {"role": "admin", "is_verified": true} in the request body
        foreach ($request->toArray() as $key => $value) {
            $setter = 'set' . ucfirst($key);
            if (method_exists($user, $setter)) {
                $user->$setter($value);
            }
        }

        $this->em->flush();

        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// VULNERABLE: Laravel mass assignment without $fillable
class User extends Model
{
    // No $fillable or $guarded defined - all columns assignable
}

// Attacker sends POST with {"name": "Alice", "is_admin": true}
$user = User::create($request->all());
```

```php
<?php

declare(strict_types=1);

// SECURE: Explicit allowlist of updatable fields
class UserController
{
    private const array ALLOWED_UPDATE_FIELDS = ['name', 'email', 'bio'];

    public function update(Request $request, int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);
        $data = $request->toArray();

        foreach (self::ALLOWED_UPDATE_FIELDS as $field) {
            if (array_key_exists($field, $data)) {
                $setter = 'set' . ucfirst($field);
                $user->$setter($data[$field]);
            }
        }

        $this->em->flush();

        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel with explicit $fillable
class User extends Model
{
    protected $fillable = ['name', 'email', 'bio'];

    // 'role', 'is_admin', 'email_verified_at' are NOT fillable
}
```

## API3:2025 - Broken Object Property Level Authorization › Excessive Data Exposure

```php
<?php

declare(strict_types=1);

// VULNERABLE: Returning entire model including sensitive fields
class UserController
{
    public function show(int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        // Exposes password_hash, internal_notes, ssn, etc.
        return new JsonResponse($user->toArray());
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: DTO pattern - only expose intended fields
final readonly class UserPublicDto
{
    public function __construct(
        public int $id,
        public string $name,
        public string $email,
        public string $createdAt,
    ) {}

    public static function fromEntity(User $user): self
    {
        return new self(
            id: $user->getId(),
            name: $user->getName(),
            email: $user->getEmail(),
            createdAt: $user->getCreatedAt()->format('c'),
        );
    }
}

class UserController
{
    public function show(int $id): JsonResponse
    {
        $user = $this->userRepository->find($id);

        return new JsonResponse(UserPublicDto::fromEntity($user));
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Symfony serialization groups
use Symfony\Component\Serializer\Annotation\Groups;

class User
{
    #[Groups(['user:read', 'user:admin'])]
    private int $id;

    #[Groups(['user:read', 'user:admin'])]
    private string $name;

    #[Groups(['user:admin'])]  // Only visible to admin API consumers
    private string $internalNotes;

    #[Groups([])]  // Never serialized
    private string $passwordHash;
}

// In controller: serialize with appropriate group
return $this->json($user, context: ['groups' => 'user:read']);
```

## API4:2025 - Unrestricted Resource Consumption

```php
<?php

declare(strict_types=1);

// VULNERABLE: No rate limiting, no pagination limit
class ProductController
{
    public function list(Request $request): JsonResponse
    {
        $page = (int) ($request->query->get('page', 1));
        $limit = (int) ($request->query->get('limit', 10));

        // Attacker sends ?limit=1000000 to dump entire database
        $products = $this->repository->findBy([], null, $limit, ($page - 1) * $limit);

        return new JsonResponse($products);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Enforced pagination limits
class ProductController
{
    private const int MAX_PAGE_SIZE = 100;
    private const int DEFAULT_PAGE_SIZE = 20;

    public function list(Request $request): JsonResponse
    {
        $page = max(1, (int) ($request->query->get('page', 1)));
        $limit = min(
            self::MAX_PAGE_SIZE,
            max(1, (int) ($request->query->get('limit', self::DEFAULT_PAGE_SIZE)))
        );

        $products = $this->repository->findBy([], null, $limit, ($page - 1) * $limit);
        $total = $this->repository->count([]);

        return new JsonResponse([
            'data' => $products,
            'meta' => [
                'page' => $page,
                'limit' => $limit,
                'total' => $total,
                'pages' => (int) ceil($total / $limit),
            ],
        ]);
    }
}
```

## API4:2025 - Unrestricted Resource Consumption › Rate Limiting Middleware

```php
<?php

declare(strict_types=1);

// SECURE: Fixed-window counter rate limiter middleware
// (make the cache increment atomic in production, e.g. INCR with expiry)
final class RateLimitMiddleware
{
    public function __construct(
        private readonly CacheInterface $cache,
        private readonly int $maxRequests = 60,
        private readonly int $windowSeconds = 60,
    ) {}

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $identifier = $this->getClientIdentifier($request);
        $key = 'rate_limit:' . $identifier;

        $current = (int) $this->cache->get($key, fn () => 0);

        if ($current >= $this->maxRequests) {
            return new JsonResponse(
                ['error' => 'Rate limit exceeded', 'retry_after' => $this->windowSeconds],
                429,
                ['Retry-After' => (string) $this->windowSeconds]
            );
        }

        $this->cache->set($key, $current + 1, $this->windowSeconds);

        $response = $handler->handle($request);

        return $response->withHeader('X-RateLimit-Limit', (string) $this->maxRequests)
            ->withHeader('X-RateLimit-Remaining', (string) ($this->maxRequests - $current - 1));
    }

    private function getClientIdentifier(Request $request): string
    {
        // Prefer authenticated user ID; fall back to IP
        $user = $request->getAttribute('authenticated_user');
        if ($user !== null) {
            return 'user:' . $user->getId();
        }

        return 'ip:' . $request->getClientIp();
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Symfony rate limiter configuration
// config/packages/rate_limiter.yaml equivalent in PHP
use Symfony\Component\RateLimiter\RateLimiterFactory;

// Fixed window: 100 requests per minute
$apiLimiter = new RateLimiterFactory([
    'id' => 'api',
    'policy' => 'fixed_window',
    'limit' => 100,
    'interval' => '1 minute',
], $cacheStorage);

// Sliding window: 1000 requests per hour (smoother distribution)
$searchLimiter = new RateLimiterFactory([
    'id' => 'api_search',
    'policy' => 'sliding_window',
    'limit' => 1000,
    'interval' => '1 hour',
], $cacheStorage);
```

## API5:2025 - Broken Function-Level Authorization

```php
<?php

declare(strict_types=1);

// VULNERABLE: No role check on admin endpoint
#[Route('/api/admin/users', methods: ['GET'])]
public function listAllUsers(): JsonResponse
{
    // Any authenticated user can access the admin user list
    $users = $this->userRepository->findAll();

    return $this->json($users);
}

// VULNERABLE: HTTP method not restricted - GET is allowed but DELETE should require admin
#[Route('/api/users/{id}', methods: ['GET', 'PUT', 'DELETE'])]
public function handleUser(int $id, Request $request): JsonResponse
{
    $user = $this->userRepository->find($id);

    return match ($request->getMethod()) {
        'GET' => $this->json($user),
        'PUT' => $this->updateUser($user, $request),
        'DELETE' => $this->deleteUser($user), // No admin check!
        default => new JsonResponse(null, 405),
    };
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Role-based middleware on route groups (Symfony)
use Symfony\Component\Security\Http\Attribute\IsGranted;

#[Route('/api/admin')]
#[IsGranted('ROLE_ADMIN')]
class AdminUserController extends AbstractController
{
    #[Route('/users', methods: ['GET'])]
    public function listAllUsers(): JsonResponse
    {
        return $this->json($this->userRepository->findAll(), context: ['groups' => 'admin:read']);
    }

    #[Route('/users/{id}', methods: ['DELETE'])]
    public function deleteUser(User $user): JsonResponse
    {
        $this->em->remove($user);
        $this->em->flush();

        return new JsonResponse(null, 204);
    }
}

// SECURE: Per-method authorization
#[Route('/api/users/{id}')]
class UserController extends AbstractController
{
    #[Route(methods: ['GET'])]
    public function show(User $user): JsonResponse
    {
        $this->denyAccessUnlessGranted('VIEW', $user);

        return $this->json($user, context: ['groups' => 'user:read']);
    }

    #[Route(methods: ['DELETE'])]
    #[IsGranted('ROLE_ADMIN')]
    public function delete(User $user): JsonResponse
    {
        $this->em->remove($user);
        $this->em->flush();

        return new JsonResponse(null, 204);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Laravel middleware on route groups
// routes/api.php
Route::middleware(['auth:sanctum', 'role:admin'])->prefix('admin')->group(function () {
    Route::get('/users', [AdminUserController::class, 'index']);
    Route::delete('/users/{user}', [AdminUserController::class, 'destroy']);
});

Route::middleware(['auth:sanctum'])->group(function () {
    Route::get('/users/{user}', [UserController::class, 'show']);
    // DELETE is not available here for regular users
});
```

## API6:2025 - Unrestricted Access to Sensitive Business Flows

```php
<?php

declare(strict_types=1);

// VULNERABLE: Coupon redemption with no per-user or per-coupon limits
class CouponController
{
    public function redeem(Request $request): JsonResponse
    {
        $code = $request->toArray()['code'];
        $coupon = $this->couponRepository->findOneBy(['code' => $code, 'active' => true]);

        if ($coupon === null) {
            return new JsonResponse(['error' => 'Invalid coupon'], 400);
        }

        // No check if user already used this coupon
        // No check on total redemption count
        $this->applyDiscount($coupon, $request->getAttribute('authenticated_user'));

        return new JsonResponse(['message' => 'Coupon applied']);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Business logic protections against automation abuse
class CouponController
{
    public function __construct(
        private readonly CouponRepository $couponRepository,
        private readonly RedemptionRepository $redemptionRepository,
        private readonly CaptchaVerifier $captchaVerifier,
        private readonly RateLimiterFactory $rateLimiter,
    ) {}

    public function redeem(Request $request): JsonResponse
    {
        $user = $request->getAttribute('authenticated_user');
        $data = $request->toArray();

        // Anti-automation: verify CAPTCHA on sensitive operations
        if (!$this->captchaVerifier->verify($data['captcha_token'] ?? '')) {
            return new JsonResponse(['error' => 'CAPTCHA verification failed'], 400);
        }

        // Rate limit: max 5 coupon attempts per user per hour
        $limiter = $this->rateLimiter->create('coupon_redeem:' . $user->getId());
        if (!$limiter->consume()->isAccepted()) {
            return new JsonResponse(['error' => 'Too many attempts'], 429);
        }

        $coupon = $this->couponRepository->findOneBy([
            'code' => $data['code'],
            'active' => true,
        ]);

        if ($coupon === null) {
            return new JsonResponse(['error' => 'Invalid coupon'], 400);
        }

        // Per-user redemption check
        $existingRedemption = $this->redemptionRepository->findOneBy([
            'coupon' => $coupon,
            'user' => $user,
        ]);

        if ($existingRedemption !== null) {
            return new JsonResponse(['error' => 'Coupon already used'], 400);
        }

        // Global redemption limit check
        $totalRedemptions = $this->redemptionRepository->count(['coupon' => $coupon]);
        if ($totalRedemptions >= $coupon->getMaxRedemptions()) {
            return new JsonResponse(['error' => 'Coupon limit reached'], 400);
        }

        $this->applyDiscount($coupon, $user);

        return new JsonResponse(['message' => 'Coupon applied']);
    }
}
```

## API7:2025 - Server-Side Request Forgery (SSRF)

```php
<?php

declare(strict_types=1);

// VULNERABLE: Webhook registration with no URL validation
class WebhookController
{
    public function register(Request $request): JsonResponse
    {
        $url = $request->toArray()['callback_url'];

        // Attacker registers http://169.254.169.254/latest/meta-data/ as callback
        $webhook = new Webhook($url, $request->getAttribute('authenticated_user'));
        $this->em->persist($webhook);
        $this->em->flush();

        return new JsonResponse(['id' => $webhook->getId()], 201);
    }
}

// VULNERABLE: Image/avatar URL fetch
class AvatarController
{
    public function importFromUrl(Request $request): JsonResponse
    {
        $url = $request->toArray()['avatar_url'];
        $imageData = file_get_contents($url); // SSRF - fetches any URL

        return new JsonResponse(['avatar' => base64_encode($imageData)]);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Validate webhook URLs against allowlist and block internal networks
class WebhookController
{
    public function register(Request $request): JsonResponse
    {
        $url = $request->toArray()['callback_url'];

        if (!$this->urlValidator->isAllowedExternalUrl($url)) {
            return new JsonResponse(['error' => 'Invalid callback URL'], 400);
        }

        $webhook = new Webhook($url, $request->getAttribute('authenticated_user'));
        $this->em->persist($webhook);
        $this->em->flush();

        return new JsonResponse(['id' => $webhook->getId()], 201);
    }
}
```

## API8:2025 - Security Misconfiguration › CORS Misconfiguration

```php
<?php

declare(strict_types=1);

// VULNERABLE: Wildcard CORS with credentials - browsers block this, but misconfiguration
// often manifests as reflecting the Origin header without validation
header('Access-Control-Allow-Origin: *');
header('Access-Control-Allow-Credentials: true'); // Browsers reject * with credentials

// VULNERABLE: Reflecting arbitrary Origin header
$origin = $_SERVER['HTTP_ORIGIN'] ?? '';
header('Access-Control-Allow-Origin: ' . $origin); // Reflects any origin
header('Access-Control-Allow-Credentials: true');
```

```php
<?php

declare(strict_types=1);

// SECURE: Explicit origin allowlist
final class CorsMiddleware
{
    private const array ALLOWED_ORIGINS = [
        'https://app.example.com',
        'https://admin.example.com',
    ];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $origin = $request->getHeaderLine('Origin');

        if ($request->getMethod() === 'OPTIONS') {
            $response = new Response(204);
        } else {
            $response = $handler->handle($request);
        }

        if (in_array($origin, self::ALLOWED_ORIGINS, true)) {
            $response = $response
                ->withHeader('Access-Control-Allow-Origin', $origin)
                ->withHeader('Access-Control-Allow-Credentials', 'true')
                ->withHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE, OPTIONS')
                ->withHeader('Access-Control-Allow-Headers', 'Authorization, Content-Type')
                ->withHeader('Access-Control-Max-Age', '86400');
        }

        return $response;
    }
}
```

## API8:2025 - Security Misconfiguration › Verbose Error Responses

```php
<?php

declare(strict_types=1);

// VULNERABLE: Leaking stack traces and internal details in production
class ErrorHandler
{
    public function handle(\Throwable $e): JsonResponse
    {
        return new JsonResponse([
            'error' => $e->getMessage(),
            'trace' => $e->getTraceAsString(),     // Exposes internal file paths
            'file' => $e->getFile(),                 // Exposes server directory structure
            'query' => $this->lastQuery,             // Exposes SQL queries
        ], 500);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Environment-aware error handling
class ErrorHandler
{
    public function __construct(
        private readonly string $environment,
        private readonly LoggerInterface $logger,
    ) {}

    public function handle(\Throwable $e): JsonResponse
    {
        $errorId = bin2hex(random_bytes(8));
        $this->logger->error('API error', [
            'error_id' => $errorId,
            'exception' => $e,
        ]);

        if ($this->environment === 'dev') {
            return new JsonResponse([
                'error' => $e->getMessage(),
                'error_id' => $errorId,
                'trace' => $e->getTraceAsString(),
            ], 500);
        }

        // Production: generic message with correlation ID
        return new JsonResponse([
            'error' => 'An internal error occurred',
            'error_id' => $errorId,
        ], 500);
    }
}
```

## API8:2025 - Security Misconfiguration › Unnecessary HTTP Methods

```php
<?php

declare(strict_types=1);

// VULNERABLE: Catch-all route responds to any HTTP method
#[Route('/api/users/{id}')]
public function handleUser(Request $request, int $id): JsonResponse
{
    // TRACE and other methods are accepted
    // ...
}

// SECURE: Explicit method restrictions
#[Route('/api/users/{id}', methods: ['GET', 'PUT'])]
public function handleUser(Request $request, int $id): JsonResponse
{
    // Only GET and PUT accepted; all others return 405 Method Not Allowed
    // ...
}
```

## API9:2025 - Improper Inventory Management

```php
<?php

declare(strict_types=1);

// VULNERABLE: Old API version still active with known vulnerability
// /api/v1/users - no rate limiting, no auth, returns sensitive fields
// /api/v2/users - properly secured with auth, rate limiting, and field filtering
// v1 was never decommissioned

// VULNERABLE: Debug endpoint left in production
#[Route('/api/debug/phpinfo')]
public function debugInfo(): Response
{
    ob_start();
    phpinfo();
    $info = ob_get_clean();

    return new Response($info);
}

// VULNERABLE: Test endpoint with hardcoded credentials
#[Route('/api/test/login')]
public function testLogin(): JsonResponse
{
    $token = $this->auth->login('admin@example.com', 'test123');

    return new JsonResponse(['token' => $token]);
}
```

```php
<?php

declare(strict_types=1);

// SECURE: API version deprecation middleware
final class ApiVersionMiddleware
{
    private const array SUPPORTED_VERSIONS = ['v3', 'v2'];
    private const array DEPRECATED_VERSIONS = ['v2'];
    private const array REMOVED_VERSIONS = ['v1'];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $version = $this->extractVersion($request->getUri()->getPath());

        if (in_array($version, self::REMOVED_VERSIONS, true)) {
            return new JsonResponse([
                'error' => 'This API version has been removed',
                'migration_guide' => 'https://docs.example.com/api/migration',
            ], 410); // 410 Gone
        }

        $response = $handler->handle($request);

        if (in_array($version, self::DEPRECATED_VERSIONS, true)) {
            $response = $response
                ->withHeader('Deprecation', 'true')
                ->withHeader('Sunset', 'Sat, 01 Jun 2030 00:00:00 GMT' // example date)
                ->withHeader('Link', '<https://api.example.com/v3>; rel="successor-version"');
        }

        return $response;
    }

    private function extractVersion(string $path): string
    {
        if (preg_match('#/api/(v\d+)/#', $path, $matches)) {
            return $matches[1];
        }

        return 'unknown';
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Ensure debug/test routes are environment-gated
if ($_ENV['APP_ENV'] === 'dev') {
    $router->addRoute('GET', '/api/debug/routes', [DebugController::class, 'routes']);
}

// In Symfony: use the when() condition
// config/routes/dev/debug.yaml (only loaded in dev environment)
```

## API10:2025 - Unsafe Consumption of APIs

```php
<?php

declare(strict_types=1);

// VULNERABLE: Trusting third-party API response without validation
class PaymentService
{
    public function processPayment(Order $order): void
    {
        $response = $this->httpClient->request('POST', 'https://payment-provider.com/charge', [
            'json' => ['amount' => $order->getTotal(), 'currency' => 'USD'],
        ]);

        $data = json_decode($response->getBody()->getContents(), true);

        // Blindly trusting the response
        $order->setStatus($data['status']);           // Could be any string
        $order->setTransactionId($data['tx_id']);     // Could contain injection payload
        $order->setAmountCharged($data['charged']);   // Could differ from requested amount
        $this->em->flush();
    }
}

// VULNERABLE: Disabling SSL verification
$response = $this->httpClient->request('GET', $url, [
    'verify' => false, // Man-in-the-middle attack possible
]);
```

```php
<?php

declare(strict_types=1);

// SECURE: Validate and sanitize third-party API responses
class PaymentService
{
    public function processPayment(Order $order): void
    {
        $response = $this->httpClient->request('POST', 'https://payment-provider.com/charge', [
            'json' => ['amount' => $order->getTotal(), 'currency' => 'USD'],
            'verify' => true,          // Enforce TLS (default, but explicit is good)
            'timeout' => 10,           // Prevent hung connections
            'connect_timeout' => 5,
        ]);

        if ($response->getStatusCode() !== 200) {
            throw new PaymentException('Payment API returned non-200 status');
        }

        $data = json_decode($response->getBody()->getContents(), true, 512, JSON_THROW_ON_ERROR);

        // Validate response schema
        $status = $data['status'] ?? null;
        if (!in_array($status, ['success', 'failed', 'pending'], true)) {
            throw new PaymentException('Unexpected payment status: ' . var_export($status, true));
        }

        $txId = $data['tx_id'] ?? null;
        if (!is_string($txId) || !preg_match('/^[a-zA-Z0-9_-]{10,64}$/', $txId)) {
            throw new PaymentException('Invalid transaction ID format');
        }

        $charged = $data['charged'] ?? null;
        if (!is_numeric($charged) || (float) $charged !== (float) $order->getTotal()) {
            throw new PaymentException('Charged amount does not match order total');
        }

        $order->setStatus($status);
        $order->setTransactionId($txId);
        $order->setAmountCharged((float) $charged);
        $this->em->flush();
    }
}
```

## GraphQL-Specific Security › Introspection Enabled in Production

```php
<?php

declare(strict_types=1);

// VULNERABLE: Introspection enabled in production
// An attacker can send: { __schema { types { name fields { name type { name } } } } }
// This reveals every type, field, and relationship in the API

// SECURE: Disable introspection in production (webonyx/graphql-php)
use GraphQL\GraphQL;
use GraphQL\Validator\Rules\DisableIntrospection;
use GraphQL\Validator\DocumentValidator;

if ($_ENV['APP_ENV'] === 'prod') {
    DocumentValidator::addRule(new DisableIntrospection());
}
```

## GraphQL-Specific Security › Query Depth and Complexity Limits

```graphql
# VULNERABLE: Deeply nested query causing N+1 and exponential load
{
  users {
    posts {
      comments {
        author {
          posts {
            comments {
              author {
                # ...infinite nesting
              }
            }
          }
        }
      }
    }
  }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Enforce query depth and complexity limits (webonyx/graphql-php)
use GraphQL\GraphQL;
use GraphQL\Validator\DocumentValidator;
use GraphQL\Validator\Rules\QueryDepth;
use GraphQL\Validator\Rules\QueryComplexity;

$validationRules = array_merge(
    DocumentValidator::defaultRules(),
    [
        new QueryDepth(7),           // Maximum nesting depth of 7
        new QueryComplexity(200),    // Maximum query complexity score of 200
    ]
);

$result = GraphQL::executeQuery(
    schema: $schema,
    source: $query,
    variableValues: $variables,
    validationRules: $validationRules,
);
```

## GraphQL-Specific Security › Batching Attacks

```json
// VULNERABLE: Batch of login attempts in a single request
[
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password1\") { token } }" },
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password2\") { token } }" },
  { "query": "mutation { login(email: \"admin@example.com\", password: \"password3\") { token } }" }
]
```

```php
<?php

declare(strict_types=1);

// SECURE: Limit batch size without consuming the downstream request body.
// Read the PSR-7 stream, but rewind before/after so later handlers still see it.
final class GraphQLBatchMiddleware
{
    private const int MAX_BATCH_SIZE = 5;

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        $stream = $request->getBody();
        if ($stream->isSeekable()) {
            $stream->rewind();
        }
        $raw = $stream->getContents();
        if ($stream->isSeekable()) {
            $stream->rewind();
        }

        try {
            $body = json_decode($raw, true, 512, JSON_THROW_ON_ERROR);
        } catch (\JsonException) {
            return new JsonResponse(['error' => 'Invalid JSON payload'], 400);
        }

        if (is_array($body) && array_is_list($body) && count($body) > self::MAX_BATCH_SIZE) {
            return new JsonResponse([
                'error' => 'Batch size exceeds maximum of ' . self::MAX_BATCH_SIZE,
            ], 400);
        }

        return $handler->handle($request);
    }
}
```

## GraphQL-Specific Security › Field Suggestion Information Leakage

```json
// Query: { users { pasword } }
// Response:
{
  "errors": [
    {
      "message": "Cannot query field 'pasword' on type 'User'. Did you mean 'password_hash' or 'password_reset_token'?"
    }
  ]
}
```

```php
<?php

declare(strict_types=1);

use GraphQL\Error\Error;
use GraphQL\Error\FormattedError;
use GraphQL\GraphQL;

// SECURE: Register a custom error formatter that strips the "Did you mean …?"
// suggestion tail from validation messages before returning errors to clients.
// Field suggestions leak the schema even when introspection is disabled.
$formatter = static function (Error $error): array {
    $formatted = FormattedError::createFromException($error);
    $formatted['message'] = preg_replace(
        '/\s*Did you mean[^?]*\?\s*$/u',
        '',
        (string) $formatted['message']
    );
    return $formatted;
};

$result  = GraphQL::executeQuery($schema, $query);
$output  = $result->setErrorFormatter($formatter)->toArray();
```

## GraphQL-Specific Security › N+1 Query DoS

```php
<?php

declare(strict_types=1);

// VULNERABLE: Each user's posts resolved individually (N+1)
$resolvers = [
    'User' => [
        'posts' => function (User $user): array {
            // Called once per user in the result set - if 100 users, 100 queries
            return $this->postRepository->findBy(['author' => $user->getId()]);
        },
    ],
];

// SECURE: Use DataLoader pattern to batch resolve
use GraphQL\Deferred;

$postLoader = new DataLoader(function (array $userIds): array {
    // Single query: SELECT * FROM posts WHERE author_id IN (?, ?, ...)
    $posts = $this->postRepository->findBy(['author' => $userIds]);

    // Group posts by user ID
    $grouped = [];
    foreach ($posts as $post) {
        $grouped[$post->getAuthorId()][] = $post;
    }

    return array_map(fn (int $id) => $grouped[$id] ?? [], $userIds);
});

$resolvers = [
    'User' => [
        'posts' => function (User $user) use ($postLoader): Deferred {
            $postLoader->load($user->getId());

            return new Deferred(fn () => $postLoader->resolve($user->getId()));
        },
    ],
];
```

## REST API Security › Versioning Security

```php
<?php

declare(strict_types=1);

// SECURE: Apply security middleware to ALL active API versions
$app->group('/api', function (RouteCollectorProxy $group) {
    // Shared security middleware applied to entire /api group
    // This covers v1, v2, and all future versions
})->add(new AuthenticationMiddleware())
  ->add(new RateLimitMiddleware())
  ->add(new CorsMiddleware());
```

## REST API Security › Content-Type Validation

```php
<?php

declare(strict_types=1);

// VULNERABLE: No content-type validation - accepts any format
class ApiController
{
    public function create(Request $request): JsonResponse
    {
        // PHP itself only parses application/x-www-form-urlencoded and
        // multipart/form-data into $_POST. JSON/XML must be handled manually
        // or by framework middleware. $request->toArray() here relies on
        // whatever framework decoder is wired up — if that silently accepts
        // text/xml, you may end up with XXE or unexpected parser behavior.
        $data = $request->toArray();

        return new JsonResponse($data);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Strict Content-Type enforcement middleware
final class ContentTypeMiddleware
{
    private const array ALLOWED_CONTENT_TYPES = [
        'application/json',
        'application/json; charset=utf-8',
    ];

    public function process(Request $request, RequestHandlerInterface $handler): Response
    {
        if (in_array($request->getMethod(), ['POST', 'PUT', 'PATCH'], true)) {
            $contentType = strtolower(trim($request->getHeaderLine('Content-Type')));

            if (!in_array($contentType, self::ALLOWED_CONTENT_TYPES, true)) {
                return new JsonResponse(
                    ['error' => 'Unsupported Content-Type. Use application/json.'],
                    415 // 415 Unsupported Media Type
                );
            }
        }

        return $handler->handle($request);
    }
}
```

## REST API Security › HATEOAS Abuse

```php
<?php

declare(strict_types=1);

// VULNERABLE: Dynamic link generation using user-controlled input
class OrderController
{
    public function show(Order $order, Request $request): JsonResponse
    {
        return new JsonResponse([
            'id' => $order->getId(),
            'total' => $order->getTotal(),
            '_links' => [
                'self' => $request->getUri() . '/orders/' . $order->getId(),
                // If the Host header is spoofed, links point to attacker's domain
                'cancel' => $request->getSchemeAndHttpHost() . '/api/orders/' . $order->getId() . '/cancel',
            ],
        ]);
    }
}
```

```php
<?php

declare(strict_types=1);

// SECURE: Use a configured base URL, not request-derived values
class OrderController
{
    public function __construct(
        private readonly string $apiBaseUrl, // Injected from config: 'https://api.example.com'
    ) {}

    public function show(Order $order): JsonResponse
    {
        $orderId = $order->getId();

        return new JsonResponse([
            'id' => $orderId,
            'total' => $order->getTotal(),
            '_links' => [
                'self' => ['href' => $this->apiBaseUrl . '/orders/' . $orderId],
                'cancel' => $order->isCancellable()
                    ? ['href' => $this->apiBaseUrl . '/orders/' . $orderId . '/cancel']
                    : null,
            ],
        ]);
    }
}
```
