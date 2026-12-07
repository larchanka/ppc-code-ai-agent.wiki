# Platforms & Benchmarks

**PPCodeAgent** (`ppc-code-ai-agent`) is a **lightweight, portable, environment-aware AI coding agent** — *"a modern AI coding agent that doesn't need a modern computer."* Built in 100% pure **Perl 5.8.6** with **zero CPAN dependencies**, it runs inside a **~9–15 MB RAM** Perl process across vintage Macs, minimal and legacy Linux distributions, and modern Unix workstations.

> **Status Legend**: This page strictly separates **Verified** platforms (tested on real hardware) from **Target / Planned** and **Experimental** platforms slated for upcoming benchmark runs. Unverified Linux tiers are explicitly marked as targets rather than completed benchmarks.

---

## 1. Flagship Proof Point: Full Game Built on a PowerPC G4 (Verified)

PPCodeAgent's strongest real-world demonstration to date ran on a **PowerPC G4 running Mac OS X 10.5 Leopard** (stock **Perl 5.8.8**):

* **Real End-to-End Task**: Rather than stopping at a "hello world" boot test, PPCodeAgent orchestrated autonomous **`plan`** and **`build`** sub-agents (`invoke_subagent`) to design, implement, and debug a **complete playable game** directly on the PowerPC G4.
* **Why It Matters**: It proves that a ~9–15 MB pure-Perl client can sustain multi-turn agentic workflows, isolated sub-agent delegation, tool execution, and environment-aware code generation on 20-year-old hardware where Node.js, Electron, and Python 3 agents cannot run.
* **Strict Compatibility Floor**: While Leopard ships stock **Perl 5.8.8**, PPCodeAgent enforces **Mac OS X 10.4 Tiger** (stock **Perl 5.8.6**) as its strict language and standard-library compatibility floor — verified in CI via `scripts/check_minimum_version.pl`. On both Tiger and Leopard, `./Install.command` deploys a precompiled, statically-linked PowerPC `curl` binary (OpenSSL 1.0.2u, **TLS 1.2 & TLS 1.3**) alongside Mozilla's `cacert.pem` bundle.

---

## 2. Platform Support & Target Matrix

Vintage PowerPC Macs prove the compatibility floor; minimal and legacy Linux distributions extend that same zero-dependency design into practical low-RAM servers, older laptops, and embedded boards.

| Platform / Distribution | Status | Prerequisites & Platform Notes |
| :--- | :--- | :--- |
| **Mac OS X 10.4 Tiger / 10.5 Leopard** *(PowerPC G3 / G4 / G5)* | **Verified** *(Baseline & Flagship)* | Stock **Perl 5.8.6** (Tiger) / **Perl 5.8.8** (Leopard) + bundled PowerPC TLS 1.2/1.3 `curl` and `cacert.pem` installed by `./Install.command`. Verified on real hardware, including a full game built end-to-end on a PowerPC G4 Leopard machine. |
| **Modern macOS** *(Intel / Apple Silicon)* | **Verified** | Uses system `perl` and system `curl` via `./modern-install.command` or direct `perl code-agent.pl`. |
| **Modern Linux** *(Debian, Ubuntu, Fedora, Arch, etc.)* | **Verified** | Uses system `perl` and system `curl` via `./modern-install.command` or direct `perl code-agent.pl`. |
| **Alpine Linux** | **Target — Primary Next Benchmark** | Ultra-minimal musl/BusyBox distribution; ideal test of minimal dependencies and footprint on **512 MB RAM**. **Caveat**: minimal Alpine images omit Perl and `curl` by default — install `apk add perl curl bash` (for `./modern-install.command`) or `apk add perl curl` (for direct `perl code-agent.pl`). |
| **antiX Linux** | **Target / Planned** | Lightweight Debian-based Linux supporting older and **32-bit x86** hardware. Verify `perl` (5.8.6+) and TLS-capable `curl` are installed (`apt-get install perl curl`). |
| **Tiny Core Linux** | **Target / Planned** *(Extreme)* | Minimal RAM/disk stress test for the 128–256 MB tier. Requires loading Perl and `curl` extensions and typically running `perl code-agent.pl` directly without `bash`. |
| **Debian Minimal** | **Target / Planned** *(Control Baseline)* | Headless, no-GUI server control baseline for comparing minimal Linux setups against standard server packaging (`apt-get install perl curl`). |
| **Puppy Linux** | **Target / Planned** | Lightweight live/desktop distribution for aging PCs. Verify `perl` 5.8.6+ and TLS `curl` availability in the chosen Puppy variant. |
| **Raspberry Pi** *(Raspberry Pi OS / Debian ARM / Alpine ARM)* | **Target / Planned** | Practical constrained ARM SBC environment (512 MB+ boards). Uses distribution `perl` and `curl`. |
| **OpenWrt** | **Experimental** | Extreme embedded/network-appliance scenario. Requires installing `perl` and `curl` packages plus sufficient flash/tmpfs space for working files and session JSON. |

