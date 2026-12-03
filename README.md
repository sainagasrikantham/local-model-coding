# local-model-coding

A guide to setup local coding AI model(s) without any subscriptions. 100% free!

# What do you need?

- VS Code
- Ollama
- Continue VS Code extension 
- _and_ some models

# Setup Instructions

1) **Install Ollama**

Install it either via the terminal or download the executable [from here](https://ollama.com/download).

```sh
curl -fsSL https://ollama.com/install.sh | sh
```

2) **Update your shell variables**

Put the following lines in your `.zshrc` or `.bashrc` file on a Mac. 

```sh
export PATH="/Users/{your_user}/.local/bin:$PATH" # MacOS

# For Ollama (no auth required)
export OLLAMA_API_KEY="ollama"
export OPENAI_BASE_URL=http://localhost:11434/v1
export OPENAI_MODEL=qwen2.5-coder:7b
export OPENAI_API_KEY=ollama
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_CONTEXT_LENGTH=8192
export OLLAMA_NUM_PARALLEL=2
```

`Set` the values in your shell on Windows -- read how to do so [here](https://stackoverflow.com/questions/18701783/windows-equivalent-of-export).


2) **Download local models**

Qwen Coder 7b model:

```sh
ollama pull qwen2.5-coder:7b
```

Embedding model:

```sh
ollama pull nomic-embed-text:latest
```

Deepseek Coder 6.7b model (download this in case you don't get satisfactory results from Qwen):

```sh
ollama pull deepseek-coder:6.7b
```

3) **Install the `Continue` Extension**

Search for the "Continue" extension in VS Code and install it. Read more about Continue [here](https://docs.continue.dev/ide-extensions/install).

4) **Edit `Continue` configuration**

```yaml
name: Local Config
version: 1.0.0
schema: v1

context:
  - provider: code
  - provider: docs
  - provider: diff
  - provider: terminal

models:
  - name: Qwen Local Chat
    provider: ollama
    model: qwen2.5-coder:7b
    roles:
      - chat
      - edit
      - apply
    contextLength: 8192
    systemMessage: |
      You are a coding assistant inside VS Code.

      When editing code:
        - Respond with a minimal unified diff.
        - Do not output full files unless explicitly requested.
        - Keep explanations short.

      When answering conceptual questions, respond normally.
    defaultCompletionOptions:
      temperature: 0.2
      topP: 0.9
      topK: 40
      maxTokens: 1024
      stop:
        - "</s>"

  - name: DeepSeek Local Autocomplete
    provider: ollama
    model: deepseek-coder:6.7b
    roles:
      - autocomplete
    contextLength: 4096
    defaultCompletionOptions:
      temperature: 0.2
      maxTokens: 256

  - name: Nomic Local Embed
    provider: ollama
    model: nomic-embed-text:latest
    roles:
      - embed
```

5) **Add a `.continueignore` file**

If you don't want **Continue** to index everything, add the `.continueignore` file.

```bash
node_modules
dist
build
coverage
.git
```

6) **Start Ollama**

```sh
ollama serve
```

7) **Verify local models**

```sh
ollama list
```

You should see a list similar to this:
```sh
NAME                       ID              SIZE      MODIFIED
deepseek-coder:6.7b        ce298d984115    3.8 GB    4 minutes ago
nomic-embed-text:latest    0a109f422b47    274 MB    17 minutes ago
qwen2.5-coder:7b           dae161e27b0e    4.7 GB    4 hours ago
```

8) **Launch VS Code**

Lauch VS Code in your project repo and start vibe coding for free 🚀

# CLI based coding

## Claude Code

After the [launch of Gemma4](https://ai.google.dev/gemma/docs/integrations/ollama), I tried Claude Code again and it seems to work much better with [Gemma4 with Ollama](https://ollama.com/library/gemma4).

```sh
ollama launch claude --model gemma4
```

## Qwen

Note: IME this doesn't work as well as the tab auto-complete, but if you want to give it a try, follow the steps below:

A) **Download `qwen-code`**

```sh
brew install qwen-code
```

Check that the model selected is your local model like in the image below:

<img src="./qwen.png" alt="Qwen" style="width:550px;height:200px">

B) **Launch Qwen Code**

Launch Qwen using the following command in your project directory:

```sh
> cd my-project
> qwen
```

## OpenRouter

Thanks to [this YouTube video](https://www.youtube.com/watch?v=O2k_qwZA8HU), I tried using OpenRouter with Claude and it works _way, way_ better than your local Qwen setup SMH. 

This is my `settings.json` under `~.claude/settings.json`.

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "env": {
    "ANTHROPIC_BASE_URL": "https://openrouter.ai/api",
    "ANTHROPIC_AUTH_TOKEN": "YOUR_ANTHROPIC_API_KEY_HERE",
    "ANTHROPIC_MODEL": "openrouter/free",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "openrouter/free",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "openrouter/free",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "openrouter/free",
    "ANTHROPIC_SMALL_FAST_MODEL": "openrouter/free",
    "CLAUDE_CODE_SUBAGENT_MODEL": "openrouter/free"
  },
  "permissions": {
    "allow": [
      "Bash(npm run lint)",
      "Bash(npm run test *)",
      "Read(~/.zshrc)"
    ],
    "deny": [
      "Bash(curl *)",
      "Read(./.env)",
      "Read(./.env.*)",
      "Read(./secrets/**)"
    ]
  },
  "model": "haiku",
  "effortLevel": "medium",
  "companyAnnouncements": [
    "Welcome to Acme Corp! Review our code guidelines at docs.acme.com",
    "Reminder: Code reviews required for all PRs",
    "New security policy in effect"
  ],
  "theme": "dark"
}
```

## OpenCode

As of **Dec 02, 2026**, the following setup with OpenCode works best with my *Macbook Air M5 16GB*.

Following are the contents of my OpenCode config located at `~/.config/opencode/opencode.json`.

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "name": "Ollama",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "http://127.0.0.1:11434/v1"
      },
      "models": {
        "mimo-v2.6": {
          "name": "Mimo 2.6"
        },
        "qwen3.5:latest": {
          "name": "Qwen 3.5"
        },
        "gemma4:e4b": {
          "name": "Gemma 4 E4B",
          "limit": {
            "context": 128000,
            "output": 1024
          }
        }
      }
    }
  },
  "model": "ollama/gemma4:e4b"
}
```

Download the models with the following commands:
```sh
ollama pull mimo-v2.6
ollama pull gemma4:e4b
```
