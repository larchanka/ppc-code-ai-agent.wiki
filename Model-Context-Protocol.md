# Model Context Protocol (MCP)

**PPCodeAgent** (`ppc-code-ai-agent`) features a built-in, zero-dependency **Model Context Protocol (MCP)** client implemented in pure **Perl 5.8.6** (`src/mcp.pl`, `src/mcp_config.pl`, `src/mcp_transport.pl`, `src/mcp_stdio.pl`, `src/mcp_client.pl`, `src/mcp_exec.pl`).

This brings the open MCP standard for external AI tools to constrained and legacy Unix systems — from vintage **PowerPC Macs (Mac OS X 10.4 Tiger / 10.5 Leopard)** to **minimal and legacy Linux distributions** (Alpine Linux, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi) as well as **modern macOS and Linux**. Your agent can discover, connect to, and invoke tools hosted on both **local stdio command servers** (`command`, `args`, `env`, `cwd`) and **remote or LAN HTTP/HTTPS MCP servers** across **Anthropic Claude**, **Google Gemini**, and **OpenAI-compatible models**.

> **Honest Memory Accounting**: PPCodeAgent's MCP client communicates over either short-lived HTTP/SSE JSON-RPC requests (`curl`) or newline-delimited JSON-RPC pipes (`fork`/`exec`), keeping the main agent process within its typical **~9–15 MB RAM** footprint. External MCP servers — whether launched locally as stdio child processes, run as a separate daemon on localhost, or hosted on a LAN/remote machine — run in their own processes and consume memory **independently** of PPCodeAgent. On low-RAM hardware (128–512 MB), hosting heavy MCP servers remotely or on a LAN machine keeps local RAM usage minimal.

---

## 1. Overview & Architecture

