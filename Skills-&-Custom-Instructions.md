# Skills & Custom Instructions

**PPCodeAgent** (`ppc-code-ai-agent`) supports automatic discovery of **Skills** (`SKILL.md`) and **Custom Instructions** (`AGENTS.md`) at both the global user level (`~/.agents/`) and the project workspace level (`./` and `./.agents/`).

Implemented in pure **Perl 5.8.6** (`src/prompts.pl`) with zero CPAN dependencies, this mechanism extends PPCodeAgent with reusable domain workflows and repository-specific rules while keeping startup I/O, token overhead, and memory usage tight across constrained and legacy Unix systems — from vintage **PowerPC Macs (Mac OS X 10.4 Tiger / 10.5 Leopard)** to **minimal and legacy Linux distributions** (Alpine Linux, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi) and **modern macOS/Linux**.

---

## 1. Prompt Composition Order (`get_effective_system_prompt`)

Before every model request, `get_effective_system_prompt()` composes the active system prompt in a deterministic sequence:

1. **Base System Prompt + Dynamic `<system_environment>` Rules**: Built by `build_system_prompt()` (or `build_subagent_prompt()` for sub-agents), combining core editing, tool-boundary, and security rules with the host machine's detected OS, CPU, shell/userland, HTTPS, and Perl/Python toolchain rules from `~/.code-agent/system.info` (`src/system_info.pl`).
2. **Current Date & Time**: Appends `Current date and time: ...` (`get_current_datetime_string()`).
3. **Custom Instructions (`AGENTS.md`)**: Eagerly appends global (`~/.agents/AGENTS.md`) and project (`./AGENTS.md`) instructions when present and non-empty. Included for both the main agent and sub-agents.
4. **Skills Index (`<available_skills>`)**: Appends a compact 1-line-per-skill index for lazy on-demand loading. Included for the main agent (`$include_skills = 1`), and **omitted for sub-agents** (`$include_skills = 0`) to conserve turn budgets and context tokens.

---

## 2. Skills Discovery (`SKILL.md`)

Skills are modular, task-specific instruction packages loaded **lazily on demand** only when a user request matches a skill's description.

### Directory Locations (`discover_skills`)

`discover_skills()` scans two directories in order, sorting entries alphabetically within each scope:

| Scope | Directory Path | Tag in Prompt |
| :--- | :--- | :--- |
| **Global Skills** | `~/.agents/skills/<skill-name>/SKILL.md` | `[global]` |
| **Project Skills** | `./.agents/skills/<skill-name>/SKILL.md` | `[project]` |

* **Hidden entries ignored**: Any entry starting with `.` is skipped, as are non-directories and subdirectories lacking a `SKILL.md` file.
* **Inode Deduplication**: If you launch the agent from `$HOME` (where `~/.agents/skills` and `./.agents/skills` point to the same physical directory), `_is_same_inode()` compares `stat()` `(dev, ino)` pairs so global skills are never indexed twice.

---

### Authoring a `SKILL.md` File

Each skill lives in its own subdirectory under `skills/` and contains a `SKILL.md` file with optional YAML frontmatter at the top:

```markdown
---
name: portable-shell-scripts
description: Guidelines for writing POSIX-portable shell scripts that run cleanly across BusyBox/Alpine Linux, BSD/Mac OS X Tiger, and GNU Linux.
---

# Portable Shell Scripting Skill

When writing shell scripts for constrained or mixed Unix environments:
1. Target POSIX `#!/bin/sh` unless Bash 4+ features are verified in `<system_environment>`.
2. Avoid GNU-only extensions (`grep -P`, `sed -i` without portable backup handling) when targeting BSD or BusyBox userlands.
3. Validate syntax with `sh -n <script>` before execution.
```

#### Frontmatter Budget, Parsing & Fallbacks (`parse_skill_frontmatter`)
* **Bounded 4,096-Byte (`4 KB`) Header Read**: To stay fast on slow disks and bounded in RAM on low-memory systems, the scanner reads at most the first **4,096 bytes** (`4 KB`) of each `SKILL.md` during indexing, decoded safely as UTF-8 (`FB_DEFAULT`). Keep frontmatter (`--- ... ---`) near the top of the file so it always fits inside the 4 KB window.
* **Supported YAML Frontmatter**:
  * Case-insensitive `name:` and `description:` keys.
  * Strips matching single or double quotes and normalizes internal whitespace.
  * Supports multi-line indented `description:` continuations (including YAML `>` and `|` block indicators).
* **Automatic Fallbacks**:
  * If `name` is omitted from frontmatter, the parent directory name (`<skill-name>`, or `skill` if unavailable) is used automatically.
  * If `description` is omitted or no YAML frontmatter block exists, `_first_body_summary_line()` falls back to the first non-empty line of the Markdown body that is not a heading (`#`) or horizontal rule (`---`), or `"No description provided."` if none exists.

