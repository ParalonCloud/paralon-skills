# Provider API over HTTP

For when the ParalonCloud MCP server is not connected. The base URL is on the page "Provider API" of the ParalonCloud docs; header `Authorization: Bearer YOUR_API_KEY` (a `prlc_` key with the My nodes permission). Bodies are JSON.

| Call | What it does |
| --- | --- |
| `GET /nodes` | Your nodes: state, price, rental, live GPU metrics |
| `GET /nodes/{id}` | One node |
| `POST /nodes` | Add a node: `name`, `type` (`gpu`, `cpu` or `mac`), `os` (`linux` or `windows`). The answer has the install command for the machine, which holds the node's secret token |
| `GET /nodes/{id}/command` | The install command again |
| `PATCH /nodes/{id}` | Change any of `available`, `price_per_hour` (USD per hour, or null for the default), `spot`, `name` |
| `GET /nodes/{id}/access` | Who can rent it |
| `PUT /nodes/{id}/access` | Set who can rent it: `entries`, each `kind` (`email`, `domain` or `org`) and `value` (an organization by name or ID); the whole list at once, an empty list for everyone |
| `POST /nodes/{id}/reclaim` | Spot node: take it back (a spot rental stops two minutes later) |
| `GET /earnings` | Earnings by UTC day; `days` 1 to 366, default 30 |

Node fields: `id`, `name`, `type`, `online`, `state` (`available`, `rented`, `paused`, `not_verified`, `not_ready`, `offline`), `available`, `spot`, `gpus[]` (`model`, `vram_mb`), `price` (`default`, `min`, `max`, `custom`, `renter_pays`), `verification` (`status`, `verified_at`, `error`), `rent_ready`, `rent_ready_reason`, `reputation` (`tier`, `score`), `last_seen`, `metrics` (`at`, `gpus[]` with `utilization_pct`, `temperature_c`, `power_w`, `vram_used_mb`, `vram_free_mb`; `cpu_pct`, `memory_used_mb`, `memory_free_mb`), `rental` (`id`, `status`, `started_at`, `ends_at`, `price_per_hour`, `reclaim_at`).

Earnings: `days[]` (`day`, `rentals`, `inference`, `total`, `nodes[]`), `total`, `earnings_balance`, `running_rentals_billed_before_fee`.

Access answer: `node_id`, `private` (true when the list is not empty), `entries[]` (`kind`: `email`, `domain` or `org`; `value`; `name` for an org). A private node is seen and rented only by those listed, and takes no ParalonCloud workloads.

Errors: `400 invalid_request` (bad field, price outside min to max), `400 invalid_entry` (an access entry that is not an email, a domain or an existing organization; the list is left as it was), `401 invalid_api_key`, `403 insufficient_scope`, `404 node_not_found`, `409 conflict` (spot change while rented, reclaim on a node that is not spot), `429 rate_limit_exceeded` (also: at most 20 new nodes an hour per key).

Full docs: the page "Provider API" in the ParalonCloud docs.
