# Nodo IA · Bosgame M5

> 🌐 Read this in English: [English](en/README.md)

Guía para montar tu propio **nodo de inferencia local** (LLM + voz) sobre un **Bosgame M5** con **AMD Ryzen AI Max+ 395** y **128 GB de memoria unificada**, sirviéndolo a otros equipos de tu red con una única dirección HTTP y tokens.

> Stack probado (diciembre 2026): Ubuntu Server 24.04.5 + kernel HWE 7.0 · Lemonade Server (motor `gufo`, backend ROCm) · speaches (TTS/STT) · Caddy como puerta LAN con autenticación.
>
> **Instantánea de diciembre de 2026.** Las cifras de rendimiento son medidas en este equipo concreto con ese stack; versiones de drivers, ROCm y Lemonade evolucionan — comprueba la matriz de compatibilidad antes de replicar los pins.

## Qué obtienes

| Servicio | Endpoint (desde tu red) | Token |
|---|---|---|
| Chat / completions | `http://<IP_NODO>:8080/v1/chat/completions` | `TOKEN_HARNESS` |
| Embeddings (RAG) | `http://<IP_NODO>:8080/v1/embeddings` | `TOKEN_HARNESS` |
| Texto a voz (TTS) | `http://<IP_NODO>:8080/v1/audio/speech` | `TOKEN_VOICE` |
| Voz a texto (STT) | `http://<IP_NODO>:8080/v1/audio/transcriptions` | `TOKEN_VOICE` |

Todo es compatible con la API OpenAI: funciona con Open WebUI, n8n, LangChain, scripts propios, etc.

## Arquitectura

```mermaid
flowchart LR
    subgraph PC["Equipos de la red (PC principal, portátil…)"]
        UI["Open WebUI / n8n / scripts<br/>cliente API OpenAI"]
    end
    subgraph NODO["Bosgame M5 · Ryzen AI Max+ 395 · 128 GB UMA"]
        CADDY["Caddy :8080<br/>única puerta expuesta<br/>tokens Bearer"]
        LEM["Lemonade Server<br/>127.0.0.1:13305<br/>ciclo de vida de modelos"]
        GUFO["Contenedor gufo-runtime<br/>ROCm/HIP · GPU gfx1151<br/>LLM GGUF (Q4)"]
        EMB["llama-server (Vulkan)<br/>embeddings bge-m3"]
        SPE["speaches<br/>127.0.0.1:8000<br/>Kokoro TTS + Whisper STT"]
    end
    UI -->|"HTTP + Bearer"| CADDY
    CADDY -->|"/v1/chat, /v1/models, /v1/embeddings"| LEM
    CADDY -->|"/v1/audio/*"| SPE
    LEM --> GUFO
    LEM --> EMB
```

Decisiones clave de la arquitectura:

- **Caddy es la única superficie expuesta** (`:8080`). Lemonade y speaches escuchan solo en `127.0.0.1`; nada más sale del nodo.
- **Tokens independientes por familia**: uno para chat/embeddings, otro para voz. Se pueden rotar por separado.
- **La memoria unificada es el recurso central**: 128 GB compartidos CPU/GPU permiten modelos de 30B+ en Q4 con contexto largo. El límite real es el **ancho de banda** (~218 GB/s teóricos), no la capacidad.
- **Modelos grandes en contenedor pineado** (imagen por digest), servicios ligeros como units systemd.

## Documentos

| # | Documento | Contenido |
|---|---|---|
| 1 | [01-hardware-y-bios.md](01-hardware-y-bios.md) | Hardware del Bosgame M5 y ajustes de BIOS/EC |
| 2 | [02-instalacion-ubuntu.md](02-instalacion-ubuntu.md) | Ubuntu Server 24.04.5, kernel HWE 7.0 y pool GTT de 120 GiB |
| 3 | [03-stack-de-inferencia.md](03-stack-de-inferencia.md) | Lemonade + gufo/ROCm, speaches, Caddy, tokens y modelos |
| 4 | [04-red-y-seguridad.md](04-red-y-seguridad.md) | Red LAN, SSH, firewall y endurecimiento |
| 5 | [05-casos-de-uso.md](05-casos-de-uso.md) | Ejemplos prácticos desde el PC principal (chat, transcribir, TTS, RAG) |
| 6 | [06-operacion-y-mantenimiento.md](06-operacion-y-mantenimiento.md) | Térmica, monitorización, pitfalls conocidos y actualizaciones |

## Arranque rápido (resumen)

1. BIOS: `UMA Frame Buffer Size = 1G`, **Secure Boot OFF**, Fast Boot OFF → [doc 01](01-hardware-y-bios.md)
2. Ubuntu Server 24.04.5 + kernel HWE 7.0 + parámetros GRUB (`ttm.pages_limit`) → [doc 02](02-instalacion-ubuntu.md)
3. Docker + Lemonade + speaches + Caddy + tokens → [doc 03](03-stack-de-inferencia.md)
4. Reserva DHCP para el nodo y SSH solo con clave → [doc 04](04-red-y-seguridad.md)
5. Prueba desde tu PC y conecta tu cliente favorito → [doc 05](05-casos-de-uso.md)

## Rendimiento de referencia (medido en este hardware)

- Techo de ancho de banda: ~218 GB/s efectivos (LPDDR5X-8000, 256 bits); lo útil ronda el 85 %.
- Modelos MoE tipo Qwen (p. ej. ~35B con ~3B activos) en Q4 con decodificación especulativa MTP: **~55-60 tokens/s** por cliente.
- La concurrencia se satura sobre ~4 clientes simultáneos: el nodo rinde mejor con pocos hilos que con muchos.
- Térmica: con curva de ventiladores bien configurada (tope 80 %), cargas largas se estabilizan en 84-87 °C con la sala a 28 °C. Sin control de ventiladores, el hardware colapsa por temperatura: ver [doc 06](06-operacion-y-mantenimiento.md).

## Convenciones de esta guía

- `<IP_NODO>`: la IP reservada por DHCP al nodo en tu red (ej. `192.168.X.Y`).
- `<TU_USUARIO>`: el usuario que crees en el nodo.
- `<TOKEN_HARNESS>` / `<TOKEN_VOICE>`: tokens que generes tú (doc 03). Nunca se comparten ni se suben a un repositorio.
- Las versiones citadas (BIOS 3.12, lemonade 2026.51.5, kernel 7.0.0-56) son las probadas; comprueba siempre la matriz de ROCm para `gfx1151` antes de fijar otras.