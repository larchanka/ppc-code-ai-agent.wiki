# Tools Reference

**PPCodeAgent** (`ppc-code-ai-agent`) equips the AI with **9 native tools** — plus dynamically discovered **remote MCP tools (`mcp__<server>__<tool>`)** — to inspect, search, and edit files, fetch web resources, execute hardened shell commands, and delegate multi-step tasks to isolated sub-agents.

All native tools are implemented in **100% pure Perl 5.8.6** (`src/tools.pl`) with zero CPAN dependencies, keeping in-process file I/O and search inside the **~9–15 MB RAM** agent footprint across PowerPC Macs (Mac OS X 10.4 Tiger / 10.5 Leopard), minimal and legacy Linux distributions (Alpine, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi), and modern macOS/Linux. Strict JSON Schema definitions are exposed to **Anthropic Claude**, **Google Gemini**, and **OpenAI-compatible** backends.

---

## Tool Summary

| # | Tool | Purpose | Manual Confirmation | `<untrusted_tool_output>` Fence |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `read_file` | Read UTF-8 file contents (full or 1-based line slice) | No | Yes |
| 2 | `write_file` | Create or overwrite a file (auto-creates parent dirs) | **Yes** | No |
| 3 | `edit_file` | Surgical line-range or unique `target`-text replacement | **Yes** | No |
| 4 | `list_dir` | List sorted directory entries | No | Yes |
| 5 | `grep` | In-process recursive regex content search (`File::Find`) | No | Yes |
| 6 | `glob` | In-process recursive wildcard file discovery (`File::Find`) | No | Yes |
| 7 | `run_shell` | Execute command in isolated `/bin/sh` process group | **Yes** | Yes |
| 8 | `fetch_url` | Fetch HTTP/HTTPS text via system or bundled TLS `curl` | **Yes** | Yes |
| 9 | `invoke_subagent` | Delegate to isolated `plan` (read-only) or `build` sub-agent | Sub-agent side effects gated | Yes |
| + | `mcp_read_resource` | Read remote MCP 2.0 resource / skill URI (`resources/read`) | **Yes** | Yes |
| + | `mcp__<server>__<tool>` | Dynamically registered remote MCP tools over HTTP/SSE | **Yes** | Yes |

---

## 1. `read_file`

Reads file contents in UTF-8. Supports optional 1-based line slicing so the agent can navigate large codebases cleanly on constrained hardware without exhausting RAM or context windows.

### Parameters
* **`path`** *(string, required)*: Relative or absolute file path to read.
* **`start_line`** *(integer, optional)*: 1-based line number to begin reading from (inclusive).
* **`end_line`** *(integer, optional)*: 1-based line number to stop reading at (inclusive).

### Behavior
* If both `start_line` and `end_line` are omitted, the entire file is read.
* Returns an error if `start_line > end_line`.
* Line indices clamp to file bounds (`1 <= start_line`, `end_line <= total_lines`); if `start_line > total_lines`, returns an empty string rather than crashing.
* Output is fenced in `<untrusted_tool_output>`.

---

## 2. `write_file`

Creates a new file or completely overwrites an existing file with UTF-8 content.

### Parameters
* **`path`** *(string, required)*: Target file path to write.
* **`content`** *(string, required)*: Full content string to write into the file.

### Safety Behavior
* Subject to `confirm_tool()` permission checks when in `manual` mode.
* Automatically creates missing parent directories via `File::Path::mkpath`.

---

## 3. `edit_file`

Performs targeted line-range or exact-text replacements inside an existing file without rewriting unrelated content. Keeps diffs surgical, conserves tokens, and avoids redundant large writes on slower disks and low-RAM systems.

### Parameters
* **`path`** *(string, required)*: Target file path to edit.
* **`start_line`** *(integer, required)*: 1-based starting line of the block to replace (inclusive).
* **`end_line`** *(integer, required)*: 1-based ending line of the block to replace (inclusive).
* **`content`** *(string, required)*: Replacement text (pass empty string `""` to delete lines).
* **`target`** *(string, optional)*: Exact target text to replace or verify at the specified line range.

### Supported Edit Operations
1. **Replace Lines**: Set `start_line` and `end_line` to the range to replace, and pass new `content`.
2. **Insert Lines**: Set `start_line = N` and `end_line = N - 1` to insert before line `N` without deleting existing lines.
3. **Delete Lines**: Set `content = ""` to delete lines `start_line` through `end_line`.
4. **Target-Verified / Target-Based Replacement**:
   * When `target` is supplied alongside `start_line` and `end_line`, the tool verifies that the slice matches `target` (normalizing CRLF/LF). If line numbers drifted, it automatically relocates the edit when `target` appears uniquely elsewhere in the file, or returns an error if missing or ambiguous.
   * When `target` is supplied without both line bounds, it performs an exact unique-match replacement across the file.

