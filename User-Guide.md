# User Guide & Slash Commands

This guide covers everyday usage, interactive terminal navigation, keyboard shortcuts, safety modes, and built-in slash commands across vintage PowerPC Macs, minimal/legacy Linux TTY and SSH sessions, and modern terminals.

---

## The Startup Screen

When you launch `code` (or `perl code-agent.pl`), you are greeted by the compact startup banner:

```text
█·█·█  PPCodeAgent v1.4.5
 ▀ ▀   AI everywhere

 [gemini / gemini-3.5-flash-lite]  mode: manual
 Type /help for commands, /models to switch model.

User>
```

*(When remote MCP servers are configured, an additional line `MCP: <connected>/<total> servers connected (<N> tools)` is shown above the help hint.)*

### Visual Styling
* **Mascot & `PPCodeAgent`**: Bold Blue (`\x1b[1m\x1b[34m`) for the body and title, Blue (`\x1b[34m`) for the mascot legs (`▀ ▀`).
* **Version & Tagline (`AI everywhere`)**: Gray (`\x1b[90m`).
* **Status line**: Shows the active provider, model, local server host (`@ host:port` when using an OpenAI-compatible endpoint), and current tool safety mode (`manual` or `auto`).
* **Conversation Prompts**: `User>` in Blue (`\x1b[34m`), `Code AI>` in Magenta (`\x1b[35m`), compact tool summaries and thinking status in Yellow (`\x1b[33m`), and sub-agent execution trees in Cyan (`\x1b[36m`). All colors disable automatically when stdout is not a TTY or `NO_COLOR` is set.

---

## Interactive Terminal Controls

The agent includes a pure-Perl raw-mode line editor (`src/terminal.pl`) built on POSIX `stty` with zero external dependencies, delivering responsive line editing across vintage Apple `Terminal.app`, minimal Linux TTY/SSH consoles, and modern terminal emulators:

| Key / Shortcut | Action |
| :--- | :--- |
| **Left Arrow** / **Right Arrow** | Moves the cursor character-by-character within the input line (UTF-8 aware). |
| **Up Arrow** / **Down Arrow** | Cycles backward and forward through session command history. |
| **Backspace** | Deletes the character to the left of the cursor. |
| **Delete** (`\e[3~`) | Deletes the character directly under the cursor. |
| **Enter** | Submits the current input line. |
| **Ctrl + C** | Cancels the current input line and returns to a fresh `User>` prompt. |
| **Ctrl + D** (on empty line) / `exit` / `/exit` | Saves the current session and exits cleanly. |
| **Esc × 2** (within `0.5s`) | Interrupts an in-progress request cleanly and returns to `User>` (see **[Hotkeys & Shortcuts](Hotkeys-&-Shortcuts)**). |

### Multibyte UTF-8 & CJK Support
Perl 5.8.6 on Mac OS X 10.4 Tiger splits multibyte characters across incremental interactive read buffers when `:encoding(UTF-8)` is attached to `STDIN`. The line editor keeps `STDIN` as raw bytes, assembles full UTF-8 sequences explicitly before decoding, strips Tiger IME `0x16` (`LNEXT`) prefixes, and computes East Asian double-width character cells so Japanese, Chinese, accented European characters, and Unicode symbols wrap accurately on both vintage Macs and Linux terminals.

### 80-Column Display Discipline
Output layouts are engineered for standard 80×24 terminals, small PowerPC displays, and minimal Linux TTY or SSH sessions without line-wrap artifacts or cursor desynchronization:
* **`/sessions`**: Interactive menu strictly bounded to ≤ 78 characters (shrinking to `columns - 2` when the terminal is narrower, down to 40 columns).
* **`/models`**: Interactive menu with row labels capped at 78 characters.
* **`/sysinfo`**: Static 80-column ASCII summary table.
* **Markdown tables**: Adapt dynamically to the detected terminal width — fitting cleanly within 80 columns, expanding on wider terminals, and automatically switching to stacked vertical cards when a table is too wide for the screen.

---

## Safety & Autonomous Execution Modes

Safety is built into every side-effect tool. PPCodeAgent operates in two modes:

### Manual Mode (`mode: manual` — Default)
In manual mode, all tools with filesystem, command, or network side effects require explicit confirmation before running:
* Creating or modifying files (`write_file`, `edit_file`)
* Running shell commands (`run_shell`)
* Fetching external URLs (`fetch_url`)
* Invoking remote MCP tools (`mcp__<server>__<tool>`)

When the model requests one of these tools, an interactive prompt summarizes the action:
```text
[Confirm] Write to file 'src/main.pl'?
Proceed? [y/N]
```
Type `y` and press `Enter` to approve, or press `Enter` / `n` to deny. Denying a tool returns `Cancelled by user.` to the model so it can adjust its approach cleanly. Read-only workspace tools (`read_file`, `list_dir`, `grep`, `glob`) run without prompting.

### Autonomous Mode (`mode: auto`)
In autonomous mode, side-effect tools execute without interactive confirmation prompts:
* Switch to autonomous mode at runtime: `/auto`
* Switch back to manual mode at runtime: `/manual`
* Launch directly in auto mode: set `CODE_AUTO_MODE=1` (legacy fallback: `CLAUDE_AUTO_MODE=1`)

