# Session Management & Persistence

PPCodeAgent (`ppc-code-ai-agent`) includes an integrated pure-Perl session persistence and compaction engine designed to preserve work across terminal runs, switch between project directories, and keep memory usage compact (~9–15 MB RAM) on constrained systems — from vintage PowerPC Macs to 128–512 MB minimal Linux machines and modern desktops.

---

## 1. Overview & Storage Architecture

Sessions are stored inside your agent home directory under `~/.code-agent/sessions/` (overridable via `CODE_SESSIONS_DIR`):

* **Session Files (`<id>.json`)**: Individual conversation histories stored in Schema-v1 JSON format using atomic writes (write to temp file, `chmod 0600`, `rename`).
* **Session Index (`index.json`)**: Rebuildable metadata cache (`0600`) tracking session IDs, titles, working directories (`cwd`), message counts, user turns, provider/model, creation dates, and last update timestamps. If `index.json` is missing or corrupted, it is automatically rebuilt from the `<id>.json` files on disk.
* **Storage Directory Permissions**: Parent directory `~/.code-agent/sessions/` is created with mode `0700` (`drwx------`).

### Human-Friendly Session IDs
Sessions are identified by short timestamp-prefixed IDs in the format `MMDD-XXXX` (e.g. `1129-6424`):
* `MMDD`: Local month and day (e.g. November 29 -> `1129`).
* `XXXX`: 4-character lowercase hexadecimal random suffix (`0000`–`ffff`) checked for collisions against existing session files.

---

## 2. Automatic Lifecycle & Saving

* **Auto-Save**: The agent automatically commits non-empty session state to disk:
  * After every completed assistant turn.
  * When archiving a session via `/new`.
  * Before switching away to another session (`/session` or `/sessions`).
  * Upon clean exit (`exit`, `/exit`, or `Ctrl-D`).
* **Automatic LLM Titling**: After the first completed user/assistant exchange, a single lightweight background request generates a concise ASCII title (≤ 25 characters) summarizing the task, falling back safely to a sanitized snippet of the first prompt (or `Session <id>`) if disabled or offline. Controlled by `CODE_SESSION_AUTO_TITLE` (default: `1`).
* **Retention Pruning**: Controlled by `CODE_MAX_SESSIONS` (legacy fallback: `CLAUDE_MAX_SESSIONS`, default: `100`). When the saved session count exceeds this limit, the oldest sessions (sorted by `updated_at`) are automatically pruned from disk and `index.json`.

---

## 3. Interactive Session Switcher (`/sessions`)

Type `/sessions` to launch the interactive session switcher for the current working directory (on non-TTY streams, it gracefully falls back to a numbered prompt):

```text
Recent sessions (game) [1-2] (Up/Down, Enter: select, Esc: cancel):
  1) * How to implement a game   [1129-6424] 2026-11-29 15:10 (8 msgs)
> 2)   System profile audit      [1129-bfd9] 2026-11-29 15:09 (2 msgs)
```

### Navigation & Controls
* **Up / Down Arrow** or **j / k**: Navigate between recent sessions (up to 15 shown per view).
* **Number Keys (`1`–`15`)**: Type a single- or multi-digit entry number to jump directly to that session (Backspace edits the jump buffer).
* **Enter**: Load and resume the selected session (preserving your currently active provider and model).
* **Esc**, **q**, or **Ctrl + C**: Cancel and return to the prompt without switching.
* The currently active session is marked with an asterisk `*`.

### Global Workspace Switcher (`/sessions all`)
Type `/sessions all` to browse recent sessions across all working directories. In global mode, compact folder badges (e.g. `[game]`, `[my-proj...]`) appear beside each session.

### 80-Column Display Discipline
All menu headers, directory badges, titles, and rows are strictly bounded to ≤ 78 characters (or narrower if the terminal reports fewer columns), preventing line-wrapping and cursor desynchronization on standard 80×24 displays — from vintage Apple `Terminal.app` to minimal Linux TTY and SSH sessions.

---

## 4. Command-Line & Slash Command Switching

### Direct Slash Commands
* **`/session <id>`**: Switch directly to a saved session by exact ID or unique case-insensitive prefix:
  ```text
  /session 1129-6424
  /session 1129-64
  ```
* **`/session delete <id>`**: Permanently delete a saved session file and remove its entry from `index.json`. If you delete the active session, a fresh session starts immediately.

