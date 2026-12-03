# Enzo Roadmap & Shipping Timeline

**2,908 commits · 34 signed Mac releases · ~348,000 lines of native Swift** since the first commit on **October 25, 2025**. Every release is signed, Apple-notarized, and delivered automatically via Sparkle (and via `brew install --cask selcamx/tap/enzo`).

- **Interactive web timeline:** [tryenzo.ai/roadmap](https://tryenzo.ai/roadmap)
- **Vote on upcoming features:** React with 👍 on any open [feature request](https://github.com/selcamx/enzo/issues?q=is%3Aopen+label%3Aenhancement+sort%3Areactions-%2B1-desc) or share workflows in [Discussions](https://github.com/selcamx/enzo/discussions).
- **Full release notes:** [CHANGELOG.md](CHANGELOG.md) · [GitHub Releases](https://github.com/selcamx/enzo/releases) · [tryenzo.ai/releases](https://tryenzo.ai/releases)

---

## Up Next (Vote with 👍)

| Planned Feature | What it unlocks | Track & Vote |
| :-- | :-- | :-- |
| **Opt-in meeting & transcript sharing** | Stay 100% local by default; when you click Share on a specific meeting, generate a clean, revocable link to its notes, action items, or transcript. | [#15](https://github.com/selcamx/enzo/issues/15) |
| **Direct Google Calendar & Gmail** | Connect Gmail & Google Calendar directly in Apps (beyond Apple Mail/Calendar sync) for search, editable Gmail reply drafts, and event proposals. | [#10](https://github.com/selcamx/enzo/issues/10) |
| **Slack connector** | Search Slack channels and DMs alongside your meetings, Recall, and Mail, with reply drafts confirmed before sending. | [#11](https://github.com/selcamx/enzo/issues/11) |
| **Microsoft 365 connector** | Connect work and school Outlook Mail, Outlook Calendar, and Microsoft Teams chats with confirmation-gated drafts and event updates. | [#12](https://github.com/selcamx/enzo/issues/12) |
| **Enzo for iOS** | Bring fast dictation, in-person meeting recording, and your assistant to iPhone alongside your Mac *(first platform expansion)*. | [#16](https://github.com/selcamx/enzo/issues/16) |
| **Enzo for Windows** | Bring Enzo’s fast local dictation, bot-free meeting notes, and assistant workflows to Windows PCs *(after iOS)*. | [#17](https://github.com/selcamx/enzo/issues/17) |
| **Enzo for Android** | Bring Enzo’s dictation, meeting capture, and assistant workflows to Android *(after Windows)*. | [#18](https://github.com/selcamx/enzo/issues/18) |
| **Custom meeting note templates** | Choose or define structured post-meeting formats for 1:1s, customer calls, engineering syncs, interviews, and lectures. | [#13](https://github.com/selcamx/enzo/issues/13) |
| **More offline speech languages** | Expand on-device speech recognition beyond the 25 European languages supported today, prioritized by community votes. | [#14](https://github.com/selcamx/enzo/issues/14) |

---

## Finishing Now (`v2.0.12` — in QA)

- **Meeting notes workspace** — Open any meeting’s summary, your scratchpad notes, action items, and transcript beside Chat or full screen.
- **Custom instructions & pinned project sources** — Set global Chat instructions in `Settings › Chat` and pin key files or folders directly to any Project.
- **Meeting-triggered Loops & richer pre-call briefs** — Automatically run Loops after meetings matching specific people, projects, or title keywords; upcoming meeting briefs surface past topics, open tasks, and shared threads with attendees.
- **Sidebar, filters & native polish** — Chats/Projects sidebar switcher, Speak and Chat filtering by type/source/tags, direct inline renaming everywhere, smoother Island-to-Live transitions, exterior hover tips, and streamlined Settings (`Storage › Models`).

---

## Enzo 2.0 Timeline (November 2026 — 12 Releases · 539 Commits)

### Nov 29, 2026 — [`v2.0.11`](https://github.com/selcamx/enzo/releases/tag/v2.0.11) *(Current)*
- **Projects in Chat** — Group chats, recordings, files, and people into shared-context projects.
- **Notion & coding agent apps** — Connect Notion, Claude Code, Codex, and Gemini CLI in Apps to search pages and local sessions.
- **Live meeting scratchpad** — Jot notes in the notch or main window during a call to steer Enzo’s summary and action items.
- **Personal vocabulary** — Add custom names, terms, and spoken aliases in `Settings › Recording`.
- **Loops, `/` commands & `@` mentions** — Renamed Routines to Loops with plain-English schedules, added `/` prompts & `@` source pinning, collapsible icon rail, Glass sounds, inline mic meter, and [Homebrew Tap](https://github.com/selcamx/homebrew-tap).

### Nov 21, 2026 — [`v2.0.10`](https://github.com/selcamx/enzo/releases/tag/v2.0.10)
- **Benchmarked M4 speed** — Verified `50–100 ms` local transcription (`1.13%` WER, `87 MB` idle RAM) across 149 runs against 7 Mac rivals ([tryenzo.ai/benchmark](https://tryenzo.ai/benchmark)).
- **Speak record controls & Creator Program** — Cleaner split Solo/Meet record control, inline rename on meeting cards, and Creator Program in Settings.

### Nov 20, 2026 — [`v2.0.9`](https://github.com/selcamx/enzo/releases/tag/v2.0.9)
- **Ghost mode** — Automatically hides Enzo’s windows, cards, notch, and island during screen shares.
- **Speak stats & month view** — Track dictated words, speaking pace, time saved over typing, and monthly activity bars.
- **Meeting notes in your language** — Post-meeting summaries and action items match the language spoken in the meeting.
- **People & speed pass** — Voice clip playback/reset on People profiles, cleaner pause joins and call echo suppression, smoother Island wake animation, and instant window reopen/search.

### Nov 13 – 14, 2026 — [`v2.0.6`](https://github.com/selcamx/enzo/releases/tag/v2.0.6) · [`v2.0.7`](https://github.com/selcamx/enzo/releases/tag/v2.0.7) · [`v2.0.8`](https://github.com/selcamx/enzo/releases/tag/v2.0.8)
- **Actionable Chat** — Next-step confirmation cards, inline transcripts inside Chat, and direct Mail draft previews.
- **Allowances, usage & updates** — Matched Solo/Meet/AI meters across sidebar, notch, and menu bar; silent update checks on launch; one-click 14-day refund flow in Billing; distinct keycap styling across shortcuts.

### Nov 9 – 10, 2026 — [`v2.0.4`](https://github.com/selcamx/enzo/releases/tag/v2.0.4) · [`v2.0.5`](https://github.com/selcamx/enzo/releases/tag/v2.0.5)
- **Floating Island** — Movable floating island option for external monitors and Macs without a camera notch.
- **Recording chats & People pages** — Open dedicated chats anchored to any recording, per-person People pages, Work/Personal/School presets, inline microphone picker, and drag-and-drop file attachments in Chat.

### Nov 3 – 5, 2026 — [`v2.0.2`](https://github.com/selcamx/enzo/releases/tag/v2.0.2) · [`v2.0.3`](https://github.com/selcamx/enzo/releases/tag/v2.0.3)
- **Cited Chat & transparent steps** — Watch Chat’s search steps live and click every cited email, transcript, file, or Recall entry.
- **Browser call capture & Solo/Meet switching** — One-click meeting capture for Safari and Firefox calls, automatic detection when a second voice enters the room, and hold-to-switch Solo/Meet.

### Nov 1, 2026 — [`v2.0.0`](https://github.com/selcamx/enzo/releases/tag/v2.0.0) · [`v2.0.1`](https://github.com/selcamx/enzo/releases/tag/v2.0.1)
- **Enzo 2.0 launch** — Ground-up native SwiftUI workspace on Apple Silicon uniting offline dictation across 25 European languages, bot-free meetings with local speaker ID, opt-in encrypted zero-screenshot **Recall**, and **Chat** across connected Mac apps.

---

## The v2.0 Rebuild — Why v1 Became v2 (Jul – Oct 2026 · 1,600 Commits)

Over half of Enzo’s entire commit history (`1,600` commits across 3.5 months — peaking at `1,047` commits in October 2026) went into transforming a fast dictation and meeting recorder (`v1`) into a complete local-first personal Mac assistant (`v2`):

- **Encrypted Recall memory** — Zero-screenshot local screen text indexing with automatic redaction of secrets, passwords, API keys, and private browser windows.
- **Native Swift Chat & 11 app connectors** — Built-in tool loop inside the Mac app reading your meetings, Recall, files, and connected Mac apps with clickable citations and confirmation-gated drafts.
- **Loops & Floating Island** — Scheduled plain-English recurring checks plus a movable floating island for external monitors and non-notch Macs.

---

## Foundation Era (Mar – Jul 2026 — 22 Releases as Chirp · 691 Commits)

Before expanding into the Enzo 2.0 assistant workspace, Enzo’s core local speech, meeting capture, and voiceprint engine was built and battle-tested across 22 public Mac releases (`v1.0.0`–`v1.5.4`, shipped under the original name Chirp), preceded by **83 R&D commits** starting **October 25, 2025**:

- **Jul 4 – Jul 13, 2026 — [`v1.5.3`](https://github.com/selcamx/enzo/releases/tag/v1.5.3) – [`v1.5.4`](https://github.com/selcamx/enzo/releases/tag/v1.5.4):** Redesigned notch UI, auto-stop when meetings end, browser call detection, speaker audio samples, and in-meeting microphone selection.
- **Jun 19 – Jun 29, 2026 — [`v1.5.0`](https://github.com/selcamx/enzo/releases/tag/v1.5.0) – [`v1.5.2`](https://github.com/selcamx/enzo/releases/tag/v1.5.2):** Silent background updates, double-press recording activation, faster cold-start dictation, and macOS system audio capture polish.
- **Jun 6 – Jun 12, 2026 — [`v1.4.7`](https://github.com/selcamx/enzo/releases/tag/v1.4.7) – [`v1.4.9`](https://github.com/selcamx/enzo/releases/tag/v1.4.9):** Cross-call voice learning and auto-named speakers, overlapping-speech handling, Speaker Library, interrupted-recording recovery, and customizable recording keys.
- **Apr 19 – May 24, 2026 — [`v1.4.0`](https://github.com/selcamx/enzo/releases/tag/v1.4.0) – [`v1.4.6`](https://github.com/selcamx/enzo/releases/tag/v1.4.6):** Auto-record meetings, full history search and audio playback, mid-dictation punctuation, collapsible sidebar, reworked onboarding, and in-app feedback.
- **Mar 27 – Apr 7, 2026 — [`v1.2.0`](https://github.com/selcamx/enzo/releases/tag/v1.2.0) – [`v1.3.2`](https://github.com/selcamx/enzo/releases/tag/v1.3.2):** Multi-speaker diarization (3+ speakers), speaker profiles, unlimited recording length, automatic Spotify/Apple Music pause while dictating, and notch status indicators.
- **Mar 16 – Mar 19, 2026 — [`v1.0.0`](https://github.com/selcamx/enzo/releases/tag/v1.0.0) – [`v1.1.0`](https://github.com/selcamx/enzo/releases/tag/v1.1.0):** First public Mac release — on-device Apple Silicon dictation (Solo Mode), local Meeting Mode with system audio capture, re-transcription, and notch winglets.
