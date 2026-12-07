# Installation Guide

Setting up **PPCodeAgent** (`ppc-code-ai-agent`) requires only **Perl 5.8.6+** and **`curl`** — zero CPAN modules, no Node.js, no Python 3, no compilation, and no Xcode, Homebrew, or MacPorts.

---

## System Requirements

* **Perl**: **Perl 5.8.6 or newer** (standard stock **Perl 5.8.6** on Mac OS X 10.4 Tiger, stock **Perl 5.8.8** on Mac OS X 10.5 Leopard, or the system Perl on modern macOS and Linux).
* **HTTPS Client (`curl`)**:
  * **Linux & modern macOS**: System `curl` with TLS 1.2+ support.
  * **PowerPC Mac (Tiger / Leopard)**: Uses the bundled, statically-linked PowerPC `curl` binary (OpenSSL 1.0.2u, TLS 1.2/1.3) and Mozilla `cacert.pem` deployed by `Install.command`.
* **Supported & Target Platforms**:
  * **Linux (Minimal / Legacy / Modern)**: Alpine Linux, antiX Linux, Tiny Core Linux, Debian Minimal, Puppy Linux, Raspberry Pi, Ubuntu/Debian/Fedora/Arch.
  * **Modern macOS**: Intel and Apple Silicon Macs.
  * **Vintage PowerPC Macs**: PowerPC G3, G4, or G5 running Mac OS X 10.4 Tiger or Mac OS X 10.5 Leopard.
* **Memory**: **~9–15 MB RAM** for the main PPCodeAgent Perl process (LLM inference runs remotely via cloud API or a LAN server; child processes from `run_shell` and external MCP servers use memory separately).
* **Terminal**: Any VT100-compatible terminal emulator or Linux TTY/SSH console (including Apple `Terminal.app`).

---

## Method 1: Interactive Installation (Recommended)

Choose the installer that matches your platform.

### Option A: Linux (Minimal / Legacy / Modern) & Modern macOS

1. **Verify `perl` and `curl` are installed**:
   Most modern macOS and Linux distributions include them by default. On ultra-minimal distributions such as **Alpine Linux**, install `perl`, `curl`, and `bash` first (the interactive installer script runs under `#!/bin/bash`):
   ```bash
   apk add perl curl bash
   ```
   *(If you prefer not to install `bash`, install only `apk add perl curl` and use [Method 2: Direct Execution](#method-2-direct-execution-no-installer) below.)*

2. **Run the Installer**:
   ```bash
   ./modern-install.command
   ```

3. **What `modern-install.command` Does Automatically**:
   * Verifies `perl` and system `curl` are present and executable in your `$PATH`.
   * Cleans up any legacy standalone directories (`~/code-toolchain`, `~/code-build`, `~/claude-toolchain`, `~/claude-build`) if present.
   * Rebuilds `code-agent.pl` from `src/*.pl` via `build.pl` (when `src/` is present) and installs `code-agent.pl` to `$HOME/.code-agent/build/code-agent.pl` and `cacert.pem` to `$HOME/.code-agent/build/src/cacert.pem`.
   * **Detects Host Environment**: Runs `scripts/detect_system_info.pl --write "$HOME/.code-agent/system.info"` to detect `OS`, `Host`, `CPU`, `RAM`, `Bash`, `Perl`, and `Python`, displaying an 80-column ASCII summary table.
   * Migrates any legacy `~/.code-agent-env` or `~/.claude-agent-env` file into `$HOME/.code-agent/env`.
   * Prompts you to choose an initial cloud provider — **1) Anthropic (Claude)** or **2) Google Gemini** (default: **2 — Gemini**, free tier with no credit card required) — reads your API key without terminal echo, and saves `$HOME/.code-agent/env` with `chmod 0600`.
     > **Using Ollama / `llama.cpp` / LocalAI?** Local OpenAI-compatible endpoints are configured after installation via `/openai` (or `/local`) inside the agent or by setting `OPENAI_BASE_URL` in `~/.code-agent/env`. See [Model Providers](Model-Providers).
   * Installs the launcher `$HOME/bin/code-agent` and symlinks `$HOME/bin/code -> $HOME/bin/code-agent` unless another `code` command (such as Visual Studio Code) is already installed in your `$PATH`.
   * Adds `$HOME/bin` to your shell startup file (`~/.zshrc`, `~/.bash_profile` on macOS, `~/.bashrc` on Linux, and/or `~/.profile` if present).
   * Executes a live API connectivity check against your chosen provider.

4. **Start the Agent**:
   Open a **new** terminal window (to reload `$PATH`) and run:
   ```bash
   code
   # or 'code-agent' if VS Code is installed
   ```

---

