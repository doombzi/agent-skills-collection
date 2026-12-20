# Attack Classes

#### Attack classes — choose and split based on Phase 1

Select classes fitting the application type; add application-specific classes from Phase 1; split large codebases per subsystem. Frame work as finding, validating, fixing, and prioritizing vulnerabilities. Validation is source review and bounded local fixtures only: no payload chains, live availability tests, or shared-environment action.

`confirmed` only when source evidence and bounded validation establish the full boundary and meaningful result. `needs_validation` when a deployment, provider, platform, identity, or runtime fact is unavailable; state the missing fact and the safe owner-observed or local check resolving it.

Domain companions by target type (contents: Detail Files below):
- Native / binary / kernel: [MEMORY-SAFETY-AND-BINARY.md](MEMORY-SAFETY-AND-BINARY.md)
- AI / LLM / agent (chatbots, RAG, memory, tools, MCP): [AI-AND-LLM.md](AI-AND-LLM.md)
- HTTP, web, identity (sessions, CSRF, JWT, OAuth/OIDC, SAML, MFA, passkeys, mTLS): [WEB-PROTOCOL-AND-AUTH.md](WEB-PROTOCOL-AND-AUTH.md)
- Client-side/browser (SPAs, extensions, webviews, CORS, WebSockets, DOM): [CLIENT-SIDE.md](CLIENT-SIDE.md)
- Supply chain/release (dependencies, CI, signing, updates, plugins): [SUPPLY-CHAIN-AND-RELEASE.md](SUPPLY-CHAIN-AND-RELEASE.md)
- Cloud/deployment (IAM, IaC, containers/Kubernetes, serverless/edge): [CLOUD-AND-DEPLOYMENT.md](CLOUD-AND-DEPLOYMENT.md)
- Protocol/RPC/messaging (gRPC, GraphQL, Protobuf/Thrift, queues, webhooks): [PROTOCOLS-RPC-AND-MESSAGING.md](PROTOCOLS-RPC-AND-MESSAGING.md)
- Resource exhaustion (shared resources, quotas, operator spend): [RESOURCE-EXHAUSTION-AND-AVAILABILITY.md](RESOURCE-EXHAUSTION-AND-AVAILABILITY.md)
- Data isolation/lifecycle (tenants, caches, export, deletion, restore): [DATA-ISOLATION-AND-LIFECYCLE.md](DATA-ISOLATION-AND-LIFECYCLE.md)
- Desktop/mobile/local IPC (deep links, bridges, helpers, daemons, sockets): [DESKTOP-MOBILE-AND-LOCAL-IPC.md](DESKTOP-MOBILE-AND-LOCAL-IPC.md)

**Injection** (subagent_type: `general`)
Trace untrusted input from entry point to dangerous sink. Sinks by application kind:
- Web apps: SQL, HTML output, shell commands, templates, file paths, redirects, deserialization
- Libraries: functions processing caller-supplied data without validation — buffers, parsers, format strings
- CLI tools: shell command construction, file paths, environment interpolation
- Services: query construction, message serialization, log injection, LDAP/XPATH queries
- Client-side: DOM XSS, prototype pollution, `postMessage`/origin trust — [CLIENT-SIDE.md](CLIENT-SIDE.md) when selected

Beyond direct paths: indirect injection (stored safely, later used dangerously); field names, keys, headers, metadata, not just values; secondary systems (logs, caches, search, analytics).

**Access control** (subagent_type: `general`)
The *right* permission, for the *right* resource, via the *right* mechanism — not merely a check that exists.
- A path to the same state change checking a different, weaker permission?
- A request-body field overriding what the permission system meant to restrict?
- Endpoints gating on authentication but forgetting authorization?
- Multiple access paths to one resource with inconsistent checks?
- Bulk/batch/export/import operations without per-item permissions?

For complex access models, split into separate agents for auth bypass vs authorization logic.

**Resource and file handling** (subagent_type: `general`)
- Path traversal, including symlinks, encoded sequences, null bytes
- SSRF, including redirects, DNS rebinding, URL parser differentials
- Unsafe deserialization, archive extraction (zip slip), temp file handling
- Memory safety where applicable: buffer overflows, use-after-free, integer overflow
- File-operation races (TOCTOU between check and use)

**Cryptography and secrets** (subagent_type: `general`)
- Weak randomness for tokens, keys, nonces; hardcoded secrets; secrets in logs, errors, URLs, client-visible responses
- Broken key derivation, missing HMAC verification, nonce reuse; timing side-channels on secret comparison
- Misused primitives: ECB, unauthenticated encryption, static IVs
- Crypto failure paths falling back to no-crypto

