---
title: GitHub Actions
weight: 30
description: "Run a script on a Podstack GPU from a GitHub workflow with Podstack-ai/run-gpu@v1. Logs stream into the workflow, and the step fails when the job fails."
keywords:
  - GitHub Actions
  - run-gpu
  - CI GPU
  - jobs
---

# GitHub Actions

[`Podstack-ai/run-gpu@v1`](https://github.com/Podstack-ai/run-gpu) runs a script on a Podstack GPU as a [job](/docs/jobs/). It streams the job's logs into the workflow and fails the step when the job fails. The job is billed to the API key's project per second of runtime. Cancelling the workflow cancels the job.

```yaml
name: train
on: [push]
jobs:
  train:
    runs-on: ubuntu-latest
    steps:
      - uses: Podstack-ai/run-gpu@v1
        with:
          api-key: ${{ secrets.PODSTACK_API_KEY }}
          gpu-type: h100_80gb
          image: pytorch/pytorch:latest
          secrets: HF_TOKEN,WANDB_API_KEY
          script: |
            pip install -r requirements.txt
            python train.py --epochs 3
```

## Setup

1. In the console, open [API Keys](https://podstack.ai/app/api-keys) and create a key. A key with the **jobs** scope is enough.
2. In GitHub, add it to the repository as the secret `PODSTACK_API_KEY`.
3. To pass tokens such as `HF_TOKEN`, save them as project secrets on the [Secrets](https://podstack.ai/app/secrets) page and name them in `secrets`.

## Inputs

| Input | Default | |
| --- | --- | --- |
| `api-key` | required | Podstack API key (`ps_live_…`). |
| `gpu-type` | required | GPU to run on, for example `h100_80gb`. Jobs › Submit job in the console lists them. |
| `script` | required | Shell script to run. |
| `image` | `pytorch/pytorch:latest` | Container image. |
| `name` | `<repo>-<run id>` | Job name. |
| `timeout-seconds` | `3600` | The job is cancelled after this and billed only for the time it ran. |
| `checkout` | `true` | Clone this repository at the triggering commit into `/workspace/repo` and run the script there. |
| `checkout-token` | `${{ github.token }}` | Used only to clone a private repository. GitHub expires it when the workflow ends. |
| `secrets` | | Podstack project secrets to pass as environment variables, comma-separated. |
| `wait` | `true` | `false` submits the job and returns at once. |
| `api-base` | `https://podstack.ai/api/v1` | |

## Outputs

`job-id`, `status` (`succeeded`, `failed`, `cancelled`, or `queued` when `wait` is `false`), and `cost-usd` when the job reports it.

## Billing

A job spends wallet credit like any other job. See [Jobs pricing and billing](/docs/jobs/pricing-and-billing/). Keep the key in repository secrets. Never put it in the workflow file.
