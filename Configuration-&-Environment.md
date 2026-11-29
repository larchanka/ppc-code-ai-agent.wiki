# Configuration & Environment

`code-agent` stores configuration, runtime files, and remote MCP settings in a dedicated directory located at `~/.code-agent/`.

---

## Overview & The `~/.code-agent/` Directory

All agent files are consolidated inside `$HOME/.code-agent/` (e.g. `/Users/yourname/.code-agent/` on OS X Tiger / macOS, `/home/yourname/.code-agent/` on Linux):

* **`~/.code-agent/env`**: Your primary environment configuration file (API credentials, active provider, model overrides, and preferences). Mode `0600`.
* **`~/.code-agent/system.info`**: Hardware and environment profile generated during installation or startup. Mode `0644`.
* **`~/.code-agent/sessions/`**: Saved conversation sessions (`<id>.json`) and session index (`index.json`). Mode `0700` / `0600`.
* **`~/.code-agent/mcp.json`**: Remote Model Context Protocol (MCP) server definitions and custom headers. Mode `0600`. (See **[Model Context Protocol (MCP)](Model-Context-Protocol)**).
* **`~/.code-agent/build/`**: Installed executable agent script (`code-agent.pl`) and the Mozilla root certificate bundle (`cacert.pem`).
* **`~/.code-agent/toolchain/`**: Prebuilt TLS 1.2/1.3 PowerPC curl binary (`bin/curl`, deployed on PowerPC Tiger).

### Automatic Sourcing & Security
* **Shell Launchers**: The generated wrapper scripts (`~/bin/code` and `~/bin/code-agent`) automatically source `~/.code-agent/env` before launching `~/.code-agent/build/code-agent.pl`.
* **Internal Parser**: `code-agent.pl` includes a pure-Perl environment loader (`load_env_file()`) that reads and parses `~/.code-agent/env` on startup, ensuring variables are loaded even if you execute the script directly.
* **Security & Permissions**: Sensitive credentials are protected via `0600` permissions (`-rw-------`), and the parent directory is restricted to `0700` (`drwx------`):
  ```bash
  chmod 0700 ~/.code-agent
  chmod 0600 ~/.code-agent/env ~/.code-agent/mcp.json
  ```
* **Precedence Order**: Environment variables defined in your active shell or passed inline before the command always take precedence over values in `~/.code-agent/env`. For example:
  ```bash
  CLAUDE_PROVIDER=anthropic code
  ```
* **Automated Migration**: Install scripts (`Install.command` and `modern-install.command`) automatically migrate legacy dotfiles (`~/.code-agent-env`, `~/.claude-agent-env`) into `~/.code-agent/env` and clean up older standalone directories.

---

## Syntax & File Format (`~/.code-agent/env`)

The file follows standard POSIX shell variable assignment. Lines can use `export KEY="VALUE"`, `export KEY=VALUE`, or bare `KEY=VALUE`. Comments starting with `#` and empty lines are ignored.

```bash
# ~/.code-agent/env - Code Agent Configuration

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

# Typewriter Output Delay (seconds per character; "0" disables delay for fast table rendering)
# export CLAUDE_TYPE_DELAY="0"

# Session Persistence Settings (Optional)
# export CLAUDE_MAX_SESSIONS="100"
# export CLAUDE_SESSION_AUTO_TITLE="1"

# Context Compaction Settings (Optional)
# export CLAUDE_AUTO_COMPACT="1"
# export CLAUDE_COMPACT_THRESHOLD_CHARS="60000"
# export CLAUDE_COMPACT_THRESHOLD_TURNS="15"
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
| `CLAUDE_TYPE_DELAY` | Retro typewriter typing speed delay | Number (seconds per character, e.g. `0.005` or `0`) | `0` (instant output) |
| `CLAUDE_SYSTEM_INFO_FILE` | Custom path to system info profile file | Absolute or relative file path | `~/.code-agent/system.info` |
| `CLAUDE_SESSIONS_DIR` | Custom storage directory for saved sessions | Directory path | `~/.code-agent/sessions` |
| `CLAUDE_MAX_SESSIONS` | Maximum saved sessions to retain (prunes oldest by update date) | Positive integer | `100` |
| `CLAUDE_SESSION_AUTO_TITLE` | Enable background LLM titling for new sessions | `1` (enabled) or `0` (disabled) | `1` |
| `CLAUDE_AUTO_COMPACT` | Enable automatic context window compaction | `1` (enabled) or `0` (disabled) | `1` |
| `CLAUDE_COMPACT_THRESHOLD_CHARS` | Character threshold to trigger auto-compaction | Positive integer | `60000` |
| `CLAUDE_COMPACT_THRESHOLD_TURNS` | Turn threshold to trigger auto-compaction | Positive integer | `15` |
| `CLAUDE_SHELL_TIMEOUT` | Max execution timeout for `run_shell` commands (in seconds) | Positive integer | `60` |
| `CLAUDE_SHELL_MAX_OUTPUT` | Max stdout/stderr capture size for `run_shell` (in bytes) | Positive integer | `102400` (100KB) |
| `CLAUDE_CURL` | Path to TLS 1.2+ capable `curl` binary | Absolute or relative file path | Bundled PowerPC curl / system curl |
| `CLAUDE_CACERT` | Path to Mozilla CA root certificate bundle | File path to `.pem` bundle | Bundled `cacert.pem` |
| `CLAUDE_MCP_CONFIG` | Path to custom MCP server configuration JSON | File path to JSON file | `~/.code-agent/mcp.json` |
| `CLAUDE_MCP_SERVERS` | Inline JSON string of MCP server definitions | Valid JSON object string | None |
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
You can store keys for multiple providers in the same file and seamlessly switch between them using slash commands (`/gemini`, `/claude`, `/openai`, `/local`) during your chat session:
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
nano ~/.code-agent/env
```
After making changes, simply launch `code` (or `code-agent`).

### Resetting or Re-running the Installer Wizard
To re-run the interactive setup wizard from scratch:
```bash
rm ~/.code-agent/env
./Install.command          # On PowerPC Tiger / Leopard
# or
./modern-install.command  # On modern macOS / Linux
```
