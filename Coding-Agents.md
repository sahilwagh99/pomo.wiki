Pomo can watch your [Claude Code](https://code.claude.com), [Codex CLI](https://github.com/openai/codex) and [Gemini CLI](https://github.com/google-gemini/gemini-cli) sessions, so you can stay in your focus session and still know when an agent needs you.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/agents.png" alt="Pomo with a thought bubble while an agent works, and an approval card" width="662"></p>

## Connect your agents

Open *Settings > Agents* and click the button for each agent you use. Pomo adds small hooks to that agent's settings file. Your other settings are kept, a backup is saved next to the file the first time, and **Disconnect** removes only Pomo's entries.

| Agent | File Pomo edits | Notes |
|---|---|---|
| Claude Code | `%USERPROFILE%\.claude\settings.json` | New sessions pick it up |
| Codex CLI | `%USERPROFILE%\.codex\hooks.json` | Codex asks you to trust new hooks once: run `/hooks` in Codex and trust Pomo's |
| Gemini CLI | `%USERPROFILE%\.gemini\settings.json` | Needs a Gemini CLI version with hooks |

## What you get

| | Claude Code | Codex CLI | Gemini CLI |
|---|---|---|---|
| Live status (thought bubble, island, menu) | Yes | Yes | Yes |
| Approve or deny requests in Pomo | Yes | Yes | Heads-up only (answer in the terminal) |
| Answer multiple-choice questions in Pomo | Yes | No | No |
| Reply when a turn ends | Yes | Yes | Yes |
| Changes to review | Yes | Yes | Yes |
| Finish and waiting notices | Yes | Yes | Yes |

- **Live status.** Pomo's thought bubble while an agent works, and each session's project and activity on the island and on the panel's Agents tab (for example *pomo: Editing app.py*). A "!" appears when one needs you, and each agent has [its own little mochi](#a-mochi-for-every-agent).
- **Approvals.** When the agent would ask for permission, a card shows the project and the exact command or file, with **Allow**, **Deny**, **Deny with a note** and **In terminal**. If you don't answer within the wait time (60 seconds by default), the agent asks in the terminal as usual. Nothing is ever approved without your click.
- **Heads-up when it's done.** A notification when an agent finishes a long task (over 30 seconds by default) or waits for your input. Cards name the agent (*web: Codex finished*).

## A mochi for every agent

Each coding agent gets its own little mochi on the timer, right next to Pomo, in its own color: Claude Code is Peach, Codex CLI is Snow and Gemini CLI is Blueberry, and when more sessions run at once they get Strawberry, Custard, Taro and more.

The mochis are there from the start, even before you connect anything. An agent with no session running naps on the timer, and one you haven't connected yet is faded: click it and *Settings > Agents* opens, where you connect it. You can tell what every agent is doing at a glance:

- **Naps** while the agent is idle, or has gone quiet for 10 minutes: eyes closed, a slow breath and a drifting "z".
- **Sweats** while it works: a busy little bounce and a drop of sweat.
- **Puts a hand up** when it needs you, for a permission or a question, with a "!" over its head.
- **Waves** when it's done, then sits there happily until it dozes off.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/agent_mochis.png" alt="The island with four agents' mochis beside Pomo, compact and open, and the five moods: naps when idle, sweats while working, hand up when it needs you, waves when done, happy a while after" width="760"></p>

On the island the mochis sit between Pomo and the time, and the pill grows a little for each. With more than four agents, the ones that need you or are busy get the seats and the rest show as *+2*. On the orb they sit on the rim, beside Pomo. Each agent keeps its mochi while it runs, and the same mochi shows on the panel's Agents tab.

Hover a mochi to see which project it is and what it's doing; rest on it and the panel opens on your agents. Click it and it jumps, and your agents open in the panel. Turn the mochis off in *Settings > Agents* to get the small status dot back.

## Answer Claude from Pomo

When you're away from your terminal (Pomo checks whether a terminal or code editor is in front), the agent's messages come to Pomo, word for word:

- **Questions:** Claude's multiple-choice questions with every option. Click one, or type your own answer.
- **When a turn ends:** the agent's final message, with a box for your reply, which it picks up as your next instruction. *Done* (or no reply within 45 seconds) lets it stop as usual.

At your terminal nothing waits: the agent asks and stops there as usual, and Pomo only shows the news.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/agent_reply.png" alt="Claude's question with two options, and Claude's message at the end of a turn with a reply box" width="760"></p>

## Review your agents' changes

When an agent finishes a turn that changed files, the finish notice offers them as focus work: *api: Claude finished. It changed 4 files (+138 / -26 lines). Review them in your next focus session?* **Review next** makes *Review Claude's changes in api* your next focus task.

Reviews you leave for later wait in *Reviews waiting* on the panel's Agents tab, on the dashboard, and on the "Where was I?" card. More changes in the same project add up to one review. Finish a focus session on a review and it leaves the list (and counts toward the *Code reviewer* quest). Line counts are estimated from the edits the agent made.

## Agent-paced pomodoros

- **Break while it works.** When an agent has been on a long task (2 minutes by default) and you're well into a focus session, Pomo offers your break now.
- **Focus while you wait.** When an agent starts a long task and your timer is idle, Pomo suggests a focus session of your own.
- **News on your break.** During focus, finished and waiting notices are held and shown together on your break card. Permission requests still come through right away.
- **Back to focus.** When the agent finishes during your break, the notice offers to start your next session.

## Good to know

- Watching never slows Claude Code or Codex down: everything except answering runs in the background. Gemini CLI runs every hook in line, so Pomo listens to only a few of its events, each a quick hand-off.
- If Pomo isn't running, your agent behaves exactly as before.
- Agent events stay on your PC. They travel over a local named pipe that only your Windows account can open.
- Every part (approvals, questions, replies, reviews, break suggestions) can be turned on or off in *Settings > Agents*, with its wait times.

Something not working? See [FAQ and Troubleshooting](FAQ-and-Troubleshooting#coding-agents).
