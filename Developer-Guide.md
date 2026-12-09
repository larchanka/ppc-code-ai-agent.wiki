# Developer Guide

This guide covers contributing to **PPCodeAgent** (`ppc-code-ai-agent`), working with the 17-module build system, enforcing the **Perl 5.8.6 compatibility floor**, running the 49 automated test suites, CI workflows, and maintaining codebase context graphs.

PPCodeAgent is engineered to stay **lightweight (~9–15 MB RAM)**, **portable**, and **environment-aware** with **zero CPAN dependencies** across constrained and legacy Unix systems — from vintage **PowerPC Macs (Mac OS X 10.4 Tiger / 10.5 Leopard)** to **minimal and legacy Linux distributions** (Alpine Linux, antiX, Tiny Core, Debian Minimal, Puppy Linux, Raspberry Pi) as well as **modern macOS and Linux**.

---

## 1. Development Workflow & Modular Build System

### Modifying Code
Always edit the **18 modular source files** in `src/*.pl`. **Never edit `code-agent.pl` directly**, as it is a generated standalone distribution artifact assembled by `build.pl`.

`build.pl` concatenates the 18 modules in explicit manifest order:
`src/header.pl`, `src/system_info.pl`, `src/prompts.pl`, `src/json.pl`, `src/transport.pl`, `src/providers.pl`, `src/models_menu.pl`, `src/session_store.pl`, `src/session.pl`, `src/sessions_menu.pl`, `src/hooks.pl`, `src/tools.pl`, `src/subagents.pl`, `src/mcp.pl`, `src/terminal.pl`, `src/markdown.pl`, `src/ui.pl`, `src/main.pl`.

```bash
# 1. Edit the relevant module in src/ (e.g. src/system_info.pl)
# 2. Assemble code-agent.pl (sets 0755 permissions, runs perl -c, renames atomically)
perl build.pl

# 3. Verify source-to-artifact synchronization (non-destructive)
perl build.pl --check

# 4. Verify Perl syntax directly
perl -c code-agent.pl
```

`build.pl` also accepts optional `--src-dir <dir>` (`-s`) and `--output <file>` (`-o`) flags for custom build targets.

---

## 2. Running Tests

The test suite lives in `t/` and uses standard Perl `Test::More`. There are currently **49 test suites** covering **3,219 assertions**.

```bash
# Run the full test suite
prove -I. t/*.t

# Run specific test suites in verbose mode
prove -v -I. t/system_info.t
prove -v -I. t/sessions_menu.t
prove -v -I. t/build.t
```

### Self-Healing Test Suite
Test scripts in `t/` detect when `code-agent.pl` is missing on disk and invoke `build.pl` on demand, allowing fresh checkouts to run tests immediately.

### Mock Curl Transport (`t/mock_curl.pl`)
Tests point `$ENV{CODE_CURL}` (with legacy fallback `$ENV{CLAUDE_CURL}`) to a lightweight mock `curl` script so standard test runs make zero live network or API calls.

---

## 3. Perl 5.8.6 Compatibility Floor (`scripts/check_minimum_version.pl`)

**Mac OS X 10.4 Tiger (stock Perl 5.8.6)** is enforced as the strict language and standard-library compatibility floor. Keeping every module strictly within core Perl 5.8.6 guarantees that `code-agent.pl` runs with **zero CPAN installs** everywhere — on vintage PowerPC Macs, minimal Linux boxes (Alpine, Tiny Core, Debian Minimal, antiX, Raspberry Pi), and modern macOS/Linux.

```bash
# Verify strict Perl 5.8.6 compatibility across the repository
perl scripts/check_minimum_version.pl --perl 5.008006 code-agent.pl build.pl scripts/check_minimum_version.pl src/*.pl scripts/*.pl

# Optional: include rule attribution if Perl::MinimumVersion / perlver is installed
perl scripts/check_minimum_version.pl --perl 5.008006 --blame code-agent.pl build.pl scripts/check_minimum_version.pl src/*.pl scripts/*.pl
```

