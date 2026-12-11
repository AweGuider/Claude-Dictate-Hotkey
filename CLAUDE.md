# Claude Dictate Hotkey

AutoHotkey v2 (64-bit) companion for dictation in the Claude desktop app (Windows), working through
Windows UI Automation: silence stop, maximum length and a countdown overlay for any recording,
plus an optional tap-or-hold hotkey. Claude has its own dictation shortcut since 2026-10; this
tool adds what it lacks. Unofficial; not affiliated with Anthropic.

## Files

- `ClaudeDictateHotkey.ahk`: hotkey, stop logic, silence monitor, countdown overlay, settings GUI
- `ClaudeUia.ahk`: raw-COM UI Automation helpers (find button/composer, read state, click)
- `ClaudeAudio.ahk`: raw-COM Core Audio helpers (meter of Claude's own capture session)
- `build.ps1`: builds `dist\` (exe, portable zip, installer, SHA256SUMS); version comes from
  `;@Ahk2Exe-SetVersion` in the main script
- `installer\ClaudeDictateHotkey.iss`: Inno Setup 7 per-user installer; never change `AppId`
- `assets\`: icon and warning sounds (embedded via `FileInstall` when compiled)
- `CHANGELOG.md` + `docs\history\`: version history with illustrative mockups and measured charts
- `.github\workflows\build.yml` (push to main/dev: syntax check + build, artifacts) and
  `release.yml` (tag `vX.Y.Z` must match `;@Ahk2Exe-SetVersion`; builds and attaches the
  installer, portable zip and SHA256SUMS to a pre-release, notes from that CHANGELOG section).
  Tool versions are pinned in `.github\scripts\install-build-tools.ps1`.
- `THIRD-PARTY-NOTICES.md`: shipped in the zip and installer; update it if bundled software changes

## Hard-won facts (don't re-learn these)

- Match the button by name, never by automation ID (React IDs change): `Dictate`,
  `Press and hold to record` (Claude's hold mode), `Stop dictation` (recording). English UI only.
- Filter by ControlType Button; `Group` elements share the names.
- Raw COM: use `GetCurrentPattern` + QueryInterface (`GetCurrentPatternAs` returns null here).
  Toggle pattern is intermittent → fall back to LegacyIAccessible `DoDefaultAction`.
- Claude rebuilds the button on every state change → element refs go stale (`0x80040201`).
  Always go through `WithDictateButton` (fresh lookup + retry).
- Claude timing: ~2.1 s restart cooldown after a stop (clicks are queued); stops within ~0.7 s of a
  recording starting are dropped or delayed. All stops go through `StopReliably`.
- Silence = Claude's capture-session peak below `VoiceThreshold` and no composer text change.
  Since 2026-10 some accounts get no live transcript ("Listening…" only, not exposed to UIA;
  text inserted at stop), so text alone can't tell speech from silence. Claude records through
  its own claude.exe capture session (state 1 only while recording); its meter reads 0.05–0.31
  speaking, ≤0.005 in pauses (MV7+). Endpoint meters were rejected earlier (device unknown).
  Peaks alone let claps/snaps count as voice (they hit 0.99 for ~100–220 ms), so `VoiceTick`
  (50 ms) needs 6 of the last 10 checks loud; speech bursts last 450 ms and more. One meter
  read costs ~0.18 ms (cross-process), ~0.4% of a core at 50 ms; don't poll faster.
- Claude's own stops: every dictation at 600 s ("Dictation stopped at its time limit. Your words
  so far are in the message box.", measured 600.7 s, 2026-11-30), and on accounts without live
  text at 60 s ("heard no words for 1 minute"), even mid-speech (anthropics/claude-code#102548).
  The notice is in the main window's UIA tree but was not found in a second window, and the chat
  transcript can quote it (skip anything under "Chat messages"). `ClaudeStopKind` trusts a notice
  that wasn't showing at the start, else timing (±3–4 s of 60 s/600 s); "no words" also needs
  voice in the last 5 s, so real silence isn't restarted. Only the 10-minute limit gets the blue
  countdown: the 1-minute stop can't be predicted (a countdown at 50 s showed although Claude
  didn't stop). `MaxSilenceSeconds` = 55, since Claude ends a recording after 60 s without words. Last-input time is useless for telling
  user stops apart: mouse movement keeps it near 0.
  Without a meter, silence stop needs at least one composer change since the start.
- Layout changes break geometry silently. Until 2026-09 the mic was in a row below the text;
  since 2.37337 at the right end of the text row; since 6.28899 (2026-11) beside it, right of
  where the Edit ends (Edit 306–893, mic 936–965), with the row under the box right-aligned
  (model, Auto, usage). `ComposerGap` accepts an Edit spanning the mic or ending within 150 px
  left of it on the same row; `FindComposerBox` (raw-view ancestor enclosing both with padding)
  and `FindCountdownTextPos` (beside the row's leftmost button, or the box's left edge when the
  row starts right of centre) follow. No composer → no bar; silence stop still uses the meter.
- Button lookups can take 200–700 ms (first one after a pause is slowest), so never time user
  input across a lookup: tap vs hold uses `GetKeyState` after the click.
- Timer threads (`MonitorTick`) can be interrupted by the hotkey thread mid-run; anything that
  draws must re-check `MonitorActive`/`Stopping` right before drawing. The hotkey can also start
  during a slow UIA call (`FindAll`), so never `ObjRelease` an element another thread may still
  read: `Scan.buttons` holds `ComValue(13, …)` wrappers that release themselves (a freed raw
  pointer crashed with "Invalid memory read/write", 2026-12-11).
- The overlay shows when Claude is the topmost window at the bar and text spots
  (`IsClaudeOnTopAt`, z-order walk, <1 ms), not only when Claude is active.
- Full window searches cost 300–900 ms in long conversations; never put one on a hot path.
  `WithDictateButton` acts on held references (`KeptDictateButton`: monitor's button, else the
  scan's pick) and falls back to `FreshDictateButton`, which also refreshes the scan. Search
  outward from the mic (`FindComposerNear`, `ModeButtonUnderBox` on the box's ancestors), not
  window-wide.
- `ScanTick` reads held refs every 0.5 s, re-searches every 60 s, on a stale ref, or when
  `FocusedComposerIsNew` (throttled to 2 s: the focus query itself costs ~12 ms).
- UIA rects are physical pixels; the script runs per-monitor DPI aware. Keep it that way.
- Detect Claude by window (`ahk_exe claude.exe ahk_class Chrome_WidgetWin_1`); the Claude Code
  CLI is also `claude.exe`.
- Since Claude 2.37337 (2026-10) there is a native dictation shortcut (focused-only, toggle or hold).
  The button's UIA `AcceleratorKey` reports `Shift+F10`, not the configured key; it can't be read.

## Working rules

- Validate syntax: `"C:\Program Files\AutoHotkey\v2\AutoHotkey64.exe" /ErrorStdOut /validate ClaudeDictateHotkey.ahk`
- Don't launch the script or exe from an agent shell: keyboard hooks fail in the sandbox and
  screen capture returns blank. UIA probes that don't use hotkeys are fine; ask the user to run
  hotkey, GUI and visual tests.
- Probes that click Dictate turn the user's microphone on; say so before running them.
- Build: `.\build.ps1 -Ahk2Exe <path>\Ahk2Exe.exe` (uncompressed on purpose: fewer antivirus
  false positives). `dist\` is ignored.
- Branches: feature branches off `dev`, merged into `dev`; `main` for releases.
- Commit style: `[Action : Area] Summary`, single line, no AI attribution.

## Project notes (outside the repo, in the parent folder)

Keep these current as part of any change; don't wait to be asked:

- `DEVLOG.md`: append a short dated entry for each decision, measurement, fix or reversal
  (evidence, not assumptions). Keep its `Open` section in sync: remove done items, add new ones.
- `PUBLISH_CHECKLIST.md`: tick items when done; add new pre-publish work; rewrite items whose
  plan changed.
- `SIGNPATH_PLAN.md`: update when the version, release, CI workflow or signing status changes.

In the repo, add user-visible changes to `CHANGELOG.md` under `Unreleased`.

Before handing off, check all of these against what just changed and mention any updates made.
