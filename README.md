# HQ Tower for macOS

**Watch every local AI agent on one live office floor.**

HQ Tower is a native macOS app that visualizes active and recent **Claude Code**, **ChatGPT / Codex**, and **Antigravity** sessions as agents working across three customizable wings — with Git metadata, waiting alerts, a quiet menu bar monitor, and 24-hour activity replay.

**Website:** [hqtower.app](https://hqtower.app) · **Download:** [HQTower-0.2.0.dmg (3.7 MB)](https://hqtower.app/download) · **Built by:** [Krish](https://krishcdbry.com)

> This public repository hosts signed releases, Sparkle update feeds, issue tracking, and public trust documentation. It contains no user workspaces or private source code.

---

## Requirements

- **macOS 15.0 (Sequoia)** or later
- **Apple silicon** Mac (`arm64`)
- No account, no login, and no invasive macOS permissions required

---

## Installation

1. Download the latest DMG from [hqtower.app/download](https://hqtower.app/download) or the [Releases](https://github.com/krishcdbry/hqtower-releases/releases/latest) page.
2. Open `HQTower-0.2.0.dmg` and drag **HQ Tower** into `/Applications`.
3. Launch **HQ Tower** — your local active and recent agent sessions auto-fill your wings right away. Click any room to pin it with Git metadata, move wings, or press `⌘,` to customize.

### Bundled CLI Helper

Every release ships the `hqtower` CLI helper inside the app bundle so it always stays in sync with your installed version:

```bash
/Applications/HQTower.app/Contents/Helpers/hqtower status
```

To symlink it onto your `PATH`:

```bash
mkdir -p ~/.local/bin && ln -sf /Applications/HQTower.app/Contents/Helpers/hqtower ~/.local/bin/hqtower
```

---

## Verify Your Download (v0.2.0)

Every public build is signed with Apple Developer ID (`F64K3AV394`), Apple Notarized, hardened-runtime verified, and published with SHA-256 checksums and an EdDSA-signed Sparkle appcast.

```bash
# 1. Verify DMG SHA-256 checksum
shasum -a 256 HQTower-0.2.0.dmg
# Expected: 4fb53acbcac8c9a482485678cf69e5fb465689ac47e233cbe9bb4003db1478a5

# 2. Verify Gatekeeper acceptance after copying to /Applications
spctl -a -vv /Applications/HQTower.app

# 3. Verify strict deep code signature
codesign --verify --deep --strict --verbose=2 /Applications/HQTower.app
```

Full checksums for each release are attached as `SHA256SUMS` on the [Releases](https://github.com/krishcdbry/hqtower-releases/releases) page.

---

## Privacy & Local-Only Guarantee

- **Zero accounts, zero telemetry, zero analytics, zero cloud sync.**
- **Strictly read-only:** SQLite stores are opened with `SQLITE_OPEN_READONLY` (`PRAGMA query_only=ON; PRAGMA trusted_schema=OFF`), Claude JSONL logs are tailed with strict size caps, and Git runs only inside pinned folders with hooks disabled (`core.hooksPath=/dev/null`).
- **No prompts, assistant prose, source code, diffs, or terminal outputs** are read into the UI or transmitted anywhere.
- **One outbound check:** Production builds check `https://hqtower.app/appcast.xml` via Sparkle 2.11 (`SUEnableSystemProfiling = false`) to verify EdDSA-signed app updates.

*Note: Provider local storage formats vary across versions; cloud-only web chats and Gemini CLI are outside v0.2.0 coverage.*

---

## Documentation & Trust

| Document | Description |
| :--- | :--- |
| [PRIVACY.md](PRIVACY.md) | Full privacy policy & uninstall / data removal guide (mirrors [hqtower.app/privacy](https://hqtower.app/privacy)) |
| [SECURITY.md](SECURITY.md) | Vulnerability reporting, code-signing identity, Sparkle EdDSA public key & security architecture |
| [LICENSE](LICENSE) | End-user license terms (free for personal & commercial use) |
| [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | Open-source attributions for bundled third-party software (Sparkle 2.11.0) |
| [CHANGELOG.md](CHANGELOG.md) | Release notes and version history |

---

## Feedback & Bug Reports

Found a bug or want to request a provider or feature? Open an issue in [Issues](https://github.com/krishcdbry/hqtower-releases/issues).

> **Tip:** Before attaching screenshots to a public issue, review them for private repository names or local folder paths.
