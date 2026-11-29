# Code Agent for PowerPC Mac

Welcome to the **Code Agent for PowerPC Mac** (`ppc-code-ai-agent`) wiki!

`ppc-code-ai-agent` is a self-contained, interactive terminal AI coding assistant engineered specifically for vintage PowerPC Macintosh computers running **Apple Mac OS X 10.4 (Tiger)** or **10.5 (Leopard)**, as well as modern macOS and Linux workstations.

It brings modern agentic coding capabilities—reading files, writing files, targeted line replacements, recursive project search, web content fetching, and running shell commands—to classic Apple hardware (iBook G4, PowerBook G4, PowerMac G4/G5, iMac G4/G5, Mac mini G4) using **Anthropic Claude**, **Google Gemini**, or **local LAN OpenAI-compatible models (Ollama / llama.cpp)**.

---

## Key Highlights

* **Zero CPAN Dependencies**: 100% pure standard Perl 5.8.6. No compiling, no Xcode, and no MacPorts or Homebrew required.
* **Modern TLS 1.2 & 1.3 on Tiger**: Bundles a precompiled PowerPC `curl` binary statically linked against OpenSSL 1.0.2u with the Mozilla CA certificate bundle, bypassing Tiger's outdated system SSL libraries.
* **Hardware & Environment Detection Engine**: Automatically identifies your Mac's CPU (G3/G4/G5 model and cores), physical RAM, OS version/build, Darwin kernel, Bash version, running Perl, and installed Python runtimes. Persists to `~/.code-agent/system.info` and formats an 80-column retro ASCII profile table (`/sysinfo`).
* **Adaptive System Prompts**: Eliminates static assumptions by tailoring the model's `<system_environment>` context to your detected architecture (BSD vs GNU userland, Bash 3.2 vs 4+, PowerPC TLS curl requirements vs modern curl).
* **Session Persistence & Resumption**: Automatically saves conversations to `~/.code-agent/sessions/` with short, human-friendly session IDs (`MMDD-XXXX`), background LLM auto-titling, interactive terminal switcher (`/sessions`), and CLI resume (`--session <id>`).
* **Automatic & Manual Context Compaction**: Intelligently summarizes older history while preserving active tool use/result pairing, maintaining tight token economy on vintage hardware (`/compact`, `/stats`).
* **Pure-Perl JSON Engine (`MiniJSON`)**: Custom built-in recursive descent parser and encoder written in pure Perl.
* **Full-Featured Interactive Line Editor**: Raw terminal mode (`stty raw -echo`) with VT100 ANSI cursor positioning, arrow keys, history recall, 80-column line wrapping safety, and multibyte UTF-8 preservation.
* **Multi-Provider & Fast Switching**: Seamlessly switch between Anthropic Claude, Google Gemini (free tier), and local LAN models (`/claude`, `/gemini`, `/openai`, `/local`) without losing conversation context.
* **Remote Model Context Protocol (MCP)**: Zero-dependency JSON-RPC 2.0 client supporting external tools over HTTP with SSE streaming, tool namespacing, and interactive `/mcp` management.
* **Safe Autonomous or Manual Execution**: Configurable safety modes (`/auto` vs `/manual`) with interactive `[y/N]` confirmation prompts for all disk writes and command executions.
* **Shell Hardening & Safety**: Command execution timeouts, stdout/stderr truncation guards, and `<untrusted_tool_output>` output spotlighting to prevent prompt injection.
* **Two-Tone Retro ASCII Art & Markdown**: Hand-crafted 80-column ANSI terminal banner and pure-Perl Markdown renderer designed for vintage terminal displays.

---

## Quick Navigation

| Section | Description |
| :--- | :--- |
| **[Installation Guide](Installation-Guide)** | One-click setup via `Install.command` / `modern-install.command`, toolchain deployment, environment profiling, and API key configuration. |
| **[User Guide & Slash Commands](User-Guide)** | How to use the interactive line editor, keyboard shortcuts, and slash commands (`/help`, `/sessions`, `/sysinfo`, `/models`, etc.). |
| **[Session Management](Session-Management)** | Managing sessions, automatic saving, auto-titling, interactive switcher, context compaction, and CLI flags. |
| **[Configuration & Environment](Configuration-&-Environment)** | Managing `~/.code-agent/` (`env`, `system.info`, `mcp.json`), API keys, model overrides, safety modes, and custom curl/cacert settings. |
| **[Model Providers](Model-Providers)** | Setting up Google Gemini (free tier), Anthropic Claude, and local OpenAI-compatible endpoints over LAN. |
| **[Model Context Protocol (MCP)](Model-Context-Protocol)** | Connecting to external MCP servers, tool discovery, SSE streaming, and runtime management via `/mcp`. |
| **[Skills & Custom Instructions](Skills-&-Custom-Instructions)** | Extending the agent with global/project `SKILL.md` skills (`~/.agents/skills/`, `./.agents/skills/`) and `AGENTS.md` instructions. |
| **[Tools Reference](Tools-Reference)** | Detailed specifications and parameter references for the built-in agent tools (`read_file`, `write_file`, `edit_file`, `search_files`, `fetch_url`, `run_shell`, `invoke_subagent`). |
| **[Architecture & Internals](Architecture-&-Internals)** | System design, 16-module source layout, pure-Perl constraints, `MiniJSON` engine, and manifest assembly pipeline. |
| **[Developer Guide](Developer-Guide)** | Building from source (`build.pl`), 39 test suites (`prove`), compatibility checker, CI, and context graph maintenance. |

---

## Quick Start in 3 Steps

1. **Download & Transfer**: Copy the repository folder onto your PowerPC Mac via USB flash drive or network file sharing.
2. **Install**: Double-click `Install.command` in the Finder (or `./modern-install.command` on modern machines) to detect system info and choose your AI provider.
3. **Launch**: Open a Terminal window and type:
   ```bash
   code
   ```
