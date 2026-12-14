# Bike4Mind Desktop

Chat with AI, run coding agents, and generate images and video from your desktop. Use cloud models, models on your computer, or inference servers you manage.

**[Download Bike4Mind Desktop](https://github.com/Bike4Mind/desktop-releases/releases/latest)** for macOS (Apple silicon), Windows (x64 or ARM64), or Linux (x64).

**macOS (Apple silicon) and Linux (x64):** run this in a terminal. Rerun it to update.

```sh
curl -fsSL https://github.com/Bike4Mind/desktop-releases/releases/latest/download/install.sh | sh
```

You can also download the installer from the [latest release](https://github.com/Bike4Mind/desktop-releases/releases/latest):

- **macOS:** `arm64.dmg`. The macOS build is a beta signed with a self-signed certificate, not Developer ID signed or notarized. If you download the `.dmg` in a browser, allow it under **Privacy & Security > Open Anyway**. Intel Mac builds are temporarily paused.
- **Windows:** `setup.exe`, one installer for x64 and ARM64. It is not code signed yet, so SmartScreen shows a warning the first time it runs.
- **Linux:** `x64.AppImage`. Make it executable and launch it.

On macOS, Desktop updates itself: when a new version is out, it shows an **Update** button, downloads the update, and restarts into it. If **Settings > About and updates** says "This build does not check for updates.", run the install command once more. Your chats and settings are kept.

## Chat and code

Use **Chat** for general work, or open a project folder in **Code** to give an agent access to your repo. Work on the current branch or give the session its own Git worktree. Switch places with **Cmd/Ctrl+1** to **6**: Chat, Code, Studio, Artifacts, Agents, and Library.

Create and run interactive artifacts in a chat, like this tic-tac-toe game built with a hosted model. Every artifact you make is also collected in the **Artifacts** place.

![An interactive tic-tac-toe game running in a Bike4Mind Desktop chat](screenshots/interactive-artifacts.png)

- **Slash commands:** `/loop`, `/compact`, `/clear`, `/pr`, and `/add-dir`. You can also invoke a skill in the middle of a sentence.
- **Keep working mid-turn:** queue a follow-up while the agent is still replying, and edit and resend a prompt or regenerate a reply.
- **Never lose a draft:** unsent prompts survive a quit or a crash.
- **See your context:** a context ring shows how full the conversation is, and each reply shows its token count and speed.
- **Find and branch:** search the conversation with **Cmd/Ctrl+F**, or start a side chat from selected text.
- **Attach files**, including PDFs.

<details>
<summary>See Code mode build and test a browser game</summary>

The agent writes a local HTML file, opens the game in a browser, and checks that the controls and scoring work.

![Code mode showing a browser preview of the game and its background task](screenshots/code-mode-browser-preview.png)

![Code mode reporting the game's controls and browser test results](screenshots/code-mode-test-results.png)

</details>

## Panes beside the chat

Open panes from the **Panes** menu in the header so you and the agent can work side by side. The menu shows only the panes the current session can use.

- **Terminal:** a shell in the session's folder. Toggle it with **Ctrl+`** on every platform.
- **Browser:** the agent previews and tests what it builds, and can open other sites and upload files from your shared folders once you approve. Select **Always allow this site** to skip the prompt next time.
- **iOS Simulator** (macOS): the agent runs, taps through, and screenshots your iOS app.
- **3D model** (in a Code session): describe a model and the agent builds it, measure it or cut a section, keep versions, and export a turntable video.

## Approvals and the sandbox

The mode pill in the composer controls how much the agent can do on its own:

- **Ask for approval:** you approve file edits, shell commands, and tool calls as they come up.
- **Approve for me:** most calls run without asking. Desktop stops to ask only when a call has a specific reason to need you.
- **Full access:** commands run without the sandbox and most calls run unasked, but irreversible actions still ask. It applies to one conversation only, and Desktop switches back to **Ask for approval** when it relaunches.

Set your rules under **Settings > Permissions**, including **Run commands in a sandbox** and **Sandbox network**. The sandbox is available on macOS only for now. To keep a record, choose **Help > Export approval log...**.

## Agents and orchestration

The **Agents** place lists every session that needs you, grouped into waiting, failed, and finished.

Turn on **Orchestrate** in the composer to split a large task across several agents, with an optional credit budget that the whole run shares. Sub-sessions nest under their parent in the sidebar, and sessions can message each other. Agent View shows the run as a Board, Table, Plan, Tile Wall, Swimlanes, Constellation, or Transit layout, or as the Tavern, Aquarium, or Office scene. Its **Mini window** stays on top while you work elsewhere.

You get a notification when a session needs you. On macOS, the menu bar shows progress (turn it off with **Show in menu bar** in Settings). On macOS and Linux, a badge counts the sessions waiting.

## Pull requests

When an agent finishes a change, select **Create PR** from the changes bar. The pull request bar offers **Auto-fix CI, conflicts & comments**, **Auto-merge when ready**, and **Auto-archive on merge or close**. On pull requests you review, **Auto review** reviews them for you. Set the defaults under **Settings > Agents and code > Pull request automations**. To find a session, search the sidebar by issue or PR number.

## Skills and MCP servers

Under **Customize** in the account menu:

- **Skills:** select **Browse Skill Market** to import skills and keep them up to date, or upload a skill and publish it to the Skill Market.
- **MCP:** add, inspect, and remove MCP servers. MCP tool calls follow the same approval rules as everything else.

## Studio and Library

**Studio** generates images and video with the models on your Bike4Mind account. **Productions** lays out shots on a timeline you can edit, with an AI director chat alongside. Productions is rolling out gradually, account by account. Everything you generate is kept in the **Library** place.

## Work on other machines

Under **Settings > Connections**, add another computer by its SSH host name. Desktop verifies the host key, installs a small host program, and runs sessions there with no Node.js needed on the remote. Remote sessions show a host badge in the sidebar.

On Windows, you can also open projects inside WSL.

## Hosted models and shared credits

Sign in to [Bike4Mind](https://app.bike4mind.com) from Desktop to use the cloud models available to your account across supported providers, including OpenAI, Anthropic, Google, and xAI. Desktop and the web app draw from the same credit balance. The credits indicator shows how long your balance will last, and you can buy more from **Billing** in the account menu.

Prefer your own provider account? Add [your provider API keys](https://docs.bike4mind.com/features/ai-models#bring-your-own-keys) in your Bike4Mind profile. Desktop uses the model access configured on your account.

To see your Bike4Mind web chats in Desktop, select **Turn on** next to **Web conversations not synced** in the sidebar. Synced chats stay live in both places. Messages and files you send from Desktop go to the same web chat, and if you share a folder, Desktop can run approved shell commands in a synced chat. Editing, regenerating, or clearing context in a synced chat continues it as a local copy.

## Local models and your own servers

- **Find and install models.** Open **Models** from the account menu. **Curated** shows which models fit your hardware, and **Explore** searches Hugging Face for GGUF builds. Pick a build and select **Download** to install it for Ollama. Gated and private repos need a **Hugging Face token**.
- **Run on your computer.** Install [Ollama](https://ollama.com/download) and download a model. Select **Use local models** to chat or code without signing in to Bike4Mind. Desktop can start and stop Ollama or llama-server for you. Hover a model's fit badge for an estimate of its reply speed on your hardware, and set each model's **Context** and **Keep loaded** time.
- **Connect your own inference server.** Under **Settings > Models > Model servers**, add a local or remote Ollama or OpenAI-compatible endpoint, such as llama.cpp, LM Studio, or vLLM. Its models appear in the same picker. [Model server setup](https://docs.bike4mind.com/desktop/model-servers)

<details>
<summary>See the Hugging Face explorer and a local model in chat</summary>

![The Hugging Face explorer showing model builds, hardware fit, and download buttons](screenshots/hugging-face-explorer.png)

![A desktop chat with a Qwen model running through Ollama on the same laptop](screenshots/local-model-chat.png)

</details>

## Bring your history with you

Under **Settings > Data and privacy**, use **Import from Claude** to bring in Claude Code sessions and a claude.ai chat export, or export your local data.

To connect to a self-hosted Bike4Mind instance, select **Change server** on the sign-in screen, or use **Settings > Advanced > Bike4Mind server**.

[Full documentation](https://docs.bike4mind.com/desktop) | [Source code](https://github.com/Bike4Mind/bike4mind/tree/main/apps/desktop) | Questions or ideas? Choose **Send Feedback** in the account menu.
