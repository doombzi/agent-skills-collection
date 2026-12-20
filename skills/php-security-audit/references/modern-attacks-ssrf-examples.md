<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Modern Attacks — SSRF Code Examples

Full code for the SSRF section of `modern-attacks.md`: cloud metadata and IMDSv2 chain, DNS-rebinding-vulnerable vs IP-pinned fetch, URL-validation bypasses, `SafeUrlFetcher`, and Symfony/Laravel/TYPO3 patterns. Note: `SafeUrlFetcher` as written validates DNS then fetches by hostname, so pair it with IP pinning (`CURLOPT_RESOLVE`, see DNS rebinding example) to close the rebinding window. The pinning example resolves with `gethostbyname()` (IPv4 only); production code must validate every A/AAAA answer and pin the one it connects to.

## Cloud Metadata Attacks

Cloud providers expose instance metadata at well-known IP addresses. An SSRF vulnerability can leak IAM credentials, API tokens, and configuration data.

```php
<?php
declare(strict_types=1);

// VULNERABLE: Fetches any URL the user provides
function fetchUrl(string $url): string
{
    return file_get_contents($url);
}

// Attacker payload examples:
// AWS IMDSv1: http://169.254.169.254/latest/meta-data/iam/security-credentials/
// AWS IMDSv2: requires token header but SSRF can chain requests
// GCP: http://metadata.google.internal/computeMetadata/v1/instance/service-accounts/default/token
// Azure: http://169.254.169.254/metadata/identity/oauth2/token?api-version=2018-02-01
// Digital Ocean: http://169.254.169.254/metadata/v1/
```

**AWS IMDSv2 bypass**: IMDSv2 requires a PUT request to obtain a session token. If the SSRF allows control over HTTP method and headers, an attacker can still reach IMDSv2:

```php
<?php
declare(strict_types=1);

// VULNERABLE: Attacker can control method and headers via cURL options
function fetchWithOptions(string $url, string $method = 'GET', array $headers = []): string
{
    $ch = curl_init($url);
    curl_setopt($ch, CURLOPT_CUSTOMREQUEST, $method);
    curl_setopt($ch, CURLOPT_HTTPHEADER, $headers);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    $result = curl_exec($ch);
    curl_close($ch);
    return $result ?: '';
}

// Attack chain for IMDSv2:
// Step 1: PUT http://169.254.169.254/latest/api/token with X-aws-ec2-metadata-token-ttl-seconds: 21600
// Step 2: GET http://169.254.169.254/latest/meta-data/ with X-aws-ec2-metadata-token: <token>
```

## DNS Rebinding Attacks

DNS rebinding bypasses IP-based SSRF protections by resolving a domain to a safe IP during validation, then to an internal IP during the actual request.

```php
<?php
declare(strict_types=1);

// VULNERABLE: DNS rebinding attack - TOCTOU between validation and request
function fetchUrlWithDnsCheck(string $url): string
{
    $parsed = parse_url($url);
    $host = $parsed['host'] ?? '';

    // Check 1: Resolve DNS and validate IP (attacker's DNS returns public IP)
    $ip = gethostbyname($host);
    if (isInternalIp($ip)) {
        throw new \RuntimeException('Internal IP not allowed');
    }

    // Time passes... attacker's DNS TTL expires, now resolves to 169.254.169.254
    // Check 2: Actual request uses re-resolved DNS (now points to internal IP)
    return file_get_contents($url);  // Fetches internal resource
}

// SECURE: Pin the resolved IP and connect directly to it
function fetchUrlSafe(string $url): string
{
    $parsed = parse_url($url);
    $host = $parsed['host'] ?? '';

    // Resolve DNS once
    $ip = gethostbyname($host);
    if (isInternalIp($ip)) {
        throw new \RuntimeException('Internal IP not allowed');
    }

    // Connect directly to the resolved IP, not the hostname
    $ch = curl_init();
    curl_setopt($ch, CURLOPT_URL, $url);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_FOLLOWLOCATION, false);  // No redirects
    curl_setopt($ch, CURLOPT_RESOLVE, [$host . ':80:' . $ip, $host . ':443:' . $ip]);
    curl_setopt($ch, CURLOPT_TIMEOUT, 10);

    $result = curl_exec($ch);
    curl_close($ch);

    return $result ?: '';
}
```

