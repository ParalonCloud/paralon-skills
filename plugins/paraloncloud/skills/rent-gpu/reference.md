# Rental API over HTTP

For when the ParalonCloud MCP server is not connected. The base URL is on the page "Rental API" of the ParalonCloud docs; header `Authorization: Bearer YOUR_API_KEY` (a `prlc_` key with the GPU rentals permission). Bodies are JSON (`Content-Type: application/json`).

| Call | What it does |
| --- | --- |
| `GET /gpus` | GPUs free now |
| `GET /templates` | Apps a rental can start with (ComfyUI, Open WebUI with Ollama, Unsloth Studio) |
| `GET /balance` | The credit balance, in USD |
| `POST /rentals` | Start a rental (asynchronous). Send an `Idempotency-Key` header (a new UUID per rental): a retry with the same key returns the same rental |
| `GET /rentals/{id}` | Status and connection; ask again every few seconds until `connection_pending` is false |
| `GET /rentals` | Active rentals (`?status=all` for history) |
| `PATCH /rentals/{id}` | Move or remove the auto-stop of a running rental, or rename it |
| `DELETE /rentals/{id}` | Stop it and its billing (safe to repeat) |
| `GET /ssh-keys`, `POST /ssh-keys`, `DELETE /ssh-keys/{id}` | The SSH public keys every SSH rental installs |

`POST /rentals` body: `node_id` (required, from `/gpus`), `type` (`"jupyter"`, the default, or `"ssh"`), `template` (an app slug from `/templates`, on a node whose `/gpus` `templates` has it), `hours` (1 to 720, optional auto-stop), `name` (optional label), `max_price_per_hour` (the price shown to the user; a higher price is refused with `409 price_changed`).

`PATCH /rentals/{id}` body: `hours` (whole hours from now, 1 to 720, for a new auto-stop earlier or later than before; `null` removes it) and/or `name` (empty string clears it). A new auto-stop needs a balance that covers the rental until then. Answers `rental_id`, `expires_at`, `name`.

`POST /ssh-keys` body: `public_key` (the one line of a `.pub` file, never a private key), `name` (optional).

`GET /gpus` item: `node_id`, `gpus[]` (`model`, `vram_mb`, `compute_cap`), `price_per_hour`, `list_price_per_hour`, `spot`, `verified`, `reserved_for_you` (a node its provider keeps for you or your organization; listed first, nobody else sees it), `ssh` (can start with `type: "ssh"`), `templates`, `country`, `country_code`.

`GET /rentals/{id}`: `status` (`pending`, `running`, `stopped`, ...), `connection_pending`, `connection.access_url` (the Jupyter link), for SSH `connection.ssh_command` / `ssh_host` / `ssh_user`, with a template `app.state` (`installing`, `starting`, `ready`, `failed`) and `connection.app_url` (its link, with its token), `price_per_hour`, `expires_at` (the auto-stop, or null), `spot`, `reclaim_at`.

Errors: `401 invalid_api_key`, `402 insufficient_credits`, `403 insufficient_scope` / `fixed_length` (a free trial rental keeps its length), `404 rental_not_found` / `node_not_found`, `409 node_rented` / `node_offline` / `node_not_ready` / `rental_limit_reached` / `ssh_not_available` / `price_changed` / `rental_not_running`, `400 no_ssh_key` / `invalid_key` / `invalid_request`, `429 rate_limit_exceeded`.

Full docs: the page "Rental API" in the ParalonCloud docs.