### Safety Behavior
* Fails with a descriptive error if `path` does not exist, bounds are invalid, or `target` is missing/ambiguous.
* Subject to `confirm_tool()` confirmation when in `manual` mode.

---

## 4. `list_dir`

Lists entries within a directory.

### Parameters
* **`path`** *(string, optional)*: Directory path to inspect (defaults to current working directory `.` if omitted).

### Behavior
* Returns a sorted newline-delimited list of entry names (excluding `.` and `..`, including hidden dotfiles).
* Output is fenced in `<untrusted_tool_output>`.

---

## 5. `grep`

Recursively searches file contents using Perl regular expressions completely in-process (`File::Find`) — requiring no external `grep`, `ripgrep`, or child processes, and avoiding BSD vs GNU vs BusyBox `grep` flag differences across Unix systems.

### Parameters
* **`pattern`** *(string, required)*: Regular expression pattern to search for.
* **`path`** *(string, optional)*: Directory or single file path to search (defaults to current directory `.`).
* **`glob`** *(string, optional)*: File glob/extension filter (e.g. `*.pl`, `*.pm`, `src/*.c`).
* **`case_sensitive`** *(boolean, optional)*: Whether matching is case-sensitive (default: `true`).
* **`max_matches`** *(integer, optional)*: Maximum number of matching lines to return (default: `50`).

### Behavior
* Automatically prunes `.git`, `node_modules`, `.context_cache`, `CVS`, and `.svn` directories.
* Skips binary files (`-B` check and NUL-byte detection).
* Formats matches as `path:line:content` and appends a limit notice if `max_matches` is reached.
* Output is fenced in `<untrusted_tool_output>`.

---

## 6. `glob`

Recursively discovers files matching wildcard patterns completely in-process (`File::Find`), supporting `*`, `?`, `[...]`, and recursive `**` patterns with zero external dependencies.

### Parameters
* **`pattern`** *(string, required)*: Wildcard pattern to match (e.g. `**/*.pl`, `src/*.pm`, `*.txt`).
* **`path`** *(string, optional)*: Directory to search (defaults to current directory `.`).
* **`max_results`** *(integer, optional)*: Maximum number of matching file paths to return (default: `100`).

### Behavior
* Automatically prunes `.git`, `node_modules`, `.context_cache`, `CVS`, and `.svn` directories.
* Returns a sorted list of relative file paths (appending a limit notice if `max_results` is reached).
* Output is fenced in `<untrusted_tool_output>`.

---

## 7. `run_shell`

Executes a command string in a POSIX subshell (`/bin/sh -c`) inside an isolated process group (`POSIX::setsid` / `setpgrp`) and captures combined stdout and stderr.

### Parameters
* **`command`** *(string, required)*: Shell command to execute (e.g. `perl build.pl --check`, `prove -I. t/*.t`, `git status`).
* **`timeout`** *(integer, optional)*: Per-call execution timeout in seconds. Overrides `CODE_SHELL_TIMEOUT` (default: **`30`** seconds).
* **`max_output`** *(integer, optional)*: Per-call maximum output size in bytes. Overrides `CODE_SHELL_MAX_OUTPUT` (default: **`8192`** bytes / **8 KB**).

### Execution Hardening, Safety & Resource Notes
* **Safety Gate**: Gated behind `confirm_tool()` in `manual` mode, displaying the full command string for user consent.
* **Execution Timeout**: Enforces a default **30-second** timeout (configurable via `CODE_SHELL_TIMEOUT`, legacy `CLAUDE_SHELL_TIMEOUT`, or `SHELL_TIMEOUT`). On timeout, terminates the entire child process group (`TERM` followed by `KILL`) so runaway subprocesses cannot hang the agent.
* **Output Truncation**: Caps captured output at **8,192 bytes (8 KB)** by default (configurable via `CODE_SHELL_MAX_OUTPUT`, legacy `CLAUDE_SHELL_MAX_OUTPUT`, or `SHELL_MAX_OUTPUT`) with UTF-8 safe decoding and a truncation notice.
* **Untrusted Output Spotlighting**: All command outputs are wrapped in `<untrusted_tool_output>` fences with closing-tag escaping to guard against prompt injection.
* **Honest Memory Accounting**: Child commands launched via `run_shell` (compilers, Git, test runners) allocate memory in their own OS processes independently of PPCodeAgent's ~9–15 MB Perl process.

---

## 8. `fetch_url`

Fetches HTTP or HTTPS text responses (`http://` and `https://` schemes only) using system `curl` on modern macOS/Linux or the bundled TLS 1.2/1.3 PowerPC `curl` binary and `cacert.pem` on PowerPC Tiger/Leopard (configurable via `CODE_CURL` and `CODE_CACERT`).

