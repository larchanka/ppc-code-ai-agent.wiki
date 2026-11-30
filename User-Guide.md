# User Guide & Slash Commands

This guide covers everyday usage, interactive terminal navigation, keyboard shortcuts, safety modes, and built-in slash commands.

---

## The Startup Screen

When you launch `code` (or `perl code-agent.pl`), you are greeted by the two-tone retro ASCII banner:

```text
   _____          _         ___                    _   
  / ____|        | |       / _ \                  | |  
 | |     ___   __| | ___  / /_\ \ __ _  ___ _ __  | |_ 
 | |    / _ \ / _` |/ _ \ |  _  |/ _` |/ _ \ '_ \ | __|
 | |___| (_) | (_| |  __/ | | | | (_| |  __/ | | || |_ 
  \_____\___/ \__,_|\___| \_| |_/\__, |\___|_| |_| \__|
                                  __/ |                
                                 |___/                 

 [gemini / gemini-3.5-flash-lite]  mode: manual
 Type /help for commands, /models to switch model.

User> █
```

### Visual Styling
* **`Code`**: Displayed in Yellow (`\x1b[33m`).
* **`Agent`**: Displayed in Magenta (`\x1b[35m`).
* **Status line**: Identifies active provider, model, local server host (if OpenAI-compatible), and current tool mode (`manual` or `auto`).
* **`User>`**: Prompts in blue with blinking cursor.

---

## Interactive Terminal Controls

The agent features a pure-Perl raw-mode line editor (`src/terminal.pl`) providing modern editing capabilities on vintage Apple terminals:

| Key / Shortcut | Action |
| :--- | :--- |
| **Left Arrow** / **Right Arrow** | Moves the cursor character-by-character within the input line. |
| **Up Arrow** / **Down Arrow** | Cycles backward and forward through command history. |
| **Ctrl + A** / **Home** | Jumps to the beginning of the line. |
| **Ctrl + E** / **End** | Jumps to the end of the line. |
| **Backspace** | Deletes the character to the left of the cursor. |
| **Delete** / `\e[3~` | Deletes the character directly under the cursor. |
| **Ctrl + K** | Kills (cuts) text from cursor position to end of line. |
| **Ctrl + U** | Clears the entire current line. |
| **Ctrl + C** | Cancels current input and starts a fresh prompt. |
| **Ctrl + D** / `exit` | Exits the agent cleanly. |

### Multibyte UTF-8 & CJK Support
Perl 5.8.6 on OS X Tiger suffered from multibyte buffer truncation in raw `STDIN`. The line editor handles raw bytes explicitly at buffer boundaries, correctly rendering Japanese, Chinese, accented European characters, and Unicode symbols with East Asian double-width calculation.

### 80-Column Display Discipline
All interactive terminal menus (`/sessions`, `/models`, `/sysinfo`) are strictly bounded to $\le 78$ characters, preventing accidental line wrapping and cursor desynchronization on standard $80 \times 24$ terminal windows.

---

## Safety & Autonomous Execution Modes

Safety is a primary design principle. Code AI Agent operates in two distinct modes:

### Manual Mode (`mode: manual` — Default)
In manual mode, all tools that create side effects require affirmative user confirmation:
* Modifying files (`write_file`, `edit_file`)
* Running shell commands (`run_shell`)
* Invoking remote MCP tools (`mcp__<server>__<tool>`)

When the model decides to invoke a side-effect tool, an interactive prompt displays the full action and parameter summary:
```text
Run tool: write_file path="src/main.pl" [y/N]?
```
Type `y` to allow execution, or press `Enter` / `n` to reject. Rejection notifies the model that permission was denied, allowing it to adapt gracefully.

### Autonomous Mode (`mode: auto`)
In autonomous mode, the agent executes file writes, file edits, shell commands, and remote MCP tools without prompting for confirmation.
* Switch to autonomous mode: Type `/auto`
* Switch back to manual mode: Type `/manual`
* Launch directly in auto mode: Set environment variable `CODE_AUTO_MODE=1` (or legacy `CLAUDE_AUTO_MODE=1`)

---

## Slash Commands Reference

Slash commands can be entered at the `User>` prompt at any time:

### Navigation & Sessions

#### `/sessions`
Opens an interactive menu to browse and resume recent sessions saved for the current workspace directory.
* Navigate with **Up / Down Arrow** keys or vim keys (**j / k**).
* Type a number to jump directly to an item.
* Press **Enter** to resume the selected session.
* Press **Esc** or **q** to cancel.

#### `/sessions all`
Opens the interactive session browser across all workspace directories. Displays folder badges for each session.

#### `/session <id>`
Directly switches to a session by exact ID or unique case-insensitive prefix (e.g. `/session 1129-64` or `/session 1129-6424`).

#### `/session delete <id>`
Deletes a saved session file and purges it from the session index.

#### `/new`
Archives the current conversation and initializes a clean session with an empty context window. Use this when starting an unrelated coding task to save tokens and avoid context pollution.

#### `/compact`
Forces immediate compaction of the conversation history. Summarizes earlier dialog while strictly keeping tool use and tool result pairs intact.

#### `/stats`
Displays conversation turn metrics, message counts, active model, and approximate token memory usage.

---

### System & Diagnostics

#### `/sysinfo` (alias: `/system`)
Displays your computer's detected hardware and software environment profile in an 80-column ASCII box table (OS version/build, CPU model & cores, RAM, Bash, Perl, and discovered Python runtimes).

---

### Model & Provider Configuration

#### `/models`
Opens the interactive terminal model selection menu.
* Fetches all models available on your active provider account.
* Use **Up / Down Arrow** keys to navigate the list, or type a number directly.
* Press **Enter** to switch to the highlighted model.
* Press **Esc** to cancel.

#### `/claude`
Switches the active AI provider to **Anthropic Claude**. If `ANTHROPIC_API_KEY` is not yet saved, it guides you through entering and saving one. The conversation history carries over to the new provider seamlessly.

#### `/gemini`
Switches the active AI provider to **Google Gemini**. If `GEMINI_API_KEY` is unset, launches the interactive setup wizard.

#### `/openai` (alias: `/local`)
Switches to an **OpenAI-compatible server** running on your local network (e.g. Ollama, llama.cpp, LocalAI). Automatically normalizes endpoint URLs (e.g. adding `http://` or `/v1` as needed) and prompts to save credentials to `~/.code-agent/env`.

#### `/ctx [tokens]`
Displays or updates the maximum token output limit per turn (`$MAX_TOKENS`). Supports abbreviations like `/ctx 4k`, `/ctx 64k`, `/ctx 1m`, or exact numbers like `/ctx 65536`.

---

### Model Context Protocol (MCP)

#### `/mcp [subcommand]`
Manages remote Model Context Protocol (MCP) servers and tools:
* `/mcp` or `/mcp list`: View connected servers and tools.
* `/mcp add <name> <url> [headers]`: Connect, discover tools, and persist to `~/.code-agent/mcp.json`.
* `/mcp remove <name>`: Disconnect server and remove from configuration.
* `/mcp refresh` / `/mcp reload`: Re-query tools from all connected servers.
* See the full **[Model Context Protocol (MCP)](Model-Context-Protocol)** guide for details.

---

### General

#### `/help`
Displays the quick reference of all available slash commands.

#### `exit` (or `Ctrl-D`)
Exits the agent and returns to the system shell.

---

## Command-Line Startup Flags

You can pass command-line arguments when launching the agent from the terminal:

```bash
# Resume a specific session directly on startup
code --session 1129-6424

# Prefix matching also works on the command line
code --session 1129-64
```
