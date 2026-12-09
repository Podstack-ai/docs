---
title: Open in Podstack
weight: 25
description: "Open a GitHub, Colab, Kaggle or Hugging Face notebook, model or paper as a Podstack notebook on a GPU. Every /open link form, the badge, and credit codes."
keywords:
  - Open in Podstack
  - Colab
  - Kaggle
  - Hugging Face
  - arXiv
  - notebooks
---

# Open in Podstack

Put `https://podstack.ai/open/` in front of where your work lives. When you press **Open** while signed in, Podstack creates your own notebook from it, ready to connect to a GPU. The notebook is billed per minute while a runtime is connected. You can also paste a link at [podstack.ai/open](https://podstack.ai/open).

## Links

| Link | Opens |
| --- | --- |
| `/open/github/<owner>/<repo>/blob/<branch>/<path>.ipynb` | That notebook file, as your own notebook. |
| `/open/github/<owner>/<repo>` or `/open/github/<owner>/<repo>/tree/<branch>` | A notebook that clones the public repository on the runtime. |
| `/open/kaggle/<owner>/<notebook>` | The Kaggle notebook. Its data loads on the first runtime. |
| `/open/huggingface/<owner>/<model>` | A starter notebook for the model. |
| `/open/huggingface/datasets/<owner>/<name>` | A starter notebook for the dataset. |
| `/open/huggingface/spaces/<owner>/<name>` | A starter notebook for the Space. |
| `/open/arxiv/<id>` | The paper's code: the repository Hugging Face Papers lists, else the first GitHub link in the abstract. |

`hf/` works wherever `huggingface/` does.

## Colab notebooks

Paste the Colab link of a notebook stored on GitHub (`colab.research.google.com/github/…`) at [podstack.ai/colab](https://podstack.ai/colab), or the GitHub link itself. Cells, markdown and outputs come across. A notebook saved only in Google Drive: download it (File › Download › .ipynb) and upload it under Notebooks › New.

## Kaggle

Kaggle calls run on your runtime with the official Kaggle CLI and your own token, saved as a notebook secret (`KAGGLE_API_TOKEN`, or `KAGGLE_USERNAME` and `KAGGLE_KEY`) with access on for that notebook. Data lands in `/kaggle/input/<name>`, as on Kaggle. Podstack's servers never call Kaggle.

## What Podstack reads

Only public metadata: the GitHub repository and the Hugging Face Hub API. Downloads and tokens stay on your runtime. Reading a link creates nothing; a notebook is made only when you press Open.

## Badge for your README

```markdown
[![Open in Podstack](https://podstack.ai/badge/open-in-podstack.svg)](https://podstack.ai/open/github/owner/repo/blob/main/notebook.ipynb)
```

Replace `colab.research.google.com/github/` with `podstack.ai/open/github/` to turn a Colab badge into a Podstack one. Add `?code=YOURCODE` to give readers sponsored credit (see [Credit codes](/docs/billing/wallet/#credit-codes)).

## Run from CI instead

To run a script on a GPU from a workflow, use the [GitHub Action](/docs/guides/github-actions/). To clone a repository onto a GPU instance, see [Launch an instance](/docs/gpu-cloud/launch-a-pod/#github-repository).