> **Minimal Linux Prerequisite Caveat**: Unlike macOS or full desktop Linux installs, ultra-minimal Linux images (especially **Alpine Linux**, **Tiny Core**, and **OpenWrt**) do **not** guarantee that `perl`, `curl`, or `bash` are pre-installed. Note also that `./modern-install.command` uses `#!/bin/bash`, whereas direct execution (`perl code-agent.pl`) requires only core `perl` (5.8.6+, zero CPAN modules) and TLS-capable `curl`. See the [Installation Guide](Installation-Guide) for direct execution instructions.

---

## 3. Hardware & RAM Tiers

Real-world testing is organized into verified baselines plus three constrained-hardware benchmark tiers:

| Tier | Representative Hardware / OS | RAM Budget | Status |
| :--- | :--- | :--- | :--- |
| **Modern Desktop / Server** | Modern macOS (Intel / Apple Silicon), modern Linux | 4 GB+ | **Verified** |
| **PowerPC Flagship** | PowerPC G4 / G5 on Mac OS X 10.4 Tiger / 10.5 Leopard *(e.g. iBook G4 `PowerBook6,5`, PowerBook, Power Mac)* | 512 MB – 1.5 GB | **Verified** *(incl. full game built on G4 Leopard)* |
| **Standard Legacy** | Older x86 / x64 laptop or desktop running Linux | **2 GB** | **Target / Planned** |
| **Constrained** | Raspberry Pi, older PC, or **Alpine Linux** | **512 MB** | **Primary Next Benchmark Target** |
| **Extreme** | Minimal Linux (Alpine, Tiny Core, Debian Minimal) | **128–256 MB** | **Target / Planned** |

**Planned Benchmark Sequence**:
1. **First**: **Alpine Linux on 512 MB RAM** — minimal OS, tight memory budget, remote LLM inference, and full agentic execution with sub-agents completing a real coding task.
2. **Next**: **Extreme 128–256 MB RAM** — pushing minimal Linux environments (Alpine / Tiny Core / Debian Minimal) to measure where the lower bound sits for completing real work without OOM failures.

---

## 4. Honest Resource Accounting

Benchmark numbers for an AI coding agent are only meaningful when local overhead, child commands, external servers, and remote model inference are accounted for separately:

| Component | Where It Runs | Typical Footprint & PPCodeAgent Controls |
| :--- | :--- | :--- |
| **LLM Inference** | **Remote** (Anthropic Claude, Google Gemini, or a LAN OpenAI-compatible server like Ollama / `llama.cpp` / LocalAI) | **0 local GPU/VRAM** on the host machine. Network traffic is plain HTTPS/HTTP JSON payloads via `curl`. |
| **Main Agent Process (`code-agent.pl`)** | **Local** (single pure-Perl process) | **~9–15 MB RAM** typical RSS. Covers REPL, VT100 line editor, `MiniJSON`, session persistence (`~/.code-agent/sessions/`), context compaction (`100,000` chars / `10` turns default), and in-process tools (`read_file`, `write_file`, `edit_file`, `list_dir`, `grep`, `glob`). |
| **Sub-Agents (`invoke_subagent`)** | **Local (in-process)** inside the same Perl process | Runs with a temporary isolated message list (capped at **50 turns**, no nested recursion) and returns only its final text summary to the parent session — adding temporary history RAM while active, then releasing it on completion. |
| **Child Processes (`run_shell`, `curl`)** | **Local (short-lived / forked children)** | Measured **separately** from main Perl RSS. `run_shell` executes in an isolated process group (`setsid`) with default `30s` timeout (`CODE_SHELL_TIMEOUT`) and `8 KB` output cap (`CODE_SHELL_MAX_OUTPUT`). `fetch_url` uses `curl` capped at `32 KB` (`CODE_FETCH_MAX_OUTPUT`, `15s` timeout). Heavy compilers, Git repos, or test suites launched by `run_shell` consume their own RAM. |
| **Remote MCP Servers** | **External** (remote host, LAN machine, or separate localhost daemon) | Measured **separately**. PPCodeAgent connects over HTTP/SSE JSON-RPC 2.0 (`src/mcp.pl`, `20s` timeout); any MCP server process running on the same box adds its own memory footprint independently of PPCodeAgent. |

