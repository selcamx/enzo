# Enzo Roadmap & Shipping Timeline

**3,060+ commits · 38 signed Mac releases · ~350,000 lines of native Swift** since the first commit on **October 25, 2025**. Every release is signed, Apple-notarized, and delivered automatically via Sparkle (and via `brew install --cask selcamx/tap/enzo`).

- **Interactive web timeline:** [tryenzo.ai/roadmap](https://tryenzo.ai/roadmap)
- **Vote on upcoming features:** React with 👍 on any open [feature request](https://github.com/selcamx/enzo/issues?q=is%3Aopen+label%3Aenhancement+sort%3Areactions-%2B1-desc) or share workflows in [Discussions](https://github.com/selcamx/enzo/discussions).
- **Full release notes:** [CHANGELOG.md](CHANGELOG.md) · [GitHub Releases](https://github.com/selcamx/enzo/releases) · [tryenzo.ai/releases](https://tryenzo.ai/releases)

---

## Up Next (Vote with 👍)

| Planned Feature | What it unlocks | Track & Vote |
| :-- | :-- | :-- |
| **Opt-in meeting & transcript sharing** | Stay 100% local by default; when you click Share on a specific meeting, generate a clean, revocable link to its notes, action items, or transcript. | [#15](https://github.com/selcamx/enzo/issues/15) |
| **Direct Google Calendar & Gmail** | Connect Gmail & Google Calendar directly in Apps (beyond Apple Mail/Calendar sync) for search, editable Gmail reply drafts, and event proposals. | [#10](https://github.com/selcamx/enzo/issues/10) |
| **Slack connector** | Search Slack channels and DMs alongside your meetings, Memory, and Mail, with reply drafts confirmed before sending. | [#11](https://github.com/selcamx/enzo/issues/11) |
| **Microsoft 365 connector** | Connect work and school Outlook Mail, Outlook Calendar, and Microsoft Teams chats with confirmation-gated drafts and event updates. | [#12](https://github.com/selcamx/enzo/issues/12) |
| **Enzo for iOS** | Bring fast dictation, in-person meeting recording, and your assistant to iPhone alongside your Mac *(first platform expansion)*. | [#16](https://github.com/selcamx/enzo/issues/16) |
| **Enzo for Windows** | Bring Enzo’s fast local dictation, bot-free meeting notes, and assistant workflows to Windows PCs *(after iOS)*. | [#17](https://github.com/selcamx/enzo/issues/17) |
| **Enzo for Android** | Bring Enzo’s dictation, meeting capture, and assistant workflows to Android *(after Windows)*. | [#18](https://github.com/selcamx/enzo/issues/18) |
| **Custom meeting note templates** | Choose or define structured post-meeting formats for 1:1s, customer calls, engineering syncs, interviews, and lectures. | [#13](https://github.com/selcamx/enzo/issues/13) |
| **More offline speech languages** | Expand on-device speech recognition beyond the 25 European languages supported today, prioritized by community votes. | [#14](https://github.com/selcamx/enzo/issues/14) |

---

## Enzo 2.0 Timeline (Nov – Dec 2026 — 16 Releases)

### Dec 10, 2026 — [`v2.0.15`](https://github.com/selcamx/enzo/releases/tag/v2.0.15) *(Current)*
- **Intel Mac support** — Runs natively on both Apple Silicon and Intel Macs on macOS 15 or later.
- **Unlimited solo dictation on every plan** — Free includes unlimited local dictation, 30 weekly meeting minutes, and 7-day Memory & Chat history.
- **Memory & painted companion scenes** — Recall is now **Memory** across the app, paired with a new companion app icon, painted scenes, and refreshed Loops, Memory Story, and sidebar Usage cards.

### Dec 8, 2026 — [`v2.0.14`](https://github.com/selcamx/enzo/releases/tag/v2.0.14)
- **Invite friends for a free month** — Share your personal invite link or email from the Help menu to give a month of Plus and earn a month free.
- **Unified Contact sheet with screenshots** — Report a bug, suggest a feature, or message support privately from one sheet, with screenshot pasting and file attachments.
- **Refined themes, flush title bar & speed pass** — Deeper contrast across all six themes, anchored toolbar controls, crisp Speak cards, unified notification cards, and instant tab switching and scrolling.

### Dec 7, 2026 — [`v2.0.13`](https://github.com/selcamx/enzo/releases/tag/v2.0.13)
- **Story & Log in Memory** — Follow your day along a chronological Story tree synced with an interactive timeline bar, or browse a clean app Log.
- **Notch on any screen edge** — Anchor the Notch flush to the top, bottom, left, or right edge of your screen alongside the Floating Island.
- **Recordings unified into Projects** — Organize recordings and chats together inside borderless Project workspaces, with redesigned Notch/Island Live · Notes · Chat panels and smart clipboard fallback.

### Dec 2, 2026 — [`v2.0.12`](https://github.com/selcamx/enzo/releases/tag/v2.0.12)
- **Meeting notes workspace** — Open any meeting’s summary, scratchpad notes, action items, and transcript beside Chat or full screen.
- **Custom instructions & pinned project sources** — Set global Chat instructions in `Settings › Chat` and pin key files or folders directly to any Project.
- **Meeting-triggered & quiet Loops** — Run Loops automatically after matching meetings, skip runs when nothing changed, and get richer pre-call attendee briefs.

### Nov 29, 2026 — [`v2.0.11`](https://github.com/selcamx/enzo/releases/tag/v2.0.11)
- **Projects in Chat** — Group chats, recordings, files, and people into shared-context projects.
- **Notion & coding agent apps** — Connect Notion, Claude Code, Codex, and Gemini CLI in Apps to search pages and local sessions.
- **Live meeting scratchpad & Personal vocabulary** — Jot notes during calls to steer summaries and add custom names, terms, and spoken aliases.
- **Loops, `/` commands & `@` mentions** — Plain-English recurring Loops, `/` prompts, `@` source pinning, collapsible icon rail, and [Homebrew Tap](https://github.com/selcamx/homebrew-tap).

### Nov 20 – 21, 2026 — [`v2.0.9`](https://github.com/selcamx/enzo/releases/tag/v2.0.9) · [`v2.0.10`](https://github.com/selcamx/enzo/releases/tag/v2.0.10)
- **Benchmarked M4 speed** — Verified `50–100 ms` local transcription (`1.13%` WER, `87 MB` idle RAM) across 149 unattended runs against 7 Mac rivals ([tryenzo.ai/benchmark](https://tryenzo.ai/benchmark)).
- **Ghost mode & multilingual notes** — Automatically hides Enzo during screen shares, tracks Speak stats, and writes post-meeting notes in the meeting’s language.

### Nov 13 – 14, 2026 — [`v2.0.6`](https://github.com/selcamx/enzo/releases/tag/v2.0.6) · [`v2.0.7`](https://github.com/selcamx/enzo/releases/tag/v2.0.7) · [`v2.0.8`](https://github.com/selcamx/enzo/releases/tag/v2.0.8)
- **Actionable Chat & unified usage** — Next-step confirmation cards, inline transcripts inside Chat, direct Mail draft previews, and one-click 14-day refund flow in Billing.

### Nov 3 – 10, 2026 — [`v2.0.2`](https://github.com/selcamx/enzo/releases/tag/v2.0.2) · [`v2.0.3`](https://github.com/selcamx/enzo/releases/tag/v2.0.3) · [`v2.0.4`](https://github.com/selcamx/enzo/releases/tag/v2.0.4) · [`v2.0.5`](https://github.com/selcamx/enzo/releases/tag/v2.0.5)
- **Floating Island & cited Chat** — Movable floating island, clickable source citations, People voice profiles, drag-and-drop file attachments, and Safari/Firefox call capture.

### Nov 1 – 2, 2026 — [`v2.0.0`](https://github.com/selcamx/enzo/releases/tag/v2.0.0) · [`v2.0.1`](https://github.com/selcamx/enzo/releases/tag/v2.0.1)
- **Enzo 2.0 launch** — Ground-up native SwiftUI workspace on Apple Silicon uniting offline dictation across 25 European languages, bot-free meetings with local speaker ID, opt-in encrypted zero-screenshot **Memory** *(originally launched as Recall)*, and **Chat** across connected Mac apps.

---

## The v2.0 Rebuild — Why v1 Became v2 (Jul – Oct 2026 · 1,600 Commits)

Over half of Enzo’s entire commit history (`1,600` commits across 3.5 months — peaking at `1,047` commits in October 2026) went into transforming a fast dictation and meeting recorder (`v1`) into a complete local-first personal Mac assistant (`v2`):

- **Encrypted local Memory** — Zero-screenshot local screen text indexing with automatic redaction of secrets, passwords, API keys, and private browser windows.
- **Native Swift Chat & 11 app connectors** — Built-in tool loop inside the Mac app reading your meetings, Recall, files, and connected Mac apps with clickable citations and confirmation-gated drafts.
- **Loops & Floating Island** — Scheduled plain-English recurring checks plus a movable floating island for external monitors and non-notch Macs.

---

## Foundation Era (Mar – Jul 2026 — 22 Releases as Chirp · 691 Commits)

Before expanding into the Enzo 2.0 assistant workspace, Enzo’s core local speech, meeting capture, and voiceprint engine was built and battle-tested across 22 public Mac releases (`v1.0.0`–`v1.5.4`, shipped under the original name Chirp), preceded by **67 R&D commits** starting **October 25, 2025**:

- **Jun 19 – Jul 13, 2026 — [`v1.5.0`](https://github.com/selcamx/enzo/releases/tag/v1.5.0) – [`v1.5.4`](https://github.com/selcamx/enzo/releases/tag/v1.5.4):** Redesigned notch UI, auto-stop when meetings end, browser call detection, speaker audio samples, silent updates, and in-meeting microphone selection.
- **Apr 19 – Jun 12, 2026 — [`v1.4.0`](https://github.com/selcamx/enzo/releases/tag/v1.4.0) – [`v1.4.9`](https://github.com/selcamx/enzo/releases/tag/v1.4.9):** Cross-call voice learning and auto-named speakers, overlapping-speech handling, Speaker Library, auto-record meetings, and full history search.
- **Mar 16 – Apr 7, 2026 — [`v1.0.0`](https://github.com/selcamx/enzo/releases/tag/v1.0.0) – [`v1.3.2`](https://github.com/selcamx/enzo/releases/tag/v1.3.2):** First public Mac release — on-device Apple Silicon dictation (Solo Mode), local Meeting Mode with system audio capture, 3+ speaker diarization, and notch winglets.
