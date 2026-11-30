<h1 align="center">Claude Dictate Hotkey</h1>

<p align="center"><b>Tap-or-hold voice dictation hotkey for the Claude desktop app on Windows, with silence auto-stop.</b></p>

<p align="center">
  <img src="docs/images/social-preview.png" width="100%" alt="Claude Dictate Hotkey: tap or hold Ctrl+Space to dictate in the Claude desktop app, with silence auto-stop, a maximum length cap and a countdown before either stop">
</p>

<p align="center">
  <a href="https://github.com/AweGuider/Claude-Dictate-Hotkey/actions/workflows/build.yml"><img src="https://github.com/AweGuider/Claude-Dictate-Hotkey/actions/workflows/build.yml/badge.svg" alt="Build"></a>
  <a href="https://github.com/AweGuider/Claude-Dictate-Hotkey/releases"><img src="https://img.shields.io/github/v/release/AweGuider/Claude-Dictate-Hotkey?include_prereleases" alt="Release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/AweGuider/Claude-Dictate-Hotkey" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?logo=windows&logoColor=white" alt="Platform: Windows 10 | 11">
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#usage">Usage</a> ·
  <a href="#where-it-works">Where it works</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#building">Building</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

A dictation hotkey for the Claude desktop app on Windows. Press **Ctrl+Space** in Claude: **tap**
to start and tap again to stop, or **hold** to record and release to stop.

Claude has its own dictation shortcut too, but it does tap *or* hold, not both, and it stops
dictation by itself, without warning, after 1 minute without words and at 10 minutes. This tool
adds, for any dictation in Claude, however you started it:

- **Silence stop:** dictation stops by itself after 30 seconds without speech.
- **Maximum length:** dictation stops after 10 minutes at most.
- **Dictation past 10 minutes** (optional): when Claude stops dictation at its 10-minute limit,
  the tool starts it again, so a 20-minute dictation stays one dictation.
- **Countdown before any stop:** a shrinking bar on the message box, a short text under it, and
  soft warning sounds, so a stop never catches you off guard, including Claude's own limit.