## URL Validation Bypass Techniques

Attackers use various encoding techniques to bypass URL validation.

```php
<?php
declare(strict_types=1);

// Bypass techniques that a naive validator might miss:

// 1. Decimal IP encoding: http://2130706433 = http://127.0.0.1
// 2. Octal IP encoding: http://0177.0.0.1 = http://127.0.0.1
// 3. Hex IP encoding: http://0x7f000001 = http://127.0.0.1
// 4. IPv6 shorthand: http://[::1] = http://127.0.0.1
// 5. IPv6-mapped IPv4: http://[::ffff:127.0.0.1]
// 6. URL encoding: http://%31%32%37%2e%30%2e%30%2e%31
// 7. Redirects: http://attacker.com/redirect?to=http://169.254.169.254
// 8. DNS pointing to internal: attacker.com A record -> 127.0.0.1
// 9. URL fragment/auth: http://expected.com@attacker.com
// 10. Null bytes: http://expected.com%00.attacker.com

// VULNERABLE: Blocklist-based validation
function isAllowedUrlWeak(string $url): bool
{
    $host = parse_url($url, PHP_URL_HOST);
    $blocked = ['localhost', '127.0.0.1', '::1', '169.254.169.254'];
    return !in_array($host, $blocked, true);  // Bypassed by encoding tricks
}
```

## Safe URL Fetching with Allowlists

```php
<?php
declare(strict_types=1);

final class SafeUrlFetcher
{
    /** @var list<string> */
    private array $allowedHosts;

    /** @var list<string> */
    private array $allowedSchemes = ['https'];

    private int $maxRedirects = 0;

    private int $timeoutSeconds = 10;

    /**
     * @param list<string> $allowedHosts Explicitly allowed hostnames
     */
    public function __construct(array $allowedHosts)
    {
        $this->allowedHosts = $allowedHosts;
    }

    /**
     * Fetch a URL with strict validation.
     *
     * @throws \InvalidArgumentException If the URL fails validation
     * @throws \RuntimeException If the request fails
     */
    public function fetch(string $url): string
    {
        $this->validateUrl($url);

        $ch = curl_init();
        curl_setopt_array($ch, [
            CURLOPT_URL => $url,
            CURLOPT_RETURNTRANSFER => true,
            CURLOPT_FOLLOWLOCATION => $this->maxRedirects > 0,
            CURLOPT_MAXREDIRS => $this->maxRedirects,
            CURLOPT_TIMEOUT => $this->timeoutSeconds,
            CURLOPT_PROTOCOLS => CURLPROTO_HTTPS,  // Only HTTPS
            CURLOPT_REDIR_PROTOCOLS => CURLPROTO_HTTPS,
            CURLOPT_SSL_VERIFYPEER => true,
            CURLOPT_SSL_VERIFYHOST => 2,
        ]);

        $result = curl_exec($ch);
        $error = curl_error($ch);
        curl_close($ch);

        if ($result === false) {
            throw new \RuntimeException('Request failed: ' . $error);
        }

        return $result;
    }

    private function validateUrl(string $url): void
    {
        $parsed = parse_url($url);

        if ($parsed === false || !isset($parsed['host'], $parsed['scheme'])) {
            throw new \InvalidArgumentException('Invalid URL');
        }

        // Allowlist scheme
        if (!in_array(strtolower($parsed['scheme']), $this->allowedSchemes, true)) {
            throw new \InvalidArgumentException('Scheme not allowed: ' . $parsed['scheme']);
        }

        // Allowlist host
        $host = strtolower($parsed['host']);
        if (!in_array($host, $this->allowedHosts, true)) {
            throw new \InvalidArgumentException('Host not allowed: ' . $host);
        }

        // Reject URL credentials (user:pass@host)
        if (isset($parsed['user']) || isset($parsed['pass'])) {
            throw new \InvalidArgumentException('URL credentials not allowed');
        }

        // Resolve DNS and verify not internal
        $ip = gethostbyname($host);
        if ($this->isInternalIp($ip)) {
            throw new \InvalidArgumentException('Resolved IP is internal');
        }
    }

    private function isInternalIp(string $ip): bool
    {
        return filter_var(
            $ip,
            FILTER_VALIDATE_IP,
            FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE
        ) === false;
    }
}
```

