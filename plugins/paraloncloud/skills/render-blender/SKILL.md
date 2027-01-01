---
name: render-blender
description: "Render a Blender scene on ParalonCloud's GPUs: upload a .blend, render one frame or an animation (with an MP4), from one camera or several at once, test a few frames first to see what the rest costs, follow it, and download the frames. Confirms before a render that may spend credits. Use when the user wants to render a .blend file or a Blender animation in the cloud, speed up a slow Blender render, render several cameras or make variants of a scene, know what a render will cost, or asks about a render they started on ParalonCloud."
---

# Render Blender scenes on ParalonCloud

ParalonCloud renders `.blend` files on NVIDIA RTX GPUs. The user does not rent or set up a machine: the scene is uploaded, rendered in the background, and the files are downloaded. Several GPUs can work on one animation at once.

Every account starts with **free render minutes**. After them a render is paid from the account's credits, per finished frame. For work inside Blender on a remote machine (modelling, simulations, add-ons), or for other software such as Unreal Engine, rent a GPU instead (the `rent-gpu` skill).

## Tools

With the ParalonCloud MCP server this plugin connects:

| Tool | Use |
| --- | --- |
| `create_render_upload` | Open an upload (`file_name`, `file_size` in bytes): where to send the file, plus `account` (free minutes left, credits, price) and the Blender versions. With `upload_id`, the parts still missing |
| `create_render` | Start a render of an `upload_id`: `frame`, or `frame_start` and `frame_end`; `video`; `camera`, or `shots` for several cameras; `test` for a few frames first; `use_credits`; `max_credits`, the most it may take from them in dollars. **May spend credits** |
| `get_render` | Progress and result; it waits up to 24 seconds itself. With `group_id`, a render of several cameras. Without either, the newest renders |
| `get_render_files` | Links to the MP4 and the frames, valid for an hour. With `group_id`, the MP4 and first frames of every camera |
| `continue_render` | Render the frames that are missing, in the same render: the rest after a test, or where it stopped. `use_credits`, `max_credits`. **May spend credits** |
| `cancel_render` | Stop a render, or with `group_id` all its cameras; the finished frames are kept |

Without the MCP server, the same calls exist over HTTP: see the page "Render API" in the ParalonCloud docs.

The key must have the **Rendering** permission (Console → API keys). A `403 insufficient_scope` means it does not: tell the user to turn it on in the ParalonCloud Console, under API keys, or, when the app is connected by signing in, to disconnect it and connect again with Rendering ticked.

## How to do it

1. **Know the scene.** Which file, one frame or which range, whether they want an MP4, and from which cameras (see below for several). Settings (engine, samples, resolution) come from the file: change one only when the user asks.
2. **Check that it is self-contained.** Only the `.blend` is uploaded. Textures must be packed into it (in Blender: File → External Data → Pack Resources, then save), and simulations baked into the file. Ask, or check with Blender if it is installed here. Missing textures render pink. Once Blender has opened the scene, `missing_files` in `get_render` names what it did not find: tell the user.
3. **Upload it.** `create_render_upload` with the exact size in bytes, then send each part as its answer says. If the upload is cut, call it again with `upload_id` and send only what is missing. The same upload can be rendered again without sending it twice.
   - If you cannot send files from the user's computer (a chat in the browser), say so and send them to the New render page on the ParalonCloud site, where they upload and start it. You can follow that render afterwards with `get_render`.
4. **Decide how it is paid, before starting.** Look at `account` in the upload's answer.
   - Enough free minutes, or the user wants to pay nothing: `use_credits: false`. It can never cost money. An animation that runs out of minutes ends early, with the finished frames kept.
   - Otherwise `use_credits: true`, **only after the user said yes** to paying from their credits. Tell them the price per hour (`price_per_4090_hour`), their minutes and credits, and agree on the most this render may cost. Send that as `max_credits`; without it the only limit is the balance.
5. **For an animation of 10 frames or more, test first.** Send the whole range with `test: true`: it renders 6 frames across it at final quality and stops. Details are below. Skip it when the user wants the whole animation at once, or has rendered this scene already.
6. **Start it** with `create_render` and give the user its `url`, the page with live progress.
7. **Follow it** with `get_render`. For a long render, report now and then rather than at every call, or give the page and check when asked.
8. **Bring the files.** `get_render_files`, then download to where the user wants them. For an animation the MP4 (`video`) is one file; fetch hundreds of frames page by page (`next_after`) only when the user wants the frames. Files are kept for 7 days.
9. **Say what it used**: frames, free minutes, and credits if any.

