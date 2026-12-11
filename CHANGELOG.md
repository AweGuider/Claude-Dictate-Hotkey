# Changelog

All notable changes to Claude Dictate Hotkey. Images in [`docs/history`](docs/history) are
illustrative mockups and charts of measured data, not screenshots.

![Silence countdown, warning tick, and the overlay fading when speech resumes](docs/history/overlay-countdown.gif)

## Unreleased

## 1.2.0 (2026-12-11)

### Added

- The tray icon's tooltip shows the version, and the bottom of Settings shows it with the file
  path, small and grey, so copies running side by side can be told apart.

## 1.1.1 (2026-12-11)

### Fixed

- A crash ("Invalid memory read/write") when pressing the hotkey right after a recording
  stopped or right after switching back to Claude.

## 1.1.0 (2026-11-30)

### Changed

- **Restart dictation when Claude stops it on its own** (renamed from "…cuts it off after 1
  minute") now also covers Claude's 10-minute limit ("Dictation stopped at its time limit").
  Claude's own notice is read when the window shows it; the stop's timing is the fallback. A soft
  tick plays on each restart; the maximum length counts across restarts, and the silence stop
  starts fresh after each one.
  ![Claude's 10-minute limit and the restart](docs/history/v1.1-restart-timeline.png)

### Added

- A blue countdown 10 s before Claude's 10-minute limit, saying whether the tool will restart
  dictation, so you can finish a sentence and pause. Claude's 1-minute "heard no words" stop
  can't be predicted, so it gets no countdown; it is still restarted if you were talking.
  ![Blue countdown before Claude's 10-minute limit](docs/history/v1.1-claude-limit.png)
- The silence stop is capped at 55 s: Claude stops by itself after 1 minute without words, so a
  longer setting never fired. A saved value above 55 is read as 55.

## 1.0.0 (2026-11-30)

### Added

- Optional setting **Restart dictation when Claude cuts it off after 1 minute** (off by
  default), for accounts where Claude stops dictation after 1 minute with "heard no words" while
  you're still talking. Recognized by its timing (about 60 s in) plus speech on the mic level.

### Fixed

- The countdown bar shows again on Claude 6.28899 and later, which moved the mic beside the
  message box's text field. The countdown text now sits in the empty left part of the row under
  the box instead of over the model and Auto buttons, in a larger size that matches them.
- When you stop or cancel dictation during a countdown, the countdown fades out right away
  instead of lingering up to a second and then vanishing.

## 0.5.0 (2026-10-20)

### Fixed

- Silence stop no longer cuts dictation off for accounts where Claude shows only "Listening…"
  and inserts the text after the stop (a Claude change from 2026-10). Silence is now judged by
  the level meter of Claude's own recording, plus new text in the message box. Only sound that
  lasts (above the level for 300 of the last 500 ms) counts, so claps and snaps don't.

### Added

- Setting **Mic level that counts as speech** (default 2 %). `0` judges by the message box text
  only, as before, but never stops a recording whose text hasn't changed since it started.

## 0.4.2 (2026-10-14)

### Changed

- New installs start with the tool's own hotkey on (`Ctrl+Space`, tap or hold); a saved
  hotkey, or a saved "no hotkey", is kept. The README leads with the hotkey again.

## 0.4.1 (2026-10-14): performance

First public release. For what the tool does, see the
[README](https://github.com/AweGuider/Claude-Dictate-Hotkey#readme); 0.4.0 below covers the switch
to a companion for Claude's own dictation shortcut.

### Added

- `THIRD-PARTY-NOTICES.md` in the downloads: the exe contains the AutoHotkey interpreter (GPLv2),
  and the installer is built with Inno Setup.

### Changed

- Much faster in long conversations, where one full search of Claude's window takes 0.3–0.9 s:
  - Stopping clicks the held mic button right away instead of searching about six times first
    (the stop used to land 1–3 s after the tap).
  - The hotkey picks the mic button from the ones already found by the background check.
  - The message box and the countdown text position are found by searching only around the mic.
  - The countdown redraws only what changed (~45 % less work per frame).
  - Background check: full search once a minute instead of every 20 s, plus a quick check every
    2 s for a message box it hasn't seen yet (e.g. a newly opened pane).

## 0.4.0 (2026-10-14): companion to Claude's dictation shortcut

### Context

- **2026-10-14:** the Claude desktop app (version 2.37337) added its own dictation shortcut on
  Windows, configurable in Settings (default `Ctrl+D`). It works only while Claude is focused,
  targets the pane you're in, offers toggle *or* hold (one at a time), and does not stop on silence.
  The original reason for this tool, "Claude has no dictation shortcut", no longer holds.
- The Dictate button's accessibility shortcut property reports `Shift+F10`, not the configured key,
  so the native shortcut can't be read from outside.

### Changed

- Silence stop, maximum length and the countdown overlay now apply to **any** dictation in the
  active Claude window: started with Claude's own shortcut, the mouse, or this tool's hotkey.
  Recordings are detected within 0.5 s (up to 20 s in a newly opened pane).
- Maximum length counts from when recording actually began.
- The tool's own hotkey is optional: Settings → "Use own hotkey (tap to toggle, hold to talk)".
  Without it, Claude's dictation shortcut starts recording and this tool only adds the silence
  stop, maximum length and countdown. New installs start without a hotkey; a saved hotkey is kept.

### Fixed

- Claude 2.37337 moved the mic button onto the message row and the mode buttons ("Auto") below
  the box. The message box wasn't found any more, so speech was treated as silence and the
  countdown bar and text never appeared. The message box, its outline and the text position are
  now found relative to the mic button, in either layout.
- If the message box can't be found, the silence stop is skipped instead of firing.
- First hotkey press after a pause turned dictation on and immediately off: a slow button lookup
  (~0.7 s) was mistaken for a hold. Tap vs hold now follows whether the key is still held.
- The countdown bar and text could reappear after dictation stopped and stay on screen.
- The countdown stays visible while Claude is visible but not the active window (e.g. you're
  working on another monitor); it hides when Claude is covered or minimized.
- The countdown fades in and out (~0.3 s) instead of popping, including when another window
  covers and uncovers it.

### Docs

- README repositioned as a companion to Claude's own dictation shortcut.

## 0.3.0 (2026-09-29)

### Added

- **Tap or hold on one key:** tap (under 0.5 s) to toggle; hold to record and release to stop.
  ![Tap vs hold](docs/history/v0.3-tap-vs-hold.png)
- **Silence auto-stop:** stops after N seconds without new dictated text. Silence is read from the
  transcript Claude streams into the message box, so background noise doesn't count.
  ![Silence detection](docs/history/v0.3-silence-detection.png)
- **Maximum dictation length** (replaces the plain auto-stop timer).
- **Countdown overlay before automatic stops:** a bar along the top of the message box, countdown
  text next to the mic, a soft tick when a countdown starts and a double click 10 s before the stop.
  Fades out when you speak again. The countdown that ends first is shown.
  ![Silence and max-length countdowns](docs/history/v0.3-countdowns.png)
  ![Overlay design rounds](docs/history/v0.3-overlay-rounds.png)
- Settings for the silence limit, maximum length, and each overlay part.
  ![Settings v0.3.0](docs/history/v0.3-settings.png)

### Fixed

- Works with Claude's **Hold to record** setting (the button is renamed `Press and hold to record`).
- Reliable stops around Claude's timing: a ~2.1 s restart cooldown after a stop, and stops dropped
  in the first ~0.7 s of a recording. Queued starts show a hint; repeat presses are ignored.
  ![Claude's restart cooldown](docs/history/v0.3-claude-cooldown.png)
- "Element not available" error after releasing: Claude rebuilds the button on every state
  change, so every read and click now looks it up fresh.

### Changed

- Defaults: silence stop 30 s, maximum length 10 minutes.

## 0.2.0 (2026-09-29)

### Added

- **Start with Windows** option; the tray icon shows only while a Claude window is open.
- **Packaging:** compiled exe, per-user installer (no admin rights), portable zip, SHA256 hashes.
  Settings move to `%APPDATA%\ClaudeDictateHotkey\` (portable mode if `settings.ini` sits next
  to the exe).
- README: where it works (desktop Chat and Code tabs; the CLI uses its built-in `/voice`), and
  antivirus/SmartScreen notes.
  ![Settings v0.2.0](docs/history/v0.2-settings.png)

### Changed

- Default hotkey `Ctrl+Space` (was `Ctrl+Shift+Space`).
- Copyright holder: AweDev.

## 0.1.0 (2026-09-29)

### Added

- Hotkey (`Ctrl+Shift+Space`) that toggles the Claude desktop app's Dictate button through
  Windows UI Automation, only while Claude is focused. Split view: targets the focused pane.
- Settings window: type or record a hotkey, auto-stop timer (90 s).
  ![Settings v0.1.0](docs/history/v0.1-settings.png)
