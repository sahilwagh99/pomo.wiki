## General

**Is Pomo free?** Yes. Ask Pomo uses your own AI key, so the provider bills you directly for what you use; everything else costs nothing.

**Does it work on Mac or Linux?** No. Pomo is built on Windows features (the taskbar, media controls, speech, global shortcuts), so it's Windows 10 and 11 only.

**Windows says "Windows protected your PC".** The installer isn't code-signed, so SmartScreen warns about it. Click **More info**, then **Run anyway**. Only download Pomo from the [Releases page](https://github.com/sahilwagh99/pomo/releases). Each release has a `Pomo-Setup.exe.sha256` file; compare it with `Get-FileHash Pomo-Setup.exe` in PowerShell if you want to be sure.

**Smart App Control blocks Pomo.** Smart App Control (Windows 11) only runs apps Microsoft already knows or that are signed by a verified publisher, and it has no per-app exceptions. Pomo's releases aren't signed yet, and each update is new files Microsoft hasn't seen, so it can block them. Signing and a Microsoft Store version are on the way; until then, keep Smart App Control on and watch the [Releases page](https://github.com/sahilwagh99/pomo/releases) for a signed release. Your history and settings are kept when you install it.

**My antivirus flagged it.** Unsigned apps packaged with PyInstaller are sometimes flagged by mistake. Check the checksum as above, then allow it in your antivirus.

**Where did the timer go?** Click Pomo's tray icon (it may be in the hidden icons under the **^**), or press **Ctrl+Alt+Shift+H**. If the orb ended up off-screen, click **Move timer to the bottom-right corner** in *Settings > General*.

