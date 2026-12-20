<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Lufox Digital GmbH -->

# Frontend / Client-Side Security Reference

Client-side JavaScript runs untrusted: attackers can manipulate the DOM,
intercept messages, and abuse browser APIs. Worked code is in
`frontend-security-examples.md` (see Detail Files).

Standards: OWASP A03/A05/A07/A04:2021; CWE-79 (XSS), CWE-346 (Origin
Validation), CWE-598 (GET with sensitive query strings), CWE-922 (insecure
storage of sensitive information).

## 1. DOM-Based XSS

DOM-based XSS occurs entirely in the browser when untrusted data from a
**source** flows into a dangerous **sink** without sanitization; unlike
reflected or stored XSS, the payload never reaches the server.

**Sinks** (parse HTML or execute code): `element.innerHTML`,
`element.outerHTML`, `element.insertAdjacentHTML()`, `document.write()` /
`document.writeln()`, `eval()`, `Function(string)`, `setTimeout(string, ms)`
and `setInterval(string, ms)` (implicit `eval`), jQuery `.html()` (delegates
to `innerHTML`), `.append()` / `.prepend()` (parse HTML strings), and
`location.href = ...` / `location.assign()` (can navigate to `javascript:`
URLs).

**Sources:** fully attacker-controlled — `location.hash`, `location.search`,
`location.href`, `document.URL`, `window.name` (set by the opener, persists
across navigations), `postMessage` data. Partially: `document.referrer`,
`document.cookie` (subdomain/XSS injection). Web Storage falls with prior XSS.

**Tracing:** find source reads (`location.*`, `document.referrer`,
`window.name`, `postMessage` handlers); follow each value through
assignments, parameters, and returns; check context-matched sanitization
(HTML entity encoding for HTML sinks, JS escaping for JS sinks); flag any
sink reached; verify with a proof-of-concept URL or message.

**Fixes:** `textContent` and DOM APIs (`createElement` + `textContent`)
instead of markup strings, function references instead of string timers,
jQuery `.text()` instead of `.html()`, DOMPurify only where HTML rendering
is genuinely required. `setAttribute` is not blanket-safe for `href`/`src`
(unvalidated schemes) or `on*` attributes. Deploy CSP with `script-src`
restrictions and nonces; audit jQuery `.html()`/`.append()`/`.prepend()`/`.after()`.

A URL that passed a scheme allowlist is still not safe to interpolate into a
quoted HTML attribute. The WHATWG parser keeps `"`, `'` and backtick
unescaped in the host: `new URL('https://x"onmouseover=alert(1)//').href`
returns the quote unchanged (Node 26.13, Chromium 143), so
`` `<a href="${url.href}">` `` breaks out of the attribute and adds a handler.
Set the property instead of building markup (`link.href = url.href`), or
attribute-escape `& " ' < >`.

**Detection** — `grep -rnP` (PCRE); POSIX-ERE grep needs `[[:space:]]` for `\s`:

