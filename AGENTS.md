# AGENTS.md — Agent Handoff Instructions

If you are a new AI agent connected to `krishhhh88/Llm` from another account, read this file and [`HANDOFF.md`](HANDOFF.md) first before acting.

## User Goal

Run an open-source LLM for free on Google Colab using Ollama:
1. Use a free T4 GPU runtime (if you cannot access or change the Colab runtime, tell the user exactly what to tap).
2. Install `zstd` and `pciutils`, then install Ollama with its official Linux install script (`curl -fsSL https://ollama.com/install.sh | sh`).
3. Start `ollama serve` in the background and wait until it responds.
4. Pull `gemma4:e4b`. If there is no GPU, use `gemma3:1b` instead.
5. Send a test question and show the reply.
6. Add a notebook cell where the user can chat with the model until they type `exit`.

Also: keep this repo up to date so any agent on any account can read it and continue seamlessly.

## Hard Rules (Never Violate)

- **Free resources only.** Do not suggest paid APIs, Colab Pro, or ask for payment details.
- **No web UI and no public tunnel.** Keep Ollama bound to `127.0.0.1:11434` only (no Gradio, Open WebUI, ngrok, cloudflared, localtunnel, etc.).
- **Do not touch Google Drive without explicitly asking the user first.**
- **Be honest about what worked and what didn't.** Never claim a Colab T4 GPU run succeeded unless it was actually executed and verified.
- **Preserve continuity:** After any meaningful change, update `HANDOFF.md` (and `README.md` if status changes), commit, and push to `main`.

## Repository Map

| File | Purpose |
| --- | --- |
| `colab_ollama_llm.ipynb` | Self-contained Google Colab notebook (`nbformat 4.5`) implementing all 6 steps using Python stdlib (`urllib.request`, `subprocess`, `json`) with zero extra pip installs. |
| `README.md` | User-facing guide with direct Colab link (public GitHub URL), T4 GPU tap instructions, and status table. |
| `HANDOFF.md` | Exact session history, verified test outputs, gotchas discovered, and pending items. |
| `AGENTS.md` | This file. |

## Technical Decisions & Gotchas

- **Public GitHub Colab URL:** `krishhhh88/Llm` is public, so `https://colab.research.google.com/github/krishhhh88/Llm/blob/main/colab_ollama_llm.ipynb` works directly without Google Drive.
- **Systemd vs container:** Ollama's `install.sh` (`0.40.26`) prints `Warning: could not connect to a running Ollama instance` right after install, but on Linux environments with systemd the service may come up a moment later anyway. Cell 3 checks `http://127.0.0.1:11434/api/tags` *before* launching `ollama serve` so it avoids port conflicts while still working in containers without systemd (like Colab).
- **`gemma4:e4b` thinking mode:** `gemma4:e4b` supports Ollama's `think` parameter and separates `message.thinking` from `message.content`. The notebook defaults `think=False` (and `ENABLE_THINKING = False` in Cell 6) for clean, direct replies, retries without `think` if an older build returns HTTP 400 mentioning `think`, and keeps only final assistant `content` in multi-turn history.
- **Verified CPU fallback:** Ollama `0.40.26` accepted `"think": false` cleanly on `gemma3:1b` with no HTTP error.

## How to Continue

1. Check [`HANDOFF.md`](HANDOFF.md) for the latest state and open items.
2. If the user pastes Colab output or errors from their T4 GPU run, debug and patch `colab_ollama_llm.ipynb`, re-validate notebook JSON and code syntax, record the outcome in `HANDOFF.md`, and push to `main`.
3. If the user wants new features (e.g., system prompt presets, saving transcripts locally, switching models), keep changes inside the hard rules above.
