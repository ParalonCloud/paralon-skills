---
name: llm-inference
description: "Call open models on ParalonCloud's OpenAI-compatible API from code: chat completions, embeddings, classification, the Responses and Anthropic Messages formats, batch jobs and images, with the OpenAI or Anthropic SDKs. Use when the user wants to call or integrate a ParalonCloud model, switch an OpenAI-style app to an open model, or set up keys, models, streaming or batch on ParalonCloud."
---

# Call open models on ParalonCloud

ParalonCloud serves open models on independent GPU nodes behind an **OpenAI-compatible API**. Existing OpenAI code works by changing the base URL and the key.

- Base URL: shown in the ParalonCloud Console and on the page "Inference API" in the docs. Ask the user for it if you cannot read either, and do not guess it
- Auth: `Authorization: Bearer prlc_...` (the user creates a key in the Console, under API keys)
- The key needs the **Inference** permission (on by default). `403 insufficient_scope` means it was turned off for that key.

## Pick the model at runtime

The catalog changes as nodes come and go. **Never hard-code a model list from memory**: read it from `GET /v1/models` (in the SDKs, `client.models.list()`).

Each entry has `id` (the `model` value to send), `type` (`chat`, `embedding`, `classification`, ...) and `max_context`. Choose by kind first, then size: a smaller chat model is faster and cheaper, a larger one better at hard reasoning and long context. Keep prompt plus reply under `max_context`.

## Endpoints

| Endpoint | For |
| --- | --- |
| `POST /v1/chat/completions` | Chat, streaming (`"stream": true`), tools, JSON output |
| `POST /v1/responses` | The OpenAI Responses format |
| `POST /v1/messages` | The Anthropic Messages format (Anthropic SDK) |
| `POST /v1/embeddings` | Vectors for search and RAG |
| `POST /v1/classify` | Zero-shot text classification against labels you give |
| `POST /v1/images/generations` | Images |
| `POST /v1/files`, `POST /v1/batches` | Batch jobs: a JSONL file of requests, results within 24 hours at half the token price |
| `GET /v1/models` | The live catalog |

## Code

In code you write for the user, never put the key in the file: read it from an environment variable or the project's secret store, and tell the user to set it.

With the OpenAI SDK (Python or Node.js), create the client with the key and the ParalonCloud base URL, list the models, take the `id` of one whose `type` is `chat`, and call chat completions with it as with OpenAI. The reply is in the first choice's message. Complete examples in Python, Node.js and over HTTP are in the Console, under **Get code**, and on the page "Inference API" in the docs.

Embeddings take `{"model": "<embedding id>", "input": ["text one", "text two"]}`. Frameworks that accept an OpenAI base URL (LangChain, LlamaIndex, Vercel AI SDK, LiteLLM, n8n) work the same way.

## Billing and errors

- A free key has a one-time token trial, unlocked in the Console; after that a premium key pays per token from prepaid credits. Prices are on the site's Pricing page.
- `401` wrong or revoked key; `402` trial used up or no credits (the user tops up on the Add Credits page); `403 insufficient_scope` key without Inference; `404` model id not in `/v1/models` right now; `429` rate limit (retry with backoff).
- Keep keys in environment variables, never in client-side code or commits.

Docs: the page "Inference API" in the ParalonCloud docs.