```bash
grep -rnP '\.(innerHTML|outerHTML)\s*=|document\.write(ln)?\s*\(|\beval\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '(setTimeout|setInterval)\s*\(\s*['\''"`]|new\s+Function\s*\(|\.insertAdjacentHTML\s*\(' --include='*.js' --include='*.ts' --include='*.jsx' --include='*.tsx' .
grep -rnP '\$\(.*\)\.(html|append)\s*\(' --include='*.js' --include='*.ts' .
```

## 2. Subresource Integrity (SRI)

Without SRI, a compromised CDN injects code into every site loading from
it. Use it **always** for third-party CDN resources, **recommended** for
any domain you do not fully control, **optional** for your own origin.
Algorithms: `sha256`, `sha384` (default), `sha512`. Several hashes may be
listed, but the browser uses only the strongest algorithm present (any
match within it passes), so weaker hashes are not a fallback.
Cross-origin SRI requires `crossorigin="anonymous"` and an
`Access-Control-Allow-Origin` header from the serving host; without either,
the response is opaque to the integrity check and the browser blocks the
resource. Automate hash generation in the build; monitor mismatches in CSP
violation reports.

**Detection:** external `<script src="https://...">` / `<link href="https://...">`
tags with no `integrity` attribute:

```
<script[^>]+src=["']https?://[^"']+["'][^>]*>  (without 'integrity' in the tag)
<link[^>]+href=["']https?://[^"']+["'][^>]*>   (without 'integrity' in the tag)
```

## 3. postMessage Security

Two classes: **receiving** untrusted messages (missing origin validation —
any window can iframe the page and send data that becomes XSS at
`innerHTML`) and **sending** to untrusted origins (wildcard
`targetOrigin: '*'` delivers secrets to whatever origin the child frame
navigated to). Structured clone can transfer `Blob`, `ArrayBuffer`, `File`,
and `MessagePort`, so validate the type/shape received rather than assuming
a string (it carries no functions or custom `toString`); never `eval` data.

**Fixes:** `event.origin` allowlist in every handler, `event.data`
type/shape validation, safe sinks, exact target origin (never `'*'` for
sensitive data), `MessageChannel` for trusted bidirectional communication.

**Detection:**

```
addEventListener\s*\(\s*['"]message['"]   (then check for event.origin validation)
\.postMessage\s*\([^)]*,\s*['"\*]         (wildcard targetOrigin)
```

## 4. Client-Side Storage Security

`localStorage` and `sessionStorage` are readable by any JavaScript on the
same origin; a single XSS grants full read/write access to everything
stored. Never store there: authentication tokens (JWT, API keys) or session
IDs (stolen via XSS, no `httpOnly` protection, session hijacking), passwords
or secrets, PII (email, SSN, phone — persists after tab close), CSRF tokens
(accessible to attacker scripts defeats their purpose), or financial data
(PCI-DSS).

**Fixes:** server-set `httpOnly; Secure; SameSite=Strict` cookies sent with
`credentials: 'include'`; sensitive state server-side behind that cookie
(e.g. cart totals the client could otherwise edit). Non-sensitive
preferences (theme, language, sidebar) are fine in storage. Clear both
storages on logout.

**Detection:**

```
(local|session)Storage\.setItem\s*\(\s*['"][^'"]*(?:token|secret|password|key|session|jwt|auth|ssn|credit)[^'"]*['"]
```

## 5. CORS Misconfiguration

Misconfigured CORS lets attackers read authenticated responses cross-origin.

- **Wildcard with credentials:** `Access-Control-Allow-Origin: *` with
  `Access-Control-Allow-Credentials: true` is forbidden by the specification;
  browsers refuse to expose such responses, so the config is broken rather
  than exploitable — but it signals the CORS logic was never tested.
- **Origin reflection:** echoing the request `Origin` verbatim in
  `Access-Control-Allow-Origin` allows every origin; with credentials it is
  the most common exploitable CORS misconfiguration.
- **Null origin:** whitelisting `null` is exploitable — sandboxed iframes
  and `data:` URLs send `Origin: null` (example in detail file).

**Fixes:** validate `Origin` against an explicit allowlist (PHP, nginx, and
Apache configurations in the detail file); never trust `null`; limit
`Access-Control-Allow-Methods`/`-Headers` to what is needed; set
`Access-Control-Max-Age` to reduce preflight volume. Unknown origins
receive no CORS headers, and their preflight gets `403`, not a bare `204`.
Always send `Vary: Origin` — including for rejected origins, or a cached
no-CORS response can be served to an allowed origin (cache poisoning).

**Detection:**

```
Access-Control-Allow-Origin.*(\$.*origin|\$_SERVER\['HTTP_ORIGIN'\]|\$http_origin)  (reflection)
Access-Control-Allow-Origin.*\*  together with  Access-Control-Allow-Credentials.*true
Access-Control-Allow-Origin.*null
```

## 6. JavaScript Dependency Security

One compromised package exfiltrates from every application installing it.

**Fixes:** `npm audit`/`yarn audit`/`pnpm audit` in CI, failing on
high/critical (commands in detail file); Snyk or Socket.dev for
supply-chain detection (typosquatting, install scripts, obfuscated code);
Renovate/Dependabot for update PRs. Lock files pin exact versions and
hashes: commit them, review their diffs, install in CI only lock-file-strict
(`npm ci`, `yarn install --frozen-lockfile`/`--immutable` — never plain
install, which can resolve unexpected versions), and set
`ignore-scripts=true` in `.npmrc`.

**Detection:** missing lock file; `.npmrc` without `ignore-scripts=true`;
CI running `npm install` (other than `--package-lock-only`) or
`yarn install` without `--frozen-lockfile`/`--immutable`.

## 7. Dynamic Code Execution

The dangerous APIs are §1's code-execution sinks. Template construction is
the same bug: evaluating a template literal, or
`new Function('data', 'return `' + userTemplate + '`')`, with attacker
input runs JavaScript via `${...}` substitution (payloads in detail file).

**Fixes:** ban them with ESLint (`no-eval`, `no-new-func`, `no-implied-eval`)
and CSP `script-src` without `'unsafe-eval'`. Replace with a restricted
expression parser (a math library such as mathjs is not a sandbox by itself
— disable its dangerous functions per its security docs), an allowlist of
operations, and function references for timers.

**Detection:**

```
eval\s*\(|new\s+Function\s*\(|document\.write\s*\(
(setTimeout|setInterval)\s*\(\s*['"`]
setTimeout\s*\(\s*[^()\s,]+\s*,    (variable first argument — might be a string)
```

## 8. Client-Side Open Redirects

Open redirects lend a trusted domain to phishing/OAuth token theft:
`location.href`/`assign()`/`replace()` or a server-rendered meta refresh
fed from a URL parameter accepts `https://evil.com/...` and `javascript:`
URLs. String checks do not fix it:
`url.startsWith('/')` is bypassed by `//evil.com` (protocol-relative), and
`url.includes('example.com')` by `https://evil.com/example.com` or
`https://example.com.evil.com`.

**Fixes:** parse with `new URL(userUrl, window.location.origin)`, require
`http:`/`https:` (blocks `javascript:`/`data:`, and `blob:` URLs that carry
the page's own origin), validate `parsed.origin` against an allowlist — or
require it to equal the page origin for same-site redirects — fall back to
`'/'` on any failure, and return the parsed `href`, never a path string.
Log blocked attempts. (Both functions in the detail file.)

### Test Redirect Validation Against Parser Normalization

The URL parser rewrites its input before an origin exists: it removes tab,
LF and CR anywhere in the URL, treats `\` like `/` in http(s) URLs, and
resolves dot segments, so `/.//evil.example` has the path `//evil.example`.
A check that inspects or edits the string (collapsing `//`, testing for a
leading `/`) is evaluated against one URL while the browser navigates to
another. Parse with `new URL()`, compare the origin, and hand on the parsed
`href`. If a string-level sanitizer cannot be avoided, strip control
characters and backslashes first, collapse slash runs second, then parse
the result and assert the same origin.

Keep a payload table as regression tests next to the sanitizer, and assert
the scheme and the origin of what the function returns, re-parsed against
the page URL (a `blob:` URL of the page's own origin passes an origin-only
assertion). The secure examples in the detail file return a same-origin
http(s) URL for every row (measured with Node 26.13 and Chromium 143; the
`blob:` row with Node 26.13 only); an earlier version of
`safeRelativeRedirect` that returned `pathname + search + hash` returned
`//evil.example` for the dot-segment rows:

| Payload | What it exercises |
|---|---|
| `javascript:alert(1)`, `data:text/html,...` | scheme allowlist |
| `blob:https://app.example.com/<id>` | non-HTTP scheme that carries the page's origin |
| `//evil.example`, `https://evil.example` | protocol-relative and absolute URLs |
| `/\evil.example`, `\\evil.example` | backslash read as slash |
| a raw tab, LF or CR between the slashes (`/<TAB>/evil.example`; a query parameter carries it as `%09`, `%0A`, `%0D` and hands it on decoded) | control characters the parser removes |
| `/.//evil.example`, `/%2e//evil.example` | dot segments that leave a path starting with `//` |
| `https://app.example.com@evil.example` | userinfo before the real host |

**Detection:**

```
(location\.href\s*=|location\.(assign|replace)\s*\(|window\.open\s*\().*(?:URLSearchParams|location\.search|location\.hash|getParameter)
```

## 9. Password Forms Submitted as GET

A `<form>` without a `method` attribute uses `method="get"`. When the
browser submits it natively, it navigates to the `action` URL (the current
URL when `action` is absent) with every named field in the query string. A
password form that relies on a JavaScript submit handler is submitted
natively in two situations:

- JavaScript is disabled, blocked, or a script fails to load.
- The user presses Enter before the page script has registered its handler
  (slow network, large bundle, server-rendered page before hydration).

The passwords then land in browser history, in the access logs of every
reverse proxy and web server on the path, and, under the default referrer
policy, in the `Referer` header of same-origin requests from the next page.
This is CWE-598, mapped to OWASP A04:2021.

Real case: netresearch/ldap-selfservice-password-changer had no `method` on
its change-password, reset-password and forgot-password forms. With
JavaScript off, Enter on the change page navigated to
`/?username=…&current_password=…&new_password=…&confirm_password=…`, and on
the reset page to `/reset-password?new_password=…&confirm_password=…`. The
forgot-password form has no password field; a native submit of it puts the
username or e-mail address in the URL. Fixed in
[lufox-digital/ldap-selfservice-password-changer#741](https://github.com/lufox-digital/ldap-selfservice-password-changer/pull/741).

**Fix:** every form containing a password field declares `method="post"`.
That alone is a complete fix only when the `action` endpoint accepts a
form-encoded POST and handles it. When the endpoint accepts only JSON from
the script, a native POST still goes to the page URL, fails or is ignored,
and the user sees no result; the form must then also stay unusable until
the handler is registered: render the submit button `disabled` (with
`autocomplete="off"`, or Firefox restores the enabled state on reload),
enable it in the same code that registers the handler, show a `<noscript>`
notice, and serve the script under a versioned URL so a cached older script
cannot run against a newer template that ships the button disabled. A
submit button with `formmethod="get"` overrides the form's `method="post"`
for submits through that button, and an invalid value (`formmethod="pot"`)
means GET as well; check every submit button for `formmethod` (and
`formaction`) and test each one — Enter in a field submits only through
the first button. Markup and handler code: detail file.

### Detection

Look in server-side templates of every engine (`.html`, `.htm`, `.twig`,
`.tmpl`, `.gohtml`, `.tpl`, `.php`, `.erb`, `.hbs`, `.j2`, `.jinja`, `.njk`,
`.cshtml`) for a `<form>` tag without `method="post"` whose body contains a
password field. Two things make a pattern on `type="password"` miss real
cases: the `<form>` tag and its attributes often span several lines, and
the input is often rendered by a partial or component — in the real case
above the page template held `{{ template "input" InputOpts
"current_password" … "password" … }}` and the partial rendered
`type="{{ .Type }}"`, so the string `type="password"` existed in no source
file. Match the whole file as one record and look for the word `password`
anywhere between the tag and `</form>`:

```
# <form> without method="post" whose body mentions "password" (PCRE, case-insensitive, file as one record)
<form\b(?!(?:<[?%][\s\S]*?[?%]>|[^>])*?\smethod\s*=\s*["']?post(?![\w-]))(?:<[?%][\s\S]*?[?%]>|[^>])*>(?:(?!</form)[\s\S])*?password
```

```bash
# GNU grep: -z reads each file as one record, so the pattern spans lines
grep -rlzPi --include='*.html' --include='*.htm' --include='*.twig' \
  --include='*.tmpl' --include='*.gohtml' --include='*.tpl' --include='*.php' \
  --include='*.erb' --include='*.hbs' --include='*.j2' --include='*.jinja' \
  --include='*.njk' --include='*.cshtml' \
  --exclude-dir=.git --exclude-dir=node_modules --exclude-dir=vendor \
  '<form\b(?!(?:<[?%][\s\S]*?[?%]>|[^>])*?\smethod\s*=\s*["\x27]?post(?![\w-]))(?:<[?%][\s\S]*?[?%]>|[^>])*>(?:(?!</form)[\s\S])*?password' .
```

The pattern is a regex over template source, not an HTML parser: a `>`
inside a quoted attribute, `</form` in a comment, or server code in the tag
can make it miss a form or report a correct one — confirm each hit, and
check rendered HTML where the template is unusual. It also reports a form
whose label or help text
mentions "password" (a forgot-password form, which still leaks the username
or e-mail address), and it misses forms whose tag a framework renders:
TYPO3 Fluid `<f:form>`, Symfony `form_start()`. Component markup (JSX, Vue,
Svelte) is left out of the pattern: such a form can still exist before its
submit handler is registered, when the script renders it first and binds
the handler later (after an await, in a later effect), and a
server-rendered one (Next.js, Nuxt, SvelteKit) can be submitted before
hydration. Check those in the rendered HTML and in the order the script
creates the form and registers the handler. A `method` set by a template
expression (`method="{{ m }}"`) and `method="dialog"` are reported too;
confirm the rendered value.

### Verification

1. Open the page with JavaScript disabled (browser settings, or Chromium
   with `--blink-settings=scriptEnabled=false`), fill the form with
   synthetic values, and press Enter in the last field.
2. Read the address bar and the server or proxy access log. A finding shows
   the field names and values in the query string. After the fix, no
   navigation happens (button disabled) or a POST is sent; the address bar
   may then show the `action` URL, but never the field values.
3. With JavaScript enabled, throttle the network, reload, and press Enter
   before the script has loaded. The result must be the same as in step 2.
4. In Firefox, reload the page with scripts blocked and check that the
   submit button is still disabled.

## Prevention Checklist

- **DOM XSS / dynamic code:** `textContent`/DOM APIs over `innerHTML`;
  DOMPurify for unavoidable HTML; no string `eval`/timers/`new Function`
  (ESLint `no-eval`, `no-new-func`, `no-implied-eval`); CSP `script-src`
  nonces, no `'unsafe-eval'`.
- **SRI:** `integrity` + `crossorigin` on third-party `<script>`/`<link>`.
- **postMessage:** origin allowlist, data-shape validation, no `'*'`
  targetOrigin for secrets, `MessageChannel` for trusted channels.
- **Storage:** no tokens/secrets/PII in web storage; `httpOnly` cookies;
  clear storage on logout.
- **CORS:** origin allowlist, never reflection or `null`, `Vary: Origin`,
  methods/headers limited, `Max-Age` set.
- **Dependencies:** CI audit failing on high/critical, `npm ci`, lock
  files committed, `ignore-scripts`, Socket.dev/Snyk.
- **Redirects:** `new URL()` + origin allowlist, block
  `javascript:`/`data:`/`blob:`, return parsed `href`, payload-table
  regression tests, log blocked attempts.
- **Password forms:** `method="post"`, no non-`post` `formmethod`,
  disabled-until-handler + `<noscript>` + versioned script where the
  endpoint rejects native POSTs, JS-disabled verification.

## Detail Files

- `~/workspace/custom-skills/php-security-audit/references/frontend-security-examples.md`
  — worked vulnerable/secure examples for every section: DOM XSS/DOMPurify,
  SRI generation/markup, postMessage, storage, PHP/nginx/Apache CORS
  (incl. null-origin exploit), audit commands and CI YAML, dynamic-code
  payloads/replacements, `safeRedirect`/`safeRelativeRedirect`, password-form
  markup/handler. Open with `muse.read` when writing/reviewing a fix, a
  server CORS config, or a CI audit step.