### Parameters
* **`url`** *(string, required)*: Complete `http://` or `https://` URL to fetch.
* **`timeout`** *(integer, optional)*: Request timeout in seconds (default: **`15`** seconds).
* **`max_bytes`** *(integer, optional)*: Maximum response size in bytes. Overrides `CODE_FETCH_MAX_OUTPUT` (default: **`32768`** bytes / **32 KB**).

### Safety & Fencing
* **Safety Gate**: Gated behind `confirm_tool()` in `manual` mode (`Fetch URL '<url>'?`).
* **Redirect & Binary Protection**: Follows up to 5 redirects (`--max-redirs 5`), detects binary responses (`-B` / NUL bytes) and returns a safe summary (`[Binary data received: N bytes. Cannot display in terminal.]`) instead of corrupting the terminal, and truncates oversized text at `max_bytes`.
* **Untrusted Output Spotlighting**: Output is fenced in `<untrusted_tool_output>` tags to prevent prompt injection from remote websites.

---

## 9. `invoke_subagent`

Spawns a specialized sub-agent synchronously in-process with its own fresh, isolated message history so complex multi-step work can run without polluting the parent conversation context.

> **Flagship Proof Point**: On a real **PowerPC G4 running Mac OS X Leopard**, PPCodeAgent used `invoke_subagent` (`plan` and `build` sub-agents) to design, implement, and debug a **complete playable game end-to-end** — proving that full agentic delegation runs reliably inside a lightweight ~9–15 MB pure-Perl client.

### Parameters
* **`task`** *(string, required)*: Clear, detailed task description and instructions for the sub-agent.
* **`subagent_type`** *(string, optional)*: Sub-agent role (defaults to `"build"`):
  * `"plan"`: Strictly read-only exploration agent restricted to `read_file`, `list_dir`, `grep`, and `glob` only. Cannot write/edit files, run shell commands, fetch URLs, or invoke remote MCP tools.
  * `"build"`: Implementation agent with access to all native tools (`read_file`, `write_file`, `edit_file`, `list_dir`, `grep`, `glob`, `run_shell`, `fetch_url`) plus connected remote MCP tools, excluding `invoke_subagent` and `mcp_read_resource`.
* **`model`** *(string, optional)*: Custom model ID to use for this sub-agent invocation (defaults to the main agent's active model when omitted, empty, or invalid for Gemini). Temporarily scopes `$MODEL` (and `$API_URL` for Gemini) via `local` so the main agent's configuration is automatically restored on return or error. Displayed inline as `[Sub-agent: <type> (<model>)]` in the start banner and tool summary.

### Constraints, Environment & Safety
* **Hard Turn Budget**: Restricted to a maximum of **50 turns**, with per-turn countdown notes, a graceful exit warning starting at turn 47 (`max_turns - 3`), and up to 3 automatic continuations if a provider response is truncated or thinking-only.
* **No Recursive Delegation**: Sub-agents cannot call `invoke_subagent` (removed from tool list and rejected at runtime).
* **Environment & Instructions**: Sub-agents inherit the host's detected `<system_environment>` rules (`src/system_info.pl`) and `AGENTS.md` custom instructions, while omitting the `<available_skills>` catalog (`$include_skills = 0`) to conserve tokens.
* **Confirmation & Spotlighting**: In `manual` mode, side-effecting sub-agent tool calls still prompt via `confirm_tool()` (prefixed with `[Sub-agent: <type>]`). The sub-agent's final summary is returned to the parent wrapped in `<untrusted_tool_output>`, and its temporary message history is released on completion.

---

## 10. Remote MCP Tools (`mcp__<server>__<tool>`)

Dynamically discovered from external Model Context Protocol (MCP) servers connected over HTTP/SSE JSON-RPC 2.0 (configured via `CODE_MCP_CONFIG`, `./mcp_servers.json`, `~/.code-agent/mcp.json`, `CODE_MCP_SERVERS`, or interactively with `/mcp add`).

### Identifiers & Schemas
* Tools are registered into `@TOOLS` with namespaced identifiers (`mcp__<server_name>__<tool_name>`) to prevent collisions with the 9 native tools.
* Parameters follow each server's declared JSON Schema (`inputSchema`), automatically sanitized by `_clean_gemini_schema()` when running on Google Gemini.

### Safety & Fencing
* Gated by `confirm_tool()` in `manual` mode (`Call remote MCP tool 'mcp__<server>__<tool>'?`).
* Excluded from read-only `plan` sub-agents; available to the main agent and `build` sub-agents.
* Returned outputs are wrapped in `<untrusted_tool_output>` fences with closing-tag escaping.
* For full configuration, protocol, memory accounting, and `/mcp` command documentation, see the **[Model Context Protocol (MCP)](Model-Context-Protocol)** guide.
