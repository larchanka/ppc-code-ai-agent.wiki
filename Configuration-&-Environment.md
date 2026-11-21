# Configuration & Environment

`code-agent` uses a centralized environment configuration file located at `~/.code-agent-env` to store your preferred AI provider, API credentials, model selections, and operational preferences.

---

## Overview & How It Works

* **File Location**: `$HOME/.code-agent-env` (e.g. `/Users/yourname/.code-agent-env` on OS X / macOS, `/home/yourname/.code-agent-env` on Linux).
* **Automatic Sourcing**:
  * **Shell Launchers**: The generated wrapper scripts (`~/bin/code` and `~/bin/code-agent`) automatically source this file before launching the Perl process.
  * **Internal Parser**: `code-agent.pl` includes a pure-Perl environment loader (`load_env_file()`) that reads and parses `~/.code-agent-env` on startup, ensuring variables are loaded even if you execute `perl code-agent.pl` directly without using the wrapper.
* **Security & Permissions**: API keys are sensitive credentials. The installer creates the file with `0600` permissions (`-rw-------`), ensuring only your user account can read or write to it:
  ```bash
  chmod 0600 ~/.code-agent-env
  ```
* **Precedence Order**: Environment variables defined in your active shell or passed inline before the command always take precedence over values in `~/.code-agent-env`. For example:
  ```bash
  CLAUDE_PROVIDER=anthropic code
  ```
* **Legacy Compatibility**: If `~/.code-agent-env` does not exist, the agent automatically falls back to checking and loading the legacy `~/.claude-agent-env` file if present.

---

## Syntax & File Format

The file follows standard POSIX shell variable assignment. Lines can use `export KEY="VALUE"`, `export KEY=VALUE`, or bare `KEY=VALUE`. Comments starting with `#` and empty lines are ignored.

```bash
# ~/.code-agent-env - Code Agent Configuration

# Default AI provider: "gemini", "anthropic", or "openai"
export CLAUDE_PROVIDER="gemini"

# Google Gemini API key (Free tier at https://aistudio.google.com/apikey)
export GEMINI_API_KEY="AIzaSy..."

# Anthropic Claude API key (Pay-as-you-go at https://console.anthropic.com)
# export ANTHROPIC_API_KEY="sk-ant-api03-..."

# Local OpenAI / Ollama endpoint (Optional)
# export OPENAI_BASE_URL="http://192.168.1.100:11434/v1"
# export OPENAI_API_KEY="none"

# Default Model Override (Optional)
# export CLAUDE_MODEL="gemini-3.5-flash-lite"

# Tool Permission Mode: "1" for Autonomous (/auto), "0" for Manual Confirmation (/manual)
# export CLAUDE_AUTO_MODE="0"

# Typewriter Output Delay (seconds per character; set to "0" to disable typing effect)
# export CLAUDE_TYPE_DELAY="0.005"
```

---

## Supported Environment Variables

| Variable | Description | Allowed Values / Format | Default |
| :--- | :--- | :--- | :--- |
| `CLAUDE_PROVIDER` | Active AI provider backend | `gemini`, `anthropic`, or `openai` | `anthropic` (or chosen in setup) |
| `GEMINI_API_KEY` | Google Gemini API key | Starts with `AIzaSy...` | None |
| `ANTHROPIC_API_KEY` | Anthropic Claude API key | Starts with `sk-ant-api...` | None |
| `OPENAI_BASE_URL` | Base URL for OpenAI-compatible HTTP API | `http://<host>:<port>/v1` | None |
| `OPENAI_API_KEY` | API key for OpenAI-compatible endpoint | Any string (e.g. `none`) | `none` |
| `CLAUDE_MODEL` | Explicit model identifier to use | Model ID (e.g. `gemini-3.5-flash-lite`, `claude-sonnet-4-5-20250929`, `llama3.2:1b`) | Provider default recommendation |
| `CLAUDE_AUTO_MODE` | Safety mode on startup | `1` (Autonomous: execute tools without prompt), `0` (Manual: require `[y/N]` confirmation) | `0` |
| `CLAUDE_CURL` | Path to TLS 1.2+ capable `curl` binary | Absolute or relative file path | Bundled PowerPC curl / system curl |
| `CLAUDE_CACERT` | Path to Mozilla CA root certificate bundle | File path to `.pem` bundle | Bundled `cacert.pem` |
| `CLAUDE_TYPE_DELAY` | Retro typewriter typing speed delay | Number (in seconds, e.g. `0.005`, `0.002`, or `0`) | `0.005` on PPC, `0.003` on modern |
| `NO_COLOR` | Disable all ANSI terminal colors | `1` or `0` | None (ANSI colors enabled) |

---

## Configuration Recipes

### 1. Google Gemini (Free Tier)
```bash
export CLAUDE_PROVIDER="gemini"
export GEMINI_API_KEY="AIzaSyYourGeminiApiKeyHere"
```

### 2. Anthropic Claude (Sonnet 4.5)
```bash
export CLAUDE_PROVIDER="anthropic"
export ANTHROPIC_API_KEY="sk-ant-api03-YourAnthropicKeyHere"
export CLAUDE_MODEL="claude-sonnet-4-5-20250929"
```

### 3. Local LAN Ollama (Offline / Private)
```bash
export CLAUDE_PROVIDER="openai"
export OPENAI_BASE_URL="http://192.168.1.100:11434/v1"
export OPENAI_API_KEY="none"
export CLAUDE_MODEL="llama3.2:1b"
```

### 4. Multi-Provider Setup
You can store keys for multiple providers in the same file and seamlessly switch between them using slash commands (`/gemini`, `/claude`, `/openai`) during your chat session:
```bash
export CLAUDE_PROVIDER="gemini"
export GEMINI_API_KEY="AIzaSy..."
export ANTHROPIC_API_KEY="sk-ant-api03-..."
export OPENAI_BASE_URL="http://192.168.1.100:11434/v1"
export OPENAI_API_KEY="none"
```

---

## Managing and Editing the Configuration

### Editing Existing Settings
Open the file in `nano` or any text editor on your Mac:
```bash
nano ~/.code-agent-env
```
After making changes, simply launch `code` (or `code-agent`).

### Resetting or Re-running the Installer Wizard
To re-run the interactive setup wizard from scratch:
```bash
rm ~/.code-agent-env
./Install.command          # On PowerPC Tiger
# or
./modern-install.command  # On modern macOS / Linux
```
