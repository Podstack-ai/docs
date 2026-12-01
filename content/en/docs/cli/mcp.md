---
title: MCP server
weight: 60
description: "podstack mcp serve exposes 23 tools. Once the CLI and the podstack Python package include the job tools, a connected agent can run a training job. Billable and destructive tools run only when confirm is true."
keywords:
  - podstack mcp serve
  - MCP tools
  - confirm
---

# MCP server

```sh
podstack mcp serve
```

That speaks MCP on stdin and stdout. The server uses `podstack auth login` or `PODSTACK_API_KEY`. It does not read a key from the MCP config.

Streamable HTTP, for a client that cannot use stdio:

```sh
podstack mcp serve --http 127.0.0.1:8787
```

The process listens on `POST /mcp`. Keep that address on localhost.

`initialize` includes the welcome guide in its instructions. `podstack agent welcome` prints the same text.

## The 23 tools

Read-only tools do not need `confirm`. They return catalogue rows, prices, and ids from the API. Do not invent a price if a field is missing.

| Tool | Role |
| --- | --- |
| `list_gpus` | GPU catalogue |
| `list_rates` | Live `price_per_hour` rows. Optional `gpu_type`, `region`, `tier` |
| `list_instances` | Instances. Optional `status` |
| `get_instance` | One instance, including its SSH command. Requires `id` |
| `exec_command` | One command over SSH. Requires `id` and `command`. The instance is already billed while it exists |
| `upload_file` | Copy a local file to the instance over SSH |
| `download_file` | Copy a file from the instance over SSH |
| `list_models` | Hosted models and the rates the API returns |
| `list_jobs` | Jobs. Optional `status` |
| `job_logs` | Log text for one job. Requires `id` |
| `list_functions` | Functions that have run. This tool does not create one |
| `list_endpoints` | Dedicated endpoints |
| `balance` | Wallet. If the route is missing, the tool says so |

These tools spend money or destroy something. The server runs them only when `confirm` is `true`. `dry_run: true` returns the request and does not spend.

| Tool | Required fields besides confirm |
| --- | --- |
| `create_instance` | `gpu_type`, `offering_id`, or `template_id`. Also `gpu_count`, `tier`, `region`, `name`, `ssh_key_ids`, `environment`, `disk_gb` |
| `terminate_instance` | `id`. Deletes the instance and its disk |
| `submit_job` | `name`, `gpu_type`, `script`. Optional `image` (default `pytorch/pytorch:latest`) and `timeout_seconds` (default 3600) |
| `cancel_job` | `id` |
| `create_endpoint` | `name`, `model`, `gpu_type`. Optional `min_replicas`, `max_replicas` |
| `delete_endpoint` | `id` |

`run_inference` and `chat` send a chat completion and spend wallet credits. They take `model` and `prompt`, and an optional `system`. They do not read `confirm`. Ask the user before you call them.

`stop_instance` and `start_instance` are in the tool list and return not available. Terminating is how you stop the per-second charge. Launch a new instance instead of starting a stopped one.

Preview, then spend:

```json
{"name": "create_instance", "arguments": {"gpu_type": "<gpu_type>", "gpu_count": 1, "dry_run": true}}
```

```json
{"name": "create_instance", "arguments": {"gpu_type": "<gpu_type>", "gpu_count": 1, "confirm": true}}
```

Use a `gpu_type` from `list_rates`. Do not pass `confirm: true` until the user has agreed to that spend.

## Let an agent run a training job

An agent connected with `podstack agent connect` can run this loop. That command configures Claude Code, Cursor, Codex, and the other clients it supports. The loop works once the installed `podstack` CLI and the `podstack` Python package include these tools. The API is already `https://podstack.ai/api/v1/agent`.

| Tool | What it does |
| --- | --- |
| `list_gpu_offers` | Returns model, class (`Secured` or `Community`), `price_per_hour_usd`, and `available`. Use a row the tool returned. Do not invent a GPU or a price. |
| `launch_job` | Takes an image or a command, a GPU type, a count, env, a session, a max runtime, and a budget. Returns the job id and a cost estimate. `dry_run`, or a missing `confirm`, does not start a GPU. `confirm` true starts it. |
| `get_job_status` | Returns the status of one job. |
| `get_job_logs` | Returns log text. Pass the returned cursor back to read only new text. |
| `wait_for_job` | Long-polls until new logs, a status change, or a timeout. |
| `list_resources` | Lists running jobs, instances, functions, endpoints, and cost so far. |
| `launch_instance` and `terminate_instance` | Start an instance, or tear one down. |
| `cleanup` | Tears down what this caller started in this session or with a tag, and returns a summary. |

Every resource created this way is tagged `source=mcp` plus the agent session id.

Omitted max runtime defaults to 2 hours. Omitted budget defaults to $20. A single call cannot set a budget above $100. Longer than 12 hours is refused.

The per-minute reconcile stops the job or instance when that runtime or budget is reached.

`cleanup` and `terminate` only touch resources this caller started. They return what was destroyed.

The cost estimate is returned before a GPU starts. The same `idempotency_key` does not start a second machine.

Let Claude Code run your training job. Connect with `podstack agent connect claude`, then say:

```text
look up a GPU with list_gpu_offers, dry-run launch_job for python train.py on that GPU, show me the cost estimate, and after I agree launch it with confirm and an idempotency key. Watch the logs with wait_for_job, then cleanup the session.
```

Tool-call order:

```text
list_gpu_offers
launch_job  dry_run=true, image=pytorch/pytorch:latest, command=["python","train.py"], gpu_type from the offer, count=1
launch_job  confirm=true, same arguments, idempotency_key=train-run-001
wait_for_job  job_id and the cursor from the previous call
get_job_status  job_id
cleanup  confirm=true
```
