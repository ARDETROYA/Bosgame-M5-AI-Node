# 03 · Stack de inferencia

> 🌐 [English version](en/03-inference-stack.md)

Arquitectura de servicios (todo en el nodo):

| Servicio | Escucha | Función |
|---|---|---|
| **Caddy** | `0.0.0.0:8080` | Única puerta LAN: valida tokens Bearer y enruta |
| **Lemonade Server** (`lemond`) | `127.0.0.1:13305` | Ciclo de vida de modelos LLM/embeddings: carga, descarga por inactividad, API compatible OpenAI |
| **Contenedor gufo-runtime** | red interna del contenedor | Backend ROCm/HIP del LLM grande (GGUF en GPU) |
| **llama-server (Vulkan)** | `127.0.0.1:8001` | Backend de embeddings (bge-m3) |
| **speaches** (contenedor) | `127.0.0.1:8000` | Voz: TTS (Kokoro) + STT (faster-whisper) |

Los modelos se descargan a `/srv/nodo-ia/models/` (convenio sugerido: subcarpetas `chat/`, `embeddings/`, `voice/`).

## 1. Secretos (antes que nada)

Un único fichero, legible solo por root:

```bash
sudo mkdir -p /etc/nodo-ia && sudo tee /etc/nodo-ia/secrets.env >/dev/null <<EOF
TOKEN_HARNESS=*** rand -hex 24)
TOKEN_VOICE=*** rand -hex 24)
EOF
sudo chmod 600 /etc/nodo-ia/secrets.env
```

> Los valores se generan con `openssl rand -hex 24` (ejecuta cada línea por separado si pegas comando a comando). **Nunca** se versionan ni se suben a un repositorio.

## 2. Docker

```bash
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker <TU_USUARIO>   # vuelve a iniciar sesión para que aplique
```

## 3. Lemonade Server (LLM + embeddings)

```bash
sudo add-apt-repository -y ppa:lemonade-team/stable && sudo apt update && sudo apt install -y lemonade-server
```

El servicio `lemond` arranca en `127.0.0.1:13305`. Añade la API key de Lemonade al fichero de secretos (la usa la UI y clientes directos):

```bash
echo "LEMONADE_API_KEY=*** rand -hex 24)" | sudo tee -a /etc/nodo-ia/secrets.env >/dev/null && sudo chmod 600 /etc/nodo-ia/secrets.env
```

### Modelo de chat (ejemplo: Qwen4-35B-A3B GGUF Q4_K_XL, 2 shards)

Descarga los shards GGUF a `/srv/nodo-ia/models/chat/` y regístralos en Lemonade (API o UI). Lemonade los sirve con la receta **`gufo`** (backend ROCm), que lanza un contenedor pineado por digest con:

- `--device /dev/dri --device /dev/kfd` (GPU), `--cap-drop=all`, `no-new-privileges`
- pesos montados `:ro` en `/mnt/models/`
- `gufo serve llm --context 65536 --speculative mtp` (decodificación especulativa MTP: +rendimiento en MoE)

Verifícalo con:

```bash
curl -s http://127.0.0.1:13305/api/v1/health | python3 -m json.tool | grep -E "recipe|device"
# esperado: recipe "gufo", device "gpu"
```

### Modelo de embeddings (bge-m3 Q8)

Registra `bge-m3-q8_0.gguf` en Lemonade; se sirve con la receta **`llamacpp`** (binario Vulkan) en `127.0.0.1:8001` con `--embeddings --ctx-size 32768`.

> Nota: chat y embeddings pueden usar motores distintos a la vez (ROCm para el LLM, Vulkan para embeddings). Es lo habitual y evita contentiones.

## 4. speaches (voz)

```bash
sudo mkdir -p /srv/nodo-ia/compose && cd /srv/nodo-ia/compose
```

`docker-compose.yml` (ejemplo mínimo):

```yaml
services:
  speaches:
    image: ghcr.io/speaches-ai/speaches:<PIN_DE_DIGEST>
    restart: unless-stopped
    ports:
      - "127.0.0.1:8000:8000"
    volumes:
      - speaches-cache:/home/ubuntu/.cache/huggingface
volumes:
  speaches-cache:
```

Pina la imagen por digest (`docker inspect --format '{{index .RepoDigests 0}}'`). Modelos por defecto útiles:

- TTS: `speaches-ai/Kokoro-82M-v1.0-ONNX-fp16` (rápido, voces multilingües como `af_heart`)
- STT: `deepdml/faster-whisper-large-v3-turbo-ct2` (calidad) o `Systran/faster-whisper-small` (rápido)

## 5. Caddy (puerta LAN con tokens)

`/srv/nodo-ia/compose/Caddyfile` (plantilla; sustituye `<TOKEN_*>` por los valores de `secrets.env` en el fichero real, que debe ser 0600):

```caddyfile
:8080 {
	# Voz: token dedicado
	@voz {
		path /v1/audio/*
		not header_regexp Authorization ^Bearer <TOKEN_V…ICE>$
	}
	handle @voz {
		respond "unauthorized" 401
	}
	reverse_proxy /v1/audio/* 127.0.0.1:8000

	# Chat / embeddings / models: token de harness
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

Servicio systemd (o contenedor `caddy:alpine` con `restart: unless-stopped` montando el Caddyfile y los secretos de solo lectura):

```bash
docker run -d --name caddy --restart unless-stopped -p 8080:8080 \
  -v /srv/nodo-ia/compose/Caddyfile:/etc/caddy/Caddyfile:ro \
  caddy:alpine
```

## 6. Arranque durable (no olvides esto)

- `lemond`: systemd (`systemctl enable lemond`).
- Caddy y speaches: `restart: unless-stopped` en Docker.
- **El contenedor del backend LLM lo gestiona Lemonade**: si tras un reinicio el chat no responde, vuelve a registrar/cargar el modelo en Lemonade (o configura su recarga automática). Compruébalo con `docker ps` tras un `reboot`.

## Verificación final

```bash
source /etc/nodo-ia/secrets.env 2>/dev/null || true   # en tu shell, no en un repo
curl -s -H "Authorization: Bearer $TOKEN_HARNESS" http://127.0.0.1:8080/v1/models   # lista de modelos
curl -s -H "Authorization: Bearer $TOKEN_VOICE" http://127.0.0.1:8080/v1/models     # voz
```

## Siguiente paso

→ [04-red-y-seguridad.md](04-red-y-seguridad.md)