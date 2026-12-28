# Free Open-Source LLM on Google Colab (Ollama + Gemma)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/krishhhh88/Llm/blob/main/colab_ollama_llm.ipynb)

Direct Colab link (no Google Drive needed):
https://colab.research.google.com/github/krishhhh88/Llm/blob/main/colab_ollama_llm.ipynb

## What this repo does

Runs an open-source Gemma LLM for free using **Ollama** on `127.0.0.1:11434`:
- **With a free T4 GPU:** pulls and runs `gemma4:e4b`.
- **Without a GPU (CPU fallback):** pulls and runs `gemma3:1b`.
- Installs `zstd` and `pciutils`, then installs Ollama using the official Linux install script (`curl -fsSL https://ollama.com/install.sh | sh`).
- Starts `ollama serve` in the background (reusing it if already responding) and waits until `/api/tags` returns HTTP 200.
- Sends a test question and prints the reply.
- Provides an interactive multi-turn chat cell that loops until you type `exit`.

## Rules enforced

- Free resources only (no paid tiers, no payment details).
- No web UI and no public tunnel (`OLLAMA_HOST=127.0.0.1:11434` only).
- Does **not** touch Google Drive.

## How to enable the free T4 GPU runtime in Google Colab

**On desktop web:**
1. Open the Colab link above.
2. Click **Runtime** in the top menu bar.
3. Click **Change runtime type**.
4. Under **Hardware accelerator**, select **T4 GPU**.
5. Click **Save**.
6. Click **Runtime → Run all** (or run cells 1–6 in order).

**On mobile browser:**
1. Open the Colab link above.
2. Tap the **⋮** menu or **RAM/Disk** / **Connect** status button near the top.
3. Tap **Runtime** → **Change runtime type**.
4. Select **T4 GPU**.
5. Tap **Save**, then run cells 1–6 in order.

## Current Status

| Step | Colab (user's Google account) | Remote Linux VM test (CPU fallback) |
| --- | --- | --- |
| 1. Free T4 GPU runtime | Pending user tap in Colab | No GPU available in VM (`nvidia-smi` missing) |
| 2. Install `zstd`, `pciutils`, Ollama | Scripted in Cell 2 | Passed (`ollama` `0.40.26`) |
| 3. Background `ollama serve` + health check | Scripted in Cell 3 | Passed (`http://127.0.0.1:11434/api/tags`) |
| 4. Pull `gemma4:e4b` (GPU) / `gemma3:1b` (CPU) | Scripted in Cell 4 | Passed (`gemma3:1b`, 806 MB, 43.3s) |
| 5. Test question + reply | Scripted in Cell 5 | Passed (11.11s, 61 tokens) |
| 6. Interactive chat loop (`exit` to stop) | Scripted in Cell 6 | Passed (streamed reply + clean `exit` tested) |

## Repo Files

- [`colab_ollama_llm.ipynb`](colab_ollama_llm.ipynb) — Ready-to-run Google Colab notebook.
- [`AGENTS.md`](AGENTS.md) — Continuity instructions for any AI agent connected to this repo from any account.
- [`HANDOFF.md`](HANDOFF.md) — Session log, verified outputs, troubleshooting notes, and next steps.