---

## Slash Commands Reference

Slash commands can be entered at the `User>` prompt at any time:

### Navigation & Sessions

#### `/sessions`
Opens an interactive menu to browse and resume recent sessions saved for the current working directory (falls back to a numbered prompt on non-TTY streams).
* Navigate with **Up / Down Arrow** keys or vim keys (**j / k**).
* Type a number to jump directly to an entry.
* Press **Enter** to resume the selected session.
* Press **Esc**, **q**, or **Ctrl + C** to cancel.

#### `/sessions all`
Opens the interactive session browser across all directories, displaying compact folder badges (e.g. `[my-project]`) for each session.

#### `/session <id>`
Switches directly to a saved session by exact ID or unique case-insensitive prefix (e.g. `/session 1129-64` or `/session 1129-6424`).

#### `/session delete <id>`
Deletes a saved session file and removes it from `~/.code-agent/sessions/index.json`. If the deleted session is active, a fresh session is initialized automatically.

#### `/new`
Saves the current conversation and starts a fresh session with an empty context window. Useful when switching to an unrelated task to keep context lean.

#### `/compact`
Compacts older tool results in conversation history to reclaim memory and token budget while keeping the most recent user turns verbatim and strictly preserving every `tool_use_id` / `tool_result` pair.

#### `/stats`
Displays active session metrics: session ID, title, provider, model, duration, user/assistant turns, API calls, context size in characters, token usage, per-tool call counts, and compaction savings.

---

### System & Environment Awareness

#### `/sysinfo` (alias: `/system`)
Displays the detected hardware and software profile stored in `~/.code-agent/system.info` as an 80-column ASCII table (`OS`, `Host`, `CPU`, `RAM`, `Bash`, `Perl`, and discovered `Python` runtimes). These detected facts are also injected into the system prompt (`<system_environment>`) so the model generates commands and code compatible with your exact machine.

---

### Model, Provider & Safety Configuration

#### `/models`
Opens the interactive terminal model selection menu for the active provider:
* Queries available models dynamically from the active provider API.
* Navigate with **Up / Down Arrow** keys or type a number to jump directly.
* Press **Enter** to switch models, or **Esc** / **Ctrl + C** to cancel.

#### `/claude`
Switches the active provider to **Anthropic Claude**. If `ANTHROPIC_API_KEY` is not yet set, prompts for the key without echoing and offers to save it to `~/.code-agent/env`. Conversation history carries over seamlessly.

#### `/gemini`
Switches the active provider to **Google Gemini**. If `GEMINI_API_KEY` is not yet set, prompts for the key without echoing and offers to save it to `~/.code-agent/env`. *(When launching directly on Gemini with no key configured, the full interactive setup wizard runs automatically.)*

#### `/openai` (alias: `/local`)
Switches to an **OpenAI-compatible endpoint** (e.g. Ollama, `llama.cpp`, LM Studio, vLLM, or LocalAI on your LAN or local machine). If `OPENAI_BASE_URL` is unset, prompts interactively for the endpoint URL (normalizing whitespace, trailing slashes, and missing `http://`), model name, and optional API key, with an option to save them to `~/.code-agent/env`.

#### `/ctx [tokens]` (alias: `/context`)
Displays or updates the maximum output tokens per response (`$MAX_TOKENS`, default `16384` / `16k`). Supports `k` / `m` suffixes or exact integers (e.g. `/ctx 8k`, `/ctx 64k`, `/ctx 1m`, `/ctx 65536`).

#### `/auto` / `/manual`
Toggles tool confirmation mode between autonomous execution (`/auto`) and interactive `[y/N]` confirmation prompts (`/manual`).

---

### Model Context Protocol (MCP)

#### `/mcp [subcommand]`
Manages local stdio and remote HTTP Model Context Protocol (MCP) servers and dynamically discovered tools:
* `/mcp` or `/mcp list`: View configured servers, connection status, protocol mode/version, transport target (`stdio: <command> <args...> (pid <pid>)` or URL), registered tools, and skill counts.
* `/mcp add <name> [--env KEY=VAL ...] [--cwd PATH] [--] <command> [args...]`: Spawn, connect, and persist a local stdio MCP server.
* `/mcp add <name> <url> [headers]`: Connect to a remote HTTP MCP server, discover its tools/skills, and save it to `~/.code-agent/mcp.json`.
* `/mcp remove <name>` (aliases: `rm`, `delete`): Disconnect and remove a server from configuration.
* `/mcp refresh` (alias: `reload`): Re-query tool and skill catalogs from configured servers.
* `/mcp skills`: List all remote skills discovered from connected MCP 2.0 servers.
* See **[Model Context Protocol (MCP)](Model-Context-Protocol)** for full details.

---

### General

#### `/help`
Displays the built-in quick reference of all slash commands.

#### `exit` (or `/exit`, or `Ctrl-D`)
Saves the active session and exits back to the system shell.

---

## Command-Line Startup Flags

Resume any saved session directly at launch:

```bash
# Resume a specific session by full ID
code --session 1129-6424
# or using '=' syntax
code --session=1129-6424

# Unique prefix matching also works
code --session 1129-64
```
