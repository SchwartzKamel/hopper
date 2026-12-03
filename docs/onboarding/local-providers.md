# Get a first answer from local Ollama

Ollama can answer without a cloud account. **To ask through Hopper**, normal
chat currently requires `AZUREOPENAIENDPOINT` and `AZUREOPENAIAPI` (or the
equivalent saved settings) before it chooses a provider. If you have only
Ollama, use the direct request below; do not invent Azure credentials.

<a name="3-step-1-install-ollama"></a>

## Find a model this machine can serve

Use [Ollama for your platform](https://ollama.com/download), running on
`127.0.0.1:11434`, with a chat model that fits in memory. Use downloaded
weights, not a cloud-backed model. If you need a small model, an optional
`OLLAMA_HOST=http://127.0.0.1:11434 ollama pull llama3.2:1b` downloads it
while you are online.

Run these checks in **one POSIX shell** (Linux, macOS, or WSL) with `curl`.
In WSL or a container, the loopback address must reach Ollama *from that
shell*. Ask the server itself, without a proxy or credentials:

```sh
ollama_url='http://127.0.0.1:11434/v1'
curl -q --noproxy '*' -fsS "$ollama_url/models"
```

Look for an `id` in `data`, for example `llama3.2:1b`. Use the exact ID,
including the tag, in the path you choose below. If the connection is refused
or the list is empty, check the server or download a model before continuing.
`hopper models list` shows Hopper's model registry; `hopper --models` shows
configured aliases and the Azure model list. Neither discovers Ollama models.

## Ollama only: get a reply directly

Substitute your installed ID for the example. Read `choices[0].message.content`
in the response. That is an answer from Ollama, not a test of Hopper.

```sh
curl -q --noproxy '*' -fsS "$ollama_url/chat/completions" \
  -H 'Content-Type: application/json' \
  -d '{"model":"llama3.2:1b","messages":[{"role":"user","content":"Say hello."}],"stream":false}'
```

## Hopper: send one prompt to the same server

Use this path if [Hopper is installed](../../README.md#install) and its
[Azure startup settings](../prerequisites.md) are already configured.
The `llamacpp` preset and Ollama both speak the OpenAI-compatible chat
protocol. The preset does not use the Azure key. Its default endpoint is
`http://localhost:8080/v1`; override it with the URL you just checked.
There is no `ollama` preset, and `openai` points to OpenAI's cloud.
Stock Ollama needs no key: leave `AZ_AI_LLAMACPP_API_KEY` unset and do not
give Ollama your Azure or OpenAI key.

Choose an ID that isn't remapped by a Hopper alias or routed to Foundry:
a configured Foundry match takes priority over the compat mapping. In the
same shell, use the same ID in `AZ_AI_COMPAT_MODELS` and `--model`:

```sh
model='llama3.2:1b'  # Replace with the ID from your local server.
AZ_AI_LOCAL_PROVIDERS=1 AZ_AI_LLAMACPP_ENDPOINT="$ollama_url" \
  AZ_AI_COMPAT_MODELS="llamacpp:$model" \
  no_proxy=127.0.0.1 NO_PROXY=127.0.0.1 AZ_CACHE=0 \
  hopper --offline --raw --model "$model" 'Say hello.'
```

`AZ_AI_LOCAL_PROVIDERS=1` permits loopback; `--offline` refuses non-loopback
provider destinations. Keep both. The opt-in and mapping last for this command only.
Expect reply text on stdout. To confirm where it went, look for a fresh
successful `POST /v1/chat/completions` in your own Ollama server log.
The command bypasses proxies for loopback and disables the response cache.

`--doctor` is not proof of that request: it shows the preset's default URL
and checks key presence even when a key is optional. There is no need to
print or share keys, env files, or logs. For more detail see
[provider routing](../config-reference.md#provider-routing), the
[glossary](../glossary.md), or [contributor onboarding](../onboarding.md).
