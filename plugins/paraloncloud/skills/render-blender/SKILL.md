---
name: render-blender
description: "Render a Blender scene on ParalonCloud's GPUs: upload a .blend, render one frame or an animation (with an MP4), follow it, and download the frames. Confirms before a render that may spend credits. Use when the user wants to render a .blend file or a Blender animation in the cloud, speed up a slow Blender render, make variants of a scene, or asks about a render they started on ParalonCloud."
---

# Render Blender scenes on ParalonCloud

ParalonCloud renders `.blend` files on NVIDIA RTX GPUs. The user does not rent or set up a machine: the scene is uploaded, rendered in the background, and the files are downloaded. Several GPUs can work on one animation at once.

Every account starts with **free render minutes**. After them a render is paid from the account's credits, per finished frame. For work inside Blender on a remote machine (modelling, simulations, add-ons), or for other software such as Unreal Engine, rent a GPU instead (the `rent-gpu` skill).

## Tools

With the ParalonCloud MCP server this plugin connects (`https://paraloncloud.com/mcp`):

| Tool | Use |
| --- | --- |
| `create_render_upload` | Open an upload (`file_name`, `file_size` in bytes): where to send the file, plus `account` (free minutes left, credits, price) and the Blender versions. With `upload_id`, the parts still missing |
| `create_render` | Start a render of an `upload_id`: `frame`, or `frame_start` and `frame_end`; `video`; `use_credits`. **May spend credits** |
| `get_render` | Progress and result; it waits up to 24 seconds itself. Without `render_id`, the newest renders |
| `get_render_files` | Links to the MP4 and the frames, valid for an hour |
| `cancel_render` | Stop a render; the finished frames are kept |

Without the MCP server, the same calls exist over HTTP: https://paraloncloud.com/docs/render-api

The key must have the **Rendering** permission (Console → API keys). A `403 insufficient_scope` means it does not: tell the user to turn it on at https://paraloncloud.com/console, or, when the app is connected by signing in, to disconnect it and connect again with Rendering ticked.

## How to do it

1. **Know the scene.** Which file, one frame or which range, and whether they want an MP4. Settings (engine, samples, resolution) come from the file: change one only when the user asks.
2. **Check that it is self-contained.** Only the `.blend` is uploaded. Textures must be packed into it (in Blender: File → External Data → Pack Resources, then save), and simulations baked into the file. Ask, or check with Blender if it is installed here. Missing textures render pink.
3. **Upload it.** `create_render_upload` with the exact size in bytes, then send each part as its answer says. If the upload is cut, call it again with `upload_id` and send only what is missing. The same upload can be rendered again without sending it twice.
   - If you cannot send files from the user's computer (a chat in the browser), say so and send them to https://paraloncloud.com/render/jobs/new, where they upload and start it. You can follow that render afterwards with `get_render`.
4. **Decide how it is paid, before starting.** Look at `account` in the upload's answer.
   - Enough free minutes, or the user wants to pay nothing: `use_credits: false`. It can never cost money. An animation that runs out of minutes ends early, with the finished frames kept.
   - Otherwise `use_credits: true`, **only after the user said yes** to paying from their credits. Tell them the price per hour (`price_per_4090_hour`), their minutes and credits, and that there is no spending limit per render other than the balance.
5. **For a long animation, render one frame first.** Take one from the middle, read `free_minutes_used` or `credits_used`, and multiply by the number of frames. Give the user that estimate, and show them the frame, before starting the rest.
6. **Start it** with `create_render` and give the user its `url`, the page with live progress.
7. **Follow it** with `get_render`. For a long render, report now and then rather than at every call, or give the page and check when asked.
8. **Bring the files.** `get_render_files`, then download to where the user wants them. For an animation the MP4 (`video`) is one file; fetch hundreds of frames page by page (`next_after`) only when the user wants the frames. Files are kept for 7 days.
9. **Say what it used**: frames, free minutes, and credits if any.

Never start a render with `use_credits: true` without the user's yes for that render. One yes covers one render, not the next.

## When something is off

| What you see | What it means |
| --- | --- |
| `frame_end` before `frame_end_asked` | The minutes or credits ended first. If `can_continue` is true, the user can continue from the render's page, or you start a new render of the missing frames |
| `402 free_minutes_used` | No minutes left with `use_credits: false`. Nothing started. Offer credits, and wait for a yes |
| `402 credits_used` | No minutes and no credits: https://paraloncloud.com/add-credits |
| `409 upload_incomplete` | Parts are missing: `create_render_upload` with the `upload_id` lists them |
| `404 upload_not_found` | The scene is no longer kept (a day after its last render): upload it again |
| `429 max_concurrent_jobs` | 5 renders are waiting or running already |
| `status: failed` | `error` says why and what to change. Do not start it again unchanged |

EEVEE and Cycles both work. An animation needs `frame_start` and `frame_end`; `EXR` frames have no MP4.

Docs: https://paraloncloud.com/docs/render and https://paraloncloud.com/docs/render-api
