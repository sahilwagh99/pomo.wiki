Open Settings with the gear button on the timer, the settings button along the top of the panel, or *Settings…* in the tray menu.

| Tab | What you can change |
|---|---|
| Timer | Focus, short and long break lengths; long break interval; daily goal (the timer always flows on until you pause it) |
| Focus | Session ratings and length tips, Pomo cheering you on, away detection, the distraction check-in and its list, quiet focus, the break card, "Where was I?" when a break ends, naming sessions after your project (ask, automatically or off), daily quests; the morning card with today's step, the starter session's length, the evening study log; App lock, its apps (dragged in) and strict mode; the learning loop (Curious first, Teach Pomo, review cards), Study with Pomo, and the focus ladder (where it starts and your goal); the focus wallpaper, its scene and how often it changes; your habit rank on the timer, and the evening habit reminder |
| Alerts | Notifications, pop-up card, sound, volume, repeats, idle reminder |
| Appearance | Theme, timer style (island or orb), show Pomo, Pomo's outfit, Pomo dressing for what you're doing, tuck the island away when idle, orb size, opacity, fade while focusing, always on top, show task, colors for each mode, [lighting sync](Focus-Helpers#lighting-sync) and its brightness |
| Agents | Connect or disconnect Claude Code, Codex CLI and Gemini CLI; [a mochi for every agent](Coding-Agents#a-mochi-for-every-agent); suggesting reviews of agent changes; answering permission requests in Pomo and how long to wait; finish notifications; answering Claude's questions; replying when a turn ends (and how long the agent waits); break suggestions for long agent tasks |
| AI | Provider and model for Ask Pomo; your key for each provider (save, check, remove); load your models; when to offer the day review; who hears you when you talk to Pomo; reading replies aloud, the voice and Pomo's own cute voice |
| Shortcuts | Global shortcuts on or off, and each key combination (including the talk shortcut) |
| General | Run Pomo on startup; updates (on or off, check now, update now); Pomo on the taskbar; [the panel](The-Panel), remembering what you copy for its Clipboard tab; switching to [gaming mode](Gaming-Mode) when you play; focus sounds (which one, volume, only while focusing); music controls, Pomo listening along, music following the timer; move the timer to the bottom-right corner; open the data folder; export CSV; clear history |

## Where your data lives

Everything is in `%APPDATA%\Pomo` (paste that into File Explorer's address bar, or click **Open data folder** in *Settings > General*):

| File or folder | What's in it |
|---|---|
| `settings.json` | Your settings, plus quests, badges, your room, your plan, your study path, your habits, your locked apps and reviews waiting |
| `history.db` | Your sessions with their ratings, agent activity, parked thoughts, your study log, review cards, urges ridden out, the habits you ticked and, if the check-in is on, minutes per app |
| `wallpaper.json` | While the focus wallpaper is up: your own wallpaper for each monitor, so it comes back even after a crash |
| `cache\` | Focus sounds once they're prepared |
| `updates\` | A downloaded update, until it's installed |
| `ai_key*.bin` | Your API keys, if you saved any, encrypted for your Windows account |

**Start fresh:** *Clear history* in *Settings > General* deletes your sessions. To reset everything, quit Pomo and delete the `%APPDATA%\Pomo` folder.

**Move to a new PC:** quit Pomo on both, then copy `%APPDATA%\Pomo` across. API keys are encrypted for your Windows account, so re-enter them on the new PC.
