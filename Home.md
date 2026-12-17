# PPCodeAgent

**Lightweight, Portable, Environment-Aware AI Coding Agent**  
*Lightweight. Portable. Environment-aware. — Modern AI. Vintage Hardware. Minimal Footprint.*  
*A modern AI coding agent that doesn't need a modern computer.*

Welcome to the **PPCodeAgent** (`ppc-code-ai-agent`) wiki!

PPCodeAgent is a self-contained, interactive terminal AI coding assistant built in **100% pure Perl 5.8.6** with **zero CPAN dependencies**. It runs inside a **~9–15 MB RAM** process across constrained and legacy Unix systems — from vintage **PowerPC Macs (Mac OS X 10.4 Tiger with stock Perl 5.8.6 / 10.5 Leopard with stock Perl 5.8.8)** to **minimal and legacy Linux distributions** (Alpine Linux, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi) as well as **modern macOS and Linux**.

Instead of competing with heavy Node.js, Electron, or Python-based agents on feature sprawl, PPCodeAgent focuses on **minimal footprint**, **cross-architecture portability**, and **host environment awareness** — inspecting the machine it runs on so the scripts and commands it generates actually work there.

> **Flagship Proof Point — Built on a PowerPC G4**: On a real **PowerPC G4 running Mac OS X Leopard**, PPCodeAgent orchestrated autonomous sub-agents to design, implement, and debug an entire playable game end-to-end.

**Honest Resource Model**: LLM inference runs remotely — via **Anthropic Claude**, **Google Gemini**, or a LAN OpenAI-compatible server (**Ollama**, `llama.cpp`, LocalAI) — while the local agent loop, file I/O, Git/shell tooling, and sub-agent orchestration stay inside a **~9–15 MB Perl process**. Child processes spawned by `run_shell` and external/remote MCP servers consume memory independently of the main agent process.

---

## Key Highlights

* **Minimal Footprint (~9–15 MB RAM) & Zero CPAN Dependencies**: 100% pure standard Perl targeting **Perl 5.8.6** (stock Mac OS X 10.4 Tiger) as its strict compatibility floor. No Node.js, Python 3, compilers, Xcode, Homebrew, or MacPorts required.
* **Environment-Aware Code Generation (`system.info` / `/sysinfo`)**: Automatically detects 7 host properties (`OS`, `Host`, `CPU`, `RAM`, `Bash`, `Perl`, `Python`), saves them to `~/.code-agent/system.info`, renders an 80-column ASCII summary via `/sysinfo`, and injects dynamic `<system_environment>` rules into the system prompt (BSD vs GNU userland, Bash `< 4` limitations, legacy PowerPC TLS `curl` rules vs system `curl`, and Perl/Python toolchains).
* **Modern TLS 1.2 & 1.3 Everywhere**: Uses system `curl` on modern macOS and Linux, and bundles a precompiled, statically-linked PowerPC `curl` binary (OpenSSL 1.0.2u, TLS 1.2/1.3) plus the Mozilla `cacert.pem` bundle for PowerPC Tiger/Leopard Macs.
* **9 Native Tools & Autonomous Sub-Agents**: Reads and edits files (`read_file`, `write_file`, `edit_file`), explores directories and searches in-process (`list_dir`, `grep`, `glob`), runs hardened shell commands (`run_shell`), fetches web pages (`fetch_url`), and delegates complex tasks to isolated `plan` (read-only) and `build` sub-agents (`invoke_subagent`).
* **Multi-Provider & Fast Switching**: Switch interactively between **Anthropic Claude**, **Google Gemini** (free tier available with no credit card), and **local LAN OpenAI-compatible models** (`/claude`, `/gemini`, `/openai`, `/local`) without losing conversation context.
* **Session Persistence & Context Compaction**: Saves conversations automatically to `~/.code-agent/sessions/` with human-friendly `MMDD-XXXX` IDs, background LLM auto-titling, interactive switcher (`/sessions`), CLI resume (`--session <id>`), live metrics (`/stats`), and tool-output compaction (`/compact`) that preserves strict `tool_use_id` / `tool_result` pairing.
* **Model Context Protocol (MCP — Local Stdio + Remote HTTP)**: Zero-dependency JSON-RPC 2.0 client supporting both local stdio command servers (`command`, `args`, `env`, `cwd`) and remote HTTP/SSE servers, tool namespacing, and interactive `/mcp` management.
* **Pure-Perl `MiniJSON` & 80-Column Terminal UX**: Built-in recursive-descent JSON engine, raw VT100 line editor (`stty raw -echo`) with history, arrow keys, and CJK display width handling, plus a terminal-aware Markdown renderer suited for both vintage `Terminal.app` and minimal Linux TTY/SSH sessions.
* **Safe Execution & Prompt Injection Defense**: Configurable `/manual` (default, `[y/N]` prompts) and `/auto` modes, shell timeouts (`30s`) and output caps (`8 KB` shell, `32 KB` fetch), plus `<untrusted_tool_output>` spotlighting.