**Business logic** (subagent_type: `general`)
Hunt by hand: scanners miss logic errors, which yield high impact. Per workflow:
- **State machine violations**: Skip steps? Go backwards? Invalid state? Replay a completed flow? Partial failure — step 2 of 3 fails, is step 1 rolled back?
- **Race conditions with business impact**: Concurrent operations producing invalid states (double-spend, double-approve, lost updates), especially non-atomic check-then-act.
- **Numeric/quantity manipulation**: Negative or zero values, overflow, precision loss, string/number coercion.
- **Access boundary violations**: The right check for the business rule? Can one operation's input bypass a restriction another operation enforces for the same effect?
- **Implicit trust assumptions**: Stored, config, cross-component, or plugin data assumed safe because "we validated it on the way in" — what if another path wrote it?
- **Time-based logic**: Expiry, scheduling, rate windows, clock skew, exact boundaries, timezone differences between components.
- **Plan and entitlement**: Each paid feature, add-on, and count limit reads current server-side entitlement at the gate, one atomic check per count? Downgrade, cancellation, seat transfer, or failed payment ends every copy of the grant?
- **Default and fallback behavior**: Posture when config is missing, a flag is off, a dependency is unavailable, or the system is mid-migration.

**Feature abuse and data leakage** (subagent_type: `general`)
Legitimate features, unintended purposes; design bugs, not only code bugs:
- **Export/backup as exfiltration**: Low-privilege export of data above the caller's level, or other users' data? Deleted/draft/private content, or revision history meant to be pruned, included?
- **Import/restore as injection**: Overwriting existing data, records bypassing normal validation, writes to collections without write access? Same permission model as the UI?
- **Search/filter/sort as oracle**: Queries revealing inaccessible content; filter parameters probing statuses, roles, hidden fields; sorting by a hidden field revealing values through ordering.
- **Enumeration through side effects**: Error message, timing, size, or status differences between "does not exist" and "no access"; enumeration via password reset, invite, registration.
- **Preview/draft/staging leakage**: Preview tokens scoped to one item? Drafts surfacing via search, RSS, sitemaps, API listings? Cache headers letting a CDN serve private content publicly?
- **Notification/webhook as SSRF**: User-set notification, webhook, or callback URLs the server fetches, validated against internal networks including after redirect?

**Chained vulnerabilities and trust boundaries** (subagent_type: `general`)
Allowed behavior becomes a vulnerability when another component or step relies on a stronger guarantee:
- **Multi-step boundary failures**: Map what a low-privilege principal may read, write, invoke, and retain; connect only concrete outputs to later trust decisions. Confirm each prerequisite; assume no downstream effect.
- **Cross-component trust gaps**: The exact guarantee A produces vs what B assumes — truncation, coercion, normalization, tenant scope, plugin/extension access.
- **Second-order use**: Stored data turning dangerous later: field name to JSON path, slug to file path, escaped text to raw rendering, stored string to URL, regex, template, or policy expression.
- **Scope and capability growth**: Token, API-key, plugin, OAuth, MCP, or AI capabilities broadening after delegation, refresh, caching, role change, or composition. Name the operation the resulting principal should not have.
- **Timing and ordering**: Setup, migration, soft-delete, revoke/cache expiry, check/use, validate/consume windows. Confirm stale state is accepted before reporting.
- **Rollback and recovery**: Undelete, restore, revision rollback, and cancellation apply current ownership, validation, and authorization. Confirm which invalid state is restored.
- **Values that a trusted hop sets**: For each header, metadata field, context value, claim, or source address treated as set by a trusted component, find who sets it and where they do not. Can the client, tenant code, an upstream response, a loop back through the system, or a rewrite set it first? Network location is not authentication.

