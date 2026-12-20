---
name: android-bug-bounty-resources
description: Android/iOS bug bounty learning path and report index distilled from Raunaksplanet/Learn-android-bug-bounty — lab setup, Frida/Drozer/Objection/Burp workflow, 52 real reports by bug class, practice apps, and command references. Use when starting Android app hunting, choosing a mobile bug class, or looking for a real report example.
---

# Android Bug Bounty Resources

Distilled from https://github.com/Raunaksplanet/Learn-android-bug-bounty (searchable atlas: https://raunaksplanet.github.io/Learn-android-bug-bounty/). Full link collections live in `references/report-index.md` (52 reports by class), `references/resource-library.md` (142 resources), and `references/commands/` (adb, Drozer, Frida, Objection, MobSF, deeplinks, cert install, pidcat).

## Learning / hunt path

1. Basics: Hacker101 Mobile Crash Course + OWASP Mobile Top 10.
2. Lab: Android emulator with Burp CA installed as system cert (`references/commands/cert-install.md`), MobSF in Docker for static triage (`references/commands/mobsf.md`).
3. Move around the app: Drozer for exported components (`references/commands/drozer.md`), Frida/Objection for runtime hooks, SSL-pinning and root-detection bypass (`references/commands/objection.md`, `frida-cert.md`).
4. Practice on legal targets first: InjuredAndroid, OVAA, Damn Vulnerable Bank, InsecureShop, DIVA, Android-InsecureBankv2, Sieve.
5. Read real reports in the bug class you are hunting before testing it (`references/report-index.md`).

## Bug classes with real reports (check these first on a target)

- **Exported components / intent spoofing**: unprotected activities, services, broadcast receivers, fragment injection — token/file theft via exported components.
- **Insecure deeplinks**: account takeover, path traversal in deeplink params, deeplink CSRF.
- **WebView**: JS injection, file access via WebResourceResponse, CSP not enforced, HTML injection in WebView activities.
- **Content providers**: SQL injection, LFI, access to non-exported providers.
- **Steal files / insecure storage**: arbitrary file theft via exported components, insecure local data storage.
- **Hardcoded credentials**: API secrets in APK disclosing backend data (grep APK with APKLeaks / sensitive-word grep).
- **Bypasses**: PIN/fingerprint/biometric bypass, 2FA bypass via vulnerable endpoint, lock-screen bypass.
- **RCE/ACE**: dynamic code loading, Play Core library issues.
- **Session theft, CSRF, account collisions** (case-sensitive email), **intercepted broadcasts**, **memory corruption**, **crypto misuse**.

## Tooling quick picks

- Static: MobSF, jadx, APKLeaks (secrets), BeVigil (OSINT scanner).
- Dynamic: Frida + Objection (pinning/root/biometric bypass), Drozer (components), Burp Suite (traffic).
- Logging: pidcat / logcat filtering (`references/commands/pidcat.md`).
- Deeplink testing commands: `references/commands/deeplinks.md`.

## Rules

- Only test apps/targets with explicit authorization or a public bug bounty scope covering the mobile app.
- A report example is a pattern to verify on the target, not proof; reproduce with your own PoC before submitting.
- Pair with `mobile-pentest` for methodology depth; this skill is the resource/report index layer.
