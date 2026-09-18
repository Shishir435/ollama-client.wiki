# Troubleshooting Cookbook

Use the [official troubleshooting documentation](https://www.ollamaclient.in/guides/troubleshooting/)
for maintained instructions. These are quick checks for common community
reports.

## 403 or CORS errors with Ollama

The Ollama process must accept the browser extension origin. Check the process
that is actually running, not only the environment of a shell where Ollama was
configured.

```bash
curl -i -H 'Origin: moz-extension://cors-probe' \
  http://127.0.0.1:11434/api/version
```

An HTTP `200` indicates that the origin was accepted. A `403` usually means the
server was not fully restarted after setting `OLLAMA_ORIGINS`.

The optional `olc` helper can configure and verify this:

```bash
olc
olc --check --json
```

See [Fix Ollama CORS errors](https://www.ollamaclient.in/guides/troubleshooting/ollama-cors-error/)
for macOS, Linux, Windows, and Firefox instructions.

## The model list is empty

Check the following in order:

1. The provider process is running.
2. The base URL is correct, including `/v1` when required.
3. The server exposes its model catalog endpoint.
4. At least one chat model is available.
5. The provider connection test succeeds.

Some gateways support chat but do not publish a model catalog. Add the model ID
manually under the provider's **Model IDs** field.

## The connection test fails with 401 or 403

For remote providers, verify the API key and account permissions. For local
providers, a `403` is often an origin/CORS issue rather than an API-key issue.
Do not paste API keys into Issues, Wiki pages, screenshots, or diagnostic logs.

## Chat works but tools or images do not

Capabilities belong to the selected model, not only to the provider. Confirm
that the model supports the feature and that the corresponding tool or context
setting is enabled in Ollama Client.

- Vision requires a vision-capable model.
- Tool calling requires a tool-capable model and enabled tool permissions.
- Image generation is separate from image input.
- Embeddings require a compatible embedding model for local RAG.

## Useful information for a bug report

Include:

- Ollama Client version.
- Browser and browser version.
- Operating system.
- Provider type and server version.
- Base URL without secrets.
- Model ID.
- Exact visible error code and safe reproduction steps.

Open a [GitHub Issue](https://github.com/Shishir435/ollama-client/issues) for a
reproducible bug. Use [Discussions](https://github.com/Shishir435/ollama-client/discussions)
for questions and setup help.