**Absent and uneven controls** (subagent_type: `general`)
Other classes start from present code; this one from a missing control, or one applied on one path and not another — no line looks wrong. List the controls the entry point or option must have, then find the line applying each:
- **Sibling comparison**: Handlers, methods, message types, or wrappers doing the same work, compared on authentication, authorization, validation, sanitizing/wrapping, size limit, attempt limit. One sibling checking less? A method or type added after the control, never brought under it?
- **One option, every path**: Each security option (proxy, name resolution, TLS, host allow-list, redirect limit, timeout, strict/sandbox mode) across every transport, protocol version, redirect, retry, fallback, and fast path; surviving copy, merge, clone, and serialization, including values a serializer drops (functions, class instances, unknown keys).
- **Every path to the same effect**: Every route to a protected effect — hostname and alias, default platform name, preview or version URL, port, protocol, API version, rewrite target, internal call, direct origin — passing the same authentication, policy, and limits, evaluated on the request finally received.
- **State that outlives its request**: Module variables, singletons, caches, pooled connections with session settings, async context, warm workers carrying one request's identity, headers, or tenant data to the next. Identity cleared on every exit, including errors? A request-less handler (timer, job, queue consumer, socket event) gets its principal from where?
- **Limits on work before authentication**: Bounds on failed login, token, code, or reset attempts; on body/message/frame size, item count, nesting depth before the caller is known. State the secret or resource the absent bound protects.
- **Values from the peer against local state**: Identifiers, indexes, lengths, sequence numbers, state names from the other side, checked against what this side created, owns, or expects now — for a client reading from a server as much as a server reading from a client.
- **Names that reach an interpreter**: Request-chosen sort column, field name, table, operator, direction, header name, or format. Value escaping does not protect a name; check it against the registered set before it enters a query, path, template, or command.
- **Setup and first-run paths**: Installer, first-user, or bootstrap endpoint deciding "not set up yet" and acting in a separate step, so two requests both pass; closed after setup on every route reaching it?
- **Helpers written for trusted input**: Parsers, expanders, loaders, or merge functions built for operator input carry convenience features — environment expansion, file inclusion, interpolation, wildcard match. Called on package, image, manifest, repository, request, or peer data, the untrusted side controls that feature: name it.
- **Authority given to a callee**: What a child process, plugin, hook, template, or sandboxed code inherits — environment, open descriptors, credentials, working directory, globals — against what it needs.
- **Check and use on the same form**: Validated in one form (raw, encoded, mixed case, unnormalized), used in another; serializer output not parsing back to the same structure. Cite both lines: the check, and the later decode/normalize/resolve/serialize step. Two components deciding on the same bytes (inspector/parser, signer/resolver, policy matcher/router, cache/application) agreeing on duplicates, encodings, case, Unicode form, delimiters, empty or trailing parts? Over-limit or unparseable content is blocked, not passed.
- **Indirect reach of a filtered property**: A filter examining one element, key, or node at a time, while another element sets, targets, aliases, or references the filtered property (animation/binding targets, references, includes, prototypes, redirects).
- **Failure paths**: A check erroring, timing out, getting an absent or empty value, or losing its backing store (cache, database, remote service) — does the code deny? Find each `catch`, default, and early return on a security decision, and what the caller gets.

An absent control is a finding only with a concrete boundary: the caller reaching the path, the absent control, the sibling or path that has it when one exists, and the result. Do not report an absent second layer when a cited control gives the same guarantee.

**More to check: Authentication and identity** (subagent_type: `general`)
- **Canonical identifiers**: One canonical case and Unicode form for identifier comparison at registration, lookup, and cache key.
  Signals: casefold, normaliz, nfkc, unicode, lowercase

**More to check: Authorization and isolation of data** (subagent_type: `general`)
- **Property-level read exposure**: Serializers, projections, field selectors, include/expand, GraphQL selections, computed fields, errors, emails, and webhook payloads build output from a field allowlist authorized for recipient/role, operation, and object state, after names/aliases resolve — never the whole model or a related object with a protected property. Object checks do not authorize every field; compare sibling serializers, formats, and API versions.
  Signals: serializer, resolver, projection, graphql, field, expand, select_related, to_json, response, webhook, payload
- **Property-level write allowlist**: Binders, patch handlers, ORM bulk updates, nested attributes, and import rows apply a server-side writable-property allowlist per role; aliases, old field names, and embedded objects reach the same decision as the canonical field.
  Signals: permit, fillable, guarded, mass_assign, nested_attributes, patch

**More to check: Business rules and abuse of value** (subagent_type: `general`)
- **Server recomputation of price and quote at commit**: Commit recomputes amounts, quantities, tax, shipping, and currency server-side from trusted item identifiers and one stored quote version: checked decimal arithmetic, sign and maximum bounds, duplicate lines merged, repricing when destination, currency, or exemption changes.
  Signals: price, quote, amount, tax, currency, checkout
- **Payment event binding and balanced lifecycle**: Payment, refund, dispute, and payout events authenticated, deduplicated, matched to one transaction by reference, amount, and currency; lifecycle moves only forward; cumulative refunds and credits never exceed the captured amount.
  Signals: payment, refund, dispute, payout, chargeback