The hotkey, both limits and the countdown can be changed or turned off in [Settings](#usage).
If you'd rather use Claude's own shortcut, untick **Use own hotkey** and keep the rest.

<p align="center">
  <img src="docs/history/overlay-countdown.gif" width="640" alt="Silence countdown on Claude's message box, fading out when you speak again">
  <br><sub>Illustrative mockup of the silence countdown.</sub>
</p>

## Compared with Claude's own shortcut

| | Claude's dictation shortcut (default `Ctrl+D`) | This tool (default `Ctrl+Space`) |
| :- | :- | :- |
| Tap to start and stop | Yes, if **Hold to record** is off | Yes |
| Hold to talk (push-to-talk) | Yes, if **Hold to record** is on | Yes, same key as tap |
| Stops after silence | After 1 min without words (fixed) | Yes, after 30 s (up to 55 s, or off) |
| Maximum length | 10 min (fixed) | Yes, 10 min (adjustable or off) |
| Dictate longer than 10 min | No | Yes, restarts after Claude's limit (optional) |
| Warning before a stop | No, a notice afterwards | Countdown bar, text and sounds |
| Transcription | Claude's | Claude's (same Dictate button) |

> Unofficial community tool. Not affiliated with or endorsed by Anthropic.

## Requirements

- Windows 10/11 (64-bit)
- Claude desktop app
- Claude UI in English. The tool finds the mic button by its English accessible names (`Dictate` /
  `Press and hold to record` / `Stop dictation`), so other display languages aren't supported yet.
- Claude's dictation shortcut is set in Claude's own Settings (default `Ctrl+D`); it only works while
  Claude is the focused window.

## Install

Download from [Releases](https://github.com/AweGuider/Claude-Dictate-Hotkey/releases):

- **Installer** (`ClaudeDictateHotkey-<version>-setup.exe`): per-user install, no admin rights needed.
  Adds Start Menu entries for the app and its Settings, and optionally starts it with Windows.
- **Portable** (`ClaudeDictateHotkey-<version>-portable.zip`): unzip anywhere and run `ClaudeDictateHotkey.exe`.
- **From source**: install [AutoHotkey v2](https://www.autohotkey.com/) and run `ClaudeDictateHotkey.ahk`.

### Antivirus / SmartScreen warnings

Compiled AutoHotkey programs are often flagged as false positives, and the releases are not code-signed yet.
Some antivirus products (e.g. Avast) may also flag the installer, its temporary `setup.tmp`, and the uninstaller.
Every release lists SHA256 hashes in `SHA256SUMS.txt` so you can verify the download, and the source is in
this repository if you prefer to run the `.ahk` directly. False positives can be reported to
[Microsoft](https://www.microsoft.com/wdsi/filesubmission) and [Avast](https://www.avast.com/false-positive-file-form.php).

## Usage

- Settings: Start Menu → **Claude Dictate Hotkey Settings**, `Settings.bat` (portable/source), or
  double-click / right-click the tray icon → **Settings...**
  - **Use own hotkey** (on by default, `Ctrl+Space`): tap to start and tap again to stop, or hold to record
    and release to stop. Works whether Claude's **Hold to record** setting is on or off. Type a
    hotkey in AutoHotkey syntax (`^` Ctrl, `+` Shift, `!` Alt, `#` Win) or click **Record new
    hotkey...** and press the combo. It only fires while Claude is focused. Pick a key different
    from Claude's dictation shortcut: if they match, this one takes over inside Claude. If you use
    an input method that switches on Ctrl+Space (e.g. Chinese or Japanese), avoid that combo.
  - **Silence stop**: seconds without speech before dictation stops, at most 55; `0` disables it.
    Claude itself stops after 1 minute without words, so a longer setting would never fire.
    Applies to any dictation, however it was started.
  - **Mic level that counts as speech** (default `2` %): silence means Claude's own recording
    stays below this level and no new text appears in the message box. A sound has to stay above
    it for most of half a second to count, so claps, snaps and clicks don't keep dictation
    running; steady noise (music, a fan, other voices) does. Raise it if background noise keeps
    dictation running. `0` judges by the message box text only, which needs Claude
    to show the transcript live while you speak (not every account does since 2026-10).
  - **Restart dictation when Claude stops it on its own** (off by default): Claude stops every
    dictation at 10 minutes ("Dictation stopped at its time limit"), and on accounts where it shows
    only "Listening…" while you speak, also after 1 minute with "heard no words", even
    mid-sentence (a Claude bug, [anthropics/claude-code#102548](https://github.com/anthropics/claude-code/issues/102548)).
    With this on, the tool starts dictation again after either stop, with a soft tick. Claude
    needs about 2 seconds before it records again, so pause briefly. A stop you make yourself
    (Esc, the mic button, a hotkey, sending) is never restarted. Your text so far stays in the
    message box; the maximum length keeps counting across restarts, and the silence stop starts
    fresh after each one, so the pause for the restart doesn't count as silence.
  - **Maximum dictation length** in seconds; `0` means unlimited. It's the total time, counted
    across the restarts above, so 20 minutes means 20 minutes even though Claude stops at 10.
    Without the restart option, Claude's own 10-minute limit ends dictation first.
  - **Before an automatic stop**: a shrinking bar along the top of the message box, countdown text
    under the message box, a soft tick when the countdown starts and a double click 10 s before the stop.
    The silence countdown appears after 10 s of silence (halfway for limits of 20 s or less) and
    fades out when you speak again; the maximum-length one appears in the last minute; a blue one
    appears 10 s before Claude's own 10-minute limit. If several apply, the one that ends first is
    shown. It stays visible while Claude is visible on screen,
    even if you're working in another window, and fades out when something covers it. Each part
    can be turned off.
  - **Start with Windows**: adds or removes a shortcut in your Startup folder.
  - Applied immediately and saved to `%APPDATA%\ClaudeDictateHotkey\settings.ini`. If a `settings.ini`
    exists next to the program, that one is used instead (portable mode).
- The tray icon is shown only while a Claude window is open. With Claude closed, the script idles in the
  background and reappears when Claude opens, however Claude is launched.

## Where it works

| Surface | Dictation shortcut |
| :- | :- |
| Claude desktop app, **Code** tab | Claude's shortcut or this tool's hotkey; silence stop and countdown from this tool |
| Claude desktop app, **Chat** tab | Same (same Dictate button) |
| Claude Code **CLI** in a terminal | Built in: run `/voice`, then hold `Space` (or `/voice tap` to toggle). Rebind via `voice:pushToTalk` in `~/.claude/keybindings.json`. See the [voice dictation docs](https://code.claude.com/docs/en/voice-dictation). |
| Claude Code **VS Code extension** | Built in (same docs page) |

This tool's hotkey does nothing in terminals. For the CLI, use its built-in `/voice` and pick a key your
terminal doesn't intercept: Windows Terminal, for example, uses `Ctrl+Shift+Space` for its new-tab menu.

## How it works

`ClaudeUia.ahk` uses Windows UI Automation to read Claude's Dictate button. While Claude is the
active window, the tool checks every half second whether any composer is recording (split view
included). When one is, `ClaudeAudio.ahk` reads the level meter Windows keeps for Claude's own
recording (Core Audio sessions), and the tool watches the message box for new text. Neither
for the set time means silence. The tool reads the level only; it never opens the microphone or
receives audio. The hotkey toggles the button through accessibility actions. No clicks at screen
coordinates and nothing inside Claude is modified.

If an app update renames the button, the hotkey beeps and shows "Dictate button not found";
update `DICTATE_IDLE_NAME` / `DICTATE_HOLD_IDLE_NAME` / `DICTATE_ACTIVE_NAME` in `ClaudeUia.ahk`.
If Claude's recording level can't be read and the message box hasn't changed since the recording
started (or the box can't be found), the silence stop turns itself off rather than stopping you
mid-sentence.

## FAQ

**How do I start Claude dictation with a keyboard shortcut on Windows?**
Install this tool and press `Ctrl+Space` in the Claude desktop app. Claude also has its own
shortcut (default `Ctrl+D`, set in Claude's Settings); this tool adds tap-or-hold and auto-stop.

**Can I hold a key to talk (push-to-talk) in Claude?**
Yes. Hold `Ctrl+Space` to record and release to stop; a quick tap toggles instead. It works
whether Claude's **Hold to record** setting is on or off.

**How do I make Claude stop dictating when I stop talking?**
The tool stops dictation after 30 seconds without speech (adjustable, `0` turns it off) and
shows a countdown first. It works for any dictation in Claude, including ones started with
Claude's own shortcut.

**Does it record or send my audio anywhere?**
No. Claude does the transcription as usual. The tool presses Claude's Dictate button, reads the
message box through Windows UI Automation and reads the level meter of Claude's recording. It
never receives audio and makes no network connections.

**Does it work in Claude Code?**
In the desktop app's Code tab, yes. In the Claude Code CLI and VS Code extension, use the
built-in `/voice` command instead; see [Where it works](#where-it-works).

**Why does my antivirus or SmartScreen warn about it?**
Compiled AutoHotkey programs are common false positives and the releases aren't code-signed yet.
See [Antivirus / SmartScreen warnings](#antivirus--smartscreen-warnings) or run the `.ahk` from source.

**Why does Claude stop dictation after 10 minutes, or after 1 minute?**
Claude ends every dictation at 10 minutes ("Dictation stopped at its time limit") and after
1 minute without words. Turn on **Restart dictation when Claude stops it on its own** in Settings:
a blue countdown warns 10 s before the 10-minute limit, and the tool starts dictation again.

**Is this made by Anthropic?**
No. It's an unofficial community tool, not affiliated with or endorsed by Anthropic.

## Building

Requires [Ahk2Exe](https://github.com/AutoHotkey/Ahk2Exe/releases) and [Inno Setup](https://jrsoftware.org/isdl.php).

```powershell
.\build.ps1 -Ahk2Exe <path>\Ahk2Exe.exe
```

Outputs the exe, portable zip, installer and `SHA256SUMS.txt` to `dist\`. The version comes from the
`;@Ahk2Exe-SetVersion` line in `ClaudeDictateHotkey.ahk`. Ahk2Exe defaults to
`C:\Program Files\AutoHotkey\Compiler\Ahk2Exe.exe` (or `$env:AHK2EXE`); pass `-SkipInstaller` to skip Inno Setup.

GitHub Actions builds the same downloads on every push to `main` and `dev` (the **Build** workflow;
files under the run's artifacts). Pushing a version tag such as `v0.4.1` builds them and attaches
them to a pre-release, with notes taken from that version's section in `CHANGELOG.md`. The tag
must match the `;@Ahk2Exe-SetVersion` line.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history, with illustrations.

## License

[MIT](LICENSE). The compiled exe contains the AutoHotkey interpreter (GPLv2), and the installer is
built with Inno Setup; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
