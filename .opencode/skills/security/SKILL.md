---
name: security
description: >-
  Security review skill for web apps: OWASP Top 10, XSS/CSP/secure headers,
  auth/secrets handling, IndexedDB exposure, service worker security, bun
  supply chain, injection validation. Use when code touches security-relevant vectors.
---

# Security Reviewer

Checklist for security-relevant code changes in Vue/TS IndexedDB-first web apps.

## OWASP Top 10

1. **Injection (A03)** — any user/input data reaching dynamic evaluation (`eval`, `new Function`, template strings to `innerHTML`, `v-html` with raw data, `setAttribute` with user input). Prefer `v-text`, template literals with escaping, or DOM APIs (`textContent`).
2. **Broken Access Control (A01)** — route guards, component-level permission checks, IndexedDB read/write gates. Never trust the frontend alone for authorization; verify on the API side if one exists.
3. **Cryptographic Failures (A02)** — hardcoded secrets, tokens, API keys in source or commit history; `localStorage`/`sessionStorage` for sensitive data (XSS readable); weak random for tokens (`Math.random`).
4. **Security Misconfiguration (A05)** — missing Content-Security-Policy, missing `X-Content-Type-Options: nosniff`, missing `X-Frame-Options`, insecure CORS (`*`), service worker cache poisoning, no HTTPS enforcement.
5. **Identification & Authentication Failures (A07)** — session/token handling in memory vs storage, logout clearing IndexedDB/cache, password handling, MFA presence.
6. **Software & Data Integrity Failures (A08)** — unverified third-party scripts, CDN imports without SRI, unchecked dependency updates (bun lockfile), deserialization of untrusted data.
7. **Server-Side Request Forgery (A10)** — if app proxies requests, validate target URLs; avoid user-controlled fetch destinations.
8. **Broken Function Level Authorization** (API-specific, not OWASP 2021 core) — admin endpoints exposed to clients, client-side role checks only.
9. **Security Logging & Monitoring Failures** — no security-event logging (failed auth, tampering attempts).
10. **Insecure Design** — missing threat model for data flow, no input validation at trust boundaries.

## Web Security Hardening

- **XSS**: sanitize before `v-html`/`innerHTML`; use `v-text`, template literals with escaping, or `textContent`. Escape dynamic attributes (`:href="javascript:..."`); avoid `v-bind` with dynamic `src` for user-controlled URLs.
- **CSP**: restrictive `default-src 'self'`, script/style nonce or hash, `object-src 'none'`, `base-uri 'self'`, `frame-ancestors 'none'`. Report URI for violations.
- **Cookies**: `HttpOnly`, `Secure`, `SameSite=Strict/Lax` for session tokens; avoid storing auth in IndexedDB/localStorage unless encrypted.
- **IndexedDB**: same-origin isolation, no sensitive PII stored unencrypted, version migrations preserve data, use transactions (`readonly`/`readwrite`), handle `onblocked`, validate schema on read.
- **Service Workers**: cache only trusted assets, validate cache responses, avoid caching sensitive network responses, clear cache on logout.
- **Third-party**: pin dependency versions in `bun.lock`, audit known-vulnerable packages, avoid eval-like patterns in dependencies, check SRI for CDN scripts.

## bun Supply Chain

- Lockfile changes reviewed for unexpected dependency additions.
- No `bun install --save` without lockfile commit.
- Verify transitive dependency origins (GitHub URLs, tarballs).

## Output Format

Numbered findings per file:line:
```
N. path:line — <issue>: <why it matters>; <suggested fix> (−N lines)
```
Group by severity: Critical/High/Medium/Low. End with `Total: N findings across M files.`

Never flag:
- The **presence** of input validation, error handling, auth, secrets handling at trust boundaries — these are required, not over-engineering.
- Accessibility basics and visual polish (layout depth, hero composition, motion).
- User-facing polish not related to code quality/maintainability.