* **Standard**: Implements the [Model Context Protocol](https://modelcontextprotocol.io/) **2.0 (`2026-07-28`)** (`$MCP_PROTOCOL_VERSION`) with automatic fallback to **MCP 1.x (`2024-11-05`)** (`$MCP_LEGACY_PROTOCOL_VERSION`) over JSON-RPC 2.0:
  * **Stateless MCP 2.0**: Sends `server/discover` (avoiding stateful session setup), injects `params._meta` (`io.modelcontextprotocol/protocolVersion`, `clientInfo`, `clientCapabilities`), and includes `MCP-Protocol-Version` HTTP headers.
  * **Automatic 1.x Fallback**: On `-32601` / `-32600` / HTTP `405` / `501` (or when `protocolVersion` is pinned to `2024-11-05` in config), seamlessly falls back to `initialize` -> `notifications/initialized` -> paginated `tools/list`.
* **Pure-Perl Engine**: Implemented with standard Perl 5.8.6 core modules and `MiniJSON` — zero external CPAN modules required.
* **Dual Transport (Local Stdio + Remote HTTP/HTTPS)**:
  * **Local Stdio (`src/mcp_stdio.pl`)**: Spawns child processes directly via `pipe()` + `fork()` + `POSIX::setsid()` + list-form `exec()` (no `/bin/sh` interpolation), with optional `env` overrides and `cwd`. Uses non-blocking 4-arg `select()` + `sysread()`/`syswrite()` with `$MCP_TIMEOUT`, `SIGPIPE` protection, bounded `STDERR` draining, and `check_interrupt()` (`Esc` × 2) support. Uses the MCP 1.x `initialize` -> `notifications/initialized` -> `tools/list` handshake directly (unless `protocolVersion` is pinned to `2026-07-28`), and handles interleaved notifications, `ping` requests, and `elicitation/create`.
  * **Remote HTTP/HTTPS (`src/mcp_transport.pl`)**: Communicates over HTTP/HTTPS using system `curl` on modern macOS and Linux, or the bundled TLS 1.2/1.3 PowerPC `curl` binary and `cacert.pem` on PowerPC Tiger/Leopard (configurable via `CODE_CURL` / `CODE_CACERT`, with legacy `CLAUDE_CURL` / `CLAUDE_CACERT` fallbacks).
* **Security & Credential Masking**: HTTP request headers and authorization tokens are written to temporary `curl` config files (`-K`, permission `0600`) and unlinked immediately after each call. Tokens are never passed as command-line arguments, preventing credential exposure in `ps`.
* **Session Tracking**: Automatically captures `mcp-session-id` response headers (or `sessionId` in response results) and forwards `mcp-session-id` across subsequent calls when interacting with stateful MCP 1.x servers.
* **Non-Blocking Resilience**: Enforces a **20-second** per-request HTTP timeout (`$MCP_TIMEOUT = 20`) and a bounded **120-second** async task polling timeout (`CODE_MCP_TASK_TIMEOUT`, default `120`). Unreachable servers log a warning and fail gracefully at startup without blocking the interactive REPL.

---

## 2. Server Configuration & Discovery Precedence

Remote MCP servers are defined in JSON format. On startup (`get_mcp_config_path()` and `load_mcp_config()`), PPCodeAgent resolves the configuration file using the following **exact precedence** (first match wins):

1. **`CODE_MCP_CONFIG`** *(or legacy `CLAUDE_MCP_CONFIG`)* — Custom path to an MCP configuration JSON file (expands leading `~/`).
2. **`./mcp_servers.json`** — Project-specific local configuration in the current working directory.
3. **`~/.code-agent/mcp.json`** — Primary global user configuration.

In addition, servers defined in **`CODE_MCP_SERVERS`** *(or legacy `CLAUDE_MCP_SERVERS`)* — either as an inline JSON string or as a path to a JSON file — are **merged on top** of the discovered config file.

### Configuration Format

Both standard `{ "mcpServers": { ... } }` and flat `{ "server": { ... } }` JSON structures are supported:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"],
      "env": { "NODE_ENV": "production" },
      "cwd": "/path/to/dir"
    },
    "deepwiki": {
      "url": "https://mcp.deepwiki.com/mcp"
    },
    "internal-docs": {
      "url": "http://192.168.1.50:8000/mcp",
      "headers": {
        "Authorization": "Bearer s3cr3t-t0k3n",
        "X-Environment": "production"
      }
    }
  }
}
```

**Local Stdio Server Fields:**
* **`command`** *(string, required for stdio)*: Executable name or path to launch (executed via list-form `exec()`, without shell interpolation).
* **`args`** *(array of strings, optional)*: Command-line arguments passed to `command`.
* **`env`** *(object of `KEY: VALUE` strings, optional)*: Environment variable overrides merged into the child process environment.
* **`cwd`** *(string, optional)*: Working directory for the spawned child process.
* **`type` / `transport`** *(string, optional)*: Optional transport hint (e.g. `"stdio"`).

**Remote HTTP/HTTPS Server Fields:**
* **`url`** *(string, required for HTTP; alias `endpoint`)*: HTTP/HTTPS endpoint URL of the remote MCP server.
* **`headers`** *(object or array of `"Key: Value"` strings, optional)*: Custom HTTP headers sent with every request (e.g. Bearer auth, API keys, custom routing).

When saved by PPCodeAgent (`save_mcp_config()`), parent directories are created with `0700` permissions and the config file is maintained at **`0600`** (`-rw-------`) to protect tokens.

---

## 3. Interactive Runtime Commands (`/mcp`)

You can manage both local stdio and remote HTTP MCP servers directly inside the agent REPL without restarting or manually editing JSON files.

### Command Reference

| Command | Description | Example |
| :--- | :--- | :--- |
| `/mcp` or `/mcp list` | Displays configured servers, connection status, protocol mode/version, transport target (`stdio: <command> <args...> (pid <pid>)` or HTTP URL), registered tools, skill counts, and any last error. | `/mcp list` |
| `/mcp add <name> [--env KEY=VAL ...] [--cwd PATH] [--] <command> [args...]` | Spawns, connects, and persists a local stdio MCP server. Supports repeatable `--env KEY=VAL`, `--cwd PATH`, `--` separator, and shell-quoted arguments. | `/mcp add local_fs --env NODE_ENV=production --cwd /tmp -- npx -y @modelcontextprotocol/server-filesystem /tmp` |
| `/mcp add <name> <url> [headers]` | Connects to a remote HTTP MCP server, queries tools/skills, and persists the updated config. | `/mcp add deepwiki https://mcp.deepwiki.com/mcp` |
| `/mcp remove <name>` *(aliases: `rm`, `delete`)* | Disconnects the server (terminating and reaping stdio child processes), unregisters its tools and skills, and updates the config file. | `/mcp remove deepwiki` |
| `/mcp refresh` *(alias: `reload`)* | Disconnects and reconnects all configured servers and refreshes tool and skill declarations. | `/mcp refresh` |
| `/mcp skills` | Lists all skills discovered via `skills/list` across connected MCP 2.0 servers. | `/mcp skills` |
| `/mcp help` | Displays interactive `/mcp` usage instructions. | `/mcp help` |