- **Atomic benefit redemption**: Coupon, voucher, gift-card, reward, and credit eligibility and consumption in one atomic write bound to principal, transaction, stacking group, expiry, and lifetime cap; refund or cancellation of the qualifying transaction reverses the benefit.
  Signals: coupon, voucher, gift, reward, redeem, promo
- **Approval bound to the executed operation**: The executor acts on an immutable digest of requester, subject, resource, action, amount, scope, and version as rendered to the approver; later edits rejected, requester cannot approve, approval consumed once.
  Signals: approv, sign_off, consent, requester
- **Outbound message limits and consent**: Lower-trust actions sending email, SMS, push, invitations, or notifications: cumulative limit on canonical actor, recipient, and template before enqueue on every equivalent route; recipient consent or verification checked; deliveries per trigger bounded.
  Signals: sms, email, sendmail, send_mail, notification, invit
- **Server-side challenge and risk-decision verification**: Challenge, bot-check, and risk proofs verified server-side before the protected effect, bound to action, hostname, and actor, accepted once while fresh, on every route to the effect; verifier error or timeout denies.
  Signals: captcha, turnstile, siteverify, challenge, risk_score
- **Aggregate bounds on bulk reads**: List, search, export, and profile routes: server-capped page size and total reach, same minimized fields in every representation, cumulative reads counted per canonical actor across equivalent routes.
  Signals: page_size, per_page, max_results, bulk, pagination
- **Domain-format validators that gate a decision**: Checksum, card, account, postal-code, phone, and ID validators gating payment, identity, authorization, or a sink follow the published format (length, separators, digit set) and accept only valid values. Counts only when it gates a boundary or affects a principal.
  Signals: checksum, luhn, iban, postal, postcode, phone

**More to check: Cryptography, secrets, and certificates** (subagent_type: `general`)
- **Password verifier storage**: Dedicated password hashing with unique random salt at creation, login, and migration; algorithm and cost stored at current work/memory settings; rehash on login; no fast-digest or legacy fallback.
  Signals: password, bcrypt, argon2, scrypt, pbkdf2, md5
- **Cryptographic context binding**: Encryption, decryption, signing, and verification bind key version, tenant, recipient set, purpose, and protocol via associated data or a domain-separation label, envelope metadata authenticated; a valid object moved to another context or key scope is rejected.
  Signals: aad, associated_data, encrypt, decrypt, envelope, key_id
- **Uniform cryptographic failure and compression**: Tag check before padding removal, parsing, or decompression; every failure cause gives identical status, body, and connection behavior; secrets not compressed with lower-trust input.
  Signals: decrypt, padding, mac, compress, gzip
- **Algorithm and parameter allowlist**: Algorithm, mode, padding, key-size, and tag-length arguments, including provider defaults and aliases, resolve through one allowlist excluding obsolete digests/ciphers, short keys, legacy padding, truncated tags; no peer, header, or stored record selects outside it.
  Signals: algorithm, cipher, sha1, md5, ecb
- **Effective entropy of generated values**: Tokens, codes, and keys from the system generator, no caller-managed seed, enough bits after truncation/encoding for lifetime and attempt limit, no modulo bias, no generator state copied across fork.
  Signals: random, uuid, nonce, seed, entropy
- **Verified object is the consumed object**: After signature verification the consumer uses the exact bytes or typed object returned — no second parse, reserialization, or separate fetch of detached content; duplicate keys and non-canonical encodings rejected.
  Signals: verify, signature, jws, canonical, reserializ
- **In-repo primitive implementations**: Vendored ciphers, curves, big-number, and signature math validate points and parameters, have no secret-dependent branch, table index, or early exit, and pass published test vectors; otherwise a maintained, version-pinned provider.
  Signals: curve, bigint, montgomery, scalar, ecdsa, ed25519

**More to check: Deployment and exposed services** (subagent_type: `general`)
- **Retired and shadow API routes**: Old versions, preview/staging hosts, schema/introspection routes in gateway and router tables each have a current owner and the current version's authentication, authorization, and limits; retired versions unrouted at gateway and origin.
  Signals: v1, legacy, deprecated, staging, introspection, swagger
- **Sample and default content in release builds**: No sample applications, demo tenants, example configurations, or default principals in release builds; reset restores no default credential and reopens no setup on a reachable listener.
  Signals: sample, demo, default_password, seed, fixture
