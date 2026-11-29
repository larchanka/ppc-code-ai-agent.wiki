# Architecture & Internals

This page details the internal architecture, operating constraints, and engineering decisions behind `ppc-code-ai-agent`.

---

## 1. Design Constraints for Mac OS X 10.4 Tiger

Vintage PowerPC Macs running OS X 10.4 Tiger (released in 2005) present unique runtime limitations:
1. **Outdated Native TLS**: The system `curl` and OpenSSL libraries only support SSLv3 and TLS 1.0, which all modern AI APIs reject.
2. **Standard Perl 5.8.6**: Perl 5.8.6 is preinstalled, but CPAN is broken or inaccessible due to modern TLS requirements and outdated compilers.
3. **Restricted CPU and RAM**: G3/G4 chips range from 300 MHz to 1.67 GHz with typical memory from 512 MB to 1.5 GB. Inefficient loops or high token serialization memory overhead can freeze the desktop.

### Architectural Solution
* **Zero CPAN Modules**: Built entirely using core standard Perl 5.8.6 built-ins.
* **Prebuilt Bundled Curl**: Uses a self-contained PowerPC binary statically linked against OpenSSL 1.0.2u supporting TLS 1.2 and TLS 1.3 with Mozilla `cacert.pem`.
* **Zero 5.10+ Perl Features**: Strictly avoids defined-or `//`, `state` variables, `say`, named regular expression captures, or smartmatch operators.

---

## 2. Subsystem Layout

```mermaid
graph TD
    User["Terminal User"] --> REPL["REPL Loop (src/main.pl)"]
    REPL --> Editor["Line Editor (src/terminal.pl)"]
    REPL --> SysInfo["Environment Profiler (src/system_info.pl)"]
    REPL --> Session["Session Lifecycle & Compaction (src/session.pl)"]
    Session --> Store["Session Store (src/session_store.pl)"]
    REPL --> SessionsMenu["Sessions Menu (src/sessions_menu.pl)"]
    
    Session --> Prompts["Adaptive Prompts (src/prompts.pl)"]
    SysInfo --> Prompts
    Prompts --> Providers["API Adapters (src/providers.pl)"]
    
    Providers --> JSON["MiniJSON Engine (src/json.pl)"]
    JSON --> Transport["Curl Transport (src/transport.pl)"]
    Transport --> API["Cloud / Local Endpoints"]
    
    Providers --> ToolDispatch["Tool Dispatcher (src/tools.pl)"]
    ToolDispatch --> Safety{"Safety Gate<br/>confirm_tool()"}
    Safety --> Tools["Built-in Tools<br/>read/write/edit/search/fetch/shell/subagent"]
    Safety --> MCPClient["Remote MCP Client (src/mcp.pl)"]
    
    Providers --> UI["UI & Banner (src/ui.pl)"]
    Providers --> MD["Markdown Engine (src/markdown.pl)"]
    UI --> REPL
    MD --> REPL
```

---

## 3. Modular Source Tree (`src/`) & Build System

The codebase is split into 16 modular files in `src/` concatenated in a strict manifest order by `build.pl`:

| Order | Module | Core Responsibilities |
| :--- | :--- | :--- |
| 1 | `src/header.pl` | Pragmas, global configuration, color constants, environment loading (`load_env_file`). |
| 2 | `src/system_info.pl` | Multi-platform hardware/OS detection, `system.info` persistence, ASCII table formatting, `<system_environment>` rules synthesis. |
| 3 | `src/prompts.pl` | Adaptive `$SYSTEM_PROMPT` composition, sub-agent prompts ('plan' & 'build'), `AGENTS.md` discovery, and `SKILL.md` frontmatter indexing. |
| 4 | `src/json.pl` | Pure-Perl `MiniJSON` recursive descent parser and serializer. |
| 5 | `src/transport.pl` | `call_api` curl execution, exponential backoff retries, shell quotation, certificate verification. |
| 6 | `src/providers.pl` | Request building and response parsing for Anthropic, Gemini, and OpenAI backends. |
| 7 | `src/models_menu.pl` | Interactive curses-like model selection menu with dynamic pagination. |
| 8 | `src/session_store.pl` | Session persistence (schema v1), atomic JSON file writes (`0600`), rebuildable index (`index.json`), retention pruning, and exact/prefix ID resolution. |
| 9 | `src/session.pl` | Session lifecycle, state accessors, slash command handlers (`/new`, `/compact`, `/stats`, `/ctx`, `/session`, `/sysinfo`), LLM auto-titling. |
| 10 | `src/sessions_menu.pl` | Interactive curses-like terminal session switcher (`/sessions`, `/sessions all`), non-TTY fallback, and 80-column line-width safety guards. |
| 11 | `src/tools.pl` | Tool schemas (`read_file`, `write_file`, `edit_file`, `search_files`, `fetch_url`, `run_shell`, `invoke_subagent`), execution dispatcher, permission prompts. |
| 12 | `src/mcp.pl` | Remote Model Context Protocol (MCP) client, JSON-RPC 2.0 protocol engine, dynamic tool discovery and registration, curl transport, and `/mcp` command handler. |
| 13 | `src/terminal.pl` | Pure-Perl interactive readline implementation with history and ANSI cursor positioning. |
| 14 | `src/markdown.pl` | Pure-Perl 5.8.6 Markdown renderer tailored for Mac OS X 10.4 Tiger `Terminal.app` (`render_markdown`, ASCII tables, and standalone CLI preview mode). |
| 15 | `src/ui.pl` | Formatting helpers for tool calls, session resume summaries, sub-agent tree visuals, summaries, thinking status, and ANSI-aware `slow_print`. |
| 16 | `src/main.pl` | Guarded entrypoint (`unless (caller)`) with CLI argument parsing (`--session`), session auto-saving, REPL loop, and turnaround. |

