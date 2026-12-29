# ParalonCloud skills for Claude Code

A Claude Code plugin for [ParalonCloud](https://paraloncloud.com): four skills that teach the agent how to use ParalonCloud well, and the ParalonCloud MCP server, hosted by ParalonCloud at `https://paraloncloud.com/mcp`, that gives it the tools.

| Skill | What the agent learns |
| --- | --- |
| `rent-gpu` | Rent a GPU by the minute for any job (training, running models, image or video generation, rendering, CUDA work, data processing): pick a GPU that fits, confirm the cost, start it, hand over the JupyterLab link, stop it when done |
| `render-blender` | Render a `.blend` on ParalonCloud's GPUs: check the scene is packed, upload it, render a frame or an animation, from one camera or up to 20 at once, test 6 frames first to see what the rest costs, follow it, bring back the frames and the MP4; free minutes first, credits only after your yes |
| `gpu-provider` | Run the GPU machines you rent out: node states and health (load, temperature), add a node, take it off the market and back, price against the market, earnings |
| `llm-inference` | Call open models through the OpenAI-compatible API: chat, embeddings, classification, Responses, Anthropic Messages, batch, images |

## Install

```bash
claude plugin marketplace add ParalonCloud/paralon-skills
claude plugin install paraloncloud@paraloncloud
```

Or inside Claude Code: `/plugin marketplace add ParalonCloud/paralon-skills`, then `/plugin install paraloncloud@paraloncloud`.

When you enable the plugin, Claude Code asks for your ParalonCloud API key and keeps it as a secret; the plugin sends it only to the ParalonCloud MCP server that ParalonCloud hosts at `https://paraloncloud.com/mcp`, as an `Authorization` header. Nothing is installed or run on your computer. The server keeps no session and no key: each request carries its key, used only for that request's calls to the ParalonCloud API. Create a key at [paraloncloud.com/console](https://paraloncloud.com/console) (API keys) and give it the permissions you need:

- **Inference** to call models (on by default),
- **GPU rentals** to rent GPUs,
- **Rendering** to render Blender scenes,
- **My nodes** to manage the nodes you provide.

Use a key only for the agent, with only the permissions it needs. Starting a rental spends credits: it takes a price ceiling, and Claude confirms it with you first. Starting a render says whether it may use credits; without that it stays on your free minutes; stopping a rental stops billing.

The skills' code examples (the OpenAI and Anthropic SDKs) show `YOUR_API_KEY` where your key goes; in your own code, read it from an environment variable or a secret store rather than writing it in the file.

## Try it

> "I want to fine-tune an 8B model with LoRA for about three hours. What GPU do I need and what will it cost? Start it if it's under $5."

> "Render frames 1 to 250 of lighthouse.blend and give me the MP4, on my free minutes."

> "Render frame 1 of house.blend from the cameras Front, Side and Top."

> "How are my nodes doing? Is any GPU running hot? Am I priced right for my 4090?"

> "Switch this script from OpenAI to an open model on ParalonCloud."

## Safety

The skills tell the agent to confirm before anything that costs money or changes a node: starting a rental, a render on credits, a price, availability, adding a node, reclaiming a spot node. Rentals bill per minute until stopped; the agent offers an auto-stop and stops rentals it started when the work is done. Payouts are never reachable from the API.

## What data goes where

Everything goes to ParalonCloud and nowhere else:

- **`https://paraloncloud.com/mcp`**, the MCP server this plugin connects: the tool calls, with your API key in the `Authorization` header. It keeps no session and no key, and passes each call to the ParalonCloud API.
- **`https://paraloncloud.com/api/v1`**, the Rental, Render and Provider API: the `rent-gpu`, `render-blender` and `gpu-provider` skills can call it directly over HTTP when the MCP server is not connected (their `reference.md`).
- **`https://paraloncloud.com/v1`**, the inference API: the `llm-inference` skill writes code that calls it with your prompts.

What ParalonCloud keeps: your account's rentals, nodes, SSH public keys and the email addresses on a private node's access list, for as long as the account has them (rentals stay for billing). A Blender scene you render goes from your computer straight to ParalonCloud's storage, and is deleted a day after its last render; the frames 7 days after the render ended. Prompts and outputs sent to the inference API are not stored. Server logs are kept 14 days. Details: [paraloncloud.com/privacy](https://paraloncloud.com/privacy).

## Other clients

The skills are plain `SKILL.md` folders under `plugins/paraloncloud/skills/` and can be used wherever Agent Skills are supported.

## Links

- Render API: https://paraloncloud.com/docs/render-api
- Rental API: https://paraloncloud.com/docs/rental-api
- Provider API: https://paraloncloud.com/docs/provider-api
- Inference API: https://paraloncloud.com/docs/inference-api

MIT