**Pomo crashed. How do I report it?** Open an issue on [GitHub](https://github.com/sahilwagh99/pomo/issues) with what you were doing, and attach `crash.log` from `%APPDATA%\Pomo` (from 1.16.4 on). It records each start and, if Pomo crashes, which part of Pomo's code was running at that moment. It holds none of your notes, tasks or keys.

**Can I move my history to a new PC?** Yes, copy `%APPDATA%\Pomo` across with Pomo closed on both. Re-enter your API keys on the new PC. See [Settings](Settings#where-your-data-lives).

## Updates

**How do I update?** From 1.5 on, Pomo does it for you: when a new version is ready, a card offers **Update now**. See [Getting Started](Getting-Started#updating). On 1.4 or earlier, download and run the latest installer once.

**The update card never shows.** Check that updates are on in *Settings > General* and click **Check now**: if a new version is out, the card shows right away. Otherwise the card waits for your break during a focus session and for you to come back when you're away, and *Later* waits until tomorrow. With the timer hidden, look for a Windows notification instead. Copies older than 1.6.1 check every few hours, so a new release can take a while to show up there.

**Pomo 1.16.1 or 1.16.2 closes right after it starts.** That was a bug in those two versions, fixed in 1.16.4. They can't update themselves, since they close before they check: download `Pomo-Setup.exe` from the [Releases page](https://github.com/sahilwagh99/pomo/releases) and run it. Your history and settings are kept.

**Pomo closed and opened again while I was away.** That was a bug fix installing itself (from 1.17.0): they go in only when no timer is running or paused and you're away, and Pomo says *Pomo updated itself* when you're back. To have bug fixes ask first, untick *Let bug fixes install themselves while I'm away* in *Settings > General*.

**Pomo says it couldn't start.** From 1.17.0 on, a version that can't start looks for the fixed one and installs it by itself. If you see *there's no fixed version yet*, the fix isn't out: click *Yes* to open the folder with `crash.log` and attach it to an issue on [GitHub](https://github.com/sahilwagh99/pomo/issues). Pomo checks again each time you open it.

**The update didn't take.** After two tries that don't work, Pomo offers the download page instead. Download `Pomo-Setup.exe` and run it; your history and settings are kept. Portable copies and copies installed for all users always get a download link instead of the one-click update.

## Sound, music and voice

**I can't hear the focus sounds.** Check the focus sound volume in *Settings > General* and your Windows volume. Pomo plays through your default output device.

**Pomo doesn't show my music.** Pomo sees players that appear in Windows' media controls (the box that shows when you press a volume key). Check that music controls are on in *Settings > General*. To see what Pomo sees, run `"%LOCALAPPDATA%\Programs\Pomo\Pomo.exe" --media-check | more` in Command Prompt.

**Talk to Pomo doesn't hear me.** Allow desktop apps to use your microphone in Windows *Settings > Privacy & security > Microphone*. With *This PC* picked, Windows needs a speech recognizer for your language (*Settings > Time & language > Speech*). OpenAI or Gemini need a saved key for that provider.

## Shortcuts

**A shortcut doesn't work.** Another app may have taken that key combination first. *Settings > Shortcuts* lists any that are *Not working right now*; pick a different combination. Also check that shortcuts are on there.

## App lock and Ultra focus

**A game I locked still opens.** Pomo can't stop a program from starting (that needs administrator rights, which Pomo never asks for), but it puts the game away whenever it comes to the front during a lock. If a desktop shortcut starts a launcher (Riot's, for example), drag in the game's own `.exe` from its install folder too.

**Pomo couldn't tell which program a shortcut starts.** Some shortcuts point at a web link or a launcher Pomo can't trace. Drag in the program's `.exe` from its folder instead, or use *Browse…*.

**How do I leave Ultra focus?** Click the lightning button beside Pomo, wait the 10 seconds, then **Power down**. It stays on across restarts until you do.

## Learning and focus training

**Pomo didn't ask a curious question.** It asks when a focus session starts on a step of [your path](Study-Coach#my-path), once per step, with an AI key saved in Ask Pomo and the learning loop on in *Settings > Focus*. A session with another task, or a step it already asked about, gets none.

**My focus length keeps changing.** That's the [focus ladder](Learn-and-Train#focus-ladder): it sets your focus length and moves it 5 minutes at a time. Turn it off in *Settings > Focus* to pick your own length again.

**Where are my review cards?** On the panel's Pomo tab: *Review*, in the Study card, with a bubble showing how many are due. Cards only show on the days they're due; the morning card and the dashboard tell you how many.

## The panel and gaming mode

**The panel opens when I just pass the island.** It waits for the mouse to rest there a moment. If it still gets in your way, turn off *Open the panel from the timer* in *Settings > General*.

**Gaming mode didn't start.** It waits a few seconds, and never starts during a focus session. A game outside the usual launcher folders that runs in a window may not be recognised: click *Gaming mode now* on the panel's Gaming tab. An app that isn't a game keeps switching it on? Click *Not a game* there.

**No FPS.** Run RivaTuner Statistics Server (it comes with MSI Afterburner), or click *Turn on FPS* on the Gaming tab once and sign out and back in. See [Gaming Mode](Gaming-Mode#turn-on-fps).

**No CPU temperature.** Windows doesn't share it with apps on most PCs. Run HWiNFO with *Shared Memory Support* on, and Pomo reads it from there.

## Notes and sticky notes

**Where are my notes?** In *Documents\Pomo Notes*, as plain `.md` files, unless you picked another folder with **Change…** in the notes window. Deleted notes go to its *.trash* folder.

**Can I use my Obsidian vault?** Yes: click **Change…** in the notes window and pick the vault's folder. Pomo skips Obsidian's `.obsidian` folder and writes links the way Obsidian reads them.

**My sticky notes didn't come back after a restart.** They come back when Pomo starts, so turn on *On startup* on the panel's Pomo tab. Hidden notes (×) stay hidden until *Show all*.

**A reminder didn't go off.** Pomo has to be running at that time. If it wasn't, the reminder goes off as missed the next time Pomo starts.

## Habits and ranks

**My rank went down, but I did my habits.** A day counts from your ticks, at midnight. Forgot to tick something? Tick it today: yesterday stays open. Days before that are final. A day without ticks counts as less than half your target, even if Pomo wasn't running.

**How is my daily target worked out?** It's what your monthly goals add up to per day, rounded down: the total of your goals divided by the days in the month. Set your own number in **Edit habits**. See [Habits and Ranks](Habits-and-Ranks#every-day-is-a-ranked-match).

**Can I bring my habits over from Excel?** Yes: **Import from Excel…** in the habit tracker reads the HABIT and GOAL columns. Your ticks stay in the spreadsheet; your rank counts from the day you add a habit.

**I don't want the medal on my timer.** Turn it off with *Habits* in *Settings > Focus*. The tracker keeps working.

## Coding agents

**Pomo doesn't see my Claude Code session.** Connect it in *Settings > Agents*, then start a new Claude Code session (running ones don't pick up new hooks). Pomo must be running.

**Codex isn't showing up.** Codex asks you to trust new hooks once: run `/hooks` in Codex and trust Pomo's.

**Gemini isn't showing up.** Pomo needs a Gemini CLI version with hooks. Update Gemini CLI, then reconnect in *Settings > Agents*.

**The approval card went away and the terminal asked instead.** That's the wait time running out (60 seconds by default). Change it in *Settings > Agents*. Nothing is approved without your click.

**Claude's replies don't come to Pomo.** Pomo only asks you when no terminal or code editor is in front, so you aren't asked twice. At your terminal, answer there as usual.

**Does Pomo slow my agent down?** No. Everything except answering runs in the background, and if Pomo isn't running, your agent behaves exactly as before.

**How do I remove Pomo from my agents' settings?** Click **Disconnect** for each agent in *Settings > Agents*. Only Pomo's own entries are removed.

## Still stuck?

[Open an issue](https://github.com/sahilwagh99/pomo/issues) with your Windows version, your Pomo version (at the bottom of *Settings > General*), and what you expected to happen.