---

### How Lazy Skill Loading Works

Instead of injecting the entire body of every skill into the system prompt on every turn (which would bloat context and RAM), `get_skills_context()` builds a compact `<available_skills>` index appended to the main agent's system prompt:

```xml
<available_skills>
When a task matches a skill below, use read_file on its path to load its full instructions before proceeding:
- [global] portable-shell-scripts: Guidelines for writing POSIX-portable shell scripts that run cleanly across BusyBox/Alpine Linux, BSD/Mac OS X Tiger, and GNU Linux. (path: /home/user/.agents/skills/portable-shell-scripts/SKILL.md)
- [project] release-checklist: Steps to run build.pl and prove test suite before tagging a release. (path: ./.agents/skills/release-checklist/SKILL.md)
</available_skills>
```

1. **Compact Indexing**: Only the single-line summary (`scope`, `name`, `description`, and `path`) enters the system prompt.
2. **On-Demand Activation**: When a task matches a listed local skill, the agent calls `read_file` on its `SKILL.md` path to load the full instructions before acting. When a task matches a remote MCP 2.0 skill (`[mcp:<server>] ... (uri: ...)` discovered via `skills/list`), the agent calls `mcp_read_resource` (`resources/read`).
3. **Sub-Agent Token Conservation**: Both `plan` and `build` sub-agents invoked via `invoke_subagent` pass `$include_skills = 0` to `get_effective_system_prompt()`, omitting `<available_skills>` so delegated sub-tasks stay focused and lightweight.

---

## 3. Custom Instructions (`AGENTS.md`)

Unlike skills (loaded lazily when relevant), `AGENTS.md` files define **always-on** rules and conventions injected directly into the system prompt for both the main agent and sub-agents.

### Discovery Order (`get_agents_context`)

| Scope | File Path | System Prompt Heading |
| :--- | :--- | :--- |
| **Global Instructions** | `~/.agents/AGENTS.md` | `# Global Instructions (~/.agents/AGENTS.md)` |
| **Project Instructions** | `./AGENTS.md` | `# Project Instructions (AGENTS.md)` |

* Both files are optional, decoded safely as UTF-8 (`FB_DEFAULT`), and whitespace-trimmed (missing or blank files are omitted).
* When both exist, global instructions appear first, followed by project instructions.
* If `~/.agents/AGENTS.md` and `./AGENTS.md` resolve to the same physical file on disk (`_is_same_inode()` checks `stat()` `dev`/`ino`), the file is injected only once.
* Unlike `SKILL.md` frontmatter indexing, `AGENTS.md` files are read in full (`read_agents_file()`), so keep them concise to preserve context window headroom on long sessions.

---

## 4. When to Use `AGENTS.md` vs. Skills

| Feature | `AGENTS.md` | Skills (`SKILL.md`) |
| :--- | :--- | :--- |
| **Loading Strategy** | Eager (full file injected into every system prompt) | Lazy (1-line summary indexed from first **4,096 bytes**; full file read via `read_file` on demand) |
| **Best For** | Always-applicable repo rules, build/test commands, coding standards, safety constraints | Specialized workflows, porting guides, multi-step recipes used only on matching tasks |
| **Available to Sub-Agents?** | Yes (`plan` and `build` sub-agents inherit `AGENTS.md` alongside `<system_environment>`) | Main agent only (`$include_skills = 0` in sub-agents) |
| **Locations** | `~/.agents/AGENTS.md`, `./AGENTS.md` | `~/.agents/skills/<name>/SKILL.md`, `./.agents/skills/<name>/SKILL.md` |

---

## Related Documentation

* **[Architecture & Internals](Architecture-&-Internals)** — How `src/system_info.pl` and `src/prompts.pl` generate environment-aware prompts.
* **[Tools Reference](Tools-Reference)** — Details on `read_file` and `invoke_subagent` (`plan` / `build`) tool boundaries.
