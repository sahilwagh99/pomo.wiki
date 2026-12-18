Click the chat button on the timer to chat with Pomo, powered by the AI of your choice. Pomo knows your timer, focus stats, current task and what your agents did today.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/chat.png" alt="Ask Pomo: the bring-your-own-key panel, and a chat planning a task into pomodoros" width="760"></p>

## Things to ask

The chips under the chat give you a head start:

- **Plan my task:** splits your current task into pomodoro-sized steps.
- **My week:** observations about your week, and one suggestion.
- **My day:** a short review of today: what you got done, how sessions felt, what your agents did, and one thing to carry into tomorrow. From 6 PM (change it in *Settings > AI*), Pomo offers this once a day, and only asks the AI if you say yes.
- **Agents today:** a per-project summary of your coding agents' work.
- **Pep talk:** a nudge before your next session.

## Ask Pomo can do it for you

Say what you want and Pomo sets it up: *"45 minutes on the thesis, then 10 off, three rounds"*. It can start a focus session or a break, set your current task, line up a plan of tasks (each with a number of pomodoros), and change your session lengths. A line in the chat shows what it did. Your plan is on the panel's Timer tab, and when a focus session ends the card tells you what's next.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/ask_tools.png" alt="Ask Pomo setting up three 45-minute rounds and starting the first one" width="350"></p>

## Pick your AI, bring your own key

There's no subscription: you pay the provider directly for what you use.

| Provider | Models to start with | Key from |
|---|---|---|
| Anthropic (Claude), the default | Claude Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable 5.1, Opus 5 | [console.anthropic.com](https://console.anthropic.com/settings/keys) |
| OpenAI (ChatGPT) | GPT-5.4, GPT-5.4 mini, GPT-5.4 nano | [platform.openai.com](https://platform.openai.com/api-keys) |
| Google Gemini | Gemini 3.5 Flash, Gemini 3.1 Pro (preview), Gemini Flash (latest) | [aistudio.google.com](https://aistudio.google.com/apikey) |
| xAI (Grok) | Grok 4.6, Grok 4.3 | [console.x.ai](https://console.x.ai) |
| OpenRouter | Auto, plus hundreds of models behind one key | [openrouter.ai](https://openrouter.ai/keys) |

1. The first time you open Ask Pomo, it asks for a key. Click **Get a key**, create one, and paste it in.
2. Pomo checks the key with a free call that uses no tokens.
3. Click the model name under *Ask Pomo* to switch provider or model any time.

In *Settings > AI* you can click **Load models** to see every model your key can use, or type any model ID. Each provider's key is stored encrypted for your Windows account and only ever sent to that provider. With no key saved, Pomo uses `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `XAI_API_KEY` or `OPENROUTER_API_KEY` from your environment.

## Talk to Pomo

Ask out loud instead of typing:

- **From any app:** hold **Ctrl+Alt+Shift+Space**, say your question, and let go. Ask Pomo opens with your question and answers it.
- **In Ask Pomo:** hold the mic button while you speak, or click it once and talk; Pomo stops when you pause.
- **Replies read aloud:** click the speaker in Ask Pomo's header (or turn on *Read Pomo's replies aloud* in *Settings > AI*) and Pomo reads its answers in its own cute voice, its mouth moving along. It's a Windows voice made higher, sing-song and softer, all on your PC; untick *Pomo's own cute voice* in *Settings > AI* for the plain one.

| Who hears you (*Settings > AI*) | How | Your voice goes to |
|---|---|---|
| This PC | Windows' own speech recognition, offline | Nowhere: it stays on your PC |
| OpenAI | OpenAI's transcription, with your OpenAI key (the most accurate) | OpenAI |
| Gemini | A Gemini model, with your Gemini key | Google |
| Automatic (the default) | OpenAI or Gemini when Ask Pomo already uses that provider, this PC otherwise | As above |

Windows asks whether desktop apps may use your microphone (*Settings > Privacy & security > Microphone*). Pomo only listens while you hold the shortcut or the mic.

<p align="center"><img src="https://raw.githubusercontent.com/sahilwagh99/pomo/main/docs/talk.png" alt="The Listening card, and Ask Pomo reading its plan aloud" width="760"></p>

## What gets sent

Nothing is sent until you ask something. Then Pomo sends your question to the provider you picked, with a short summary: timer state, focus stats, task names, your plan, parked thoughts, how your sessions felt, your focus score, and agent activity (project names, prompts and tool counts). See [Privacy](Privacy).
