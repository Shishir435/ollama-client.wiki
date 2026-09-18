# Configuration Examples

These examples are starting points for local-first workflows. Adapt them to
your operating system and provider version.

## Local RAG with Ollama

Install one chat model and one embedding model:

```bash
ollama pull llama3.2
ollama pull all-minilm:latest
```

In Ollama Client:

1. Select the Ollama provider.
2. Choose the chat model in the model menu.
3. Open **Settings → Knowledge**.
4. Confirm the embedding model and enable local file/chat retrieval as needed.
5. Upload a file and verify that retrieved sources appear after a response.

Chat history and embeddings are stored locally by default. See the
[privacy documentation](https://www.ollamaclient.in/concepts/privacy/) for
storage and network details.

## Private local web search with SearXNG

From the Ollama Client repository:

```bash
cd searxng
docker compose up -d
```

Then open **Settings → Knowledge & web → Web Search**:

1. Enable web search.
2. Select **SearXNG**.
3. Set the endpoint to `http://localhost:8080`.
4. Run **Test search**.

Web search is optional and off by default. Treat returned page titles and
snippets as untrusted content.

## Using `olc` for Ollama setup

`olc` is optional; Ollama Client works without it. Once installed:

```bash
olc                 # start or reuse local Ollama
olc --check --json  # inspect readiness without generating text
olc --debug         # run with foreground diagnostics
```

Use `olc --lan` only when trusted-network access is intended. Ollama's native
API does not provide authentication, so avoid exposing it to an untrusted
network.

## Local OpenAI-compatible proxy

For a compatible local proxy, add an OpenAI-compatible provider and use the
proxy's documented `/v1` base URL. Add model IDs manually if the proxy does not
provide a model catalog.

When sharing a configuration, redact API keys, access tokens, private IP
addresses, and user-specific filesystem paths.