### Option B: PowerPC Macs (Mac OS X 10.4 Tiger / 10.5 Leopard)

1. **Transfer the Repository**:
   Copy the repository folder onto your PowerPC Mac via USB flash drive, AFP/SMB network share, FTP, or Target Disk Mode.

2. **Launch the Installer**:
   Double-click **`Install.command`** in Finder (or run `./Install.command` in Terminal).

3. **What `Install.command` Does Automatically**:
   * Installs the bundled, statically-linked TLS 1.2/1.3 PowerPC `curl` binary to `$HOME/.code-agent/toolchain/bin/curl` and verifies that it runs cleanly on your Mac's CPU.
   * Rebuilds `code-agent.pl` from `src/*.pl` via `build.pl` (when `src/` is present) and installs `code-agent.pl` to `$HOME/.code-agent/build/code-agent.pl` and the Mozilla root bundle `cacert.pem` to `$HOME/.code-agent/build/src/cacert.pem`.
   * **Detects Host Environment**: Runs `scripts/detect_system_info.pl --write "$HOME/.code-agent/system.info"` and displays an 80-column ASCII table of your Mac's `OS`, `Host`, `CPU`, `RAM`, `Bash`, `Perl`, and `Python`.
   * Migrates any legacy `~/.code-agent-env` or `~/.claude-agent-env` file into `$HOME/.code-agent/env`.
   * Prompts you to choose **1) Anthropic (Claude)** or **2) Google Gemini** (default: **2 — Gemini**), reads your API key silently, and writes `$HOME/.code-agent/env` (`chmod 0600`). *(Local OpenAI/Ollama endpoints over LAN can be configured afterward via `/openai` or `~/.code-agent/env`.)*
   * Creates `$HOME/bin/code` and symlink `$HOME/bin/code-agent -> $HOME/bin/code`, wired to the bundled `CODE_CURL` and `CODE_CACERT`.
   * Adds `$HOME/bin` to `~/.bash_profile`.
   * Runs a live HTTPS connectivity check against the selected API.

4. **Start the Agent**:
   Open a **new** Terminal window and run:
   ```bash
   code
   ```

---

## Method 2: Direct Execution (No Installer)

If you want to run directly from the repository without installing wrappers — ideal for ultra-minimal Linux systems (such as Alpine or Tiny Core with only `perl` and `curl`, without `bash`) or quick testing:

```bash
# 1. Assemble code-agent.pl from src/ (if not already built)
perl build.pl

# 2. Configure credentials in your shell or ~/.code-agent/env
export CODE_PROVIDER="gemini"
export GEMINI_API_KEY="AIzaSyYourKeyHere"

# Or point at a local LAN OpenAI-compatible server (no API key needed):
# export CODE_PROVIDER="openai"
# export OPENAI_BASE_URL="http://192.168.1.100:11434/v1"
# export OPENAI_API_KEY="none"

# 3. On PowerPC OS X Tiger/Leopard only, point to the bundled TLS curl:
# export CODE_CURL="./curl"
# export CODE_CACERT="./cacert.pem"

# 4. Run the standalone script
perl code-agent.pl
```

---

## Troubleshooting

### Missing `perl`, `curl`, or `bash` on minimal Linux
Minimal container or live images (such as Alpine Linux or Tiny Core) often omit Perl and curl by default:
* **Alpine Linux**: `apk add perl curl bash` (for `./modern-install.command`) or `apk add perl curl` (for direct `perl code-agent.pl`).
* **Debian / Ubuntu / Raspberry Pi OS**: `sudo apt-get install perl curl`
* **Fedora / RHEL**: `sudo dnf install perl curl`

### "Permission denied" when running scripts
If executable bits were stripped during file transfer (for example, via a FAT32 USB drive):
```bash
chmod +x Install.command modern-install.command curl
```

### "curl: certificate verification failed"
Ensure `cacert.pem` exists and `CODE_CACERT` (or legacy `CLAUDE_CACERT`) points to it:
```bash
export CODE_CACERT="./cacert.pem"
```

### "command not found: code" (or `code-agent`)
Your current shell has not reloaded `$PATH`. Open a new terminal window or reload your shell config:
```bash
source ~/.bash_profile   # macOS bash / PowerPC Tiger & Leopard
source ~/.bashrc         # Linux bash
source ~/.zshrc          # macOS / Linux zsh
```
If Visual Studio Code was detected by `modern-install.command`, launch the agent with `code-agent` instead of `code`.

### Inspecting or Refreshing Detected System Specs
You can inspect or regenerate your detected host environment profile at any time:
```bash
perl scripts/detect_system_info.pl
perl scripts/detect_system_info.pl --save
```
Or run `/sysinfo` (alias `/system`) inside any running agent session.