### Automatic Configuration Persistence

Whenever `/mcp add` succeeds or `/mcp remove` deletes a server, changes are **automatically persisted** to the active config file (`get_mcp_config_path()`, defaulting to `~/.code-agent/mcp.json`). On your next launch, all saved servers reconnect automatically.

### Adding with Custom Headers

Supply authentication headers with `/mcp add` either as a JSON object or as a single `Key: Value` pair:

```text
User> /mcp add private-db http://192.168.1.100:8080/mcp {"Authorization":"Bearer mytoken"}
Connected to MCP server 'private-db'. Discovered 4 tool(s). Saved to /Users/user/.code-agent/mcp.json.
```

---

## 4. Protocol Features & Compatibility

### MCP 2.0 Extensions (`2026-07-28`)
* **Async Tasks (`io.modelcontextprotocol/tasks`)**: When `tools/call` returns a non-terminal task handle (`taskId`), PPCodeAgent polls `tasks/get` in pure Perl (`select()`) up to `CODE_MCP_TASK_TIMEOUT` seconds (default `120`), sending `tasks/cancel` on timeout.
* **Interactive Elicitation (`form` & `url`)**: When a task enters `input_required`, PPCodeAgent prompts interactively for `form` schema fields (enforcing `required`, `enum`, `default`, and `boolean`/`integer`/`number`/`string` coercion) or `url` confirmations, submitting the response via `tasks/update`. Non-TTY sessions safely decline (`action: "decline"`) without hanging.
* **Skills over MCP (`io.modelcontextprotocol/skills`)**: Connected servers advertising `skills` are queried via paginated `skills/list` and surfaced in `<available_skills>` (sanitized against prompt injection). The agent loads remote skill instructions on demand using the built-in `mcp_read_resource` tool (`resources/read`), gated by `confirm_tool()` and `<untrusted_tool_output>` spotlighting.

### SSE & Streaming Transport
Modern MCP frameworks (such as FastMCP and DeepWiki) require clients to accept both `application/json` and `text/event-stream`. PPCodeAgent automatically sends:

```http
Accept: application/json, text/event-stream
```

When a server responds with Server-Sent Events (`event:` / `data:` frames), `_mcp_extract_sse_data()` parses the stream blocks in pure Perl and extracts the embedded JSON-RPC payload seamlessly. Paginated `tools/list` responses (`nextCursor`) are also followed automatically.

### Gemini Schema Sanitizer
Google Gemini's Function Declarations API enforces a strict protobuf schema subset and rejects schemas containing standard JSON Schema metadata fields with HTTP 400 (`INVALID_ARGUMENT: Unknown name "additionalProperties"...`).

PPCodeAgent's recursive schema cleaner (`_clean_gemini_schema()` in `src/providers.pl`) automatically:
* Retains only Gemini-supported schema keys (`type`, `format`, `description`, `nullable`, `enum`, `maxItems`, `minItems`, `required`, `properties`, `items`), pruning unsupported keywords (`additionalProperties`, `$schema`, `title`, `default`, etc.).
* Simplifies polymorphic `anyOf` / `oneOf` unions into a primary variant with `nullable: true` when `null` is present.
* Recursively normalizes nested object `properties` and array `items`.

This ensures third-party MCP tools work reliably across **Google Gemini**, **Anthropic Claude**, and **OpenAI-compatible** backends.

---

## 5. Tool Dispatch & Safety

### Dynamic Namespacing
Discovered MCP tools are registered into `%MCP_TOOLS` and `@TOOLS` with namespaced identifiers:

```text
mcp__<server_name>__<tool_name>
```

For example, `read_wiki_structure` on server `deepwiki` becomes `mcp__deepwiki__read_wiki_structure`, preventing collisions with the 9 native tools (`read_file`, `write_file`, `grep`, `glob`, etc.).

