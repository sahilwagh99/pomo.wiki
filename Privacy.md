Pomo has no account, no server and no analytics. Your history stays on your PC. A few features talk to the internet, and only when you use them.

## What leaves your PC

| When | Sent to | What |
|---|---|---|
| You ask Ask Pomo something | The AI provider you picked (Anthropic, OpenAI, Google, xAI or OpenRouter) | Your question, plus a short summary: timer state, focus stats, task names, your plan, parked thoughts, how sessions felt, your focus score, your habit rank and today's habits (their names, and which are done), and agent activity (project names, prompts and tool counts) |
| You check or load models for a key | That provider | Your key, to check it (a free call that uses no tokens) |
| You talk to Pomo with OpenAI or Gemini picked | OpenAI or Google | The recording of what you said |
| You ask Pomo to check your study log's English | The AI provider you picked | That entry of your log |
| A focus session starts on a step of your path, with the learning loop on | The AI provider you picked | Your goal, the milestone and the step's name, to ask a curious question |
| You teach Pomo a step | The AI provider you picked | Your goal, the milestone and the step's name, and what you write; then what you taught, to make review cards |
| You draw the big picture of your path | The AI provider you picked | Your goal, and your milestones' and steps' names |
| You set a city for the weather (the panel's Calendar tab) | Open-Meteo | The name you typed, once, to find the place; then its latitude and longitude about every half hour, for the weather |
| Every hour, with updates on | GitHub's public API | A request for the latest release. Nothing about you is sent. |
| An update is ready | GitHub | The installer download |
| Pomo fails to start (installed copies) | GitHub | A request for the latest release and, if it's a fix, its installer |

Nothing else leaves your PC. Turn updates off in *Settings > General*. Pick *This PC* for Talk to Pomo to keep your voice on your PC.

## What stays on your PC

- **Your history:** sessions, ratings, tasks, parked thoughts, your study log, review cards, urges ridden out and agent activity, in `%APPDATA%\Pomo\history.db`.
- **Your habits:** their names, goals and ticks, in `settings.json` and `history.db`.
- **Your notes:** Markdown files in your notes folder (*Documents\Pomo Notes* unless you chose another). Pomo never sends them anywhere.
- **Your sticky notes:** their text, colors, places and reminders, in `%APPDATA%\Pomo\stickies.json`.
- **A crash log:** the time and version each time Pomo starts and, if it ever crashes, which part of Pomo's code was running, and any error Pomo got past, in `%APPDATA%\Pomo\crash.log`. It holds none of your notes, tasks or keys, and it's never sent anywhere: you choose whether to attach it to a bug report.
- **What you copy** (the panel's Clipboard tab): in memory only, never written to disk, gone when Pomo quits; skipped for anything a password manager marks private.
- **The Shelf's files, the Launcher's apps and your weather city:** their paths and the city, in `settings.json`.
- **Gaming mode's readings** (what's in front, CPU and GPU use and temperatures, memory, FPS): read on your PC, never saved or sent.
- **The focus wallpaper:** drawn on your PC. Pomo notes your own wallpaper in `wallpaper.json` to put it back.
- **App lock and Ultra focus:** Pomo looks only at which app is in front, and keeps the names of the apps you locked.
- **Your API keys:** encrypted with Windows DPAPI, so only your Windows account can read them. Each key is only ever sent to its own provider.
- **Coding agent events:** they travel from your agents to Pomo over a local named pipe that only your Windows account can open.
- **Music:** Pomo reads what's playing through Windows' own media controls.
- **Window titles** (for "Where was I?" and naming sessions after your project): kept in memory only, never written to disk.
- **The distraction check-in** (off unless you turn it on): Pomo looks only at which app is in front and the site name in a browser's title, never at what's in the window, and keeps app names and minutes.
- **Your voice** with *This PC* picked: recognized by Windows offline. The recording and the replies Pomo reads aloud only pass through a temporary file in `%APPDATA%\Pomo\cache`, deleted as soon as Windows is done with it.
- **Focus sounds:** recordings that come with Pomo, or sounds synthesized on your PC. Nothing is downloaded.

## Deleting your data

*Clear history* in *Settings > General* deletes your sessions. Remove a saved key in *Settings > AI*. To remove everything, quit Pomo and delete `%APPDATA%\Pomo`. Uninstalling asks whether to keep your history. Your notes folder is yours: uninstalling never touches it.
