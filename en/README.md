# AI Node · Bosgame M5

> 🌐 Lee esto en español: [Español](../README.md)

Guide to building your own **local inference node** (LLM + voice) on a **Bosgame M5** with an **AMD Ryzen AI Max+ 395** and **128 GB of unified memory**, served to other machines on your network through a single HTTP endpoint with tokens.

> Tested stack (December 2026): Ubuntu Server 24.04.5 + HWE kernel 7.0 · Lemonade Server (`gufo` recipe, ROCm backend) · speaches (TTS/STT) · Caddy as the LAN gateway with authentication.
>
> **Snapshot of December 2026.** Performance figures were measured on this specific machine with this stack; drivers, ROCm and Lemonade versions move fast — check the compatibility matrix before replicating the pins.

## What you get

| Service | Endpoint (from your network) | Token |
|---|---|---|
| Chat / completions | `http://<NODE_IP>:8080/v1/chat/completions` | `TOKEN_HARNESS` |
| Embeddings (RAG) | `http://<NODE_IP>:8080/v1/embeddings` | `TOKEN_HARNESS` |
| Text to speech (TTS) | `http://<NODE_IP>:8080/v1/audio/speech` | `TOKEN_VOICE` |
| Speech to text (STT) | `http://<NODE_IP>:8080/v1/audio/transcriptions` | `TOKEN_VOICE` |

Everything is OpenAI-API compatible: it works with Open WebUI, n8n, LangChain, your own scripts, etc.

## Architecture

```mermaid
flowchart LR
    subgraph PC["Network machines (main PC, laptop…)"]
        UI["Open WebUI / n8n / scripts<br/>OpenAI API client"]
    end
    subgraph NODO["Bosgame M5 · Ryzen AI Max+ 395 · 128 GB UMA"]
        CADDY["Caddy :8080<br/>only exposed surface<br/>Bearer tokens"]
        LEM["Lemonade Server<br/>127.0.0.1:13305<br/>model lifecycle"]
        GUFO["gufo-runtime container<br/>ROCm/HIP · GPU gfx1151<br/>GGUF LLM (Q4)"]
        EMB["llama-server (Vulkan)<br/>bge-m3 embeddings"]
        SPE["speaches<br/>127.0.0.1:8000<br/>Kokoro TTS + Whisper STT"]
    end
    UI -->|"HTTP + Bearer"| CADDY
    CADDY -->|"/v1/chat, /v1/models, /v1/embeddings"| LEM
    CADDY -->|"/v1/audio/*"| SPE
    LEM --> GUFO
    LEM --> EMB
```

Key architecture decisions:

- **Caddy is the only exposed surface** (`:8080`). Lemonade and speaches listen on `127.0.0.1` only; nothing else leaves the node.
- **Independent tokens per family**: one for chat/embeddings, another for voice. They can be rotated separately.
- **Unified memory is the central resource**: 128 GB shared between CPU/GPU let you run 30B+ models at Q4 with long context. The real limit is **bandwidth** (~218 GB/s theoretical), not capacity.
- **Large models in digest-pinned containers** (image pinned by digest), lightweight services as systemd units.

## Documents

| # | Document | Contents |
|---|---|---|
| 1 | [01-hardware-and-bios.md](01-hardware-and-bios.md) | Bosgame M5 hardware and BIOS/EC settings |
| 2 | [02-installing-ubuntu.md](02-installing-ubuntu.md) | Ubuntu Server 24.04.5, HWE kernel 7.0 and the 120 GiB GTT pool |
| 3 | [03-inference-stack.md](03-inference-stack.md) | Lemonade + gufo/ROCm, speaches, Caddy, tokens and models |
| 4 | [04-network-and-security.md](04-network-and-security.md) | LAN network, SSH, firewall and hardening |
| 5 | [05-use-cases.md](05-use-cases.md) | Practical examples from the main PC (chat, transcription, TTS, RAG) |
| 6 | [06-operations-and-maintenance.md](06-operations-and-maintenance.md) | Thermals, monitoring, known pitfalls and updates |

## Quick start (summary)

1. BIOS: `UMA Frame Buffer Size = 1G`, **Secure Boot OFF**, Fast Boot OFF → [doc 01](01-hardware-and-bios.md)
2. Ubuntu Server 24.04.5 + HWE kernel 7.0 + GRUB params (`ttm.pages_limit`) → [doc 02](02-installing-ubuntu.md)
3. Docker + Lemonade + speaches + Caddy + tokens → [doc 03](03-inference-stack.md)
4. DHCP reservation for the node and key-only SSH → [doc 04](04-network-and-security.md)
5. Test from your PC and plug in your favorite client → [doc 05](05-use-cases.md)

## Reference performance (measured on this hardware)

- Bandwidth ceiling: ~218 GB/s effective (LPDDR5X-8000, 256-bit); usable is around 85 %.
- MoE models like Qwen (~35B with ~3B active) at Q4 with MTP speculative decoding: **~55-60 tokens/s** per client.
- Concurrency saturates at around 4 simultaneous clients: the node performs better with few threads than with many.
- Thermals: with a properly configured fan curve (80 % cap), long loads stabilize at 84-87 °C with the room at 28 °C. Without fan control the hardware thermally collapses: see [doc 06](06-operations-and-maintenance.md).

## Conventions in this guide

- `<NODE_IP>`: the DHCP-reserved IP of the node on your network (e.g. `192.168.X.Y`).
- `<YOUR_USER>`: the user you create on the node.
- `<TOKEN_HARNESS>` / `<TOKEN_VOICE>`: tokens you generate yourself (doc 03). Never shared, never committed to a repository.
- Cited versions (BIOS 3.12, lemonade 2026.51.5, kernel 7.0.0-56) are the tested ones; always check the ROCm compatibility matrix for `gfx1151` before pinning others.