- **Mode flags as security gates**: Routes, auth bypasses, seed users, debug tools, or weaker settings a mode flag enables (`import.meta.env.DEV`, `NODE_ENV`, `app.get('env')`, `settings.DEBUG`, `dev` profile, `cfg!(debug_assertions)`): the name is not the condition. Trace what sets it, when evaluated, value when unset (Express `env`/not-`production` are on with `NODE_ENV` unset), and which shipped builds enable it (staging, preview, test, self-hosted). Report lower-trust reach to privileged action, data, or weakened control; dev-only code excluded from shipped build/routes or behind authorization.
  Signals: dev, meta, node_env, is_dev

**More to check: Exposure of data** (subagent_type: `general`)
- **Obvious things: source maps and diagnostic build output**: Source maps with embedded sources, build manifests, profilers, and management endpoints excluded from production output or behind reader authorization; old deployment slots do not keep them reachable.
  Signals: sourcemap, source_map, devtool, actuator, profiler

**More to check: Files, parsers, and serialization** (subagent_type: `general`)
- **XML external resource resolution**: Parsers, schema validators, and stylesheet transformers on untrusted documents: DTDs, external entities/schemas, XInclude, stylesheet imports, document and extension functions disabled or behind a denying resolver. Verify defaults at the pinned version.
  Signals: xml, dtd, entity, xinclude, xslt, lxml, saxparser
- **Object deserialization of untrusted bytes**: Type-building decoders on request, cookie, cache, queue, or file bytes: Java `readObject`/`XMLDecoder`/XStream/SnakeYAML; PHP `unserialize`, `phar://` file calls before 8.0; Ruby `Marshal.load`, unsafe `YAML.load`; Python `pickle`/`shelve`/`torch.load`/`joblib`, unsafe `yaml.load`; .NET `BinaryFormatter`/`LosFormatter`; JSON type tags (Jackson default typing, Json.NET `TypeNameHandling`, fastjson `autoType`). Lower-trust bytes reach only data-only formats or a closed type allowlist; gadget classes suffice.
  Signals: deserializ, unserialize, pickle, marshal, loads, read_object, object_input_stream, binary_formatter, type_name_handling, auto_type, phar
- **Signed serialized state with a known key**: Server-signed client state (ViewState, Rails cookies, Flask/Django signed sessions): deployment-unique key absent from repo, samples, images, framework defaults; signature checked before decoding; ViewState MAC off needs no key. Known key plus type-building decoder runs code; with data-only decoder, forges the session.
  Signals: viewstate, machine_key, validation_key, decryption_key, secret_key, itsdangerous, cookies_serializer, session_serializer
- **Rooted and device path components**: Path joins reject caller components that are rooted, drive-relative, network-share, device, extended-length, alternate-stream, or pseudo-file names on every platform, before joining — many joins discard the base for a rooted component.
  Signals: filepath, path_join, drive, unc, win32
- **Caller-selected file targets**: Fields naming a file to read, write, delete, include, or load, even without traversal: opaque identifier or allow-listed handle, resolved to an object the caller is authorized for, checked at use by the consuming process.
  Signals: filename, file_path, filepath, sendfile, send_file
- **One file-type decision**: One decision from decoded content governs acceptance, storage, and serving over extension, declared type, leading bytes, parse success, and response header. Ambiguous/trailing content rejected; fixed response type, no-sniff header, attachment disposition.
  Signals: mime, content_type, magic, extension, upload, sniff
- **Uploads that the server runs or includes**: Uploads and extracted archives outside roots mapping script extensions (`.php`, `.phtml`, `.phar`, `.jsp`, `.aspx`, `.cgi`); no `.htaccess`/`web.config`/`.user.ini` read there. Case-insensitive allowlist on every extension of the final decoded name; declared content type is not a check. Upload-controlled paths never reach `include`, `require`, template render, or class loader.
  Signals: upload, move_uploaded_file, htaccess, pathinfo, document_root, multipart, multer
- **Active content in exported files**: Stored, imported, or user fields exported to spreadsheet, delimited, calendar, contact, or document formats forced to literal text: no formula, link, or external reference active after leading whitespace/control characters, locale delimiters, conversion, or round-trip import. Native spreadsheets write string cells, never formula cells.
  Signals: csv, xlsx, ics, vcard, spreadsheet, cell, formula
- **Filename lifecycle**: Storage under a generated identifier; display name normalized once with collision checks (case, Unicode form, reserved names, trailing dots, truncation), encoded for download header, log, command, and UI.
  Signals: filename, original_name, originalname, content_disposition, upload
- **File creation permissions and placement**: Restrictive mode and owner set at creation, not after, for sensitive create/copy/restore/backup; inherited ACLs and preserved modes reset; backups, editor files, and exports never under a served or shared root.
  Signals: chmod, umask, mkstemp, o_creat, backup, permission

