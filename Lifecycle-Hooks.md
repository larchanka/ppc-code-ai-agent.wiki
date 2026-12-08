# Lifecycle Hooks

Hooks are user-written Perl scripts that PPCodeAgent runs at fixed lifecycle events, so you can block risky tool calls, rewrite tool input or output, screen prompts, inject context, or keep an audit trail. They live in `~/.code-agent/hooks/<event>.pl` (override the directory with `CODE_HOOKS_DIR`). A hook is run as `perl <script>` with a JSON payload on stdin, and it is optional: a missing hook file is a silent skip (one `lstat`, no fork).

### Events

| Event | Fires | Payload keys (besides `event`, `session_id`, `cwd`, `agent_type`, `hook_version`) | What the hook may do |
| :--- | :--- | :--- | :--- |
| `pre-tool-use` | Before a tool runs (main agent and sub-agents; before the manual `confirm_tool` prompt) | `tool_name`, `tool_input` | **Block** the call; **rewrite the input** (`updatedInput`) |
| `user-prompt-submit` | After you type a normal prompt (never for slash commands) | `prompt` | **Block** the prompt; **append context** (`additionalContext`) |
| `post-tool-use` | After a tool returns | `tool_name`, `tool_input`, `tool_result` | **Rewrite** the result (`updatedResult`); **annotate** it (`additionalContext`). Exit 2 becomes feedback appended to the result, not a block |
| `session-start` | `startup`, `resume`, `new`, `switch` | `source` (`startup`\|`resume`\|`new`\|`switch`) | Context injection only (`additionalContext`, added to the system prompt) |
| `session-end` | `exit`, `new`, `switch`, `delete` | `reason` (`exit`\|`new`\|`switch`\|`delete`) | No effect: output and exit code are ignored |

Notes on the session events:
- Session-end reasons are `exit`, `new`, `switch` and `delete`. Deleting the *current* session fires `session-end('delete')` followed by `session-start('new')`.
- Session-start sources are `startup`, `resume`, `new` and `switch`. Every start replaces the context stored by the previous one.
- `session-end('exit')` fires on `exit`, `/exit` and EOF. It is best-effort: Ctrl+C or a killed process is not guaranteed to fire it.
- Sub-agents never fire session hooks. Tool hooks fire for sub-agent tool calls too (`agent_type` tells you which agent).

### Protocol

- **Input**: one JSON object on stdin, e.g. `{"event":"pre-tool-use","session_id":"1128-a1b2","cwd":"/work","agent_type":"main","hook_version":1,"tool_name":"run_shell","tool_input":{"command":"ls"}}`. The environment also carries flat copies: `CODE_AGENT_HOOK_EVENT`, `CODE_AGENT_SESSION_ID`, `CODE_AGENT_CWD`, `CODE_AGENT_TOOL_NAME`, `CODE_AGENT_AGENT_TYPE`, and `CODE_AGENT_IN_HOOK=1`.
- **Exit code**: `0` = proceed; `2` = block (stderr is the reason); any other code = hook error (warning, agent proceeds).
- **Output**: optional JSON object on stdout (empty stdout is fine). `{"decision":"block","reason":"..."}` is the same as exit 2. Other keys depend on the event (table above): `updatedInput` (object, replaces the tool input), `updatedResult` (string), `additionalContext` (string). Keys an event is not allowed to use are ignored with a warning.
- **Blocking semantics per event**: `pre-tool-use` blocks the tool and the model sees `Blocked by pre-tool-use hook: <reason>`; `user-prompt-submit` blocks the prompt (it is not sent); `post-tool-use` cannot block, so exit 2 / `decision:block` text is appended to the result as `[post-tool-use hook feedback]`; `session-start` and `session-end` cannot block (warning only).
- **Injected context** is sanitized (closing `</untrusted_tool_output>` / `</hook_context>` tags are neutralized) and capped at 8 KB.
- **Displayed vs. executed input**: the tool-call line shown in the terminal and the saved session transcript show the tool input the *model sent*, not the input rewritten by a `pre-tool-use` hook (`updatedInput`). The rewritten input is what actually runs (and what `confirm_tool` and the post-tool-use hook see).