## Test first, then the rest

- **What comes back.** When the test is `completed`, `get_render` has `rest`: how many frames are left, `minutes_low` to `minutes_high` of compute time, and `credits_low` to `credits_high` in dollars. It is an estimate from the test frames, so give it as a range.
- **Show the user** the test frames (`get_render_files`), the estimate, and `missing_files` if there are any. If the free minutes left cover `minutes_high`, say that instead of the price.
- **Render the rest** with `continue_render` once the user has seen them and agrees. It is the same render: the test frames are kept, not paid again, and the MP4 is made at the end. It is possible for 7 days.
- **The yes for the test is not the yes for the rest.** With `use_credits: true`, ask again with the estimate.
- **`max_credits` is the total for the whole render**, the test included, not the amount to add. To continue, send `credits_used` plus what the user agreed to for the rest.
- **If something looks wrong**, do not continue. The user fixes the scene, and it is uploaded again as a new render.
- **With `shots`**, every animation of 10 frames or more is tested, and the group's `rest` is for all of them. Continue with the `group_id`.

## Several cameras of one scene

Upload the file once and send one `create_render` with `shots`, a list with an entry per camera, up to 20. Do not start one render per camera: a group counts as one render toward the limit of 5, and is followed and stopped as one.

- **Names are exact**, capitals and spaces included, as in Blender's Outliner. If Blender is installed here, read them from the file; otherwise ask the user. Do not guess: a wrong name fails that camera, while the others render.
- **Shared settings go beside `shots`**, and an entry has only what differs. For example `samples: 128` for all, with `{"camera": "Front", "frame_start": 1, "frame_end": 120, "video": "with_frames"}` and `{"camera": "Side", "frame": 1}`.
- **A scene with more than one camera**: without `camera` or `shots`, the file's own active camera renders, or the ones on its timeline markers. Ask which ones the user wants when it is not clear.
- **The estimate is for all the cameras**: frames times cameras. The price is the same as rendering them one by one, and the user's yes covers the whole group, so say how many cameras and frames it has.
- **On free minutes they render one after another**, on credits at the same time.
- **The answer has a `group_id`** and one render per camera. Follow it with `get_render` and that `group_id`. `partial` means some frames are missing; each camera's `error` says why.
- **Files**: `get_render_files` with the `group_id` gives every camera's MP4 and first frames. For the rest of one camera's frames use its `render_id`. Save an animation's cameras in a folder each.

Never start or continue a render with `use_credits: true` without the user's yes for it. One yes covers one start, not the next.

## When something is off

| What you see | What it means |
| --- | --- |
| `frame_end` before `frame_end_asked` | The minutes, the credits or `max_credits` ended first. If `can_continue` is true, `continue_render` renders the missing ones; with credits, only after a yes |
| `402 free_minutes_used` | No minutes left with `use_credits: false`. Nothing started. Offer credits, and wait for a yes |
| `402 credits_used` | No minutes and no credits: the user adds credits on the Add Credits page of the site |
| `402 max_credits_reached` | Too little of the render's `max_credits` is left to continue. Ask the user before sending a higher one |
| `cancelled`, the error names `max_credits` | A frame cost more than what was left, and was not charged. With `can_continue`, continue with a higher `max_credits`; without it, start the render again with a higher one. Only after a yes |
| `409 upload_incomplete` | Parts are missing: `create_render_upload` with the `upload_id` lists them |
| `404 upload_not_found` | The scene is no longer kept (a day after its last render): upload it again |
| `429 max_concurrent_jobs` | 5 renders are waiting or running already |
| A camera of a group `failed` with a name in `error` | The file has no camera with that name. Check the name and render that camera alone |
| `missing_files` with a `total` above 0 | The scene uses files that are not in it. The user packs them, and it is uploaded and rendered again |
| `409 nothing_left` | Every frame is rendered, or the 7 days have passed: start a new render |
| `status: failed` | `error` says why and what to change. Do not start it again unchanged |

EEVEE and Cycles both work. An animation needs `frame_start` and `frame_end`; `EXR` frames have no MP4.

Docs: the pages "Render with Blender" and "Render API" in the ParalonCloud docs.