The checker always runs its zero-dependency pure-Perl static scanner, and automatically layers PPI AST analysis via `Perl::MinimumVersion` when installed (as in CI). Forbidden post-5.8.6 features include:
* Explicit `use 5.010+` or `use feature` pragmas
* Defined-or operators (`//` and `//=`)
* `state` variables and the `say` keyword
* Smartmatch (`~~`) and `given`/`when`
* Named regular expression captures (`(?<name>...)`)
* Postfix dereference (`->@*`, `->%*`, etc.)

---

## 4. Hardware Detection Utility (`scripts/detect_system_info.pl`)

You can run the cross-platform environment profiler directly from the command line on macOS, PowerPC, or Linux:

```bash
# Display formatted 80-column ASCII table
perl scripts/detect_system_info.pl

# Output plain key-value pairs (Key: Value)
perl scripts/detect_system_info.pl --plain

# Output structured JSON
perl scripts/detect_system_info.pl --json

# Save to the default profile path (~/.code-agent/system.info)
perl scripts/detect_system_info.pl --save

# Save to a custom profile path (alias: --write / -w)
perl scripts/detect_system_info.pl --file ~/.code-agent/system.info
```

---

## 5. Continuous Integration (GitHub Actions)

Two GitHub Actions workflows live under `.github/workflows/`:

* **`test.yml`** *(runs on pushes and PRs to `main`)*:
  * **`static-compatibility`**: Installs `libperl-minimumversion-perl`, builds `code-agent.pl`, verifies `perl build.pl --check`, runs `scripts/check_minimum_version.pl --perl 5.008006 --blame`, and executes `prove -I. t/*.t`.
  * **`test`**: Builds `code-agent.pl`, verifies `perl build.pl --check`, and runs all 49 test suites on Ubuntu's modern Perl.
  * **`test-perl-58`**: Installs **Perl 5.8** via `shogo82148/actions-setup-perl`, builds `code-agent.pl`, verifies `perl build.pl --check`, and executes the full test suite directly under Perl 5.8.
* **`release.yml`** *(runs on `v*` tag pushes)*:
  * Builds `code-agent.pl`, verifies `perl build.pl --check`, and runs `prove -I. t/*.t`.
  * Packages `Install.command`, `modern-install.command`, `build.pl`, `src/`, `code-agent.pl`, `curl`, `cacert.pem`, `README.txt`, and `LICENSE` into `.zip` and `.tar.gz` release archives and publishes a GitHub Release with generated release notes.

---

## 6. Codebase Context & Symbol Graphs

The repository maintains an automated AST symbol and call graph inside `.context_cache/` and `context/` for AI agents and contributors. After creating, modifying, or deleting code, refresh and verify context documentation:

```bash
# 1. Rescan AST and update dependency & symbol graphs
python3 ~/.gemini/config/skills/codebase-context-generator/scripts/ast_scanner.py --root .
python3 ~/.gemini/config/skills/codebase-context-generator/scripts/dependency_graph.py --manifest .context_cache/ast_manifest.json
python3 ~/.gemini/config/skills/codebase-context-generator/scripts/symbol_graph.py \
  --manifest .context_cache/ast_manifest.json \
  --save-graph .context_cache/symbol_graph.json \
  --export-signatures context/signatures.md

# 2. Verify documentation integrity and markdown links
python3 ~/.gemini/config/skills/codebase-context-generator/scripts/verify_context.py --root .
```

---

## Related Documentation

* **[Architecture & Internals](Architecture-&-Internals)** — Detailed breakdown of all 18 source modules, `MiniJSON`, and `src/system_info.pl`.
* **[Platforms & Benchmarks](Platforms-&-Benchmarks)** — Hardware tiers, minimal Linux targets, and the 8-point real-world benchmark checklist.
* **[Tools Reference](Tools-Reference)** — Exact contracts for all 9 native tools and remote MCP dispatch.