### CLI Startup Flag
Resume any saved session directly at launch:

```bash
# Resume by full ID (space or '=' syntax)
code --session 1129-6424
code --session=1129-6424

# Resume by unique prefix
code --session 1129-64
```

Upon resuming, PPCodeAgent prints a brief summary header along with the last two user/assistant exchanges so you can pick up right where you left off.

---

## 5. Context Window Compaction (`/compact`)

On constrained hardware (128–512 MB RAM Linux boxes, Raspberry Pis, and vintage PowerPC Macs), keeping in-memory conversation buffers and API payload sizes bounded is critical for both RAM footprint and response latency.

PPCodeAgent includes a **deterministic, zero-API-call compaction engine** (no extra LLM round-trip required):

### Automatic Compaction
* Enabled by default (`CODE_AUTO_COMPACT=1`, legacy fallback `CLAUDE_AUTO_COMPACT`).
* Triggers automatically before an API call whenever estimated session size exceeds `CODE_COMPACT_THRESHOLD_CHARS` (default: `100000` characters) **or** user turns exceed `CODE_COMPACT_THRESHOLD_TURNS` (default: `10` turns).
* Keeps the most recent user turns verbatim (`CODE_COMPACT_KEEP_TURNS`, default: `2`) and truncates bulky `tool_result` outputs in older turns that exceed `CODE_COMPACT_MAX_LINES` (default: `20` lines, preserving head 8 + tail 8) or `CODE_COMPACT_MAX_BYTES` (default: `2000` bytes, preserving head 500 + tail 500), while keeping `<untrusted_tool_output>` wrappers intact.

### Tool Pairing Preservation Invariant
API providers strictly require every `tool_use_id` to remain paired with its matching `tool_result` in message sequence. Compaction only shrinks the text content inside older `tool_result` blocks — it never drops, reorders, or orphans any `tool_use` or `tool_result` pair.

### Manual Compaction (`/compact`)
Type `/compact` at any time to run compaction immediately, report the number of truncated tool results and bytes saved, and persist the compacted session to disk.

### Inspecting Session Metrics (`/stats`)
Type `/stats` to inspect active session duration, message counts, token usage, tool calls, and compaction savings:
```text
=== Session Statistics ===
  Session ID: 1129-6424
  Title:      How to implement a game
  Provider:   gemini
  Model:      gemini-3.5-flash-lite
  Started:    2026-11-29 15:02:10
  Duration:   8m 14s

Activity:
  User turns:      4
  Assistant turns: 4
  Total messages:  8
  API calls:       4
  Context size:    4,210 chars

Token Usage:
  Input tokens:    3,120
  Output tokens:   1,090
  Total tokens:    4,210

Tool Invocations:
  Total tool calls: 3
    read_file: 2
    run_shell: 1
```
*(When prompt cache hits, sub-agent invocations, or compactions have occurred in the session, additional `Cache read` / `Cache write`, `Sub-agents`, and `Context Compaction` lines are shown automatically.)*

---

## 6. Configuration Variables

Customize session persistence and compaction in `~/.code-agent/env` (all `CODE_*` variables automatically fall back to legacy `CLAUDE_*` names if unset):

```bash
# Custom directory for session files (default: ~/.code-agent/sessions)
export CODE_SESSIONS_DIR="$HOME/.code-agent/sessions"

# Maximum number of sessions to retain (default: 100)
export CODE_MAX_SESSIONS="100"

# Enable/disable background LLM auto-titling (1=enabled, 0=disabled; default: 1)
export CODE_SESSION_AUTO_TITLE="1"

# Enable/disable automatic context compaction (1=enabled, 0=disabled; default: 1)
export CODE_AUTO_COMPACT="1"

# Character count threshold to trigger compaction (default: 100000)
export CODE_COMPACT_THRESHOLD_CHARS="100000"

# User turn threshold to trigger compaction (default: 10)
export CODE_COMPACT_THRESHOLD_TURNS="10"

# Optional compaction fine-tuning (defaults: 2 turns, 20 lines, 2000 bytes)
# export CODE_COMPACT_KEEP_TURNS="2"
# export CODE_COMPACT_MAX_LINES="20"
# export CODE_COMPACT_MAX_BYTES="2000"
```

See **[Configuration & Environment](Configuration-&-Environment)** for the complete environment variable reference.
