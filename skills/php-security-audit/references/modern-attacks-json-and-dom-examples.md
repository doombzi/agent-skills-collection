<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attacks — JSON Prototype Pollution and DOM XSS Code Examples

Full code for the prototype-pollution and CodeQL `js/xss-through-dom` sections of `modern-attacks.md`: JSON key sanitizers, `SecureJsonDecoder`, Symfony DTO and Laravel validation patterns, and the boolean-validator vs return-sanitized-value CodeQL patterns.

## JSON Key Injection in API Payloads

```php
<?php
declare(strict_types=1);

// VULNERABLE: PHP API that stores and forwards JSON without sanitization
final class ApiControllerUnsafe
{
    public function updateSettings(Request $request): JsonResponse
    {
        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

        // Attacker sends: {"__proto__": {"isAdmin": true}, "name": "Mallory"}
        // PHP itself is unaffected, but if this data is:
        // 1. Stored in DB and later consumed by JavaScript frontend
        // 2. Forwarded to a Node.js microservice
        // 3. Rendered as JSON in a <script> tag
        // ...the __proto__ key can pollute JavaScript Object.prototype

        $this->settingsRepository->save($data);  // Stored with __proto__ key

        return new JsonResponse(['status' => 'ok']);
    }
}

// SECURE: Sanitize dangerous keys from JSON input
final class JsonSanitizer
{
    /** @var list<string> */
    private const array DANGEROUS_KEYS = [
        '__proto__',
        'prototype',
        'constructor',
    ];

    /**
     * Recursively remove dangerous keys from parsed JSON data.
     */
    public static function sanitize(mixed $data): mixed
    {
        if (is_array($data)) {
            $cleaned = [];
            foreach ($data as $key => $value) {
                if (is_string($key) && in_array($key, self::DANGEROUS_KEYS, true)) {
                    continue;  // Skip dangerous keys
                }
                $cleaned[$key] = self::sanitize($value);
            }
            return $cleaned;
        }

        return $data;
    }
}

// SECURE: API controller with sanitization
final class ApiControllerSafe
{
    public function updateSettings(Request $request): JsonResponse
    {
        $data = json_decode($request->getContent(), true, 512, JSON_THROW_ON_ERROR);

        // Remove dangerous keys before processing
        $data = JsonSanitizer::sanitize($data);

        // Validate with explicit schema
        $validated = $this->validateSchema($data, [
            'name' => 'string',
            'theme' => 'string',
            'language' => 'string',
        ]);

        $this->settingsRepository->save($validated);

        return new JsonResponse(['status' => 'ok']);
    }

    /**
     * Schema-based validation: only allow expected keys and types.
     * This is the strongest defense against key injection.
     */
    private function validateSchema(array $data, array $schema): array
    {
        $result = [];
        foreach ($schema as $key => $type) {
            if (isset($data[$key]) && gettype($data[$key]) === $type) {
                $result[$key] = $data[$key];
            }
        }
        return $result;
    }
}
```

## Safe JSON Processing in PHP

```php
<?php
declare(strict_types=1);

/**
 * Secure JSON decoder that validates structure and prevents injection.
 */
final class SecureJsonDecoder
{
    /**
     * Decode JSON with strict validation.
     *
     * @param string $json Raw JSON string
     * @param int $maxDepth Maximum nesting depth (prevents DoS via deep nesting)
     * @param int $maxSize Maximum JSON string size in bytes
     * @return array<string, mixed> Decoded and validated data
     */
    public static function decode(
        string $json,
        int $maxDepth = 10,
        int $maxSize = 1_048_576  // 1 MB
    ): array {
        if (strlen($json) > $maxSize) {
            throw new \InvalidArgumentException('JSON payload exceeds maximum size');
        }

        $data = json_decode($json, true, $maxDepth, JSON_THROW_ON_ERROR);

        if (!is_array($data)) {
            throw new \InvalidArgumentException('JSON root must be an object or array');
        }

        return self::removePrototypePollutionKeys($data);
    }

    private static function removePrototypePollutionKeys(array $data): array
    {
        $cleaned = [];

        foreach ($data as $key => $value) {
            if (is_string($key) && in_array($key, ['__proto__', 'prototype', 'constructor'], true)) {
                continue;
            }

            $cleaned[$key] = is_array($value)
                ? self::removePrototypePollutionKeys($value)
                : $value;
        }

        return $cleaned;
    }
}
```

## Framework Patterns

### Symfony JSON Validation

