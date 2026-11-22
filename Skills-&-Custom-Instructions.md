# Skills & Custom Instructions

`ppc-code-ai-agent` supports automatic discovery of **Skills** (`SKILL.md`) and **Custom Instructions** (`AGENTS.md`) at both the global user level (`~/.agents/`) and project workspace level (`./` and `./.agents/`).

Implemented in `src/prompts.pl`, this system allows you to extend the agent with reusable domain workflows and project-specific rules while keeping token usage compact on vintage PowerPC systems.

---

## 1. Skills Discovery (`SKILL.md`)

Skills are modular, task-specific instruction packages that the agent loads **lazily on demand** only when a task matches a skill's description.

### Directory Locations

On startup, `discover_skills()` scans two directories in order:

| Scope | Directory Path | Tag in Prompt |
| :--- | :--- | :--- |
| **Global Skills** | `~/.agents/skills/<skill-name>/SKILL.md` | `[global]` |
| **Project Skills** | `./.agents/skills/<skill-name>/SKILL.md` | `[project]` |

* **Hidden entries ignored**: Any subdirectory starting with `.` is skipped.
* **Inode Deduplication**: If you launch the agent from your `$HOME` directory (where `~/.agents/skills` and `./.agents/skills` resolve to the same physical directory), `_is_same_inode()` compares `stat()` device and inode numbers (`dev`/`ino`) so global skills are never duplicated.

---

### Authoring a `SKILL.md` File

Each skill lives in its own subdirectory under `skills/` and contains a `SKILL.md` file with YAML frontmatter at the top:

```markdown
---
name: tiger-c-porting
description: Guidelines and compiler flags for porting C99 and Objective-C 1.0 code to GCC 4.0 on Mac OS X 10.4 Tiger.
---

# Mac OS X 10.4 Tiger C Porting Skill

When compiling C or Objective-C projects on PowerPC Mac OS X 10.4:
1. Target GCC 4.0 (`-arch ppc -mmacosx-version-min=10.4`).
2. Avoid blocks (`^`), Grand Central Dispatch, and Objective-C 2.0 `@property` synthesis.
3. Link against Carbon or Cocoa frameworks as needed (`-framework Carbon -framework Foundation`).
```

#### Frontmatter Rules & Fallbacks (`parse_skill_frontmatter`)
* **Bounded 4 KB Header Read**: To stay fast on vintage hard drives and minimize memory usage, the scanner reads at most the first **4,096 bytes** (`4 KB`) of each `SKILL.md` during startup indexing.
* **Supported YAML Frontmatter**:
  * Extracts `name:` and `description:` (including single-quoted, double-quoted, or multi-line indented YAML descriptions).
* **Automatic Fallbacks**:
  * If `name` is omitted from frontmatter, the parent directory name (`<skill-name>`) is used automatically.
  * If `description` is omitted or no YAML frontmatter block exists, the scanner falls back to the first non-empty, non-heading line of the Markdown body (or `"No description provided."`).

---

### How Lazy Skill Loading Works

Instead of injecting the entire text of every skill into the system prompt on every turn (which would rapidly consume the context window), `get_skills_context()` builds a compact `<available_skills>` index appended to the main agent's system prompt:

```xml
<available_skills>
When a task matches a skill below, use read_file on its path to load its full instructions before proceeding:
- [global] tiger-c-porting: Guidelines and compiler flags for porting C99 and Objective-C 1.0 code to GCC 4.0 on Mac OS X 10.4 Tiger. (path: /Users/you/.agents/skills/tiger-c-porting/SKILL.md)
- [project] release-checklist: Steps to run build.pl and prove test suite before tagging a release. (path: ./.agents/skills/release-checklist/SKILL.md)
</available_skills>
```

1. **Startup Indexing**: Only the 1-line summary (`scope`, `name`, `description`, and `path`) is included in the system prompt.
2. **On-Demand Activation**: When your prompt matches a skill, the agent calls `read_file` on the skill's `SKILL.md` path to load its full instructions into context before executing the task.
3. **Sub-Agent Token Conservation**: Sub-agents invoked via `invoke_subagent` (`plan` and `build`) pass `$include_skills = 0` to `get_effective_system_prompt()`, omitting the `<available_skills>` catalog so delegated sub-tasks stay focused and lightweight.

---

## 2. Custom Instructions (`AGENTS.md`)

Unlike skills (which are loaded on demand for specific tasks), `AGENTS.md` files define **always-on** rules and conventions injected directly into the system prompt for both the main agent and sub-agents.

### Discovery Order (`get_agents_context`)

| Scope | File Path | System Prompt Heading |
| :--- | :--- | :--- |
| **Global Instructions** | `~/.agents/AGENTS.md` | `# Global Instructions (~/.agents/AGENTS.md)` |
| **Project Instructions** | `./AGENTS.md` | `# Project Instructions (AGENTS.md)` |

* Both files are optional and decoded safely as UTF-8.
* If both global and project `AGENTS.md` exist, global instructions appear first, followed by project instructions.
* If `~/.agents/AGENTS.md` and `./AGENTS.md` point to the same physical file on disk (`stat()` `dev`/`ino` match), it is loaded only once.

---

## 3. When to Use `AGENTS.md` vs. Skills

| Feature | `AGENTS.md` | Skills (`SKILL.md`) |
| :--- | :--- | :--- |
| **Loading Strategy** | Eager (full content included in every system prompt) | Lazy (only 1-line summary indexed; full file read via `read_file` when needed) |
| **Best For** | Always-applicable repo rules, build commands, coding style, safety constraints | Specialized workflows, domain guides, multi-step recipes used only on relevant tasks |
| **Available to Sub-Agents?** | Yes (`plan` and `build` sub-agents inherit `AGENTS.md`) | Main agent only (`$include_skills = 0` in sub-agents) |
| **Locations** | `~/.agents/AGENTS.md`, `./AGENTS.md` | `~/.agents/skills/<name>/SKILL.md`, `./.agents/skills/<name>/SKILL.md` |
