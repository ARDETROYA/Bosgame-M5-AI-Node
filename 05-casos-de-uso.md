# 05 · Casos de uso prácticos

> 🌐 [English version](en/05-use-cases.md)

Todo se consume desde cualquier equipo de la red con la API OpenAI del nodo. Sustituye `<IP_NODO>` por la IP de tu nodo y exporta el token que toque en tu shell:

```bash
export TOKEN_HAR…NESS   # chat y embeddings
export TOKEN_VOICE=***   # voz
```

## 1. Chat / asistente

```bash
curl -s http://<IP_NODO>:8080/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN_HARNESS" -H "Content-Type: application/json" \
  -d '{"model":"<TU_MODELO_CHAT>","messages":[{"role":"user","content":"Resume en 3 puntos las ventajas de la memoria unificada"}],"max_tokens":500}'
```

> Si tu modelo emite razonamiento (`reasoning_content`), reserva `max_tokens` generoso: con presupuestos muy bajos la respuesta sale vacía porque todo el presupuesto se gasta en razonar.

## 2. Transcribir conversaciones / reuniones (STT)

```bash
curl -s http://<IP_NODO>:8080/v1/audio/transcriptions \
  -H "Authorization: Bearer $TOKEN_VOICE" \
  -F file=@reunion.m4a \
  -F model=deepdml/faster-whisper-large-v3-turbo-ct2 \
  -F response_format=json
```

Variantes útiles:
- **Subtítulos SRT**: añade `-F response_format=srt` y `-F timestamp_granularities[]=segment`.
- **Dictado rápido**: graba con tu herramienta favorita y pásalo por el mismo endpoint.
- Modelo `Systran/faster-whisper-small` si prefieres velocidad sobre precisión.

## 3. Texto a voz (TTS)

```bash
curl -s http://<IP_NODO>:8080/v1/audio/speech \
  -H "Authorization: Bearer $TOKEN_VOICE" \
  -d '{"model":"speaches-ai/Kokoro-82M-v1.0-ONNX-fp16","input":"Hola, esta es la voz de mi nodo local.","voice":"af_heart","response_format":"mp3"}' \
  -o voz.mp3
```

Kokoro es rápido (frases de segundos en <1 s) y tiene voces multilingües (`af_*`, `ef*`, `bf*`…).

## 4. Embeddings + RAG (preguntar sobre tus documentos)

```bash
curl -s http://<IP_NODO>:8080/v1/embeddings \
  -H "Authorization: Bearer $TOKEN_HARNESS" -H "Content-Type: application/json" \
  -d '{"model":"<TU_MODELO_EMBED>","input":"texto a vectorizar"}'
```

Con esos vectores monta un RAG con lo que ya uses (LangChain, LlamaIndex, la base vectorial de n8n, o simply Open WebUI con la carpeta de documentos).

## 5. Open WebUI (cliente web para el PC principal)

En el PC principal (o en otro servidor de la red):

```bash
docker run -d --name open-webui --restart unless-stopped -p 3000:8080 \
  -e OPENAI_API_BASE_URL=http://<IP_NODO>:8080/v1 \
  -e OPENAI_API_KEY=<TU_TO…ESS> \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Abre `http://<IP_PC_PRINCIPAL>:3000`, crea tu cuenta (la primera queda como admin) y selecciona los modelos del nodo. Desde ahí tienes chat con historial, subida de documentos (RAG), voces y comparación de modelos, sin instalar nada más.

## 6. Automatizaciones (n8n, scripts, Hermes, etc.)

Cualquier orquestador que hable HTTP OpenAI funciona:

- **n8n**: nodo HTTP Request → `http://<IP_NODO>:8080/v1/chat/completions` con el header `Authorization`. Ejemplo: carpeta de grabaciones → STT → resumen del LLM → guardar en Postgres/Notion.
- **Hermes / agentes**: configura el endpoint OpenAI del nodo como proveedor y usa el LLM local como cerebro.
- **Scripts**: `requests`/`fetch` con la misma API; el nodo no necesita SDK propio.

## 7. Ideas para exprimir el nodo

| Caso | Servicios implicados |
|---|---|
| Transcripción + resumen automático de reuniones | STT + chat |
| Subtítulos de tus vídeos | STT (SRT) |
| Buscador semántico de tus notas | embeddings + chat |
| Lectura en voz alta de artículos/documentos | TTS |
| Chat privado sin nube (código, datos sensibles) | chat |
| Asistente del hogar con voz | TTS + STT + chat |
| Clasificación/análisis de logs con el LLM local | chat |

## Siguiente paso

→ [06-operacion-y-mantenimiento.md](06-operacion-y-mantenimiento.md)