```php
<?php
declare(strict_types=1);

use Symfony\Component\Validator\Constraints as Assert;
use Symfony\Component\Serializer\SerializerInterface;

// SECURE: Use Symfony Serializer with strict DTO mapping
final class SettingsDto
{
    public function __construct(
        #[Assert\NotBlank]
        #[Assert\Length(max: 255)]
        public readonly string $name,

        #[Assert\Choice(choices: ['light', 'dark'])]
        public readonly string $theme = 'light',
    ) {}
    // Only declared properties are mapped - __proto__ is ignored
}

final class SettingsController
{
    public function update(
        Request $request,
        SerializerInterface $serializer,
    ): JsonResponse {
        $dto = $serializer->deserialize(
            $request->getContent(),
            SettingsDto::class,
            'json'
        );

        // Only name and theme are accessible - prototype pollution impossible
        return new JsonResponse(['status' => 'updated']);
    }
}
```

### Laravel JSON Validation

```php
<?php
declare(strict_types=1);

use Illuminate\Http\Request;

// SECURE: Laravel validation acts as schema enforcement
final class SettingsController
{
    public function update(Request $request): JsonResponse
    {
        // Only validated keys are returned - __proto__ is excluded
        $validated = $request->validate([
            'name' => 'required|string|max:255',
            'theme' => 'in:light,dark',
            'language' => 'string|max:10',
        ]);

        // $validated only contains name, theme, language
        Settings::updateOrCreate(['user_id' => auth()->id()], $validated);

        return response()->json(['status' => 'updated']);
    }
}
```

## Detection Patterns

```php
// Grep patterns for potential prototype pollution vectors:
$prototypePollutionPatterns = [
    'json_decode.*true.*\$_',             // Decoding superglobals to arrays
    'json_decode.*getContent',             // Decoding request body without validation
    'echo.*json_encode\(\$',              // Echoing unsanitized JSON to frontend
    'JsonResponse\(\$data\)',              // Returning unvalidated data as JSON
    'response\(\)->json\(\$request',      // Forwarding raw request data
    '<script>.*var.*=.*json_encode',       // Embedding JSON in HTML script tags
];
```

## CodeQL `js/xss-through-dom` Remediation

### Overview

CodeQL's `js/xss-through-dom` query tracks taint from DOM sources (e.g., `element.getAttribute()`, `document.querySelector().dataset`) to DOM sinks (e.g., `script.src`, `element.innerHTML`). This is a common finding in frontend code that reads configuration from `data-*` attributes and uses the values to load scripts or set HTML content.

### Why Boolean Validation Does Not Work

CodeQL performs taint tracking through the entire data flow. A boolean validation function (returning `true`/`false`) does **not** break the taint chain because the original tainted value is still used at the sink:

```javascript
// BAD: Boolean check -- CodeQL still tracks taint through cfgPath
function isSafeUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    return parsed.origin === window.location.origin;
  } catch {
    return false;
  }
}

const cfgPath = el.getAttribute('data-config');
if (!isSafeUrl(cfgPath)) return;
script.src = cfgPath;  // CodeQL alert: js/xss-through-dom
```

The variable `cfgPath` remains tainted regardless of the boolean check. CodeQL (correctly) identifies that an attacker who controls the DOM attribute value can still reach the sink.

### Correct Pattern: Return a Sanitized Value

To break CodeQL's taint chain, the sanitizer must return a **new constructed value** rather than the original input:

```javascript
// GOOD: Return sanitized value -- breaks taint chain
function sanitizeScriptUrl(url) {
  try {
    const parsed = new URL(url, window.location.origin);
    if (parsed.origin !== window.location.origin) {
      return null;
    }
    return parsed.href;  // New string from URL constructor
  } catch {
    return null;
  }
}

const safeUrl = sanitizeScriptUrl(el.getAttribute('data-config'));
if (!safeUrl) return;
script.src = safeUrl;  // No alert -- safeUrl is a new value
```

The key insight: `parsed.href` is a **new string** produced by the `URL` constructor, not the original tainted input. CodeQL recognizes that the `URL` constructor normalizes and reconstructs the value, breaking the taint chain.

### Common Scenarios

| DOM Source | DOM Sink | Fix Pattern |
|-----------|----------|-------------|
| `el.getAttribute('data-src')` | `script.src` | Return `new URL(...).href` |
| `el.dataset.template` | `el.innerHTML` | Use `textContent` or a sanitizer library (DOMPurify) |
| `el.getAttribute('data-url')` | `window.location` | Return `new URL(...).href` with origin check |
| `el.getAttribute('data-path')` | `fetch(...)` | Return `new URL(...).pathname` with allowlist |

### Detection Patterns

```
# Grep patterns for potential js/xss-through-dom vectors:
getAttribute\(.*\).*\.src\s*=
getAttribute\(.*\).*\.href\s*=
getAttribute\(.*\).*innerHTML\s*=
\.dataset\..*\.src\s*=
\.dataset\..*innerHTML\s*=
```
