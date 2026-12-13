# Architecture & Internals

This page details the internal architecture, minimal-footprint engineering decisions, environment-awareness pipeline, and Perl 5.8.6 compatibility constraints behind **PPCodeAgent** (`ppc-code-ai-agent`).

---

## 1. Minimal-Footprint Portability & the Perl 5.8.6 Baseline

PPCodeAgent is engineered to run anywhere a POSIX shell, Perl 5.8.6+, and TLS-capable `curl` exist — from **minimal and legacy Linux systems** (Alpine Linux, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi, 128–512 MB RAM hardware) and **modern macOS/Linux** down to vintage **PowerPC Macs**.

To guarantee that portability across decades of Unix environments, PPCodeAgent enforces **Mac OS X 10.4 Tiger (stock Perl 5.8.6)** as its strict compatibility floor (with **Mac OS X 10.5 Leopard** shipping stock **Perl 5.8.8**):

1. **Zero CPAN Dependencies**: Built 100% on the core Perl 5.8.6 standard library. On vintage OSes and stripped-down minimal Linux images alike, CPAN mirrors, compilers, Node.js, or Python 3 are often unavailable or impractical.
2. **Minimal Memory Footprint (~9–15 MB RAM)**: The main PPCodeAgent Perl process typically consumes ~9–15 MB of RAM, avoiding multi-hundred-megabyte Node/Electron/Python runtimes. *(LLM inference executes remotely via cloud APIs or a LAN server; child processes launched by `run_shell` and external MCP servers consume memory separately from the main Perl process.)*
3. **Modern TLS Across Eras**: Uses system `curl` on modern macOS and Linux, and ships a prebuilt, statically-linked PowerPC `curl` binary (OpenSSL 1.0.2u, **TLS 1.2 & TLS 1.3**) with Mozilla `cacert.pem` so Tiger/Leopard Macs bypass their outdated SSLv3/TLS 1.0 system libraries.
4. **Strict Perl 5.8.6 Syntax Discipline**: Strictly avoids Perl 5.10+ language features (no defined-or `//`, `state` variables, `say`, named regex captures, or smartmatch). Compliance is enforced mechanically via `scripts/check_minimum_version.pl` in CI.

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
    REPL --> Hooks["Lifecycle Hooks (src/hooks.pl)"]

    Session --> Prompts["Adaptive Prompts (src/prompts.pl)"]
    SysInfo --> Prompts
    Prompts --> Providers["API Adapters (src/providers.pl)"]

    Providers --> JSON["MiniJSON Engine (src/json.pl)"]
    JSON --> Transport["Curl Transport (src/transport.pl)"]
    Transport --> API["Cloud / LAN Endpoints"]

    Providers --> ToolDispatch["Tool Dispatcher (src/tools.pl)"]
    ToolDispatch --> Safety{"Safety Gate<br/>confirm_tool()"}
    Safety --> Tools["9 Native Tools<br/>read/write/edit/list/grep/glob/fetch/shell/subagent"]
    Safety --> MCPClient["Remote MCP Client (src/mcp.pl)"]

    Providers --> UI["UI & Banner (src/ui.pl)"]
    Providers --> MD["Markdown Engine (src/markdown.pl)"]
    UI --> REPL
    MD --> REPL
