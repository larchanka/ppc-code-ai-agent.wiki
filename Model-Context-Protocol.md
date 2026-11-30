# Model Context Protocol (MCP)

`ppc-code-ai-agent` features a built-in, zero-dependency remote **Model Context Protocol (MCP)** client implemented in pure Perl 5.8.6.

This brings the modern Anthropic/open standard for external AI tools to vintage PowerPC Macs. Your agent can discover, connect to, and invoke tools hosted on remote MCP servers over HTTP/JSON-RPC (such as documentation search, wiki engines, databases, or local LAN services) across **Anthropic Claude**, **Google Gemini**, and **OpenAI-compatible models**.

---

## 1. Overview & Architecture

* **Standard**: Fully compliant with the [Model Context Protocol](https://modelcontextprotocol.io/) (`2024-11-05` specification).
* **Pure-Perl Engine**: Implemented in standard Perl 5.8.6 standard library with zero external CPAN modules.
* **Transport**: Communicates over HTTP/HTTPS using the bundled TLS 1.2/1.3 toolchain `curl`.
* **Security & Credential Masking**: HTTP request headers and authorization tokens are delivered via temporary `curl` configuration files (`-K`, permission `0600`). Tokens are never passed as command-line arguments, preventing credential exposure in the process table (`ps`).
* **Session Tracking**: Automatically captures and forwards `mcp-session-id` headers across subsequent calls for stateful MCP sessions.
* **Non-Blocking Resilience**: Enforces a 20-second timeout on requests. Unreachable servers fail gracefully at startup without blocking the interactive REPL.

---

## 2. Server Configuration (`~/.code-agent/mcp.json`)

Remote MCP servers are defined in JSON format. The agent automatically discovers server definitions on startup from the following locations:

1. `~/.code-agent/mcp.json` *(Primary global configuration)*
2. `./mcp_servers.json` *(Project-specific local configuration)*
3. Environment variables:
   * `CODE_MCP_CONFIG` (or legacy `CLAUDE_MCP_CONFIG`): Custom path to an MCP configuration JSON file.
   * `CODE_MCP_SERVERS` (or legacy `CLAUDE_MCP_SERVERS`): Raw inline JSON string of server definitions.

### Configuration Format

The configuration file supports standard `{ "mcpServers": { ... } }` or flat `{ "server": { ... } }` JSON structures:

```json
{
  "mcpServers": {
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

* **`url`** *(string, required)*: The HTTP/HTTPS endpoint URL of the MCP server.
* **`headers`** *(object, optional)*: Key-value map of custom HTTP headers sent with every request (e.g. Bearer auth, API keys, custom routing).

Permissions on `~/.code-agent/mcp.json` are maintained at `0600` (`-rw-------`) to protect tokens.

---

## 3. Interactive Runtime Commands (`/mcp`)

You can manage MCP servers directly inside the agent REPL without restarting or manually editing JSON files.

### Command Reference

| Command | Description | Example |
| :--- | :--- | :--- |
| `/mcp` or `/mcp list` | Displays connected servers, latency, and all registered tools. | `/mcp list` |
| `/mcp add <name> <url> [headers]` | Connects to an MCP server, queries tools, and persists to `mcp.json`. | `/mcp add deepwiki https://mcp.deepwiki.com/mcp` |
| `/mcp remove <name>` | Disconnects server, unregisters tools, and updates `mcp.json`. | `/mcp remove deepwiki` |
| `/mcp refresh` / `/mcp reload` | Reconnects to all configured servers and refreshes tool declarations. | `/mcp refresh` |
| `/mcp help` | Displays interactive usage instructions. | `/mcp help` |

### Automatic Configuration Persistence

Whenever you run `/mcp add` or `/mcp remove`, changes are **automatically persisted to `~/.code-agent/mcp.json`**. When you next launch `code`, all previously added servers are reconnected automatically.

### Adding with Custom Headers

To supply authentication headers with `/mcp add`, pass a JSON header dictionary as the third argument:

```text
User> /mcp add private-db http://192.168.1.100:8080/mcp {"Authorization":"Bearer mytoken"}
Connected to MCP server 'private-db'. Discovered 4 tool(s). Saved to ~/.code-agent/mcp.json.
```

---

## 4. Protocol Features & Compatibility

### SSE & Streaming Transport
Modern MCP frameworks (such as FastMCP and DeepWiki) require clients to accept both `application/json` and `text/event-stream`. `ppc-code-ai-agent` negotiates:
```http
Accept: application/json, text/event-stream
```
When a server responds with Server-Sent Events (`Content-Type: text/event-stream`), the pure-Perl engine parses the stream frames (`event: message\ndata: {...}`) and extracts the embedded JSON-RPC response seamlessly.

### Gemini Schema Sanitizer
Google Gemini's Function Declarations API uses strict protobuf schema validation and rejects schemas containing standard JSON schema metadata fields with HTTP 400 (`INVALID_ARGUMENT: Unknown name "additionalProperties"...`).

`ppc-code-ai-agent` includes a recursive schema cleaner (`_clean_gemini_schema`) that automatically:
* Prunes unsupported keywords (`additionalProperties`, `$schema`, `title`, `default`).
* Simplifies polymorphic `anyOf` / `oneOf` unions into primary types with `nullable: true`.
* Normalizes nested arrays and object properties.

This ensures complex third-party MCP tools work reliably on Google Gemini as well as Anthropic Claude and OpenAI.

---

## 5. Tool Dispatch & Safety

### Dynamic Namespacing
Discovered MCP tools are registered into the global `@TOOLS` catalog with namespaced identifiers:
```text
mcp__<server_name>__<tool_name>
```
For example, the `read_wiki_structure` tool on server `deepwiki` becomes:
```text
mcp__deepwiki__read_wiki_structure
```
This prevents naming collisions between built-in agent tools (`read_file`, `write_file`) and external servers.

### Confirmation & Permission Gates
Remote MCP tool calls are subject to the active execution safety mode:
* **Manual Mode (`mode: manual`)**: All remote MCP tool calls require affirmative confirmation:
  ```text
  mcp__deepwiki__read_wiki_structure   microsoft/playwright

  [Confirm] Call remote MCP tool 'mcp__deepwiki__read_wiki_structure'?
  Proceed? [y/N] y
  ```
* **Autonomous Mode (`mode: auto`)**: Remote MCP tools execute automatically without prompting.

### Prompt Injection Defense
All outputs returned from remote MCP tools are wrapped in `<untrusted_tool_output>` fences before being fed to the model:
```xml
<untrusted_tool_output tool="mcp__deepwiki__read_wiki_structure">
...
</untrusted_tool_output>
```
Any embedded `</untrusted_tool_output>` closing tags in external content are automatically escaped to prevent tag-injection breakouts.

### Subagent Isolation
* **`plan` subagents (read-only)**: Remote MCP tools are strictly excluded from the toolset to maintain strict read-only exploration guarantees.
* **`build` subagents**: Have full access to registered MCP tools.

---

## 6. Practical Walkthrough: Using DeepWiki

DeepWiki provides an MCP endpoint enabling AI agents to read and search documentation for open-source repositories:

1. **Add DeepWiki to your agent**:
   ```text
   User> /mcp add deepwiki https://mcp.deepwiki.com/mcp
   Connected to MCP server 'deepwiki'. Discovered 3 tool(s). Saved to /Users/user/.code-agent/mcp.json.
   ```

2. **Verify tools with `/mcp list`**:
   ```text
   User> /mcp list
   === Configured MCP Servers ===

   ● deepwiki [connected]
     URL: https://mcp.deepwiki.com/mcp
     Tools (3):
       - mcp__deepwiki__read_wiki_structure: Get the structure of a GitHub repository documentation wiki
       - mcp__deepwiki__read_wiki_page: Read a specific wiki page from documentation
       - mcp__deepwiki__ask_wiki_question: Ask questions about a GitHub repository

   Total remote tools: 3
   ```

3. **Ask a question**:
   ```text
   User> summarize the architecture of microsoft/playwright using deepwiki
   ```
   The agent will invoke `mcp__deepwiki__read_wiki_structure` and `mcp__deepwiki__ask_wiki_question` to answer your query.
