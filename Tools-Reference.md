# Tools Reference

`ppc-code-ai-agent` equips the AI with seven core tools to inspect, modify, search, and manage files, fetch web resources, and execute commands within your workspace.

All tools are defined in pure Perl with strict JSON Schema definitions exposed to Claude, Gemini, and OpenAI backends.

---

## 1. `read_file`

Reads file contents in UTF-8. Supports optional line-slicing parameters to navigate large codebases efficiently on vintage machines without exhausting memory.

### Parameters
* **`path`** *(string, required)*: The relative or absolute file path to read.
* **`start_line`** *(integer, optional)*: 1-based line number to begin reading from (inclusive).
* **`end_line`** *(integer, optional)*: 1-based line number to stop reading at (inclusive).

### Behavior
* If `start_line` and `end_line` are omitted, the entire file is read.
* Line indices are automatically clamped to file bounds (`1 <= start_line <= end_line <= total_lines`).
* If `start_line > total_lines`, returns an informative out-of-range message rather than crashing.

---

## 2. `write_file`

Creates a new file or completely overwrites an existing file with the provided content.

### Parameters
* **`path`** *(string, required)*: The file path to write.
* **`content`** *(string, required)*: Full content string to write into the file.

### Safety Behavior
* Subject to `confirm_tool()` permission checks when in `manual` mode.
* Automatically creates parent directories if they do not exist.

---

## 3. `edit_file`

Performs targeted multi-line replacements inside an existing file without rewriting the entire file. This is crucial for vintage PowerPC systems where saving large files repeatedly degrades disk performance.

### Parameters
* **`path`** *(string, required)*: The file path to edit.
* **`start_line`** *(integer, required)*: 1-based starting line of the block to replace.
* **`end_line`** *(integer, required)*: 1-based ending line of the block to replace.
* **`content`** *(string, required)*: The replacement string.

### Supported Edit Operations
1. **Replace Lines**: Set `start_line` and `end_line` to the range to replace, and pass new `content`.
2. **Insert Lines**: To insert lines before line `N` without deleting existing lines, set `start_line = N` and `end_line = N - 1`.
3. **Delete Lines**: To delete lines between `start_line` and `end_line`, provide an empty string `""` as `content`.

### Safety Behavior
* Fails with a descriptive error if `path` does not exist.
* Subject to `confirm_tool()` confirmation when in `manual` mode.

---

## 4. `search_files`

Recursively searches for matching text or regex patterns across files in a directory without spawning external grep processes or dependencies.

### Parameters
* **`pattern`** *(string, required)*: The string or regular expression to search for.
* **`path`** *(string, optional)*: Base directory to search (defaults to current directory `.`).
* **`include`** *(string, optional)*: File glob or extension filter (e.g. `*.pl`, `*.pm`, `*.c`, `*.h`).
* **`max_results`** *(integer, optional)*: Maximum number of match lines to return (defaults to 100).

### Behavior
* Automatically ignores version control directories (`.git`, `.svn`, `CVS`) and binary files.
* Returns matched lines prefixed with relative file path and line number: `path/to/file.pl:42: matched content`.

---

## 5. `fetch_url`

Fetches web page content, API responses, or raw text over HTTP/HTTPS using the agent's bundled TLS 1.2/1.3 curl binary.

### Parameters
* **`url`** *(string, required)*: Complete URL to fetch (e.g. `https://api.github.com/repos/...`).
* **`max_bytes`** *(integer, optional)*: Maximum bytes to return to protect memory on vintage systems (defaults to 50KB).

### Safety & Fencing
* Output is wrapped in `<untrusted_tool_output>` fences to prevent prompt injection from untrusted remote websites.
* Bounded timeout prevents hanging on slow networks.

---

## 6. `list_dir`

Lists entries within a directory, appending a trailing slash `/` to directories.

### Parameters
* **`path`** *(string, optional)*: Directory path to inspect (defaults to current working directory `.` if omitted).

### Output
Returns a sorted list of filenames and subdirectories. Hidden files (starting with `.`) are included.

---

## 7. `run_shell`

Executes a command line in a POSIX subshell and captures its combined standard output and error.

### Parameters
* **`command`** *(string, required)*: The command string to execute (e.g. `make test`, `git status`, `perl build.pl`).

### Execution Hardening & Safety
* **Safety Gate**: Gated behind `confirm_tool()` in `manual` mode displaying the full command string for user consent.
* **Execution Timeout**: Enforces a strict timeout (default: 60s, configurable via `CODE_SHELL_TIMEOUT` or legacy `CLAUDE_SHELL_TIMEOUT`) to prevent infinite loops from hanging the agent.
* **Output Truncation**: Limits stdout/stderr capture (default: 100KB, configurable via `CODE_SHELL_MAX_OUTPUT` or legacy `CLAUDE_SHELL_MAX_OUTPUT`) to prevent out-of-memory errors on vintage Macs.
* **Untrusted Output Spotlighting**: All command outputs are fenced inside `<untrusted_tool_output>` tags, ensuring model instructions cannot be hijacked by malicious terminal output.

---

## 8. `invoke_subagent`

Spawns a specialized sub-agent with its own fresh, isolated context window to perform focused multi-step work without polluting main conversation history.

### Parameters
* **`type`** *(string, required)*: Sub-agent type:
  * `"plan"`: Read-only exploration agent (only `read_file`, `list_dir`, `search_files`, and `fetch_url` are available; cannot modify files, run shell commands, or invoke MCP tools).
  * `"build"`: Implementation agent (has full access to write files, edit files, run shell commands, and invoke remote MCP tools).
* **`task`** *(string, required)*: Detailed description of the task for the sub-agent to accomplish.

### Constraints & Safety
* Hard turn budget: Sub-agents are restricted to a maximum of 50 turns.
* Recursive protection: Sub-agents cannot invoke other sub-agents.
* Adaptive environment: Sub-agents receive the detected `<system_environment>` rules tailored to the host machine.

---

## 9. Remote MCP Tools (`mcp__<server>__<tool>`)

Dynamically discovered from external Model Context Protocol (MCP) servers connected over HTTP/JSON-RPC (configured in `~/.code-agent/mcp.json` or via `/mcp add`).

### Identifiers
Tools are prefixed with `mcp__<server_name>__<tool_name>` to prevent collisions with built-in tools.

### Parameters
Parameters conform to each tool's JSON Schema as declared by the remote MCP server. Google Gemini schemas are automatically sanitized for compatibility.

### Safety & Fencing
* Gated by `confirm_tool()` in `manual` mode displaying the remote server and tool name.
* Returned outputs are wrapped in `<untrusted_tool_output>` fences with closing tag sanitization to prevent prompt injection.
* For comprehensive configuration, streaming, and command references, see the **[Model Context Protocol (MCP)](Model-Context-Protocol)** guide.
