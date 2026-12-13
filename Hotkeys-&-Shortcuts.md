# Hotkeys & Shortcuts

PPCodeAgent includes a pure-Perl VT100 line editor (`src/terminal.pl`), interactive curses-like selection menus (`src/models_menu.pl`, `src/sessions_menu.pl`), and non-blocking request interruption (`src/interrupt.pl`) built on POSIX `stty` with zero external dependencies.

---

## Request Execution

| Hotkey | Action | Details |
| :--- | :--- | :--- |
| **Esc × 2** (within `0.5s`) | **Interrupt current request** | Stops the active request cleanly at its current point: terminates in-flight API `curl` calls, kills forked `run_shell` / `fetch_url` process trees, cancels remote MCP async tasks (`tasks/cancel`), halts `slow_print` output, aborts interactive `[y/N]` tool confirmation prompts, and unwinds active sub-agents (`Interrupted`). Pending `tool_use` blocks are paired with `"Interrupted by user."` `tool_result` entries, the session is saved, and control returns to `User>`. |
| **Ctrl + C** | **Abort process (`SIGINT`)** | Sends standard terminal `SIGINT` to terminate the agent process. |

> [!NOTE]
> Single **Esc** keypresses or terminal escape sequences (such as arrow keys or cursor position reports) do **not** trigger an interrupt — two standalone `Esc` presses within `0.5s` are required.

---

## `User>` Prompt & Line Editing

| Hotkey | Action |
| :--- | :--- |
| **Left Arrow** / **Right Arrow** | Move cursor character-by-character within the input line (UTF-8 and East Asian double-width aware). |
| **Up Arrow** / **Down Arrow** | Cycle backward and forward through session command history. |
| **Backspace** | Delete the character to the left of the cursor. |
| **Delete** (`ESC[3~`) | Delete the character directly under the cursor. |
| **Enter** | Submit the current input line. |
| **Ctrl + C** | Cancel the current input line and return to a fresh `User>` prompt. |
| **Ctrl + D** (on empty line) | Save the active session and exit cleanly (equivalent to `exit` or `/exit`). |

---

## Interactive Menus (`/models`, `/sessions`, `/sessions all`)

| Hotkey | Action |
| :--- | :--- |
| **Up Arrow** / **Down Arrow** (or **Left** / **Right**) | Move selection cursor up or down in the paginated list. |
| **0–9** digits | Jump directly to a numbered entry. |
| **Backspace** | Edit the numeric jump buffer. |
| **Enter** | Confirm the selected model or session. |
| **Esc** / **Ctrl + C** | Cancel menu selection and return to `User>`. |

*(In `/sessions`, **j** / **k** and **q** are also supported on non-TTY / line-mode fallback prompts.)*

---

## Setup & Confirmation Prompts

| Context | Hotkey | Action |
| :--- | :--- | :--- |
| **Tool confirmation (`[y/N]`)** | **y** + **Enter** | Approve the tool call. |
| **Tool confirmation (`[y/N]`)** | **n** / **Enter** | Deny this single tool call (`Cancelled by user.`) and let the model continue. |
| **Tool confirmation (`[y/N]`)** | **Esc × 2** | Interrupt the entire request and return to `User>`. |
| **API key / OpenAI endpoint setup** | **Esc** or **Ctrl + C** | Cancel input and abort the setup prompt without saving. |
