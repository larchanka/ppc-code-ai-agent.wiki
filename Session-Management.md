# Session Management & Persistence

`ppc-code-ai-agent` features an integrated session persistence and lifecycle engine designed to preserve work across terminal sessions, switch projects, and optimize context memory on vintage PowerPC systems.

---

## 1. Overview & Storage Architecture

Sessions are stored in your agent home directory under `~/.code-agent/sessions/`:

* **Session Files (`<id>.json`)**: Individual conversation histories stored in Schema-v1 JSON format with `0600` permissions (`-rw-------`).
* **Session Index (`index.json`)**: Rebuildable metadata cache tracking session IDs, titles, directory paths (`cwd`), message counts, creation dates, and last update timestamps.
* **Storage Directory Permissions**: Parent directory `~/.code-agent/sessions/` is secured with `0700` (`drwx------`).

### Human-Friendly Session IDs
Sessions are identified by compact timestamp-based IDs in the format `MMDD-XXXX` (e.g. `1129-6424`):
* `MMDD`: Current month and day (e.g. November 29 -> `1129`).
* `XXXX`: 4-character hex hash based on high-resolution time and process ID.

---

## 2. Automatic Lifecycle & Saving

* **Auto-Save**: The agent automatically commits session state to disk:
  * After every completed assistant response turn.
  * When executing `/new` to archive a session.
  * Upon clean exit (`exit` or `Ctrl-D`).
  * On interrupt (`Ctrl-C`).
* **Automatic LLM Titling**: After the first completed conversation turn, a background LLM query generates a concise, descriptive title (< 25 characters) summarizing the topic. This title is cached in `index.json` and displayed in the session menus.
* **Retention Pruning**: Controlled by `CODE_MAX_SESSIONS` (or legacy `CLAUDE_MAX_SESSIONS`, default: 100). When the total session count exceeds the limit, the oldest sessions (sorted by `updated_at`) are automatically pruned from disk and the index.

---

## 3. Interactive Session Switcher (`/sessions`)

Type `/sessions` to launch the curses-like interactive session switcher:

```text
Recent sessions (game) [1-2] (Up/Down, Enter: select, Esc: cancel):
  1) * How to implement a game   [1129-6424] 2026-11-29 15:10 (8 msgs)
> 2)   System profile audit      [1129-bfd9] 2026-11-29 15:09 (2 msgs)
```

### Navigation & Controls
* **Up / Down Arrow** or **j / k**: Navigate between sessions.
* **Digit Keys (1–9)**: Jump directly to an index number.
* **Enter**: Load and resume the selected session.
* **Esc** or **q**: Cancel and return to prompt without switching.
* Current active session is indicated by an asterisk `*`.

### Global Workspace Switcher (`/sessions all`)
Type `/sessions all` to browse recent sessions from all workspace directories. In global mode, directory badges (e.g. `[game]`, `[my-project]`) are displayed alongside each session.

### 80-Column Display Discipline
All menu headers, directory badges, titles, and rows are strictly constrained to $\le 78$ characters, preventing accidental line wrapping or cursor desynchronization on standard $80 \times 24$ vintage terminal displays.

---

## 4. Command-Line & Slash Command Switching

### Direct Slash Commands
* **`/session <id>`**: Switch directly to another session by exact ID or unique case-insensitive prefix:
  ```text
  /session 1129-6424
  /session 1129-64
  ```
* **`/session delete <id>`**: Permanently delete a saved session file and remove its record from `index.json`.

### CLI Startup Flag
Resume any previous session immediately upon launching `code` from the terminal:

```bash
# Resume by full ID
code --session 1129-6424

# Resume by unique prefix
code --session 1129-64
```

---

## 5. Context Window Compaction (`/compact`)

Older PowerPC Macs have limited RAM and slower processing speeds. As conversations grow long, token serialization overhead increases.

The agent includes an automated and manual compaction engine:

### Automatic Compaction
* When conversation characters exceed `CODE_COMPACT_THRESHOLD_CHARS` (default: 60,000) or turns exceed `CODE_COMPACT_THRESHOLD_TURNS` (default: 15), the agent automatically compacts history (legacy `CLAUDE_COMPACT_*` variables supported as fallback).
* Summarizes earlier exchanges into a concise synthesis while keeping the most recent active turns verbatim.

### Tool Pairing Preservation Invariant
In strict API specifications, every `tool_use_id` must have an exact matching `tool_result`. The compaction engine strictly guarantees that no tool use or tool result blocks are ever orphaned or truncated, preventing API validation errors.

### Manual Compaction (`/compact`)
Type `/compact` at any time to immediately summarize older history and reclaim token capacity.

### Inspecting Memory Stats (`/stats`)
Type `/stats` to view active session metrics:
```text
Session ID:     1129-6424
Title:          How to implement a game
Messages:       8 turns
Context Tokens: ~4,210 tokens
Compacted:      No
```

---

## 6. Configuration Variables

You can customize session behavior in `~/.code-agent/env`:

```bash
# Custom directory for session files (default: ~/.code-agent/sessions)
export CODE_SESSIONS_DIR="$HOME/.code-agent/sessions"

# Maximum number of sessions to retain (default: 100)
export CODE_MAX_SESSIONS="100"

# Enable/disable background LLM auto-titling (1=enabled, 0=disabled)
export CODE_SESSION_AUTO_TITLE="1"

# Enable/disable automatic context compaction (1=enabled, 0=disabled)
export CODE_AUTO_COMPACT="1"

# Character count threshold to trigger compaction (default: 60000)
export CODE_COMPACT_THRESHOLD_CHARS="60000"

# Conversation turn threshold to trigger compaction (default: 15)
export CODE_COMPACT_THRESHOLD_TURNS="15"
```
