# Security Policy — HQ Tower

## Supported Versions

Security fixes are delivered via signed releases and the Sparkle update feed for the latest release line:

| Version | Supported |
| :--- | :--- |
| `0.2.x` | Yes |
| `< 0.2.0` | No — please upgrade to the latest release |

---

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues.

- **Preferred (Private):** Submit a confidential report via [GitHub Private Security Advisories](https://github.com/krishcdbry/hqtower-releases/security/advisories/new).
- **Alternate:** Contact Krish via [krishcdbry.com](https://krishcdbry.com).

When reporting, please include:
1. HQ Tower version (`hqtower --version`) and macOS version.
2. Clear reproduction steps or a minimal proof of concept.
3. Expected impact (e.g., parsing issue, local file boundary, update verification, or UI XSS).
4. **Please redact any private repository names, folder paths, or personal data** before sharing screenshots or logs.

I aim to acknowledge valid security reports within **72 hours** and coordinate disclosure once a signed fix is published.

---

## Verifying Official Releases

Official releases of HQ Tower are distributed exclusively via [hqtower.app](https://hqtower.app) and [github.com/krishcdbry/hqtower-releases](https://github.com/krishcdbry/hqtower-releases/releases).

### Signing & Notarization Identity

| Property | Official Value |
| :--- | :--- |
| **Bundle Identifier** | `com.krishcdbry.hqtower` (`com.krishcdbry.hqtower.cli` for CLI helper) |
| **Apple Developer ID** | `Developer ID Application: Mohana Krishna Padda (F64K3AV394)` |
| **Team ID** | `F64K3AV394` |
| **Apple Notarization** | Notarized & stapled on every release |
| **Hardened Runtime** | Enabled (`flags=0x10000(runtime)`) |
| **Sparkle EdDSA Public Key** | `/LNX0yUjKxPtnzwsvkmPS9NWv2utAWkjrWf+3DqefBc=` |
| **Update Feed URL** | `https://hqtower.app/appcast.xml` |

### Verification Commands

```bash
# Verify DMG integrity against SHA256SUMS from the GitHub Release
shasum -a 256 HQTower-0.2.0.dmg

# Verify Apple Gatekeeper & notarization acceptance
spctl -a -vv /Applications/HQTower.app

# Verify deep strict code signature & designated requirements
codesign --verify --deep --strict --verbose=2 /Applications/HQTower.app

# Inspect signing certificate authority and TeamIdentifier (must be F64K3AV394)
codesign -dv --verbose=4 /Applications/HQTower.app
```

---

## Security Architecture & Hardening

HQ Tower is designed to minimize local and network attack surface:

1. **Zero Local Server / No Listening Ports:** HQ Tower runs no localhost HTTP server and opens no network sockets. State snapshots move from the Swift core into the UI exclusively through `WKScriptMessageHandler`.
2. **Read-Only Local Data Ingestion:**
   - SQLite stores (`~/.codex/*.sqlite`, `~/.gemini/antigravity/*.db`) are opened strictly with `SQLITE_OPEN_READONLY`, `PRAGMA query_only=ON`, and `PRAGMA trusted_schema=OFF`.
   - Claude JSONL files are tailed incrementally with bounded caps (32 MiB file cap / 2 MB chunk cap).
   - Antigravity step blobs use a restricted protobuf wire parser extracting timestamps and tool names only.
3. **Hardened Git Execution:**
   - Git commands run **only** inside folders you explicitly pin.
   - Invocations disable optional locks, hooks, filesystem monitors, and interactive prompts (`--no-optional-locks`, `core.hooksPath=/dev/null`, `core.fsmonitor=false`, `GIT_TERMINAL_PROMPT=0`) with a strict 3-second timeout.
4. **Hardened Sparkle 2.11 Update Pipeline:**
   - Enforces `SURequireSignedFeed = true`, `SUVerifyUpdateBeforeExtraction = true`, `SURequireFeedBundleIdentifier = true`, `SUAllowsPackageUpdates = false`, `SUEnableSystemProfiling = false`, `SUAutomaticallyUpdate = false`, and `SUAllowsAutomaticUpdates = false`.
   - Ships without Sparkle XPCServices; the bundled `hqtower` CLI helper does not link Sparkle and makes zero network requests.
5. **Minimal macOS Permissions:**
   - Never requests Accessibility, Screen Recording, or Full Disk Access.
6. **Website Security (`hqtower.app`):**
   - Served over HTTPS with HSTS preload, strict `Content-Security-Policy` (`default-src 'none'; script-src 'self'; style-src 'self'; connect-src 'none'; frame-ancestors 'none'`), `COOP`/`CORP`, `Referrer-Policy: no-referrer`, and `/.well-known/security.txt`.
