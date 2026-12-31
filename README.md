# FactusConsulting Homebrew tap

Single Homebrew tap for all FactusConsulting tools. (The old
[`homebrew-tools`](https://github.com/FactusConsulting/homebrew-tools) tap is
archived; everything consolidated here.)

```bash
brew tap factusconsulting/tap
```

## Formulas

| Formula | Purpose |
| ------- | ------- |
| [`whisper-dictate`](https://github.com/FactusConsulting/whisper-dictate) | Local push-to-talk dictation — speak prompts instead of typing them |
| [`llmprobe`](https://github.com/FactusConsulting/llmprobe) | Probe OpenAI-compatible LLM endpoints — ping, models, test, stream, capabilities |
| [`inferstat`](https://github.com/FactusConsulting/inferstat) | Inspect llama.cpp / vLLM / Ollama inference servers — health, models, slots, metrics |
| [`certwatch`](https://github.com/FactusConsulting/certwatch) | Monitor SSL/TLS certificate expiry across many hosts |
| [`token-usage`](https://github.com/FactusConsulting/token-usage) | Cross-machine LLM token-usage tracking — ccusage installers per OS + shim that ships data to self-hosted Langfuse |

Example:

```bash
brew install whisper-dictate llmprobe inferstat certwatch token-usage
```

## Updating formulas

Bump `url` + `sha256` in the relevant `Formula/<name>.rb` to a new release tag
of the tool's repo. Most tools are bumped automatically by Renovate PRs.

### whisper-dictate notes

First run builds a machine-local venv and downloads the Whisper model
(idempotent — later runs just launch). **CPU only via brew** (no NVIDIA
acceleration). **Wayland:** global hotkey + auto-typing (pynput) are
X11-only; on GNOME/Wayland use an Xorg session or `--no-type`. A
clipboard tool (`wl-clipboard`/`xclip`) is needed for `--paste`.
