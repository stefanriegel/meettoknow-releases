# Tester guide

Version: 2026.11.10

## Requirements

- macOS 26, Apple Silicon (M1 or newer), 8 GB RAM
- ~1 GB disk for required models (speech model ~630 MB); on-device AI: +2.8 GB (< 16 GB RAM) or +4.6 GB (≥ 16 GB)

## Install

1. Download the DMG from [Releases](https://github.com/stefanriegel/meettoknow-releases/releases), drag MeetToKnow to Applications.
2. Gatekeeper warning? Stop and report it — builds are notarized.
3. Updates: MeetToKnow checks once a day and tells you with a notification (never during a recording). Switch it off in **Settings ▸ General**. Manual: **MeetToKnow ▸ Check for Updates…**

## Permissions

| Permission | Needed for |
|---|---|
| Microphone | required |
| System Audio Recording | the other side of calls |
| Calendar | meeting titles, reminders (optional) |
| Notifications | reminders, "Call ended", "Record this call?" (optional) |
| Screen Recording | screenshot text (optional, off by default) |
| Accessibility | screenshots of Teams and browser calls, Zoom speaker names (optional) |
| Local Network | an AI server on your network |

## AI for summaries

- **On-device:** Gemma 4, download in **Settings ▸ AI** (E4B from 16 GB RAM, E2B below).
- **Own server:** see [server-endpoint.md](server-endpoint.md).
- **What goes to the AI:** with a server or a cloud command (`claude`, `gemini`, Codex), every summary includes your calendar guests' names (no e-mail addresses); the on-device model sends nothing.
- **Chat in one meeting** with a command-line AI or the on-device model reads the whole transcript when it fits ("Read the whole meeting"), instead of search results. With a command-line AI on a paid plan, a long meeting can cost tens of thousands of tokens per question.

## Spotlight (privacy)

- **Spotlight (off by default):** **Settings ▸ Recording ▸ Spotlight** puts the title and summary of finished meetings into the macOS Spotlight index, so a search finds them outside the app. That index belongs to macOS, outside MeetToKnow's database; the app cannot show or protect what is in it. A meeting a deny rule excludes stays out, a deleted meeting is removed, and turning the switch off removes every entry again. A Spotlight result opens the meeting.

## What's in

- Recording of calls (mic and call audio separate) and in-person meetings; pause/resume; crash recovery
- **Record this call?** — bar at the top right when Teams, Zoom or Webex (apps) use the mic; browser calls only while a calendar event with a conference link is current
- **Auto-stop after a call** — 15 s after the call app releases the mic, cut back to the hang-up; **Keep Recording** to continue
- Auto-Record, calendar reminders
- Live text and quick notes while recording
- On-device transcription (Parakeet on the Neural Engine), speaker labels ("Me", "Speaker 1", …; pyannote community-1 on Core ML, Neural Engine), renaming
- Summaries (templates, meeting language): on-device, server, or `claude`/`gemini` command line
- Chat with citations, on-device or server
- Link a meeting to a calendar event (row menu)
- Search, audio import, export (Markdown, bundle), Obsidian export
- Screenshot text in search (off by default)
- Problem report (**Help ▸ Report a Problem…**), signed updates

## Please test

- [ ] Teams/Zoom call ≥ 15 min: suggestion appears, auto-stop after hang-up, nothing after hang-up in the transcript
- [ ] With headphones, without, with AirPods/Bluetooth
- [ ] Call with 3+ remote participants: are they separated?
- [ ] In-person meeting, built-in mic
- [ ] Meeting > 1 h
- [ ] German and English summary; chat question with citation, on-device and server: does the citation jump to the quoted sentence?
- [ ] First transcription after the update: "Preparing…" once, then fast; live text while recording
- [ ] Browser call (Meet, Teams/Zoom web) with a calendar event: suggestion appears with the event title
- [ ] Google Meet in Chrome and in Safari with other tabs open, Accessibility allowed: screenshots only while the meeting tab is shown, none from Meet's start page or another tab
- [ ] Teams call with the Teams chat open, switching between chat and call for ~5 min: the meeting only has screenshots of the call window
- [ ] Allow Accessibility from the hint in **Settings ▸ Recording**: the hint disappears, the next Teams call gets screenshots
- [ ] Rename speaker, Re-transcribe, Delete Meeting
- [ ] File ▸ Import Audio…
- [ ] Quit during "Transcribing…", reopen: continues
- [ ] Update via Check for Updates…

## Needs more testing

- Real Teams/Zoom/Webex calls: suggestion over full-screen calls, mute, rejoin, device switch
- German and mixed German/English accuracy (new speech engine) and summaries
- Several remote speakers; Zoom speaker names
- 8 GB Macs with on-device AI
- Bluetooth headsets, docks, external mics; sleep or lid closed while recording

## Reporting

- Bugs, ideas, questions: [new issue](https://github.com/stefanriegel/meettoknow-releases/issues/new/choose)
- Problem report: **Help ▸ Report a Problem…** → zip on Desktop. Send privately, not in the issue.
- No meeting content (transcripts, summaries, titles, names) in issues.

## Known limits

- On-device chat searches once, then answers; follow-up searches need a server
- Speaker labels are numbers; one person can show as two (rename to merge) or two as one
- No Teams names yet; Zoom names only in speaker view
- Browser calls: suggestion only with a current calendar event; no auto-stop. FaceTime: neither
- Short German phrases less accurate
- Bluetooth headsets may drop to low quality while recording
- Experimental features (Settings ▸ General): off, not part of the test
- No downgrades: newer versions change the database