---

## 5. Environment Awareness: Detected Fields vs. Heuristic Rules

A core benchmark criterion is whether generated scripts and commands actually work on the host machine. PPCodeAgent achieves this via `src/system_info.pl` (persisted to `~/.code-agent/system.info` and viewable via `/sysinfo` or `perl scripts/detect_system_info.pl`). For accurate benchmarking, note the exact boundary between **directly detected fields** and **heuristic prompt rules**:

* **7 Directly Detected Fields (`detect_system_info()`)**:
  1. `OS` (`sw_vers` + `uname` on macOS; `/etc/os-release` `PRETTY_NAME` + `uname` on Linux)
  2. `Host` (`uname -n`, `uname -m`)
  3. `CPU` (`sysctl` `hw.machine` / `machdep.cpu.brand_string` / `hw.ncpu` on macOS, detecting PowerPC G3/G4/G5 & Apple Silicon; `/proc/cpuinfo` on Linux)
  4. `RAM` (`sysctl` `hw.memsize` / `hw.physmem` on macOS; `/proc/meminfo` `MemTotal` on Linux)
  5. `Bash` (`bash --version`, or `Unknown` when `bash` is not installed)
  6. `Perl` (running `$^V` and `$Config{archname}`)
  7. `Python` (probed across `$PATH` and standard bin directories; `Not installed` if absent)
* **Heuristic `<system_environment>` Rules (`format_system_environment_rules()`)**:
  * **Shell & Userland**: Flags `Bash` major version `< 4` (or `Unknown`) as lacking `declare -A` and `|&`, and heuristically labels the host **GNU userland** (`sed -i`, `grep -P` supported) when `OS` matches `Linux|GNU`, or **BSD userland** (`sed -i ''`, `find .`, no `grep -P`) otherwise.
    > **Minimal Linux Benchmark Note**: BusyBox-based distributions (Alpine Linux, Tiny Core, OpenWrt) match `Linux` in `OS`, triggering the GNU userland heuristic even when BusyBox `grep`/`sed` omit GNU-only flags such as `grep -P`. Checking how the agent handles BusyBox vs GNU flags is an explicit focus of Check #8 below.
  * **HTTPS / `curl`**: `detect_system_info()` does **not** probe `curl` directly. Instead, `_format_env_https()` inspects `OS`, `CPU`, and `Host` for legacy PowerPC / Mac OS X 10.0–10.6 / Darwin 1–10 signatures and injects either `"$CODE_CURL" --cacert "$CODE_CACERT"` guidance (for vintage Macs) or standard system `curl` guidance.
  * **Toolchain**: Emits Python 2.3 hints (`except X, e:`, `urllib2`, no f-strings, GCC 4.0) when Python 2.3 is detected, dual Python 2/3 (`python3`) hints when both are present, or the detected Perl/Python versions directly.

See [Architecture & Internals](Architecture-&-Internals) for implementation details.

---

## 6. 8-Point Honest Real-World Benchmark Checklist

Benchmarks evaluate **useful, end-to-end coding tasks** — never synthetic microbenchmarks or boot-only screenshots. Run all 8 checks on every target system and RAM tier:

