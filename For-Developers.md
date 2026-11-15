Pomo is a Python desktop app built with PySide6 (Qt). Everything you see, Pomo included, is drawn in code with QPainter: there are no image files in the app apart from the icon it generates and two sound recordings.

## Run from source

From the project folder, in PowerShell or Command Prompt:

```powershell
.\run.bat
```

The first run creates a `.venv` and installs the dependencies (PySide6 and the Anthropic SDK). To try the dashboard with sample history, kept in a separate data folder, run `.\run.bat --demo`.

## Tests

```powershell
.venv\Scripts\python -m unittest discover -s tests -t .
```

`tests/__init__.py` creates the Qt application, so the suite runs headless. Set `QT_QPA_PLATFORM=offscreen` to keep windows off your screen, and `QT_QPA_FONTDIR=C:/Windows/Fonts` when rendering text offscreen (for screenshots), or text draws as boxes.

## Build the installer

Install [Inno Setup 6](https://jrsoftware.org/isinfo.php) (`winget install JRSoftware.InnoSetup`), then:

```powershell
.\build.bat
```

It runs the tests, then writes `dist\Pomo-Setup.exe` (the installer) and `dist\Pomo-portable.zip` (the portable build).

## Publish a release

The workflow in `.github/workflows/release.yml` builds on every push. A version tag also publishes a GitHub Release:

1. Bump `APP_VERSION` in `pomodoro/__init__.py` and commit.
2. Tag and push the tag: `git tag v1.9.0` then `git push origin v1.9.0`.
3. GitHub Actions attaches `Pomo-Setup.exe`, `Pomo-Setup.exe.sha256` and `Pomo-portable.zip` to the release. Installed copies of Pomo find it within an hour, verify the installer against the checksum and offer the one-click update.

## How it fits together

| Part | How it works |
|---|---|
| Timer | `engine.py`: a state machine on a monotonic clock, logging each session to SQLite (`storage.py`) |
| Views | `island.py` and `orb.py` draw the timer; `pomo.py` draws and animates Pomo; `toast.py` shows the cards |
| Controller | `app.py` wires it all together: tray, menus, notifications, quests, updates |
| Coding agents | The agents run `Pomo.exe --pomo-hook` from their hooks (`hook.py`), which hands each event to the running Pomo over a local named pipe (`agents.py`). `claude_hooks.py` and `agent_hooks.py` add and remove the hooks. |
| Sound | PySide6 Essentials has no QtMultimedia, so `audio.py` plays and records through Windows' waveOut and waveIn with ctypes, and decodes MP3 with Media Foundation |
| Voice | `voice.py` uses Windows' speech engines through Windows PowerShell, or OpenAI and Gemini transcription |
| Music | `media.py` reads Windows' media sessions through WinRT on a background thread |
| AI | `ai.py` and `providers.py`: the Anthropic SDK, and OpenAI-compatible APIs for the other providers |
| Keys | `keystore.py` encrypts them with Windows DPAPI |
| Updates | `updater.py` asks GitHub's API for the latest release, downloads and verifies the installer, and runs it silently (`installer/Pomo.iss`) |
| Rewards | `garden.py` (the tree and outfit unlocks), `quests.py` (quests and badges), `room.py` (Pomo's room) |
| Study | `studypath.py` (your path), `learnloop.py` (the learning loop and focus ladder), `skills.py` (XP, levels and the big picture) and their windows; `wallpaper.py` swaps the desktop wallpaper through Windows' `IDesktopWallpaper` on a worker thread |
| Habits | `habits.py` (habits, the daily match, the rank ladder, the month view, Excel import with the standard library), `medals.py` (the medals, the arc and the bar), `habit_window.py`; ticks and settled days in `history.db` |

The README has the [full project layout](https://github.com/sahilwagh99/pomo#project-layout), file by file.

## Handy switches

- `Pomo.exe --media-check` prints the media sessions Windows reports and the song Pomo would show.
- `run.bat --demo` uses sample history in its own data folder.
- The `POMO_AGENT_PIPE` environment variable gives a test copy of Pomo its own pipe name, so it doesn't collide with an installed Pomo.

## Contributing

Bug reports and ideas are welcome in [Issues](https://github.com/sahilwagh99/pomo/issues). Please keep the look soft and pastel, and run the tests before sending a change.
