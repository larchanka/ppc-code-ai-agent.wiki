# Model Providers

PPCodeAgent (`ppc-code-ai-agent`) supports three provider backends and lets you switch between them on the fly with `/claude`, `/gemini`, and `/openai` (alias: `/local`) while carrying your conversation context over seamlessly.

> **Remote / LAN Inference + Minimal Local Client**: Heavy LLM inference runs remotely (via Google Gemini, Anthropic Claude, or a LAN machine running Ollama / `llama.cpp` / LM Studio), while the local Perl client, file tools, shell orchestration, and sub-agents stay inside a **~9–15 MB RAM** process. This is how vintage PowerPC Macs, Raspberry Pis, and 128–512 MB minimal Linux machines run modern frontier coding models without local GPUs or heavy runtimes.

If `CODE_PROVIDER` (or legacy `CLAUDE_PROVIDER`) is unset at startup, PPCodeAgent selects `anthropic` when `ANTHROPIC_API_KEY` is already defined, or falls back to `gemini` (launching the guided free-tier setup wizard if `GEMINI_API_KEY` is missing).

---

## 1. Google Gemini (Free Tier Available)

Google Gemini offers free-tier API quotas with no credit card required, making it a fast out-of-the-box choice on any Unix machine.

### How to Get a Free API Key
1. Visit [Google AI Studio](https://ai.google.dev/gemini-api/docs/api-key).
2. Sign in with a Google account.
3. Click **"Get a Gemini API key"** / **"Create API key"**.
4. Copy the resulting key (starts with `AIza...`).

### Interactive Terminal Setup Wizard
When launched on Gemini without `GEMINI_API_KEY` set, the agent displays a guided terminal setup flow:
* On macOS / Mac OS X (where `/usr/bin/open` is available), offers to open the API key page automatically; on Linux, prints the URL to open manually.
* Prompts you to paste the key without echoing it to the terminal.
* Validates the key live against the Generative Language API.
* Offers to save it to `~/.code-agent/env` (`chmod 0600`).

### Supported Gemini Models
* `gemini-3.5-flash-lite` (Default: fast, lightweight token usage)
* `gemini-2.5-flash`
* `gemini-2.5-pro`
* Any model with `generateContent` support returned dynamically by `/models`.

### Extended Thinking / Reasoning
PPCodeAgent configures Gemini thinking behavior via `GEMINI_THINKING` (fallbacks: `CODE_GEMINI_THINKING`, `CLAUDE_GEMINI_THINKING`), defaulting to `low` for snappy interactive latency on constrained hardware:
* **Gemini 3.x models**: sends `thinkingLevel: "LOW"` by default, or `"HIGH"` when `GEMINI_THINKING=high`.
* **Gemini 2.5 models**: sends `thinkingBudget: 0` by default, or `-1` (dynamic) when `GEMINI_THINKING=high`.

While waiting on reasoning responses, the terminal displays a live elapsed timer:
```text
* Thinking 4s...
```
Once reasoning finishes, the elapsed thinking line is finalized and the Markdown-rendered response is printed.

---

## 2. Anthropic Claude

Anthropic's Claude models deliver top-tier coding, debugging, and architectural reasoning over the Anthropic Messages API v1 (`anthropic-version: 2023-06-01`).

### How to Set Up
1. Sign up at [Anthropic Console](https://console.anthropic.com/).
2. Generate an API key starting with `sk-ant-...`.
3. Export your credentials (or save them to `~/.code-agent/env`):
   ```bash
   export ANTHROPIC_API_KEY="sk-ant-api03-..."
   export CODE_PROVIDER="anthropic"
   ```
   Or switch inside a running session with `/claude` (if unset, PPCodeAgent prompts for the key and offers to save it to `~/.code-agent/env`).

### Supported Anthropic Models
* `claude-sonnet-4-5-20250929` (Default)
* Any Claude model available on your account, discovered dynamically via `GET /v1/models` using `/models`.

### Protocol Integration
Uses Anthropic Messages API v1 (`https://api.anthropic.com/v1/messages`) with native `tool_use` / `tool_result` content blocks and `<system_environment>` system prompt injection.

---

## 3. OpenAI-Compatible Endpoints (LAN / Local LLMs)

Vintage PowerPC Macs, Raspberry Pis, and 128–512 MB minimal Linux boxes cannot host 8B–70B LLMs locally — so you can run a local inference server on another machine on your LAN (or on `localhost` on a modern workstation) and connect PPCodeAgent to it privately with zero cloud calls.

### Supported Backends
* **Ollama**: `http://192.168.1.50:11434/v1`
* **`llama.cpp` server**: `http://192.168.1.50:8080/v1`
* **LM Studio**: `http://192.168.1.50:1234/v1`
* **vLLM / LocalAI** or any server implementing OpenAI `/v1/chat/completions` and `/v1/models`

### Configuration
Set the endpoint URL and provider in your shell or `~/.code-agent/env`:
```bash
export OPENAI_BASE_URL="http://192.168.1.50:8080/v1"
export CODE_PROVIDER="openai"
export CODE_MODEL="qwen2.5-coder:7b"
# Optional: defaults to "not-needed" if unset
export OPENAI_API_KEY="not-needed"
```
If `CODE_MODEL` is unset, the OpenAI backend defaults to `local-model`.

Or switch interactively during a session with `/openai` (or `/local`): when `OPENAI_BASE_URL` is unset, PPCodeAgent prompts for the URL (normalizing trailing slashes and adding `http://` if omitted), model name, and optional API key, and offers to persist them to `~/.code-agent/env`.

The startup banner and status line display the active endpoint host:
```text
 [openai / qwen2.5-coder:7b @ 192.168.1.50:8080]  mode: manual
```

---

## Switching Models & Providers at Runtime

You can switch models or providers mid-conversation without losing history:
* Type `/models` to fetch available models from the active provider and pick one interactively.
* Type `/claude`, `/gemini`, or `/openai` (alias: `/local`) to change backends on the fly.

---

## Persisting Provider Preferences

Save provider settings, default models, and API keys permanently in `~/.code-agent/env` (`chmod 0600`) so they load automatically on every launch. See **[Configuration & Environment](Configuration-&-Environment)** for full recipes and variable defaults, and **[Platforms & Benchmarks](Platforms-&-Benchmarks)** for hardware tiers and LAN/remote resource guidance.
