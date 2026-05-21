# 03 — Security

**Default: BLOCKING**

Check the diff for code-level security issues. Block on any finding with realistic exploitability.

## When this topic applies

Always.

## What to check

### Injection

- **SQL injection**: string concatenation or interpolation into SQL. Confirm parameterized queries / prepared statements are used.
- **Command injection**: user-controlled input passed to shell, `exec`, `spawn`, `system`, etc. without strict validation.
- **Template / SSTI**: user input rendered through a template engine without sandboxing.
- **XSS** (web): user input rendered into HTML without escaping; `innerHTML` / `dangerouslySetInnerHTML` / `v-html` on untrusted data.
- **Path traversal**: user input concatenated into a filesystem path; confirm normalization and allow-list checks.
- **LDAP / NoSQL / XPath / header injection** when applicable.

### Secrets and credentials

- Hardcoded credentials, API keys, tokens, signing keys, connection strings.
- Test fixtures containing real-looking secrets (even if "fake", they get flagged by scanners and leak by accident).
- Credentials logged or echoed in error messages.

### AuthN / AuthZ

- Endpoints/handlers that accept input without an explicit authn check (or rely solely on framework defaults that may not be enabled).
- Missing authZ check after an authN check: "we know who they are, but does this person own this resource?"
- AuthZ that trusts client-supplied identity (`request.body.userId`) instead of the server-verified principal.
- Privilege escalation paths: a low-privilege call that can reach a high-privilege action.

### Input handling

- Missing validation at trust boundaries (HTTP endpoints, queue handlers, RPC entry).
- Unbounded input accepted (no length limit, no count limit) — pairs with **13-performance**.
- Unsafe deserialization (pickle, Java native, YAML `unsafe_load`, `eval`).

### Cryptography

- Custom crypto (rolling your own).
- Weak algorithms: MD5/SHA1 for security, DES, ECB mode, static IVs, hardcoded keys.
- Random for security purposes that uses non-CSPRNG (`Math.random()`, `random.random()`).

### Sensitive data exposure

- PII / secrets in logs (cross-checks **12-observability**).
- Stack traces or DB error messages returned to clients.
- Verbose 500 responses that leak file paths or query structure.

### Dependencies

- Newly added dependencies — surface the addition; the user may want to scan them.
- Dependencies pinned to ranges that admit known vulnerable versions (when the project pins precisely elsewhere).
- Packages from non-canonical sources (typo-squat names, mirror registries) — flag for confirmation.

## Parameters

| Key | Meaning |
|---|---|
| `secret-scan-tool` | Optional command to run for secret scanning (e.g. `gitleaks detect --no-git`). If absent, the agent does best-effort regex scanning for obvious patterns. |
| `dep-scan-tool` | Optional command for dependency scanning (e.g. `npm audit --omit=dev`). |
| `public-attack-surface` | Optional list of paths considered external-trust boundaries (HTTP routes, queue handlers). If absent, the agent infers from common frameworks. |

## How to perform the check

1. Walk the diff hunk by hunk.
2. For each hunk that introduces input handling, query construction, command execution, file IO, cryptographic operations, auth code, or new endpoints, apply the checks above.
3. If `secret-scan-tool` is configured, run it against the diff.
4. If `dep-scan-tool` is configured and the diff touches dependencies, run it.

## What counts as a finding

- Anything in the **Injection**, **Secrets**, **AuthN/AuthZ**, or **Crypto** sections with plausible exploitability → **BLOCKING**.
- Sensitive data exposure → **BLOCKING** if it includes credentials or PII; otherwise **WARNING**.
- Dependency additions without context → **WARNING** with a request for explanation.
- Missing input validation at a trust boundary → **BLOCKING**.

## False positives to avoid

- A "SQL string" that turns out to be a constant or schema name (not user input) is fine.
- A test fixture clearly marked as fake — still flag as **WARNING** if it pattern-matches a real secret (scanners will catch it).
- Internal-only endpoints behind authn middleware that the framework enforces globally — confirm by checking the middleware config.
