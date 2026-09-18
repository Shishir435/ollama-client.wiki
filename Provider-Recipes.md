# Provider Recipes

This page collects practical provider setups contributed by the community.
For the complete provider matrix and current configuration behavior, see the
[official Provider Setup guide](https://www.ollamaclient.in/guides/provider-setup/).

## Default local endpoints

| Server | Ollama Client base URL | Notes |
| --- | --- | --- |
| Ollama | `http://localhost:11434` | Native API; default fallback provider. |
| LM Studio | `http://localhost:1234/v1` | OpenAI-compatible API. Start the local server in LM Studio. |
| llama.cpp | `http://localhost:8000/v1` | Start `llama-server` with an OpenAI-compatible endpoint. |

After starting a server, open **Settings → Providers**, select the provider,
test the connection, and choose a model.

## Ollama

```bash
ollama serve
ollama pull llama3.2
```

If the extension receives `403` or CORS errors, configure the running Ollama
process with browser-extension origins. The simplest option is the optional
`olc` helper:

```bash
olc
olc --check --json
```

Manual setup and platform-specific instructions are in the
[CORS troubleshooting guide](https://www.ollamaclient.in/guides/troubleshooting/ollama-cors-error/).

## LM Studio

1. Load a model in LM Studio.
2. Start its local server.
3. Use `http://localhost:1234/v1` as the base URL.
4. Select **LM Studio** or an OpenAI-compatible provider in Ollama Client.

The server must expose the OpenAI-compatible `/v1/models` and chat routes. If
your server uses a different port, update the base URL accordingly.

## llama.cpp

```bash
llama-server \
  -m /path/to/model.gguf \
  --host 127.0.0.1 \
  --port 8000
```

Use `http://localhost:8000/v1` in Ollama Client. The model path and command-line
options vary by platform and llama.cpp build.

## Other OpenAI-compatible servers

Use **Add provider → OpenAI-compatible** for vLLM, LocalAI, KoboldCPP, reverse
proxies, and similar servers. Confirm these details before troubleshooting:

- The base URL includes the required version suffix, often `/v1`.
- The server exposes `/models` or `/v1/models`, or you added model IDs manually.
- Authentication is configured if the server requires a bearer token.
- The server accepts requests from the browser extension origin.
- The selected model supports the capabilities you intend to use.

When sharing a recipe, never include API keys, private hostnames, or personal
network details.

## Recipe template

```markdown
### Provider/server name

- Version:
- OS:
- Browser:
- Base URL:
- Start command:
- Model tested:
- Vision/tools/RAG tested:
- Date tested:

Notes and known limitations:
```