---

## Quick Navigation

| Section | Description |
| :--- | :--- |
| **[Installation Guide](Installation-Guide)** | Setup for Linux (minimal/legacy/modern), modern macOS (`modern-install.command`), PowerPC Tiger/Leopard (`Install.command`), and direct `perl code-agent.pl` execution. |
| **[Platforms & Benchmarks](Platforms-&-Benchmarks)** | PowerPC G4 Leopard full-game showcase, minimal Linux targets (Alpine, antiX, Tiny Core, Debian Minimal, Puppy, OpenWrt, Raspberry Pi), 3 RAM tiers (2 GB / 512 MB / 128–256 MB), and honest benchmark methodology. |
| **[User Guide & Slash Commands](User-Guide)** | Interactive line editor, keyboard shortcuts, and slash commands (`/help`, `/sessions`, `/sysinfo`, `/models`, `/compact`, `/stats`, etc.). |
| **[Session Management](Session-Management)** | Automatic session saving, auto-titling, interactive switcher, context compaction, and `--session` CLI resumption. |
| **[Configuration & Environment](Configuration-&-Environment)** | Managing `~/.code-agent/` (`env`, `system.info`, `mcp.json`), `CODE_*` environment variables (with `CLAUDE_*` fallbacks), safety modes, and custom `curl`/`cacert` paths. |
| **[Model Providers](Model-Providers)** | Setting up Google Gemini (free tier), Anthropic Claude, and local OpenAI-compatible endpoints (Ollama, `llama.cpp`, LocalAI) over LAN. |
| **[Model Context Protocol (MCP)](Model-Context-Protocol)** | Connecting to local stdio and remote HTTP MCP servers, tool discovery, SSE streaming, and runtime management via `/mcp`. |
| **[Skills & Custom Instructions](Skills-&-Custom-Instructions)** | Extending the agent with global/project `SKILL.md` skills (`~/.agents/skills/`, `./.agents/skills/`) and `AGENTS.md` instructions. |
| **[Tools Reference](Tools-Reference)** | Detailed specifications for all 9 native tools (`read_file`, `write_file`, `edit_file`, `list_dir`, `grep`, `glob`, `run_shell`, `fetch_url`, `invoke_subagent`) and remote MCP tools. |
| **[Lifecycle Hooks](Lifecycle-Hooks)** | User-written hook scripts at pre-tool-use, user-prompt-submit, post-tool-use, session-start and session-end: protocol, safety rules, fail-open behaviour, env vars, examples. |
| **[Architecture & Internals](Architecture-&-Internals)** | Minimal-footprint design, 17-module source layout, Perl 5.8.6 baseline, environment profiler, `MiniJSON` engine, and `build.pl` assembly pipeline. |
| **[Developer Guide](Developer-Guide)** | Building from source (`build.pl`), 49 automated test suites (`prove`), Perl 5.8.6 compatibility checker, CI, and context graph maintenance. |

---

## Quick Start in 3 Steps

1. **Get the Code**: Clone or copy the repository onto your machine (Git, USB drive, AFP/SMB, or SCP). On ultra-minimal Linux images such as **Alpine Linux**, ensure `perl` and `curl` are installed (`apk add perl curl bash` for the installer, or `apk add perl curl` to run `perl code-agent.pl` directly).
2. **Install**:
   * **Linux & modern macOS**: Run `./modern-install.command`
   * **PowerPC Mac (Tiger / Leopard)**: Double-click `Install.command` in Finder or run `./Install.command`
   *(The installer detects your host environment into `~/.code-agent/system.info` and configures Anthropic Claude or Google Gemini; local OpenAI/Ollama endpoints can be configured afterward via `/openai`.)*
3. **Launch**: Open a new terminal window and run:
   ```bash
   code
   # or 'code-agent' if VS Code already provides 'code'
   # or run directly without installing: perl code-agent.pl
   ```