```

---

## 3. Modular Source Tree (`src/`) & Build System

The codebase is organized into **18 modular source files** in `src/` concatenated in a strict manifest order by `build.pl`:

| Order | Module | Core Responsibilities |
| :--- | :--- | :--- |
| 1 | `src/header.pl` | Pragmas, global configuration, `env_lookup` (`CODE_*` with `CLAUDE_*` fallbacks), color constants, environment loading (`load_env_file`), `configure_provider`. |
| 2 | `src/system_info.pl` | Multi-platform hardware/OS detection, `system.info` persistence, 80-column ASCII table formatting, and dynamic `<system_environment>` prompt rule synthesis. |
| 3 | `src/prompts.pl` | Adaptive `$SYSTEM_PROMPT` composition, sub-agent prompts (`plan` & `build`), `AGENTS.md` discovery, and bounded 4 KB `SKILL.md` frontmatter indexing. |
| — | `src/interrupt.pl` | Non-blocking double-`Esc` (`0.5s`) interrupt watcher (`stty -icanon -echo` + `select()`), CSI/SS3 filtering, `interruptible_sleep()`, and `__INTERRUPTED__` helpers. |
| 4 | `src/json.pl` | Pure-Perl `MiniJSON` recursive-descent parser and serializer. |
| 5 | `src/transport.pl` | `call_api` curl execution via hardened `0600` tempfiles and `-K` curl configs (keeping API keys out of `ps`), exponential backoff retries (default 3 retries, 5s base delay doubled up to 60s), and live elapsed timer. |
| 6 | `src/providers.pl` | Request building, response parsing, and model discovery for Anthropic, Gemini, and OpenAI-compatible backends. |
| 7 | `src/models_menu.pl` | Interactive curses-like model selection menu with dynamic pagination. |
| 8 | `src/session_store.pl` | Session persistence (schema v1), atomic JSON file writes (`0600`), rebuildable index (`index.json`), retention pruning (default 100), and exact/prefix ID resolution. |
| 9 | `src/session.pl` | Session lifecycle, state accessors, slash command handlers (`/new`, `/compact`, `/stats`, `/ctx`, `/session`, `/sysinfo`), and background LLM auto-titling. |
| 10 | `src/sessions_menu.pl` | Interactive curses-like terminal session switcher (`/sessions`, `/sessions all`), non-TTY fallback, and 80-column line-width safety guards. |
| 11 | `src/hooks.pl` | Lifecycle hook runner: user scripts in `~/.code-agent/hooks/<event>.pl` run at pre-tool-use, user-prompt-submit, post-tool-use, session-start and session-end; fail-open, owner-only safety checks, timeout with process-group kill. See [Lifecycle Hooks](Lifecycle-Hooks). |
| 12 | `src/tools.pl` | All 9 native tool schemas (`read_file`, `write_file`, `edit_file`, `list_dir`, `grep`, `glob`, `run_shell`, `fetch_url`, `invoke_subagent`), execution dispatcher, and `confirm_tool()` permission prompts. |
| 13 | `src/subagents.pl` | Sub-agent orchestration (`run_subagent`), custom `model` resolution (`_resolve_subagent_model`), 50-turn budgeting, and sub-agent tool-call loop. |
| 14 | `src/mcp.pl` | Remote Model Context Protocol (MCP) client, JSON-RPC 2.0 protocol engine, dynamic tool discovery and registration, curl transport, and `/mcp` command handler. |
| 15 | `src/terminal.pl` | Pure-Perl interactive readline implementation with raw `stty`, history, CJK width handling, and VT100 ANSI cursor positioning. |
| 16 | `src/markdown.pl` | Pure-Perl 5.8.6 Markdown renderer tuned for 80-column terminals including Tiger `Terminal.app` and Linux TTY/SSH (`render_markdown`, ASCII tables, and standalone CLI preview mode). |
| 17 | `src/ui.pl` | Compact banner, tool-call and session-resume summaries, sub-agent tree visuals, thinking status, and ANSI-aware `slow_print`. |
| 18 | `src/main.pl` | Guarded entrypoint (`unless (caller)`) with CLI argument parsing (`--session`), session auto-saving, REPL loop, and turnaround. |

### Build System (`build.pl`)
* `perl build.pl`: Concatenates the 18 modules in `src/` into standalone `code-agent.pl`, applies `chmod 0755`, and verifies syntax with `perl -c`.
* `perl build.pl --check`: Compares the on-disk `code-agent.pl` artifact against `src/` without modifying files (exit 0 if in sync, non-zero otherwise).
* `code-agent.pl` is listed in `.gitignore` so source changes stay modular and diffs remain clean.

---

## 4. Environment Awareness & Host Detection Subsystem

Environment awareness is a core differentiator of PPCodeAgent: rather than emitting scripts that blindly assume GNU utilities, Bash 4+, or Python 3, the agent inspects the actual host and adapts its system prompt so generated commands work reliably on the target machine.

Implemented in `src/system_info.pl` (with standalone CLI utility `scripts/detect_system_info.pl`):

* **7 Detected Host Fields (`detect_system_info()`)**:
  Collects `OS`, `Host`, `CPU`, `RAM`, `Bash`, `Perl`, and `Python`:
  * **macOS (`Darwin`)**: Queries `sw_vers`, `uname`, and `sysctl` (`hw.machine`, `machdep.cpu.brand_string`, `hw.ncpu`, `hw.memsize` with `hw.physmem` fallback) — identifying PowerPC G3 (`ppc75`/`ppc74x`), G4 (`ppc74xx`), G5 (`ppc97x`), Intel, or Apple Silicon CPUs.
  * **Linux**: Reads `/etc/os-release` (`PRETTY_NAME`), `uname`, `/proc/cpuinfo` (model/CPU and processor count), and `/proc/meminfo` (`MemTotal`).
  * **Cross-platform runtimes**: Probes `bash --version`, running Perl version (`$^V`) and `$Config{archname}`, and Python interpreters across `$PATH` plus standard bin directories (`/usr/bin`, `/usr/local/bin`, `/opt/local/bin`, `/sw/bin`, `/opt/homebrew/bin`).
* **Atomic Profile Persistence**: Writes the key-value profile to `~/.code-agent/system.info` (`chmod 0644`, overridable via `CODE_SYSTEM_INFO_FILE`) using a temporary file and atomic `rename()`.
* **Heuristic `<system_environment>` Rule Synthesis (`format_system_environment_rules()`)**:
  Injects structured rules into the system prompt derived from the detected profile:
  * **Shell & Userland**: Checks the detected `Bash` major version (flagging versions `< 4` as lacking `declare -A` and `|&`) and heuristically selects **GNU userland** (`sed -i`, `grep -P` supported) when `OS` matches `Linux|GNU` vs **BSD userland** (`sed -i ''`, `find .`, no `grep -P`) otherwise.
  * **HTTPS / `curl` (heuristic)**: `detect_system_info()` does not probe `curl` directly; instead, `_format_env_https()` inspects `OS`, `CPU`, and `Host` for legacy PowerPC / Mac OS X 10.0–10.6 / Darwin 1–10 signatures and emits either `"$CODE_CURL" --cacert "$CODE_CACERT"` guidance (for legacy Macs whose stock `curl` lacks modern TLS) or standard system `curl` guidance (for modern macOS and Linux).
  * **Toolchain**: Emits Python 2.3 compatibility hints (`except X, e:`, `urllib2`, no f-strings, GCC 4.0) when Python 2.3 is detected, or dual Python 2.x/3.x (`python3`) guidance alongside the running Perl version.
* **80-Column ASCII Table Formatter**: `format_system_info_table()` formats the profile into a plain-ASCII bordered table (`+---+`) used during installation, by `scripts/detect_system_info.pl`, and inside sessions via `/sysinfo` (alias `/system`).

---

## 5. Session Persistence & Compaction Subsystem

Implemented across `src/session_store.pl`, `src/session.pl`, and `src/sessions_menu.pl`:

* **Schema v1 JSON**: Each conversation is persisted atomically to `~/.code-agent/sessions/<id>.json` (`0600` permissions) with metadata cached in a rebuildable `index.json` and retention pruning (default `100` sessions via `CODE_MAX_SESSIONS`).
* **Short Session IDs**: Human-friendly `MMDD-XXXX` identifiers (e.g. `1129-6424`), resolvable by exact ID or unique case-insensitive prefix.
* **Auto-Titling**: After the first completed exchange, a lightweight background LLM query generates a concise title (sanitized to alphanumeric/spaces, at most 25 characters).
* **Tool-Output Compaction Engine**: On constrained CPUs, re-serializing huge conversation histories slows down pure-Perl JSON encoding. When history exceeds configured thresholds (default `100,000` characters or `10` user turns) — or manually via `/compact` — older verbose tool results are truncated (default caps: 20 lines keeping 8 head/tail lines, and 2,000 bytes keeping 500 head/tail bytes) while strictly preserving `tool_use_id` / `tool_result` pairing and `<untrusted_tool_output>` fences.
* **Interactive Switcher**: Curses-like terminal menu (`/sessions`, `/sessions all`) with 80-column line wrapping protection, arrow/`j`/`k` navigation, and non-TTY fallback.

---

## 6. `MiniJSON`: Zero-Dependency JSON Engine

To avoid external C extensions (`JSON::XS`) or CPAN modules (`JSON::PP`), `src/json.pl` implements a self-contained recursive-descent JSON engine:

* **Encoding**: Transforms Perl hashes, arrays, strings, numbers, scalar-ref booleans, and `undef` into RFC 8259 JSON, using core `B::svref_2object` SV flags to accurately distinguish numeric values from strings.
* **Decoding**: Character-by-character scanner handling escapes (`\n`, `\t`, `\r`, `\b`, `\f`, `\"`, `\\`, `\/`, `\uXXXX`), full UTF-16 surrogate pair decoding (`\uD800..\uDBFF\uDC00..\uDFFF`), nested objects, arrays, booleans, `null`, and numbers.
* **UTF-8 Handling**: Operates cleanly on decoded character strings, avoiding double-encoding artifacts.

---

## 7. Pure-Perl ANSI Terminal Engine

Located in `src/terminal.pl`, this module implements an interactive readline editor with zero `Term::ReadLine` dependencies:

* Enters raw terminal mode (`stty raw -echo`) during input and restores canonical mode cleanly on exit.
* Keeps `STDIN` as raw bytes and decodes UTF-8 at line/buffer boundaries, preventing Perl 5.8.6 PerlIO multibyte buffer-split corruption.
* Measures real terminal dimensions via cursor-movement + VT100 Cursor Position Report (CPR `\e[6n`) probing (`_probe_terminal_size`), with a 2-second cached `stty size` fallback (invalidated on `SIGWINCH`) and safe 80-column default — avoiding desynced or `0 0` pty sizes observed on vintage hardware.
* Tracks visual line wrapping using CJK East Asian Width calculations for double-width characters.
* Maintains interactive command history across turns.
