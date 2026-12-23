<p align="center"><img src="images/assistant-logo.webp" width="96" alt="Assistant logo"></p>

# Assistant | Extension for After Effects

**A free AI assistant that works inside After Effects.** Tell it what you want in plain words. It reads your project, builds the animation, writes the expressions and checks its own work by looking at rendered frames.

**100% free.** No account, no subscription, no credits, no limits.
It runs on the AI model you already have: your Claude or ChatGPT plan, or any model you connect in OpenCode.

[**⬇ Download the latest version**](../../releases/latest)

---
## Install

1. Download **`Assistant-x.y.z.zxp`** from [Releases](../../releases/latest).
2. Install it with a ZXP installer, for example [ZXP Installer by aescripts](https://aescripts.com/learn/zxp-installer/).
3. Restart After Effects and open **Window → Extensions → Assistant**.
4. Pick a tab (OpenCode, Claude or ChatGPT) and type what you want.
   
---


## Screenshots

<p align="center">
  <a href="images/comp-shortcut.jpg"><img src="images/comp-shortcut.jpg" width="200" alt="Type # to pick a composition"></a>
  <a href="images/opencode-models.jpg"><img src="images/opencode-models.jpg" width="200" alt="Pick any model"></a>
  <a href="images/providers.jpg"><img src="images/providers.jpg" width="200" alt="Your AI accounts"></a>
  <a href="images/skills.jpg"><img src="images/skills.jpg" width="200" alt="Your skills"></a>
</p>
<p align="center"><sub>Type # to pick a composition | Pick any model | Your AI accounts | Your skills. Click a picture to see it full size.</sub></p>

---

## What it can do

| Feature | What you get |
|---|---|
| **Knows your project** | Recognizes the open project and the active composition right away, with no setup |
| **Upload files** | Any type: images, video, CSV, PDF, text, JSON and more |
| **Drag and drop** | Drop files on the panel to attach them |
| **Alt + drag and drop** | Sends only the path to the file, without importing or copying it. Ideal for big footage |
| **Paste images** | Ctrl+V puts an image from the clipboard in your message, for example a screenshot |
| **Links** | Web addresses in messages are clickable and open in your browser |
| **Shortcuts** | `#` picks a composition, `/` a skill, `@` a file from the project |
| **Skills** | Add your own (a folder, a `.zip` or a `SKILL.md`), turn them on or off, or delete them. Every AI in the panel can use them |
| **Several AIs** | OpenCode, Claude and ChatGPT, each in its own tab with its own chat. Hide the tabs you don't use |
| **Model picker** | Choose the model from a list, including every model you have in OpenCode, and how hard it thinks |
| **Context indicator** | Shows how much of the AI's memory the chat uses, and tells you when a long chat was summarized |
| **Chat history** | Open, rename or delete old chats, and choose how long they are kept |
| **Stop and Edit** | Stop a reply at any time, or take a sent message back to change it |
| **Long tasks** | Keeps the task going when it moves through several projects, closing one and opening the next |
| **Notifications** | A sound and a badge when the work is done, or only when you are looking elsewhere |
| **Update notice** | Tells you when a new version is out. You decide when to install it |
| **Auto-start** | Opens and connects together with After Effects |
| **Checks its work** | Renders frames and looks at them before saying it is done |
| **Easy to undo** | Each script is one Undo step, and checkpoints save a copy of the `.aep` before big changes |

It works directly in your project: comps, layers, keyframes, easing, effects, masks, text, shape layers and expressions.

---

## Why Assistant

### It costs nothing
No price, no subscription, no credits that run out mid-project, no trial that ends. Install it on as many computers as you like: at home, at the studio, on the render box.

### You choose the AI
Most AI tools pick the model for you. Here you use the one you trust and already pay for:
- **Claude** with your Claude plan
- **ChatGPT** with your ChatGPT plan
- **Any model through OpenCode**: DeepSeek, GLM, Gemini, Grok, Claude, GPT and more, including cheap and fast ones for simple jobs

When a better model comes out, you switch the same day. When one is having a bad day, you open another tab and keep working.

### It does the boring part
Retiming, renaming, rebuilding the same title for the tenth time, writing and debugging expressions, adapting a layout, checking every comp for a mistake. Describe it once and get back to the creative work.

### It does not guess blindly
It reads your comps, layers and expressions before changing anything. After a change it renders frames and looks at them, so it catches its own mistakes before you do.

### It's safe to try things
Each script is one **Undo** step, checkpoints save a copy of the `.aep` before big changes, and **Stop** halts a reply at any moment. Forgot something in your message? **Edit** stops the reply and gives your message back to finish it.

### It learns your way of working
Save your easing rules, your studio's look or a repeated workflow as a **skill**. Every AI in the panel follows it, every time, without you explaining it again.

### It stays on your computer
No server of ours in between. Your project, skills and chat history are kept on your machine. What the AI needs for a task (your message, attachments, project details, preview frames) goes only to the AI you picked, through your own account.

### It fits a real working day
Three chats side by side, `#` `/` `@` shortcuts for comps, skills and files, chat history, a gauge showing how much of the AI's memory is used, clickable links, and a notice when a long task is done.

---

## Requirements

- **After Effects 2024 (v24) or newer**
- **Windows 10/11.** macOS should work, since the panel uses the same cross-platform Adobe extension system, but it has **not been tested on Mac yet**. Reports are welcome.
- At least one AI, installed and signed in:
  - **Claude:** [Claude Code](https://claude.com/claude-code), with a Claude plan or API key
  - **ChatGPT:** [Codex CLI](https://github.com/openai/codex), with a ChatGPT plan
  - **OpenCode:** the [OpenCode](https://opencode.ai) app, with any model provider


## Examples

- "Make an animated title from the selected text layer, with a soft overshoot."
- "Animate this style frame." (with an image attached)
- "Look at the active comp and tell me what looks off visually, then fix it."
- "Add a slider to control the speed of this loop."

---

## Where it keeps files

Everything is saved on your computer. Only what a task needs is sent, and only to the AI you choose, through your own account. Once a day the panel also asks GitHub for the newest version number; you can turn this off in Settings → General → Updates.

**Main folder:** `.assistant` in your user folder
- Windows: `C:\Users\<you>\.assistant`
- macOS: `/Users/<you>/.assistant`

| Inside | What it is | Cleaned up |
|---|---|---|
| `sessions/` | Chat history | After the number of days set in Settings → General (or never) |
| `skills/` | Your installed skills | When you delete a skill |
| `uploads/` | Copies of files you attached | Not automatically; safe to delete when no chat needs them |
| `frames/` | Preview frames the AI rendered to check its work | Automatically, after 24 hours |
| `workspace/` | Working folder used when no project is saved yet | n/a |
| `settings.json` and other `.json` files | Panel settings and links to each AI's chats | n/a |

**Checkpoints** are saved next to your project, in `Adobe MCP/checkpoints/` beside the `.aep`.

**Panel cache** (window state, written by After Effects itself):
- Windows: `%TEMP%\cep_cache\AEFT_<version>_com.altfilm.assistant`
- macOS: `~/Library/Caches/CSXS/cep_cache/`

To remove everything: uninstall the extension, then delete the `.assistant` folder.

---

## Tips and troubleshooting

- **Claude or ChatGPT says it is not installed:** click **Install automatically**, wait for it to finish, then sign in. Nothing else is needed. If it fails, the panel shows the reason.
- **OpenCode says it is not running:** install the [OpenCode](https://opencode.ai) app, open it, then click **Check again**.
- **After Effects is slow or stuck:** press **Stop**. Ask for big changes in smaller steps, and save, or ask for a checkpoint, before large changes.
- **The AI can't reach After Effects:** close and reopen the panel from Window → Extensions → Assistant.

## Help and ideas

- **Something broke?** [Report a bug](../../issues/new?template=bug.yml)
- **Missing something?** [Request a feature](../../issues/new?template=request.yml)
- **Not sure how it works?** [Ask a question](../../issues/new?template=question.yml)

Reports are first read and sorted by an AI, which may ask you for missing details. Every release is tested by a person in After Effects before it is published.

## License

Free to download and use, for personal and commercial work. All rights reserved. Redistribution or resale is not allowed.
