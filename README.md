# Bike4Mind Desktop

Chat with AI and run coding agents from your desktop. Switch between cloud models, models on your computer, and inference servers you manage.

**[Download Bike4Mind Desktop](https://github.com/Bike4Mind/desktop-releases/releases/latest)** for macOS (Apple silicon), Windows (x64 or ARM64), or Linux (x64).

On macOS, open the `.dmg` and drag Bike4Mind into Applications. On Windows, run `setup.exe`. On Linux, make the `.AppImage` executable and launch it.

## Chat and code

Use **Chat** for general work or open a project folder in **Code** to give an agent access to your repo. Work on the current branch or give the session its own Git worktree. Set approval rules for file edits and shell commands.

Create and run interactive artifacts in a chat, like this tic-tac-toe game built with a hosted model.

![An interactive tic-tac-toe game running in a Bike4Mind Desktop chat](screenshots/interactive-artifacts.png)

<details>
<summary>See Code mode build and test a browser game</summary>

The agent writes a local HTML file, opens the game in a browser, and checks that the controls and scoring work.

![Code mode showing a browser preview of the game and its background task](screenshots/code-mode-browser-preview.png)

![Code mode reporting the game's controls and browser test results](screenshots/code-mode-test-results.png)

</details>

## Hosted models and shared credits

Sign in to [Bike4Mind](https://app.bike4mind.com) from Desktop to use the cloud models available to your account across supported providers, including OpenAI, Anthropic, Google, and xAI. Desktop and the web app draw from the same credit balance.

Prefer your own provider account? Add [your provider API keys](https://docs.bike4mind.com/features/ai-models#bring-your-own-keys) in your Bike4Mind profile. Desktop uses the model access configured on your account.

## Local models and your own servers

- **Find and install models.** See which models fit your hardware in **Models > Curated** or search Hugging Face for GGUF builds in **Models > Explore**. Pick a build and select **Download** to install it for Ollama from the app.
- **Run on your computer.** Install [Ollama](https://ollama.com/download) and download a model. Select **Use local models** to chat or code without signing in to Bike4Mind.
- **Connect your own inference server.** Under **Settings > Model servers**, add a local or remote Ollama or OpenAI-compatible endpoint, such as llama.cpp, LM Studio, or vLLM. Its models appear in the same picker. [Model server setup](https://docs.bike4mind.com/features/desktop-model-servers)

<details>
<summary>See the Hugging Face explorer and a local model in chat</summary>

![The Hugging Face explorer showing model builds, hardware fit, and download buttons](screenshots/hugging-face-explorer.png)

![A desktop chat with a Qwen model running through Ollama on the same laptop](screenshots/local-model-chat.png)

</details>

Connect to a self-hosted Bike4Mind instance with **Change server** on the sign-in screen.

[Source code](https://github.com/Bike4Mind/bike4mind/tree/main/apps/desktop)