### Build System (`build.pl`)
* `perl build.pl`: Concatenates `src/*.pl` into `code-agent.pl`, sets executable permissions (`chmod 0755`), and verifies syntax with `perl -c`.
* `perl build.pl --check`: Compares disk artifact with source tree without modifications (exit 0 if in sync, non-zero otherwise).
* `code-agent.pl` is ignored in Git via `.gitignore`, preserving clean repository diffs.

---

## 4. Hardware & Environment Detection Subsystem

Located in `src/system_info.pl` (with standalone CLI `scripts/detect_system_info.pl`):
* **Host Discovery**: Detects OS codename and kernel via `sw_vers` and `uname`, hostname, CPU model (G3 `ppc75`/`ppc74x`, G4 `ppc74xx`, G5 `ppc970`, Intel, or Apple Silicon), core counts via `hw.ncpu`, physical memory via `hw.memsize`, Bash version, running Perl, and discovered Python runtimes in `$PATH`.
* **Atomic Profile Persistence**: Formats a key-value text profile into `~/.code-agent/system.info` (`0644` permissions) using a temporary file and atomic rename pattern.
* **Dynamic Environment Rules**: Generates dynamic `<system_environment>` XML blocks injected into system prompts, tailoring BSD vs GNU syntax, TLS curl requirements, and Python guidelines to the detected host machine.
* **Terminal Table Box Formatter**: Generates an 80-column retro green-bordered ASCII box table for installer setup and interactive display via `/sysinfo`.

---

## 5. Session Persistence & Compaction Subsystem

Implemented across `src/session_store.pl`, `src/session.pl`, and `src/sessions_menu.pl`:
* **Schema v1 JSON**: Each conversation is stored in `~/.code-agent/sessions/<id>.json` (`0600` permissions) with metadata cached in `index.json`.
* **Short Session IDs**: Generated using human-friendly `MMDD-XXXX` timestamps (e.g. `1129-6424`).
* **Auto-Titling**: After the first completed turn, a lightweight background LLM query generates a concise, descriptive title (< 25 characters).
* **Compaction Engine**: When history exceeds configured character or turn thresholds, older messages are summarized while strictly keeping `tool_use_id` blocks paired with their results.
* **Interactive Switcher**: Terminal curses-like menu with 80-column line wrapping protection, vim navigation (`j`/`k`), and prefix search.

---

## 6. `MiniJSON`: Zero-Dependency JSON Engine

To avoid external C dependencies like `JSON::XS` or CPAN's `JSON::PP`, `src/json.pl` implements a recursive descent parser:
* **Encoding**: Transforms Perl hashes, arrays, strings, numbers, booleans, and undef into RFC 8259 JSON.
* **Decoding**: High-performance character-by-character scanner handling string escapes (`\n`, `\t`, `\"`, `\\`, `\/`, `\uXXXX`), nested objects, numbers, and arrays.
* **UTF-8 Handling**: Operates cleanly on decoded text strings, preventing double-encoding artifacts.

---

## 7. Pure-Perl ANSI Terminal Engine

Located in `src/terminal.pl`, this module implements a complete interactive readline engine:
* Puts the terminal into raw mode (`stty raw -echo`) and restores canonical mode on exit.
* Dynamically detects screen size using `TIOCGWINSZ` ioctl with VT100 fallback probes.
* Issues VT100 Device Status Report (DSR `\e[6n`) queries to locate the actual hardware cursor on screen.
* Calculates visual display width using East Asian Width tables for Japanese and CJK character support.
* Preserves command history across session turns.
