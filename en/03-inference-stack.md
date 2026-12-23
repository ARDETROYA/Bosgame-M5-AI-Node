# 03 · Inference stack

> 🌐 [Versión en español](../03-stack-de-inferencia.md)

Service architecture (everything on the node):

| Service | Listens on | Role |
|---|---|---|
| **Caddy** | `0.0.0.0:8080` | Only LAN gateway: validates Bearer tokens and routes |
| **Lemonade Server** (`lemond`) | `127.0.0.1:13305` | LLM/embedding model lifecycle: load, unload on idle, OpenAI-compatible API |
| **gufo-runtime container** | container-internal network | ROCm/HIP backend for the large LLM (GGUF on GPU) |
| **llama-server (Vulkan)** | `127.0.0.1:8001` | Embeddings backend (bge-m3) |
| **speaches** (container) | `127.0.0.1:8000` | Voice: TTS (Kokoro) + STT (faster-whisper) |

Models are downloaded to `/srv/nodo-ia/models/` (suggested convention: `chat/`, `embeddings/`, `voice/` subfolders).

## 1. Secrets (before anything else)

A single file, readable by root only:

```bash
sudo mkdir -p /etc/nodo-ia && sudo tee /etc/nodo-ia/secrets.env >/dev/null <<EOF
TOKEN_HARNESS=*** rand -hex 24)
TOKEN_VOICE=*** rand -hex 24)
EOF
sudo chmod 600 /etc/nodo-ia/secrets.env
```

> Values are generated with `openssl rand -hex 24` (run each line separately if you paste commands one at a time). **Never** versioned or pushed to a repository.

## 2. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker <YOUR_USER>   # log in again for it to apply
```

## 3. Lemonade Server (LLM + embeddings)

```bash
sudo add-apt-repository -y ppa:lemonade-team/stable && sudo apt update && sudo apt install -y lemonade-server
```

The `lemond` service starts on `127.0.0.1:13305`. Add the Lemonade API key to the secrets file (used by the UI and direct clients):

```bash
echo "LEMONADE_API_KEY=*** rand -hex 24)" | sudo tee -a /etc/nodo-ia/secrets.env >/dev/null && sudo chmod 600 /etc/nodo-ia/secrets.env
```

### Chat model (example: Qwen4-35B-A3B GGUF Q4_K_XL, 2 shards)

Download the GGUF shards to `/srv/nodo-ia/models/chat/` and register them with Lemonade (API or UI). Lemonade serves them with the **`gufo`** recipe (ROCm backend), which launches a digest-pinned container with:

- `--device /dev/dri --device /dev/kfd` (GPU), `--cap-drop=all`, `no-new-privileges`
- weights mounted `:ro` at `/mnt/models/`
- `gufo serve llm --context 65536 --speculative mtp` (MTP speculative decoding: better performance on MoE)

Verify it:

```bash
curl -s http://127.0.0.1:13305/api/v1/health | python3 -m json.tool | grep -E "recipe|device"
# expected: recipe "gufo", device "gpu"
```

### Embeddings model (bge-m3 Q8)

Register `bge-m3-q8_0.gguf` with Lemonade; it is served with the **`llamacpp`** recipe (Vulkan binary) on `127.0.0.1:8001` with `--embeddings --ctx-size 32768`.

> Note: chat and embeddings can use different engines at the same time (ROCm for the LLM, Vulkan for embeddings). That is common and avoids contention.

## 4. speaches (voice)

```bash
sudo mkdir -p /srv/nodo-ia/compose && cd /srv/nodo-ia/compose
```

`docker-compose.yml` (minimal example):

```yaml
services:
  speaches:
    image: ghcr.io/speaches-ai/speaches:<PIN_BY_DIGEST>
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - speaches-cache:/home/ubuntu/.cache/huggingface
volumes:
  speaches-cache:
```

Pin the image by digest (`docker inspect --format '{{index .RepoDigests 0}}'`). Useful default models:

- TTS: `speaches-ai/Kokoro-82M-v1.0-ONNX-fp16` (fast, multilingual voices like `af_heart`)
- STT: `deepdml/faster-whisper-large-v3-turbo-ct2` (quality) or `Systran/faster-whisper-small` (fast)

## 5. Caddy (LAN gateway with tokens)

`/srv/nodo-ia/compose/Caddyfile` (template; replace `<TOKEN_*>` with the values from `secrets.env` in the real file, which must be 0600):

```caddyfile
:8080 {
	# Voice: dedicated token
	@voz {
		path /v1/audio/*
		not header_regexp Authorization ^Bearer <TOKEN_V…ICE>$
	}
	handle @voz {
		respond "unauthorized" 401
	}
	reverse_proxy /v1/audio/* 127.0.0.1:8000

	# Chat / embeddings / models: harness token
	@noharness {
		path /v1/*
		not header_regexp Authorization ^Bearer <TOKEN_…ESS>$
	}
	handle @noharness {
		respond "unauthorized" 401
	}
	reverse_proxy /v1/* 127.0.0.1:13305
}
```

systemd service (or a `caddy:alpine` container with `restart: unless-stopped` mounting the Caddyfile and the secrets read-only):

```bash
docker run -d --name caddy --restart unless-stopped -p 8080:8080 \
  -v /srv/nodo-ia/compose/Caddyfile:/etc/caddy/Caddyfile:ro \
  caddy:alpine
```

## 6. Durable startup (do not skip this)

- `lemond`: systemd (`systemctl enable lemond`).
- Caddy and speaches: `restart: unless-stopped` in Docker.
- **The LLM backend container is managed by Lemonade**: if chat does not answer after a reboot, re-register/reload the model in Lemonade (or set up its automatic reload). Check with `docker ps` after a `reboot`.

## Final verification

```bash
source /etc/nodo-ia/secrets.env 2>/dev/null || true   # in your shell, not in a repo
curl -s -H "Authorization: Bearer $TOKEN_HARNESS" http://127.0.0.1:8080/v1/models   # model list
curl -s -H "Authorization: Bearer $TOKEN_VOICE" http://127.0.0.1:8080/v1/models     # voice
```

## Next step

→ [04-network-and-security.md](04-network-and-security.md)