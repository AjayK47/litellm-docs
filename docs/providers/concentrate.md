---
title: "Concentrate API with LiteLLM: Python SDK and Gateway"
sidebar_label: "Concentrate"
description: Call Concentrate's models through LiteLLM with the Python SDK or Gateway. Configure your API key and model name, with no base URL needed. Chat Completions, Responses, and Messages are native.
---

# Concentrate

<SinceVersion v="1.115.0" />

[Concentrate](https://concentrate.ai) is an AI gateway that serves models from several labs through one API key. Use the `concentrate/` prefix with a model ID from Concentrate's model list.

## Overview

| Property | Details |
|----------|---------|
| Provider prefix | `concentrate/` |
| API key environment variable | `CONCENTRATE_API_KEY` |
| Default API base | `https://api.concentrate.ai/v1` |
| Optional API base override | `CONCENTRATE_API_BASE` or the `api_base` parameter |
| Upstream endpoints | `/chat/completions`, `/responses`, `/messages` |
| Model list | `GET https://api.concentrate.ai/v1/models` (public, no key needed) |

LiteLLM sends Responses and Messages requests to Concentrate's own `/responses` and `/messages` endpoints, not through chat completions. Embeddings are not supported.

## Setup

Create an API key in your Concentrate account and export it before you start the SDK or proxy:

```bash
export CONCENTRATE_API_KEY="your-concentrate-api-key"
```

Concentrate model IDs are the bare model name, for example `concentrate/claude-sonnet-5-5`. LiteLLM removes the `concentrate/` prefix and sends `claude-sonnet-5-5` to Concentrate.

## Models with prices in LiteLLM

LiteLLM has prices and limits for the models Concentrate released in the last nine months. Some examples:

| LiteLLM model name | Context | Notes |
|---|---|---|
| `concentrate/claude-sonnet-5-5` | 1M | images and PDFs in, prompt caching, reasoning |
| `concentrate/gpt-6.3-astra` | 1.05M | images and PDFs in, prompt caching, reasoning |
| `concentrate/glm-5.3-flash` | 1M | images and PDFs in, prompt caching, reasoning |
| `concentrate/gemini-3.6-flash` | 1M | images and PDFs in, prompt caching, reasoning |

Any other Concentrate model works with the `concentrate/` prefix. A model without a price in LiteLLM answers normally but logs no spend. The full list is at `GET https://api.concentrate.ai/v1/models`.

Some models are served by more than one upstream provider at different prices. LiteLLM uses the highest price, so the spend it logs can be higher than Concentrate's charge for those models.

## LiteLLM Python SDK

```python
from litellm import completion

response = completion(
    model="concentrate/claude-sonnet-5-5",
    messages=[{"role": "user", "content": "Say hello in five words"}],
)

print(response.choices[0].message.content)
```

For streaming, pass `stream=True` and iterate over the response chunks:

```python
from litellm import completion

response = completion(
    model="concentrate/claude-sonnet-5-5",
    messages=[{"role": "user", "content": "Say hello in five words"}],
    stream=True,
)

for chunk in response:
    print(chunk.choices[0].delta.content or "", end="")
```

### Responses API

```python
import litellm

first = litellm.responses(
    model="concentrate/claude-sonnet-5-5",
    input="My favorite number is 7342. Reply with only OK.",
)

second = litellm.responses(
    model="concentrate/claude-sonnet-5-5",
    previous_response_id=first.id,
    input="What is my favorite number? Reply with only the number.",
)
```

Concentrate keeps the conversation, so `previous_response_id` works without resending the earlier turns.

## LiteLLM Gateway

Save this configuration as `config.yaml`:

```yaml
model_list:
  - model_name: claude-sonnet-5-5
    litellm_params:
      model: concentrate/claude-sonnet-5-5
      api_key: os.environ/CONCENTRATE_API_KEY

general_settings:
  master_key: os.environ/LITELLM_MASTER_KEY
```

Start the proxy with `CONCENTRATE_API_KEY` and `LITELLM_MASTER_KEY` exported in its environment:

```bash
litellm --config config.yaml
```

Set `LITELLM_API_KEY` to the master key or a virtual key from the proxy, then send a request using the configured model alias. This is your LiteLLM key, not your Concentrate API key.

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-5-5",
    "messages": [{"role": "user", "content": "Say hello in five words"}]
  }'
```

The same model answers [Responses API](/docs/response_api) and [Anthropic Messages](/docs/anthropic_unified) requests:

```bash
curl http://localhost:4000/v1/responses \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-sonnet-5-5", "input": "Say hello in five words"}'

curl http://localhost:4000/v1/messages \
  -H "Authorization: Bearer $LITELLM_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-sonnet-5-5", "max_tokens": 200, "messages": [{"role": "user", "content": "Say hello in five words"}]}'
```

A `cache_control` block with `"ttl": "1h"` on a Messages request reaches Concentrate unchanged.

To add every Concentrate model at once, use the wildcard `concentrate/*` as the model:

```yaml
model_list:
  - model_name: concentrate/*
    litellm_params:
      model: concentrate/*
      api_key: os.environ/CONCENTRATE_API_KEY
```

### Add a model in the Admin UI

1. Open **Models + Endpoints**, then **Add Model**.
2. Pick **Concentrate** as the provider and choose a model.
3. Paste your Concentrate API key. Leave **API Base** empty, since LiteLLM already uses `https://api.concentrate.ai/v1`.
4. Click **Add Model**.