## Framework Patterns for SSRF Prevention

### Symfony HttpClient

```php
<?php
declare(strict_types=1);

use Symfony\Component\HttpClient\HttpClient;
use Symfony\Component\HttpClient\NoPrivateNetworkHttpClient;

// SECURE: Symfony's built-in protection against private network access
$client = HttpClient::create();
$safeClient = new NoPrivateNetworkHttpClient($client);

// This will throw TransportException if the resolved IP is private
$response = $safeClient->request('GET', $userProvidedUrl);
```

### Laravel HTTP Client

```php
<?php
declare(strict_types=1);

use Illuminate\Support\Facades\Http;

// SECURE: Validate before making request
final class WebhookService
{
    /** @var list<string> */
    private const array ALLOWED_HOSTS = ['api.example.com', 'hooks.slack.com'];

    public function sendWebhook(string $url, array $payload): void
    {
        $host = parse_url($url, PHP_URL_HOST);

        if (!in_array($host, self::ALLOWED_HOSTS, true)) {
            throw new \InvalidArgumentException('Webhook host not allowed');
        }

        Http::timeout(10)
            ->withOptions(['allow_redirects' => false])
            ->post($url, $payload);
    }
}
```

### TYPO3 Request Handling

```php
<?php
declare(strict_types=1);

use TYPO3\CMS\Core\Http\RequestFactory;

// SECURE: Use TYPO3 RequestFactory with validated URLs
final class ExternalResourceFetcher
{
    public function __construct(
        private readonly RequestFactory $requestFactory,
    ) {}

    public function fetch(string $url): string
    {
        // Validate URL against allowlist before making request
        if (!$this->isAllowedUrl($url)) {
            throw new \InvalidArgumentException('URL not allowed');
        }

        $response = $this->requestFactory->request($url, 'GET', [
            'timeout' => 10,
            'allow_redirects' => false,
        ]);

        return $response->getBody()->getContents();
    }

    private function isAllowedUrl(string $url): bool
    {
        $parsed = parse_url($url);
        $host = strtolower($parsed['host'] ?? '');
        $scheme = strtolower($parsed['scheme'] ?? '');

        // Allowlist approach
        $allowedHosts = ['api.trusted-service.com'];
        return $scheme === 'https' && in_array($host, $allowedHosts, true);
    }
}
```

## Detection Patterns

```php
// Grep patterns for potential SSRF vulnerabilities:
$ssrfPatterns = [
    'file_get_contents(\$',        // Dynamic URL in file_get_contents
    'curl_setopt.*CURLOPT_URL',    // cURL with dynamic URL
    'fopen\(\$.*https?:',          // fopen with remote URL
    'new \SoapClient\(\$',         // SOAP with user-controlled WSDL
    'simplexml_load_file\(\$',     // XML loading from remote
    'readfile\(\$',                // readfile with dynamic path
    'copy\(\$.*,',                 // copy() with remote source
    'get_headers\(\$',             // get_headers with dynamic URL
    'gethostbyname\(\$',           // DNS resolution of user input
];
```