**More to check: Firmware and devices** (subagent_type: `general`)
- **Debug and manufacturing capability in production builds**: Debug ports, serial consoles, and manufacturing commands disabled or behind device-bound per-operation authorization, gated on a lifecycle state no boot mode, strap, or maintenance command can move back.
  Signals: jtag, uart, swd, manufactur, fuse, debug
- **Secret-independent and fault-tolerant security decisions**: Boot, authentication, and crypto verification: branches, table indexes, and loop lengths independent of secrets; pass/fail defaults to failure, uses non-trivial encoded values, checked more than once before a security transition.
  Signals: memcmp, constant_time, glitch, fault, boot
- **Presence and interlock inputs**: Reset, recover, unlock, interlock-override, and actuator handlers take inputs software and the command channel cannot write, fresh for that action, defaulting to denied/safe when lost or stale.
  Signals: interlock, presence, actuator, button, unlock

**More to check: Interpreters and injection** (subagent_type: `general`)
- **Option injection in argument vectors**: Request, file, or stored values in argument arrays must not parse as option, subcommand, or response file: end-of-options marker, fixed option set, validated positionals. An argument array alone is not a control.
  Signals: exec, spawn, subprocess, argv, child_process
- **Command strings passed to a shell**: One string to a shell or word splitter (`sh -c`, `cmd /c`, `shell=True`, `system`, `popen`, backticks, `child_process.exec`, `spawn` with `shell: true`, single-string `Runtime.exec`, batch-file target): lower-trust values as separate arguments or environment values, never in the string. Platform quoting (`shlex.quote`, `escapeshellarg`) controls one whole POSIX-shell argument only; homemade quoting is not a control.
  Signals: shell, popen, passthru, shlex, subprocess, child_process, exec
- **Mail, outbound header, and line-protocol writers**: Mail fields, outbound headers, and line-protocol commands through structured address/header/framing libraries; line breaks and delimiters rejected after final decoding; header names and commands server-owned.
  Signals: smtp, mail, header, crlf, recipient, subject
- **Operator objects and raw fragments in query builders**: Filter, sort, projection, and relation inputs are expected-type scalars or closed-schema members; reject operator keys, nested objects, raw fragments, pipeline stages.
  Signals: mongo, aggregate, knex, sequelize, elasticsearch, raw_query
- **Expression engines and generated code**: Expressions, rules, workflow conditions, syntax trees, and generated source: program text and nodes server-owned; lower-trust data, including model/converter output, only as typed variables without host-object, reflection, or method access.
  Signals: eval, expression, compile, ast, spel, ognl, mvel
- **Template source from input**: Template-from-string calls (`render_template_string`, Jinja `from_string`, Jinja/Mako/Django `Template(...)`, Go `template.New(...).Parse`, `Handlebars.compile`, `ERB.new`, Velocity `evaluate`, Freemarker, Spring view name, Thymeleaf fragment): template text a server-owned file or constant, lower-trust text only a context variable; tenant-edited templates behind a sandbox blocking host objects and helpers reaching them.
  Signals: template, render_template_string, jinja, erb, handlebars, mustache, velocity, freemarker, thymeleaf, twig
- **Output-context encoding in server templates**: Autoescape on wherever markup is emitted; raw helpers (`|safe`, `mark_safe`, `Markup(...)`, `html_safe`, `raw`, `{{{ }}}`, `{!! !!}`, Go `template.HTML`/`text/template` for HTML, server-rendered `v-html`/`dangerouslySetInnerHTML`) get only server-owned or sanitized markup. HTML escaping does not cover script blocks, event/unquoted attributes, URLs, or CSS: context encoders, URL scheme allowlist blocking `javascript:`.
  Signals: autoescape, mark_safe, html_safe, safe, markup, dangerously_set_inner_html, sanitiz
- **Names resolved by the runtime**: Class, module, include, callback, variable, and naming-lookup strings map through a closed caller-specific registry; remote loading, protocol handlers, and fallback into internal names off.
  Signals: reflect, for_name, autoload, jndi, extract, class_loader
- **Directory filters and distinguished names**: Filters and DNs built with the library's builders, never filter-escaping applied to a name component or the reverse; attribute names and controls from a fixed map.
  Signals: ldap, dn, filter, directory, active_directory
- **Format and pattern text from input**: Format and regex text constant or server-owned; lower-trust text only as typed argument or literal-quoted, flags and replacement syntax server-owned. Check argument indexing, attribute traversal, match semantics, not only cost.
  Signals: regex, reg_exp, sprintf, format_string, pattern
