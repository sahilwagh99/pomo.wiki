Pomo does more than count down. Each helper below can be turned on or off in *Settings > Focus* unless it says otherwise.

## Learns what works for you

When a focus session ends, the card asks *How was that?* with three Pomo faces: tough, okay and great. After a few answers, Pomo compares your session lengths and times of day. When another length clearly suits you better, it suggests switching (at most once a week). A session you stop early counts as a tough one. The dashboard's *Insights* card shows what Pomo has learned.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/learn.png" alt="How was that? with three Pomo faces, and a tip to try 40-minute sessions" width="746"></p>

## A gentle distraction check-in

Off unless you turn on *Notice distracting apps and sites*. Then, during a focus session, Pomo notices when something on your list (YouTube, Reddit, Netflix and so on) has been in front for 20 seconds. You get a long side-eye and a quiet *Psst... YouTube?* card. Nothing is blocked, and *It's for work* takes that one off your list. The dashboard shows your focus score and where your focus time went.

Pomo only looks at which app is in front, plus the site name in a browser's title, never at what's in the window. App names and minutes stay on your PC.

## Away from the PC

The timer never stops on its own, not even when you step away. If the keyboard and mouse have been still for 5 minutes during a focus session, Pomo just notices. When you're back, a card says how long you were gone: *It was focus time* if you were reading or thinking, or *Take it off* to put that time back on the clock so it doesn't count. The timer runs on either way. Change the wait, or turn it off, in *Settings > Focus*.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/presence.png" alt="The Psst... YouTube? card, and the Welcome back card" width="746"></p>

## A little cheer

At halfway, with 5 minutes left and in the last minute, Pomo gives a small hop and says a few warm words (*Halfway through Thesis!*) in a bubble beside the timer. It fades after a few seconds, makes no sound, and clicks go straight through it. Short sessions get fewer cheers, and Pomo stays quiet while a card is on screen. The setting is *During focus*.

## Where was I?

When a break ends, the card tells you where you left off: your task, the window you were working in (say, *VS Code · pomo*), what your coding agents did while you were away, your parked thoughts, and a review your agent left you.

**Back to VS Code** starts your focus session and brings that window back to the front in one click. *Start here* just starts the session. You get the same card if you skip a break. The setting is *When a break ends*.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/recap.png" alt="Where was I? with the task, the window, agent news and a parked thought" width="728"></p>

## Sessions named after your project

Start a focus session without a task and Pomo looks at the editor you were just in: the project open there and its git branch. It asks *Working on pomo?*, and one click names the session *pomo* (or *pomo · fix-login* away from the main branch), so the dashboard's *Top tasks* shows focus per project without typing. *Always, without asking* names them for you from then on.

It works with VS Code and editors built on it (Cursor, Windsurf, VSCodium...), JetBrains IDEs, Visual Studio, Sublime Text, and terminals that show their folder in the title. Window titles stay in memory and are never written down.

## Park a thought

Something pops into your head mid-focus? Press **Ctrl+Alt+Shift+N** from any app, type it, press Enter, and you're back to work. Parked thoughts wait on the break card and under *Thoughts* on the panel's Pomo tab, where you can tick them off or have Ask Pomo turn them into a plan.

## Breathe with Pomo

When a break starts, the card offers *Breathe*: about a minute and a half of four rounds of box breathing while Pomo inflates and deflates, 20 seconds to rest your eyes on something far away, and a stretch. It's also *Breathe* on the panel's Pomo tab.

## Quiet focus

During a focus session, Pomo holds its own alerts that can wait (an agent finishing, an agent waiting for you) and shows them together when your break starts. Permission requests still come through right away. Windows doesn't let apps switch on its own Focus or Do not disturb, so this only keeps Pomo quiet, not other apps.

## Focus sounds

No music app needed. Pick a sound with the headphones button beside Pomo on the island (or on the orb's rim), on the panel's Music tab, or in *Settings > General*:

- **Rain:** a recording of steady, relaxing rain, in stereo.
- **Café murmur:** a recording of a café: soft chatter and the clink of cups.
- **Brown noise:** deep and even, to cover a noisy room.
- **Lo-fi loop:** a soft eight-bar loop with a lazy beat and a little vinyl crackle.

A sound plays on a seamless loop until you pick *Off*. Prefer silence on breaks? Turn on *Only while I focus*. Pomo puts on headphones and listens along. Nothing is downloaded, and the sounds don't touch your system volume.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/sounds.png" alt="Pomo in headphones while rain plays, and the focus sounds menu" width="750"></p>

## Lighting sync

Turn it on in *Settings > Appearance* (it's off until you do). Your RGB keyboard, mouse and anything else with lights glow in Pomo's colors: focus is steady in your focus color and pulses softly in the last minute, a break breathes in its color, a pause dims it, and a finished session flashes the next one's color. Pomo's soft pastels are turned into colors an LED can show.

- Between sessions, when you turn it off and when Pomo quits, each device gets its own effect back.
- It works through [OpenRGB](https://openrgb.org), which supports most brands. **Install OpenRGB** installs it with winget (Windows asks for permission once), and while the sync is on Pomo starts OpenRGB with its server, waiting in the tray. Turn off *Start OpenRGB and its server for me* to do that yourself.
- If OpenRGB is already open without its server, Pomo leaves it be and tells you where to turn the server on. The status line shows what it's lighting.
- Pomo never writes to a device itself. A device with only a "Static" mode gets each color once, without animation, since some save their mode to memory on every change.
- If a maker's own app keeps taking the lights back, close it while you focus.

## Listen along

Playing music on Spotify, YouTube in a browser, or any app in Windows' media controls? Pomo shows what's playing and lets you control it.

- **On the island,** a now-playing row shows the cover, the song, and previous, play/pause and next.
- **On the orb,** a music badge sits on the rim; click it for a mini player.
- **Songs left:** during focus, the music shows roughly how many songs are left until your break.
- **Music follows the timer** (off unless you turn it on in *Settings > General*): music plays while you focus and pauses on breaks.

Pomo reads what's playing through Windows' own media controls, and nothing leaves your PC.
