# Installation Guide

Setting up `ppc-code-ai-agent` on your vintage PowerPC Mac requires no compilation, no Xcode, and no package managers.

---

## System Requirements

* **Hardware**: PowerPC G3, G4, or G5 Mac (e.g. iBook, PowerBook, PowerMac, iMac, eMac, Mac mini). Also supports Intel and Apple Silicon Macs as well as Linux workstations.
* **Operating System**: Mac OS X 10.4.11 (Tiger) or Mac OS X 10.5.8 (Leopard).
* **Perl**: Perl 5.8.6 or newer (standard stock installation on OS X Tiger and Leopard).
* **Terminal**: Built-in Apple `Terminal.app` or any VT100-compatible terminal emulator.

---

## Method 1: Interactive Installation (Recommended)

The easiest method is running the interactive installer script.

### On PowerPC Macs (OS X 10.4 Tiger / 10.5 Leopard)
1. **Transfer the Repository**:
   Copy the folder onto your PowerPC Mac (via USB drive, AFP / SMB file sharing, or FTP).
2. **Launch the Installer**:
   Double-click **`Install.command`** in the Finder (or run `./Install.command` in a Terminal window).
3. **What `Install.command` Does Automatically**:
   * Creates `$HOME/.code-agent/toolchain/bin` and installs the prebuilt TLS 1.2/1.3 `curl`.
   * Verifies that the bundled `curl` executes cleanly on your Mac's CPU.
   * Compiles `code-agent.pl` from `src/*.pl` using `build.pl` into `$HOME/.code-agent/build/`.
   * Installs the Mozilla root certificate bundle (`cacert.pem`) to `$HOME/.code-agent/build/`.
   * **Detects Hardware & Environment**: Executes `scripts/detect_system_info.pl` to discover your Mac's CPU, RAM, OS build, and runtimes, saving the profile to `$HOME/.code-agent/system.info` and displaying an 80-column ASCII status table.
   * Prompts you to choose your primary AI provider (**Google Gemini**, **Anthropic Claude**, or **Local OpenAI / Ollama**).
   * Prompts for your API key (pasting without terminal echo) and writes it securely to `$HOME/.code-agent/env` with `chmod 0600` permissions.
   * Creates launcher executables at `$HOME/bin/code` and `$HOME/bin/code-agent`.
   * Adds `$HOME/bin` to your `$PATH` in `~/.bash_profile` (or `~/.profile`).
   * Executes a live verification probe against the selected API to confirm connectivity before completing setup.
4. **Start the Agent**:
   Open a **new** Terminal window (to reload `$PATH`) and type:
   ```bash
   code
   ```

### On Modern macOS (Intel / Apple Silicon) and Linux
If installing on a modern Mac or Linux workstation:
1. **Run the Modern Installer**:
   ```bash
   ./modern-install.command
   ```
2. **What `modern-install.command` Does**:
   * Verifies host `perl` and system `curl` with modern TLS capabilities.
   * Compiles `code-agent.pl` into `$HOME/.code-agent/build/` via `build.pl`.
   * Automatically detects host specs and generates `$HOME/.code-agent/system.info`.
   * Configures credentials in `$HOME/.code-agent/env` (`0600` permissions).
   * Installs `code` and `code-agent` into `~/bin/`.

---

## Method 2: Manual Direct Execution

If you prefer running directly from the repository source folder without installing to `~/bin`:

```bash
# 1. Assemble code-agent.pl
perl build.pl

# 2. Configure credentials in your shell or ~/.code-agent/env
export GEMINI_API_KEY="AIzaSyYourKeyHere"
export CODE_PROVIDER="gemini"

# 3. Specify bundled PowerPC curl on OS X Tiger
export CODE_CURL="./curl"
export CODE_CACERT="./cacert.pem"

# 4. Run the standalone script
perl code-agent.pl
```

---

## Troubleshooting

### "Permission denied" when running scripts
If executable bits were stripped during file transfer (e.g. non-Mac formatted USB drive):
```bash
chmod +x Install.command modern-install.command curl
```

### "curl: certificate verification failed"
Ensure `cacert.pem` exists and `$CODE_CACERT` (or `$CLAUDE_CACERT`) points to its path:
```bash
export CODE_CACERT="./cacert.pem"
```

### "command not found: code"
Your shell has not reloaded `$PATH`. Either open a new Terminal window or run:
```bash
source ~/.bash_profile
```

### Inspecting Detected System Specs
You can inspect or refresh detected hardware and environment specs at any time:
```bash
perl scripts/detect_system_info.pl
```
Or type `/sysinfo` inside any running agent session.