- **Log record structure**: Lower-trust log values create no record boundary, overwrite no fixed field (severity, source), carry no terminal control bytes; log-driven alerting/automation acts on authenticated event metadata, not message text.
  Signals: logger, logging, syslog, audit, log_entry

**More to check: Outbound requests between services** (subagent_type: `general`)
- **Credential bound to the destination**: Authorization headers, cookies, client certificates, proxy/stored host credentials, and signatures removed or recomputed on every redirect, retry, fallback, and re-parse when scheme, host, or port changes; signatures bind the canonical authority; pooled connections reused only for the same credential and peer identity.
  Signals: authorization, redirect, proxy, signature, sigv4, follow_redirects, keepalive
- **Derived fetches of renderers and importers**: Renderers, converters, headless browsers, previewers, and importers: every derived request (stylesheet, image, frame, font, manifest, feed, archive member) under the top-level destination policy, via request interception or renderer network isolation.
  Signals: puppeteer, playwright, headless, wkhtmltopdf, render, pdf
- **Stored delivery destinations**: Webhook, callback, and notification workers apply destination policy to the effective address at each delivery, retry, and replay, not only registration; update, disablement, deletion, and tenant transfer invalidate queued jobs; delivery host is the ownership-verified host.
  Signals: webhook, callback, delivery, retry, destination
- **Address classification, not host text**: Destination lists classify the parsed binary address — loopback, private, link-local, IPv4-mapped/translated IPv6, zone identifiers, non-decimal IPv4 — and reject userinfo, repeated encoding, ambiguous delimiters.
  Signals: ipaddress, ip_address, private, loopback, cidr, ssrf
- **Scheme, handler, port, and socket selection**: Multi-backend fetch/transfer tools: explicit scheme allow-list on first request and each redirect, unused handlers disabled, no input-selected port, local socket path, or proxy tunnel target outside a fixed set.
  Signals: scheme, protocol, curl, socket_path, gopher, port
- **Approved address is the connected address**: Every A/AAAA answer approved; connection uses the approved address or repeats the check at connect time, through proxies, retries, and pooled connections.
  Signals: dns, lookup, getaddrinfo, connect, rebind, resolve

**More to check: Protocols and messaging** (subagent_type: `general`)
- **TLS negotiation and endpoint identity**: Every client and listener: chain and hostname validation on, minimum version enforced, opportunistic upgrade mandatory with buffered plaintext discarded, resumed sessions bound to the validated identity.
  Signals: tls, ssl, starttls, hostname, cipher, resumption
- **Resolved names as trust decisions**: No reverse-lookup allowlists or name-based peer identity; connect to the exact checked address; reconnects re-apply destination policy.
  Signals: reverse_dns, gethostbyaddr, ptr, reconnect, lookup

**More to check: Sandboxes and untrusted code** (subagent_type: `general`)
- **Restricted interpreter object graph**: Nothing passed into a restricted realm — objects, callbacks, error values, module loaders — reaches host constructors, prototypes, reflection, or native bindings; modules from an explicit map; OS-level boundary around the interpreter process.
  Signals: vm, sandbox, realm, isolate, quickjs

**More to check: Smart contracts and consensus** (subagent_type: `general`)
- **Signed-digest domain binding and signer counting**: Rebuilt digests bind chain, verifying contract, action, signer-scoped nonce, and expiry unambiguously; nonce consumed atomically; malleable signatures rejected; thresholds count each validated current signer once.
  Signals: ecrecover, eip712, nonce, permit, signature, threshold
- **Rounding direction and ledger conservation**: Multiply before dividing, explicit decimal-scale conversion, rounding against the caller on entry and exit, credit measured balance change not requested amount, share price from internal totals donations cannot move.
  Signals: shares, decimals, round, total_assets, mul_div
- **Contract caller checks and initializer closure**: State-changing functions, fallbacks, batch paths, and module hooks authorize the immediate caller, never the transaction originator, before mutation; initializers atomic with deployment, disabled on implementations, behind a monotonic version guard.
  Signals: only_owner, onlyowner, initializer, upgradeable, payable
- **Commit before external call; check call result**: State committed before external calls, value transfers, and token hooks, or one lock over every entry point and pricing view sharing the state; call results checked, failure reverts dependent accounting.
  Signals: reentran, non_reentrant, safe_transfer, external_call
- **Participant-movable price, power, entropy, and order**: Prices get freshness, round-completeness, decimal, and deviation checks; voting power an earlier snapshot; entropy never from block fields; swaps and claims a caller-set minimum outcome and deadline.
  Signals: oracle, price, twap, slippage, deadline, votes