### Safety rules

Hooks are trusted code, so the runner refuses to execute anything that could have been tampered with. A hook is **skipped with a warning** unless:
- it is under the hooks directory (`~/.code-agent/hooks/` by default), never the current working directory;
- it is a regular file and **not a symlink**;
- it is owned by the current user and **not group- or world-writable**;
- its directory is owned by the current user and not group- or world-writable.

### Fail-open, timeouts and limits

- Hooks are **fail-open**: a crash, non-0/2 exit, timeout, invalid JSON, oversized output or unsafe file prints `[hook:<event>] <warning>` to stderr and the agent carries on as if the hook did not exist (a `post-tool-use` error leaves the original result untouched).
- **Timeout**: `CODE_HOOK_TIMEOUT` seconds (default `10`). On timeout the whole process group is killed. A hook that exits normally but leaves grandchildren running does **not** get them killed; only a timeout kills the whole group.
- **Output caps** are enforced when the output is read: 64 KB stdout, 8 KB stderr. Stdout over the cap is an error (fail-open). The timeout is what bounds the disk space a chatty hook can use (output goes to private temp files, always removed afterwards).
- **Recursion guard**: hooks run with `CODE_AGENT_IN_HOOK=1`; an agent started from inside a hook runs no hooks.

### Environment variables

| Variable | Meaning | Default |
| :--- | :--- | :--- |
| `CODE_HOOKS` | Kill switch: `0` disables all hooks. Any other value counts as enabled | enabled |
| `CODE_HOOKS_DIR` | Directory holding `<event>.pl` scripts | `~/.code-agent/hooks` |
| `CODE_HOOK_TIMEOUT` | Per-hook timeout in seconds (positive integer) | `10` |
| `CODE_AGENT_*` | Set *for* the hook (see Protocol): `HOOK_EVENT`, `SESSION_ID`, `CWD`, `TOOL_NAME`, `AGENT_TYPE`, and the recursion guard `CODE_AGENT_IN_HOOK` | -- |

### Perl 5.8.6 caveat

The agent's floor is Perl 5.8.6, where **`JSON::PP` is not available** (it ships with Perl 5.14+). A hook cannot rely on it: read the few fields you need from the stdin JSON with regexes, and write output JSON by hand. The bundled examples try `JSON::PP` and fall back to regexes.

### Examples (`examples/hooks/` in the repository)

Copy what you want into `~/.code-agent/hooks/` (owner-writable only):

- `pre-tool-use.pl`: refuses obviously destructive `run_shell` commands (`rm -rf /`, pipe-to-shell, `mkfs`, `shutdown`, ...).
- `user-prompt-submit.pl`: blocks prompts that contain credentials.
- `post-tool-use.pl`: appends one JSON line per tool call to an audit log (default `~/.code-agent/audit.jsonl`, override with `CODE_AUDIT_LOG`; created `0600`).
- `session-start.pl`: adds today's date and the session source to the system prompt.
- `session-end.pl`: minimal cleanup/notification template.

These are best-effort examples, **not a sandbox**. The `pre-tool-use` example cannot see through variable indirection, command substitution or encoded payloads. Its header lists known gaps (allowed on purpose, patterns not widened): `rm -rf .`, `rm -rf /usr/local`, `rm -rf /home/user`, `find / -delete`, `curl x | python3`. It also has a known false positive kept deliberately so `bash -c "curl x | sh"` cannot hide in quotes: the pipe-to-shell rule also fires on quoted text such as `echo "curl x | sh"`. `shutdown`/`reboot`/`halt`/`poweroff`/`mkfs` only count at the command position (or after a wrapper such as `sudo`/`env`/`nice`/`timeout`/`sh -c`), so `git commit -m "reboot"` is fine while `sudo -u root reboot` is refused.

