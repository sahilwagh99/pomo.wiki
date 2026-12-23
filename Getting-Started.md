## Install

1. Download **[Pomo-Setup.exe](https://github.com/sahilwagh99/pomo/releases/latest/download/Pomo-Setup.exe)**. You don't need the source code.
2. Run it. The installer isn't code-signed, so Windows SmartScreen may say *"Windows protected your PC"*. Click **More info**, then **Run anyway**.
3. Choose whether you want a desktop shortcut and whether Pomo should run on startup, then click **Finish**.

Pomo installs for your Windows account only, so it needs no admin rights. You need Windows 10 or 11, 64-bit.

**No installer?** Download the [portable zip](https://github.com/sahilwagh99/pomo/releases/latest/download/Pomo-portable.zip), extract it anywhere and run `Pomo.exe`. The portable copy can't update itself: when a new version is out, it shows a download link instead.

## Your first session

Pomo opens as a little island at the top of your screen and says hi.

1. **Pick a style.** Keep the island, or click **Switch to orb** on the welcome card for a round timer you can drag anywhere. The style button on the timer switches back and forth any time.
2. **Start.** Hover the timer and click the round play button (or press **Space** while the timer has focus). The default is 25 minutes of focus, then a 5-minute break, with a 15-minute long break after every four.
3. **Name it (optional).** Click *Set task* on the panel's Timer tab, or let Pomo [name the session after the project in your editor](Focus-Helpers#sessions-named-after-your-project).
4. **Take your break.** When the session ends, a card offers *Start break* and asks *How was that?* with three faces. One tap helps Pomo [learn what works for you](Focus-Helpers#learns-what-works-for-you).

Sessions follow each other by themselves: when one ends, the card tells you and the next one starts. The timer never stops on its own: it runs through breaks and round again until you pause it. Change the lengths and your daily goal in *Settings > Timer*. See [Using the Timer](Using-the-Timer) for every control.

## Updating

Pomo updates itself (from 1.5 on). Every hour it asks GitHub whether a new version is out (from 1.6.1; earlier versions check every few hours). When one is, it downloads the installer in the background and checks it against GitHub's SHA-256 checksum. Then a card pops up: *Pomo 1.6.1 is available*, with:

- **Update now:** Pomo closes, installs the update silently in the same folder (your startup and shortcut choices are kept), and starts again. Your history and settings are kept, and a card tells you what's new.
- **Later:** asks again tomorrow.
- **What's new:** opens the release notes.

When the card shows up:

- **In the middle of a focus session,** it waits for your break.
- **While you're away from the PC,** it waits for you to come back.
- **If you don't answer it,** it comes back a couple of hours later.
- **With the timer hidden (or pop-up cards off),** you get a Windows notification instead. Click it and the card appears.

You can also update with the *Update* button on the panel's Pomo tab (it lights up when one is ready), or with **Check now** and **Update now** in *Settings > General*, where you can also turn updates off.

**Bug fixes don't ask** (from 1.17.0). A bug fix, like 1.17.1 after 1.17.0, installs by itself the next time no timer is running or paused, nothing like your notes or chat is open, and you've stepped away from the PC. When you're back, Pomo says *Pomo updated itself to 1.17.1*. If no such moment comes within two days, the usual card asks instead. New features always ask. To have bug fixes ask too, untick *Let bug fixes install themselves while I'm away* in *Settings > General*.

**If a new version can't start** (from 1.17.0), Pomo fixes itself: it gets the fixed version from GitHub, checks it, installs it quietly and opens again. When no fix is out yet, a small Windows message says so and points to `crash.log`.

On 1.4 or earlier, download and run the newest installer once; from then on, updates come to you.

## Uninstall

Open Windows *Settings > Apps > Installed apps*, find **Pomo** and choose **Uninstall**. You'll be asked whether to keep your history. If you connected coding agents, click **Disconnect** for each in *Settings > Agents* first, so their settings files no longer mention Pomo (leaving them is harmless: the hooks do nothing when Pomo isn't there).

## Coming from FocusOrb?

Pomo used to be called FocusOrb. Run `Pomo-Setup.exe` and it removes FocusOrb for you. On its first launch, Pomo brings over your history, settings, saved API key and Claude Code connection. The old `%APPDATA%\FocusOrb` folder is left in place as a backup; delete it whenever you like.