1. **Startup & Connectivity**: Verify the agent starts cleanly (`perl code-agent.pl` or `code`), loads `~/.code-agent/env`, initializes raw VT100 input, and completes a TLS 1.2/1.3 API request (or LAN OpenAI-compatible request).
2. **Main Process RAM**: Measure idle and active resident memory (RSS) of the main Perl process (target range: **~9–15 MB**).
3. **Child Process & Sub-Agent Memory**: Measure memory used separately by child commands (`run_shell`, `curl`), temporary in-process sub-agent history (`plan`/`build`), and any external MCP servers.
4. **Minimal Dependency Audit**: Record the exact packages required on top of a clean base OS image (e.g. `perl`, `curl`, optional `bash` for the installer, `git` if used by the task) and confirm zero CPAN installs.
5. **Git & Shell Execution**: Verify `run_shell` executes shell and Git commands cleanly, respects `CODE_SHELL_TIMEOUT` (`30s`) and `CODE_SHELL_MAX_OUTPUT` (`8 KB`), and cleans up child process groups without zombie hangs.
6. **End-to-End Program Creation & Execution**: Task the agent with writing a small, useful script or utility, running it via `run_shell`, verifying its output/tests, and fixing any error until a working result is produced.
7. **Low-Memory & Long-Session Stability**: Observe behavior under tight RAM budgets (512 MB and 128–256 MB tiers), including multi-turn sessions and `/compact` (or automatic compaction at `100,000` chars / `10` turns), confirming no OOM kills or runaway memory growth.
8. **Environment-Aware Code Generation**: Confirm the agent reads `<system_environment>` (generated from `~/.code-agent/system.info`) and honors the host's actual constraints — OS, CPU, RAM, shell/userland (BSD vs GNU/BusyBox), and available Perl/Python runtimes — so generated code runs on the target machine without manual porting.

### Consistent RSS Measurement Commands

To keep measurements comparable across macOS, PowerPC, and minimal Linux:

```bash
# RSS (in KB) on macOS & standard Linux (procps):
ps -o pid,rss,vsz,comm -p <AGENT_PID>

# Resident memory breakdown on Linux, including Alpine / BusyBox (no procps needed):
grep -E '^(Name|VmRSS|VmPeak|VmSize):' /proc/<AGENT_PID>/status
```

Record **main Perl process RSS** separately from peak child-process RSS and any locally hosted MCP server RSS.

---

## 7. "Can It Run On This?" — Public Showcase Series

The benchmark roadmap doubles as a practical demonstration format — **"Can it run on this?"**: take an aging, unusual, or low-RAM machine, install an appropriate Unix/Linux OS, run PPCodeAgent, and give it a **real coding task** to complete end-to-end:

* **PowerPC G4 (Mac OS X 10.5 Leopard)** — Build a complete playable game end-to-end using autonomous sub-agents *(Verified — flagship showcase)*.
* **Alpine Linux on 512 MB RAM** — Build, test, and run a standalone CLI utility inside a minimal musl/BusyBox environment with remote LLM inference *(Primary next benchmark & demo)*.
* **Legacy 32-bit x86 Linux (e.g., antiX Linux)** — Write and execute a practical system script on aging 32-bit PC hardware *(Planned)*.
* **Raspberry Pi (512 MB+ ARM SBC)** — Complete a real Git-backed coding task over SSH with a ~9–15 MB local agent footprint *(Planned)*.
* **Minimum Viable Environment Challenge (128–256 MB RAM)** — Test Tiny Core Linux, minimal Alpine, Debian Minimal (and experimentally OpenWrt) to discover the smallest Unix environment where PPCodeAgent still completes a real coding task end-to-end *(Planned)*.

---

## Related Documentation

* **[Installation Guide](Installation-Guide)** — Setup for minimal/modern Linux, modern macOS, PowerPC Tiger/Leopard, and direct `perl code-agent.pl` execution.
* **[Architecture & Internals](Architecture-&-Internals)** — 16-module layout, Perl 5.8.6 baseline, `src/system_info.pl` environment profiler, and `MiniJSON` internals.
* **[Configuration & Environment](Configuration-&-Environment)** — `CODE_*` environment variables, compaction limits, shell timeouts, and custom `curl`/`cacert` configuration.
* **[Model Providers](Model-Providers)** — Configuring Anthropic Claude, Google Gemini (free tier), and LAN OpenAI-compatible models (Ollama, `llama.cpp`, LocalAI).
* **[Tools Reference](Tools-Reference)** — Specifications for all 9 native tools and remote MCP tools.
* **[Session Management](Session-Management)** — Session persistence, compaction, and `/stats` metrics for constrained hardware.
