When a game is in front, Pomo turns the timer into what matters while you play. No timers, no pomodoros. New in 1.11.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/gaming_timer.png" alt="Gaming mode on the island and the orb in a light and a dark theme: 144 FPS, GPU 87% at 82 degrees in red, CPU 42% at 68 degrees" width="100%"></p>

## What you see

- **Island:** the pill widens to read like *144 FPS · GPU 87% 71° · CPU 42% 68°*.
- **Orb:** FPS big in the middle (or GPU use, without FPS), its ring filled to how busy the GPU is, and GPU and CPU below. Hovering shows the top buttons only: no play, reset or skip.
- **Temperatures** of 80° and up turn red.
- **Pomo** puts his headset on (with *Pomo dresses for what you're doing* on), and the [panel](The-Panel) opens on the Gaming tab, with the last minute of each reading charted.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/gaming.png" alt="The Gaming tab: FPS, GPU, CPU and memory with the last minute charted under each, and the game" width="100%"></p>

## When it switches

- **On:** when a game has been in front for a few seconds. A game is an app in a Steam, Epic, Riot, GOG, Xbox, EA, Ubisoft or Battle.net folder, or anything running fullscreen that works the GPU's 3D engine hard. Browsers, video players, Office, editors and the like never count.
- **Off:** a little while after you leave the game, so a quick alt-tab to a guide doesn't end it.
- **Never during a focus session:** a game then is a distraction, and the [distraction check-in and app lock](Focus-Helpers) look after it.
- **By hand:** *Gaming mode now* on the Gaming tab, or *Gaming mode* in the right-click menu, turns it on (even without a game) or off until you leave that game. *Not a game* remembers an app that isn't one.
- Turn off the automatic switch with *Switch to gaming mode when I play* in *Settings > General*, or the switch on the Gaming tab.

## What it reads

All without admin rights, all on your PC:

| Reading | From |
|---|---|
| CPU use, memory | Windows |
| GPU use, graphics memory | Windows' GPU counters (the same Task Manager shows) |
| GPU temperature | Your graphics driver, where it shares it (most dedicated NVIDIA and AMD cards; integrated graphics usually don't) |
| CPU temperature | Windows doesn't share it with apps on most PCs. Pomo reads it from [HWiNFO](https://www.hwinfo.com) when that runs with *Shared Memory Support* on |
| FPS | RivaTuner Statistics Server (comes with MSI Afterburner) when it runs; otherwise PresentMon, after *Turn on FPS* |

## Turn on FPS

Counting a game's frames means reading Windows' graphics timing events, which Windows only allows for administrators and members of its *Performance Log Users* group. Click **Turn on FPS** on the Gaming tab: Windows asks for an administrator's OK once to add you to that group, then sign out and back in. Pomo uses Intel's [PresentMon](https://github.com/GameTechDev/PresentMon) (MIT licence, included with Pomo) for the game in front. Pomo never asks for this on its own, and with RivaTuner running you don't need it at all.