### Confirmation & Permission Gates
MCP tool calls (`mcp__<server>__<tool>`) and `mcp_read_resource` respect the active execution safety mode (`confirm_tool()`):
* **Manual Mode (`/manual`, default)**: Every MCP tool call requires explicit confirmation, distinguishing local stdio vs remote HTTP servers:
  ```text
  [Confirm] Call local MCP tool 'mcp__filesystem__read_file'?
  Proceed? [y/N] y
  ```
  *(Remote HTTP tools prompt `Call remote MCP tool 'mcp__deepwiki__read_wiki_structure'?`)*
* **Autonomous Mode (`/auto`)**: MCP tools execute automatically without prompting.

### Prompt Injection Defense
All outputs returned from local and remote MCP tools are wrapped in `<untrusted_tool_output>` fences before being passed back to the model:

```xml
<untrusted_tool_output tool="mcp__deepwiki__read_wiki_structure">
...
</untrusted_tool_output>
```

Embedded `</untrusted_tool_output>` closing tags inside MCP tool output are escaped automatically to prevent tag-breakout injection.

### Stdio Process Lifecycle & Clean Reaping
* **No Shell Interpolation**: Local stdio servers are launched via `fork()` + `POSIX::setsid()` + list-form `exec($command, @args)`, preventing shell injection.
* **Clean Shutdown & Reaping**: `mcp_disconnect_server()` (used by `/mcp remove` and `/mcp refresh`) closes child `STDIN`, waits briefly via `waitpid($pid, WNOHANG)`, and sends `TERM` -> `KILL` to the process group if still running so no zombie or orphan processes remain.
* **Agent Exit Guard**: On clean exit, `main.pl` calls `mcp_disconnect_all()`, backed by a PID-guarded `END` block in `src/mcp_stdio.pl` (`_stdio_owner_pid == $$`) so forked `run_shell` or `curl` children never reap the parent's MCP servers.

### Sub-Agent Isolation
* **`plan` sub-agents (read-only)**: Remote MCP tools are strictly excluded to preserve read-only exploration guarantees (`read_file`, `list_dir`, `grep`, `glob` only).
* **`build` sub-agents**: Have full access to connected remote MCP tools (subject to `confirm_tool()` in `manual` mode).

---

## 6. Practical Walkthrough: Using DeepWiki

DeepWiki exposes a hosted remote MCP endpoint (requiring zero local server RAM) that lets the agent read and query documentation for public GitHub repositories:

1. **Add DeepWiki inside your session**:
   ```text
   User> /mcp add deepwiki https://mcp.deepwiki.com/mcp
   Connected to MCP server 'deepwiki'. Discovered 3 tool(s). Saved to /Users/user/.code-agent/mcp.json.
   ```

2. **Verify connected tools with `/mcp list`**:
   ```text
   User> /mcp list
   Configured MCP servers:
     * deepwiki [connected] (MCP 2.0, 2026-07-28) - https://mcp.deepwiki.com/mcp
       Tools (3): mcp__deepwiki__read_wiki_structure, mcp__deepwiki__read_wiki_page, mcp__deepwiki__ask_wiki_question
       Skills (0)
     * filesystem [connected] (MCP 1.x, 2024-11-05) - stdio: npx -y @modelcontextprotocol/server-filesystem /tmp (pid 48210)
       Tools (5): mcp__filesystem__read_file, mcp__filesystem__list_directory, ...
       Skills (0)
   ```

   *(To add a local stdio server interactively, run e.g. `/mcp add filesystem --cwd /tmp -- npx -y @modelcontextprotocol/server-filesystem /tmp`.)*

3. **Ask a question**:
   ```text
   User> summarize the architecture of microsoft/playwright using deepwiki
   ```
   The agent invokes `mcp__deepwiki__read_wiki_structure` and `mcp__deepwiki__ask_wiki_question` over HTTPS/JSON-RPC to answer your query.

---

## Related Documentation

* **[Tools Reference](Tools-Reference)** — Full specification of all 9 native tools and remote MCP dispatch.
* **[Configuration & Environment](Configuration-&-Environment)** — `CODE_MCP_CONFIG`, `CODE_MCP_SERVERS`, `CODE_CURL`, and `CODE_CACERT` environment variables.
* **[Platforms & Benchmarks](Platforms-&-Benchmarks)** — Honest resource accounting for local agent RAM vs child processes and external MCP servers.
