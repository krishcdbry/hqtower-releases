# Privacy Policy — HQ Tower

**Effective Date:** December 18, 2026  
**Web Copy:** [https://hqtower.app/privacy](https://hqtower.app/privacy)

HQ Tower is a strictly on-device macOS application built by [Krish](https://krishcdbry.com). This policy explains in plain English what the HQ Tower macOS app and the `hqtower.app` website read, store, and transmit.

---

## 1. Data We Do Not Collect

HQ Tower collects **zero personal data**:

- No user accounts, email sign-up, login, or cloud sync.
- No analytics, telemetry, usage tracking, advertising SDKs, or crash-reporting beacons.
- No prompt text, AI responses, reasoning traces, source code, diffs, or terminal output are read into the UI or transmitted anywhere.
- No cookies, third-party fonts, or tracking pixels on `hqtower.app`.

---

## 2. Local Files Read (Read-Only, On-Device Only)

HQ Tower reads local session metadata on your Mac solely to render your live office floor and 24-hour replay:

| Source | Local Paths Accessed (Read-Only) | Metadata Displayed | Explicitly Excluded |
| :--- | :--- | :--- | :--- |
| **Claude Code** | `~/.claude/sessions/*.json`, `~/.claude/projects/*/*.jsonl`, `~/.claude/scheduled-tasks/` | Active/idle/waiting state, tool names, sub-agent links, schedule run counts & last run time | Prompt text, assistant prose, file contents, command bodies |
| **ChatGPT / Codex** | `~/.codex/state_5.sqlite`, `~/.codex/thread_history_1.sqlite` (opened with `SQLITE_OPEN_READONLY`) | Active & recent threads (3h live / 24h replay), parent/child spawn links, tool categories, approval waits | Conversation transcripts, shell output, diffs, tokens |
| **Antigravity** | `~/.gemini/antigravity/conversation_summaries.db`, `conversations/*.db` | Workspace URI, run/approval status, restricted protobuf timestamp & tool name fields | Messages, reasoning traces, tool payloads, credentials |
| **Local Git** | `.git` inside user-pinned project folders only | Branch, dirty count, latest tag, ahead/behind, worktrees, commits today/7d, last 5 commit subjects | File diffs, remotes, Git hooks (`core.hooksPath=/dev/null`) |

### macOS Permissions

HQ Tower does **not** request Accessibility, Screen Recording, or Full Disk Access permissions. Notifications (for agent waiting alerts) and Launch at Login are strictly opt-in.

---

## 3. Local Preferences

Your office name, wing names and subtitles, provider colors, pinned project paths, hidden room paths, and opt-in notification preference are stored solely on your Mac in standard macOS `UserDefaults` under bundle identifier `com.krishcdbry.hqtower` (`~/Library/Preferences/com.krishcdbry.hqtower.plist`).

---

## 4. Network Connections

Production builds of HQ Tower make **one** outbound request:

- **Update checks:** Periodically checks `https://hqtower.app/appcast.xml` (which redirects to `https://github.com/krishcdbry/hqtower-releases/releases/latest/download/appcast.xml`) using Sparkle 2.11 to verify EdDSA-signed app updates.
- **No system profiling:** `SUEnableSystemProfiling` is set to `false`. Update checks send only the app name and version — never hardware identifiers, workspace names, or user data.
- **Hosting logs:** Standard transient HTTP server logs (such as IP address and User-Agent) may be processed by Vercel (for `hqtower.app`) and GitHub (for `hqtower-releases`) to serve the download and appcast feed.

The bundled `hqtower` CLI helper makes **zero** network connections.

---

## 5. Website (`hqtower.app`)

`hqtower.app` is a static website hosted on Vercel with strict security headers including `Content-Security-Policy` (`connect-src 'none'`) and `Referrer-Policy: no-referrer`. The interactive floor simulator on the website runs 100% locally in your browser using fictional project names.

---

## 6. Uninstall & Delete All Local Data

Because HQ Tower keeps no remote account or cloud database, removing the app and its local preferences removes all traces of HQ Tower from your Mac:

```bash
rm -rf /Applications/HQTower.app
defaults delete com.krishcdbry.hqtower
rm -rf ~/Library/Preferences/com.krishcdbry.hqtower.plist \
       ~/Library/Caches/com.krishcdbry.hqtower \
       ~/Library/HTTPStorages/com.krishcdbry.hqtower
```

*(If you created a CLI symlink, also remove `~/.local/bin/hqtower`.)*

---

## 7. Contact

Built by [Krish](https://krishcdbry.com).

- **Privacy questions or general feedback:** Open an issue at [krishcdbry/hqtower-releases/issues](https://github.com/krishcdbry/hqtower-releases/issues) or reach out via [krishcdbry.com](https://krishcdbry.com).
- **Security disclosures:** See [SECURITY.md](SECURITY.md).