- **Upgrade layout, delegated target, and address code identity**: Delegated targets from a fixed authorized set, never input; new implementations keep storage slot order and namespaces; address trust binds deployer, salt, and code hash, not code size.
  Signals: delegatecall, implementation, create2, extcodesize, storage_slot, proxy

**Wildcard** (subagent_type: `general`)
No category given. Find vulnerabilities outside the assigned standard classes, under the same concrete boundary and validation requirements.

Read boring or security-disconnected code; follow incomplete, experimental, compatibility, and fallback features. Starting points, not limits:
- The strangest code in the codebase: why it exists, what abuse does.
- Half-finished, experimental, or bolted-on features: least review, weakest security.
- API calls the frontend never makes: the UI constrains users, the API does not.
- Hidden endpoints, parameters, headers, or features in routes, middleware, config.
- Features mixed against design: localization + preview + caching; import + plugins + webhooks; OAuth + impersonation + API keys.
- Git history: reverted security fixes, commented-out auth checks, removed-but-committed secrets.
- Valid-account actions harming other users, shared integrity, availability, or operator cost: containment, quotas, authorization, recovery.
- Irreversible or elevated-confirmation operations: approval bound to final principal, action, resource.
- Environment assumptions: local database, accurate clock, trustworthy DNS, case-sensitive filesystem.
- Tests: edge cases covered vs not covered.

Pursue anomalies until the invariant is settled; verify comments claiming safety; read `temp`/`hack`/`legacy` code closely.

**Obvious things** (subagent_type: `general`)
Basic exposures. Thorough and literal, not creative: check every item, report each result.
- Hardcoded passwords, keys, tokens, secrets (grep `password`, `secret`, `apikey`, `token`, `Bearer`, `-----BEGIN`, default passwords); security TODO/FIXME/HACK/XXX (`TODO: add auth`, `FIXME: validate input`, `HACK: skip permission check`)
- Debug/dev mode gated, not enableable in production via environment, query parameter, or header; no test/example/seed credentials working in production
- Unprotected `/debug`, `/admin`, `/test`, `/status`, `/health`, `/metrics`, `/env`, `/.env`, `/config`
- `.env*`, `credentials.json`, `*.pem`, `*.key` in the repo; `.gitignore` covering secrets, uploads, local config
- Dependencies pinned; known CVEs in the tree (lockfiles)
- `eval()`, `exec()`, `child_process`, `Function()`, `vm.runInContext`, dynamic `import()` on dynamic input
- CORS `*`/overly permissive, especially credentials with wildcard origin; cookies missing `HttpOnly`/`Secure`/`SameSite`
- Open redirects via unvalidated `redirect`/`return`/`next`/`url`/`goto`/`continue`
- TLS enforced, no HTTP-only endpoints; production errors without stack traces, internal paths, SQL errors

Verify the full code path, not surface appearance: missing `HttpOnly` matters only if the cookie holds sensitive data JS need not read; a field named in an error only if ever populated with sensitive data. A flag is not a finding — trace the impact.

## Detail Files

Open with `muse.read` alongside this file, not instead of it, when the target matches the routing list above:
- `MEMORY-SAFETY-AND-BINARY.md` — memory safety, integer/ABI, concurrency, loaders, privileged interfaces.
- `AI-AND-LLM.md` — context, memory poisoning, action binding, tool schema, MCP identity, output.
- `WEB-PROTOCOL-AND-AUTH.md` — HTTP parsing/caching, sessions, CSRF, JWT, OAuth/OIDC, SAML, MFA, passkeys, mTLS.
- `CLIENT-SIDE.md` — browser sources/sinks, origins, persistence, cross-site oracles.
- `SUPPLY-CHAIN-AND-RELEASE.md` — dependencies, generated inputs, CI, signing, updates, plugins.
- `CLOUD-AND-DEPLOYMENT.md` — IAM, IaC, containers/Kubernetes, mesh, serverless/edge, ingress.
- `PROTOCOLS-RPC-AND-MESSAGING.md` — gRPC, GraphQL, serialization, custom protocols, queues, webhooks.
- `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md` — shared-resource/operator-spend exhaustion.
- `DATA-ISOLATION-AND-LIFECYCLE.md` — tenant isolation, derived copies, export, migration, deletion, restore.
- `DESKTOP-MOBILE-AND-LOCAL-IPC.md` — native apps, deep links, bridges, exported components, helpers, IPC.
