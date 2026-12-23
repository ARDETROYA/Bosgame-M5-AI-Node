# 05 · Practical use cases

> 🌐 [Versión en español](../05-casos-de-uso.md)

Everything is consumed from any machine on the network through the node's OpenAI API. Replace `<NODE_IP>` with your node's IP and export the matching token in your shell:

```bash
export TOKEN_HAR…NESS   # chat and embeddings
export TOKEN_VOICE=***   # voice
```

## 1. Chat / assistant

```bash
curl -s http://<NODE_IP>:8080/v1/chat/completions \
  -H "Authorization: Bearer $TOKEN_HARNESS" -H "Content-Type: application/json" \
  -d '{"model":"<YOUR_CHAT_MODEL>","messages":[{"role":"user","content":"Summarize in 3 points the advantages of unified memory"}],"max_tokens":500}'
```

> If your model emits reasoning (`reasoning_content`), reserve a generous `max_tokens`: with very low budgets the answer comes back empty because the whole budget is spent on reasoning.

## 2. Transcribe conversations / meetings (STT)

```bash
curl -s http://<NODE_IP>:8080/v1/audio/transcriptions \
  -H "Authorization: Bearer $TOKEN_VOICE" \
  -F file=@meeting.m4a \
  -F model=deepdml/faster-whisper-large-v3-turbo-ct2 \
  -F response_format=json
```

Useful variants:
- **SRT subtitles**: add `-F response_format=srt` and `-F timestamp_granularities[]=segment`.
- **Quick dictation**: record with your favorite tool and pipe it through the same endpoint.
- Use the `Systran/faster-whisper-small` model if you prefer speed over accuracy.

## 3. Text to speech (TTS)

```bash
curl -s http://<NODE_IP>:8080/v1/audio/speech \
  -H "Authorization: Bearer $TOKEN_VOICE" \
  -d '{"model":"speaches-ai/Kokoro-82M-v1.0-ONNX-fp16","input":"Hello, this is the voice of my local node.","voice":"af_heart","response_format":"mp3"}' \
  -o voice.mp3
```

Kokoro is fast (second-long phrases in under 1 s) and has multilingual voices (`af_*`, `ef*`, `bf*`…).

## 4. Embeddings + RAG (ask questions about your documents)

```bash
curl -s http://<NODE_IP>:8080/v1/embeddings \
  -H "Authorization: Bearer $TOKEN_HARNESS" -H "Content-Type: application/json" \
  -d '{"model":"<YOUR_EMBED_MODEL>","input":"text to vectorize"}'
```

With those vectors, build a RAG with whatever you already use (LangChain, LlamaIndex, n8n's vector store, or simply Open WebUI with a documents folder).

## 5. Open WebUI (web client for the main PC)

On the main PC (or another server on the network):

```bash
docker run -d --name open-webui --restart unless-stopped -p 3000:8080 \
  -e OPENAI_API_BASE_URL=http://<NODE_IP>:8080/v1 \
  -e OPENAI_API_KEY=<YOUR_…ESS> \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Open `http://<MAIN_PC_IP>:3000`, create your account (the first one becomes admin) and select the node's models. From there you get chat with history, document upload (RAG), voices and model comparison, without installing anything else.

## 6. Automation (n8n, scripts, Hermes, etc.)

Any orchestrator that speaks the OpenAI HTTP API works:

- **n8n**: HTTP Request node → `http://<NODE_IP>:8080/v1/chat/completions` with the `Authorization` header. Example: a recordings folder → STT → LLM summary → save to Postgres/Notion.
- **Hermes / agents**: configure the node's OpenAI endpoint as a provider and use the local LLM as the brain.
- **Scripts**: `requests`/`fetch` with the same API; the node needs no proprietary SDK.

## 7. Ideas to squeeze the node

| Use case | Services involved |
|---|---|
| Automatic transcription + summary of meetings | STT + chat |
| Subtitles for your videos | STT (SRT) |
| Semantic search over your notes | embeddings + chat |
| Read-aloud of articles/documents | TTS |
| Private chat without the cloud (code, sensitive data) | chat |
| Voice home assistant | TTS + STT + chat |
| Log classification/analysis with the local LLM | chat |

## Next step

→ [06-operations-and-maintenance.md](06-operations-and-maintenance.md)