Download any version from the [Releases page](https://github.com/sahilwagh99/pomo/releases). From 1.5 on, Pomo updates itself.

## 1.18.0 (December 23, 2026): the island goes where you want it, and your notes are easy to find

- **[Drag the island to any screen edge](Using-the-Timer#moving-the-island).** Slide it along the top to wherever suits you, or round a corner to the bottom, left or right edge. It never floats in the middle of the screen. On the left and right it stands up as a column: Pomo on top, the minutes over the seconds, the ring and your agents' mochis below, all upright. It glides from one edge to the next, the panel and the open island grow out of whichever edge it's on, and it stays where you leave it, on that screen if you have more than one. A click is still a click: it only drags once you move the mouse.
- **[Your notes, one labelled click away](Notes-and-Sticky-Notes#notes).** The panel's Notes card (on Home and the Notes tab) has an **Open notes** button beside its quick note, where there was only a small icon. With the panel off, the open island has a **Notes** button and a *Jot a thought* box: type, press Enter, and the line goes into today's daily note.

## 1.17.0 (December 23, 2026): Pomo fixes itself, and bug fixes install while you're away

- **If Pomo can't start, it fixes itself.** Should a new version ever fail to start (as 1.16.1 and 1.16.2 did), Pomo gets the fixed version from GitHub, checks it against GitHub's checksum, installs it quietly and opens again, without you downloading anything. When no fix is out yet, a small Windows message says so and points to `crash.log`. The portable zip is pointed to the download page instead. See the [FAQ](FAQ-and-Troubleshooting#updates).
- **[Bug fixes install themselves](Getting-Started#updating).** A bug fix (1.17.1 after 1.17.0) no longer asks: it goes in the next time no timer is running or paused, nothing like your notes or chat is open, and you've stepped away. When you're back, Pomo says *Pomo updated itself to 1.17.1*. If no such moment comes within two days, it asks like any update. New features always ask. Turn it off in *Settings > General*.
- **`crash.log` keeps more:** errors Pomo got past (in a button, or in the background) go there too, so a bug report can say what went wrong even when Pomo didn't crash.

## 1.16.4 (December 23, 2026): Pomo starts again

(1.16.3 was tagged, but its build stopped on a test that only passed on a newer Python, before it was published.)

- **Pomo opens again.** 1.16.1 and 1.16.2 closed as soon as they started when the agent mochis were on (they are unless you turned them off): the timer asked which agents were connected before Pomo had looked. **Those two versions can't update themselves**, because they never get far enough to check: download `Pomo-Setup.exe` from the [Releases page](https://github.com/sahilwagh99/pomo/releases) and run it. Your history and settings are kept.
- **A crash leaves a note.** If Pomo ever crashes, `crash.log` in `%APPDATA%\Pomo` says where every part of it was at that moment. Attach it to a bug report. It holds none of your notes, tasks or keys, and it's never sent anywhere. See the [FAQ](FAQ-and-Troubleshooting#general).

## 1.16.2 (December 22, 2026): no more random crashes

- **A rare random crash is fixed.** Python tidies up unused objects on whichever thread happens to be busy at the time. When that was one of Pomo's background threads (a chat reply streaming in, the music or system readings) and what it tidied up was a closed window that still had a timer, the timer's next tick could crash Pomo. Pomo now does that tidying on its main thread only, once a second.
- Ultra focus's embers no longer ask for more than full opacity at full strength (it looked the same, but Qt complained).

## 1.16.1 (December 22, 2026): diagrams, mind maps, mochis from the start and six new wallpapers

(The first 1.16 release: 1.16.0 was tagged, but its build stopped when its tests hit the crash that 1.16.2 fixes, before it was published.)

- **[Mermaid diagrams](Diagrams-and-Mind-Maps#mermaid-diagrams):** type Mermaid code on the left and the diagram draws itself on the right as you type, in your theme's colors and offline. Flowcharts, sequence diagrams, state diagrams, pie charts and mind maps, saved as notes in a *Diagrams* folder.
- **[Mind maps](Diagrams-and-Mind-Maps#mind-maps):** your main idea in the middle and branches in pastel colors. Tab adds an idea, Enter adds one beside it, drag ideas to move them, fold branches away, undo anything. Saved as an outline note, exported as a picture or copied as Mermaid.
- **[Every agent's mochi, from the start](Coding-Agents#a-mochi-for-every-agent):** Claude Code (Peach), Codex CLI (Snow) and Gemini CLI (Blueberry) each have their mochi on the timer even before you connect them: napping with nothing running, and faded until connected. Click a faded one to connect it.
- **[Six new focus wallpapers](Path-as-a-Game#focus-wallpaper):** a cherry blossom river, tea terraces, a bamboo grove, a snowy village, lavender fields and sky lanterns, thirteen in all.
- **Lighting sync is gone:** the RGB keyboard and mouse sync from 1.14 has been removed, with its settings.

## 1.15.0 (December 18, 2026): a mochi for every agent, everything in Pomo's panel, and a timer that never stops

- **[A mochi for every agent](Coding-Agents#a-mochi-for-every-agent):** each coding agent gets its own little mochi next to Pomo, in its own color, on the island, the orb and the panel's Agents tab. It naps while the agent is idle, sweats while it works, puts a hand up when it needs you and waves when it's done. Hover one for its project; click it for your agents.
- **[The Pomo tab](The-Panel#the-pomo-tab):** the long right-click menu is gone. Right-click the timer and the panel opens on a new Pomo tab with everything as buttons, counts in little bubbles and every theme as a swatch. The Timer tab gains -1 and +10 minutes and buttons for your plan.
- **[A timer that never stops on its own](Using-the-Timer#controls):** start it once and it runs focus, breaks and round again until you pause it. Skipping or switching mode keeps it running, and [stepping away](Focus-Helpers#away-from-the-pc) no longer pauses it: when you're back, a card offers to take that time off.
- **[Eight new themes](Meet-Pomo#themes):** Coral, Hojicha, Earl Grey and Cotton Candy (light), Midnight, Ink, Deep Sea and Pumpkin (dark), twenty in all.
- **[Pomo's own cute voice](Ask-Pomo):** replies read aloud sound small and warm instead of robotic: higher, sing-song and softer, made on your PC. Long replies start right away.

## 1.14.0 (December 9, 2026): seven focus wallpapers, and lighting sync

- **[Focus wallpaper](Path-as-a-Game#focus-wallpaper):** six new scenes beside the misty hills (a mountain lake, a quiet sea, a pine forest, desert dunes, the northern lights and a city at dusk). On *Change by itself* each session starts with the next scene, and it moves on every 10 minutes of focus.
- **Lighting sync** (removed in 1.16): your RGB keyboard, mouse and other lights glow in Pomo's colors through OpenRGB. Focus is steady and pulses in the last minute, a break breathes, a pause dims and a finished session flashes the next color.

## 1.13.0 (December 8, 2026): Typing Race, and a Pomo who feels alive

- **[Typing Race](Meet-Pomo#games):** a fourth break game, for typing and English. Type everyday English sentences or useful words while Pomo races a ghost at your best pace. Each race saves your speed and accuracy, shows the words to practice, and compares your last 10 races with the 10 before.
- **[Pomo comes alive](Meet-Pomo#moods):** he watches your cursor and leans toward it, breathes in a natural rhythm, sighs, stretches and yawns, gives a slow blink when your cursor rests on him, and reacts to where you poke him: a boop, a giggle, a bonk or a tumble to the side.

## 1.12.0 (December 8, 2026): a calm wallpaper, and sessions that flow on

- **[Focus wallpaper](Path-as-a-Game#focus-wallpaper):** now a quiet landscape in your theme's colors, a soft dawn or a moonlit night, with no words and no Pomo on it.
- **Sessions flow on:** when a break ends, focus starts by itself, as breaks already did. The card tells you, with Pause and Skip, and the timer doesn't wait. Copies from before get this switched on once; turn it off in *Settings > Timer*.

## 1.11.1 (November 28, 2026): the panel, smoother

- **[The panel](The-Panel)** now grows out of the island's pill (or the orb) with a little spring, and tucks back into it when it closes.
- It no longer covers what it opens: Ultra focus, sticky notes, dialogs like *Turn on FPS* and *Add apps*, session cards, and apps from the Launcher and Docs all open with the panel out of the way.

## 1.11.0 (November 28, 2026): the panel, and gaming mode

- **[The panel](The-Panel):** rest on the island (or click the orb) and a wide panel drops down with thirteen tabs of cards, quick buttons (Ultra focus, a sticky note, pin, dashboard, settings) and the date and time.
- **[Home](The-Panel#the-tabs):** the timer with Pomo, the clock and today's weather (from Open-Meteo, once you set a city), quick controls and a quick note that goes into today's daily note.
- **[System controls](The-Panel#the-tabs):** volume and mute, which speakers play, brightness, paired Bluetooth devices, lock, screenshot and mic mute.
- **[Desk tools](The-Panel#good-to-know):** clipboard history (in memory only), a shelf for files you drag in and out, an app launcher and your recent documents.
- **[Calendar](The-Panel#the-tabs):** your month tinted by how much you focused, with each day's sessions, reminders and daily note.
- **[Gaming mode](Gaming-Mode):** with a game in front, the timer shows FPS, GPU and CPU use and temperatures and memory instead; the Gaming tab charts the last minute. FPS from RivaTuner, or from Intel's PresentMon after a one-time permission.

## 1.10.0 (November 26, 2026): notes and sticky notes

- **[Notes](Notes-and-Sticky-Notes#notes):** Markdown notes in a folder (Documents\Pomo Notes, or any folder, an Obsidian vault included) that format as you type, with `[[links]]` and suggestions, *Linked from* and *Links to*, #tags, search, and renaming that fixes links.
- **[Graph](Notes-and-Sticky-Notes#graph):** your notes as bubbles and your links as lines, with Pomo on the note you have open.
- **[Study notes and a daily note](Notes-and-Sticky-Notes#study-notes):** a note for each step of your path and each task, and a daily note with the day's focus sessions and parked thoughts.
- **[Sticky notes](Notes-and-Sticky-Notes#sticky-notes):** anywhere on your screen, in your theme's colors, with bullets, checklists, strikethrough and bold. They come back after a restart, and the first one offers to start Pomo with Windows.
- **[Reminders](Notes-and-Sticky-Notes#reminders):** a sticky note can remind you at a time you pick: it bounces to the front, and Pomo hops and tells you.
- **On the timer:** a notes button along the top, and a sticky-note button beside Pomo (on the orb's rim).
- **[Themes](Meet-Pomo#themes):** Lemon, Sky, Forest and Rosewood, twelve in all.
- **For Smart App Control:** the build can now be code-signed, and a Microsoft Store package is on the way (see [FAQ](FAQ-and-Troubleshooting#general)).

## 1.9.0 (November 15, 2026): your path as a game, habits and ranks

- **[Habit tracker](Habits-and-Ranks):** your habits, each with a monthly goal, ticked off day by day in a month grid like a habit tracker spreadsheet, with each habit's progress and the success rate. Import your habits and goals from an Excel tracker.
- **[Ranked medals](Habits-and-Ranks#every-day-is-a-ranked-match):** every day is a match against your daily target: +30 for reaching it, +15 for half of it, -30 for less. 150 points a star, five stars a medal, eight medals from Rookie to Eternal.
- **[Your rank on the timer](Habits-and-Ranks#on-your-timer):** the orb wears your medal with an arc that fills toward your next star; the island shows a small medal, and a rank row when it opens. Tick habits from the right-click menu, get yesterday's result in the morning and a reminder in the evening, and Ask Pomo knows your habits.
- **[XP and levels](Path-as-a-Game#xp-and-levels):** focus, finished steps, teaching Pomo and review cards earn XP, with levels from Sprout to Legend.
- **[Skill tree and big picture](Path-as-a-Game#skill-tree):** your path drawn like a game's skill tree, and as a map of how your steps connect.
- **[Focus wallpaper](Path-as-a-Game#focus-wallpaper):** today's step on your desktop while you focus, and your own wallpaper back after.
- The website fits phones better.

## 1.8.0 (October 29, 2026): learn it for real, train your focus

- **[Curious first](Learn-and-Train#curious-first):** when a focus session starts on a step of your path, Pomo asks one intriguing question the step will answer, and you can guess.
- **[Teach Pomo](Learn-and-Train#teach-pomo):** when a step is done, explain it to Pomo. He plays a curious beginner and asks one follow-up, and your explanation goes in your study log.
- **[Review cards](Learn-and-Train#review-cards):** what you taught becomes three cards that come back after 1, 3, 7, 14 and 30 days, on the morning card, the dashboard and *Study > Review cards*. Add your own too.
- **[Focus ladder](Learn-and-Train#focus-ladder):** sessions start short and grow 5 minutes after three clean ones in a row, up to your goal; two stopped early take 5 off.
- **[Ride the urge](Learn-and-Train#ride-the-urge):** 90 seconds of breathing with Pomo while the urge to play rises and passes, from the lock card, the Study menu or before powering down Ultra focus.
- **[Study with Pomo](Learn-and-Train#study-with-pomo):** Pomo reads his own little book beside your timer while you focus.
- The dashboard's study card shows cards due, the ladder's next rung and urges ridden out today.

## 1.7.0 (October 29, 2026): study coach, app lock and Ultra focus

- **[Ultra focus](Ultra-Focus):** a lightning button beside Pomo. Drag in the apps to block, and Pomo powers up (golden hair, fire in his eyes, a crackling aura, ULTRA FOCUS). Those apps stay blocked, breaks included, until you power down after a 10-second wait. The timer says ULTRA FOCUS while it's on.
- **[My path](Study-Coach#my-path):** Ask Pomo builds a path of small steps toward one goal, to try for 8 weeks. Today's step becomes your task, sessions count toward it, and Pomo asks if it's done.
- **[Start small](Study-Coach#start-small):** "just 10 minutes" sessions, and a morning card with today's step.
- **[Study log](Study-Coach#study-log):** a few sentences in English a day, with an optional gentle check of your English.
- **[App lock](Study-Coach#app-lock):** apps you drag in are put away during focus sessions.
- Two new quests (*On the path*, *In my words*), and path and log cards on the dashboard.

## 1.6.1 (October 27, 2026): update pop-up, faster dashboard

- **Pomo tells you when an update is out.** It checks GitHub every hour (it was every few hours) and pops up *Pomo 1.6.1 is available* as soon as the update is downloaded and verified. The card waits for your break if you're focusing and for you to come back if you're away, and comes back later if it goes unanswered. With the timer hidden, you get a Windows notification instead: click it to update.
- **A faster dashboard.** The room is drawn once and only Pomo is animated, the session log no longer rebuilds every minute, and badges and room items are drawn once and reused. Refreshing the dashboard went from about 0.4 seconds to under 0.02.

## 1.6.0 (October 27, 2026): Pomo's room

- **Pomo's room:** a cozy room on the dashboard that fills up with 20 items earned from focus hours, daily quests and Perfect days (a desk, plants, string lights, a trophy shelf, a sleepy cat and more). See [Rewards](Rewards#pomos-room).
- New items move straight in, and the session or quest card says so, with a *See room* button.
- Click any spot to swap what's there or leave it empty; click Pomo to poke him.
- *Room items*: what's next to earn each way, and every item so far.
- The window follows the time of day, lights and lamps glow in the evening, Pomo dozes late at night, and the wall clock shows the real time.
- *Pomo's room* in the right-click menu.

## 1.5.1 (October 26, 2026)

- Rain and café murmur are now real recordings, in stereo, made into seamless loops.
- A focus sound plays on a loop until you turn it off. *Only while I focus* is now opt-in.

## 1.5.0 (October 26, 2026)

**Agents**
- Codex CLI and Gemini CLI: live status, approvals (Codex), replies when a turn ends, and changes to review.
- Review queue: when an agent changes files, Pomo offers reviewing them as your next focus task.

**Focus**
- *Where was I?* when a break ends: your task, the window you were in (one click brings it back), what your agents did, and parked thoughts.
- Sessions named after the project and git branch open in your editor.
- Pomo cheers you on gently at halfway, 5 minutes left and the last minute.
- Focus sounds: rain, café murmur, brown noise and a lo-fi loop.
- Daily quests with badges, and three outfits earned with quests.

**More**
- Talk to Pomo: hold a shortcut and ask out loud; replies read aloud.
- The taskbar button: the countdown as progress, and reset, play/pause and skip on hover.
- A games picker with Petal Catch, Mochi Stack and Memory Match.
- One-click updates from GitHub: downloaded in the background, verified against GitHub's checksum, installed silently with *Update now*.

## 1.4.0 (October 26, 2026)

- **Focus helpers:** session ratings and length tips, the distraction check-in, away detection, park a thought, Breathe with Pomo, quiet focus, global shortcuts, music following the timer, and the focus garden with four outfits.
- **Agents:** agent-paced pomodoros, answering Claude's questions and replying when a turn ends from Pomo, deny with a note, and agent overlap on the dashboard.
- **Ask Pomo:** Anthropic, OpenAI, Gemini, xAI and OpenRouter, each with its own key; tools to start sessions, set tasks, plan and change lengths; the *My day* review.
- **Look:** Peach, Mint and Plum themes, six new outfits, and Pomo dressing for what you're doing.

## 1.3.0 (October 19, 2026)

- Music controls: see what's playing on Spotify, YouTube or any app in Windows' media controls, and play, pause or skip from Pomo.
- Pomo listens along with headphones, a sway and floating notes.

## 1.2.0 (October 19, 2026)

- FocusOrb is now **Pomo**. The installer removes FocusOrb, and Pomo brings over your data.
- The island is the default, with a welcome card offering the orb.
- Ask Pomo with your own key, and buttons on the timer for Ask Pomo and the timer style.
- Run on startup, Sakura, Lavender and Blueberry themes, eight outfits, petting, treats and Petal Catch.

## 1.1.0 (October 19, 2026), as FocusOrb

- Pomo the buddy, the Matcha and Cocoa themes, the top island, coding agent status and approvals, Ask Pomo, and agent activity on the dashboard.

## 1.0.0 (October 19, 2026), as FocusOrb

- The first release: a floating Pomodoro timer with a focus dashboard.
