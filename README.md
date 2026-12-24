<div align="center">

# Hands-On Large Language Models

### Companion notebooks: every chapter explained, executed and ready to run

Twelve notebooks that follow the book by Jay Alammar and Maarten Grootendorst,<br>
from the first token to a fine-tuned assistant. Written for people who are learning this for the first time.

[![Chapters](https://img.shields.io/badge/chapters-12%20of%2012-2ea44f)](#the-notebooks)
[![Runs on Colab](https://img.shields.io/badge/Google%20Colab-free%20T4%20GPU-F9AB00?logo=googlecolab&logoColor=white)](#getting-started)
[![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)](#getting-started)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Transformers-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/docs/transformers)

[Notebooks](#the-notebooks) &nbsp;|&nbsp; [Getting started](#getting-started) &nbsp;|&nbsp; [Where to begin](#where-to-begin) &nbsp;|&nbsp; [Experiments](#what-the-experiments-show) &nbsp;|&nbsp; [FAQ](#faq) &nbsp;|&nbsp; [Credits](#credits-and-licence)

</div>

---

## Why this repository

Reading about attention is one thing. Seeing a real attention head connect "it" with "cat" is another. These notebooks close that gap: they walk through each chapter in plain language, run its code, and explain what comes out.

- **You can read them like a chapter.** Every idea is explained in simple words, with an everyday picture and a small example you can check with a pencil. The formula comes after that.
- **Every result is explained.** Each plot comes with help on how to read it, and each training log says what the curves mean and why the loss starts where it does.
- **The outputs are already there.** All notebooks were run from top to bottom. You can study them on GitHub without starting anything.
- **The code runs today.** Listings that no longer work with current libraries are repaired and marked with `# fix:`, so you can see what changed.
- **There is more when you want it.** 32 optional *Going deeper* blocks hold the formal version, and 29 extra experiments answer the questions that come up after a chapter.

## The notebooks

### Part 1: Understanding language models

| # | Chapter | What you build and see | API key | Run |
|:-:|---|---|---|---|
| 1 | [An Introduction to Large Language Models](01.Introduction_to_LLMs.ipynb) | From counting words to attention, and a first text from an open model | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/01.Introduction_to_LLMs.ipynb) |
| 2 | [Tokens and Embeddings](02.Tokens_and_Embedding.ipynb) | How eight tokenizers cut the same text, and a song recommender built from playlists | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/02.Tokens_and_Embedding.ipynb) |
| 3 | [Looking Inside Large Language Models](03.Looking_Inside_LLMs.ipynb) | The path from a prompt to the next token: attention, the KV cache, RoPE | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/03.Looking_Inside_LLMs.ipynb) |

### Part 2: Using pretrained language models

| # | Chapter | What you build and see | API key | Run |
|:-:|---|---|---|---|
| 4 | [Text Classification](04.Text_Classification.ipynb) | Movie reviews sorted in several ways, with and without labels | OpenAI, optional | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/04.Text_Classification.ipynb) |
| 5 | [Text Clustering and Topic Modeling](05.Clustering_and_Topic_Modeling.ipynb) | Thousands of paper abstracts grouped and named with UMAP, HDBSCAN and BERTopic | OpenAI, optional | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/05.Clustering_and_Topic_Modeling.ipynb) |
| 6 | [Prompt Engineering](06.Prompt_Engineering.ipynb) | Temperature, examples, chain-of-thought, and answers in a guaranteed format | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/06.Prompt_Engineering.ipynb) |
| 7 | [Advanced Text Generation Techniques and Tools](07.Advanced_Text_Generation.ipynb) | Quantized models, chains, three kinds of memory, and a ReAct agent | OpenAI, optional | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/07.Advanced_Text_Generation.ipynb) |
| 8 | [Semantic Search and RAG](08.Semantic_Search_and_RAG.ipynb) | Dense retrieval, reranking, evaluation, and answers grounded in documents | Cohere, optional | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/08.Semantic_Search_and_RAG.ipynb) |
| 9 | [Multimodal Large Language Models](09.Multimodal_LLMs.ipynb) | CLIP and BLIP-2: comparing pictures with text, and asking questions about a photo | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/09.Multimodal_LLMs.ipynb) |

### Part 3: Training and fine-tuning language models

| # | Chapter | What you build and see | API key | Run |
|:-:|---|---|---|---|
| 10 | [Creating Text Embedding Models](10.Creating_Text_Embedding_Models.ipynb) | Contrastive learning, loss functions, Augmented SBERT and TSDAE | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/10.Creating_Text_Embedding_Models.ipynb) |
| 11 | [Fine-Tuning Representation Models for Classification](11.Fine_Tuning_Representation_Models.ipynb) | BERT, frozen layers, SetFit with 32 labels, and named-entity recognition | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/11.Fine_Tuning_Representation_Models.ipynb) |
| 12 | [Fine-Tuning Generation Models](12.Fine_Tuning_Generation_Models.ipynb) | From base model to assistant on one small GPU: QLoRA and DPO | None | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/farrelrassya/Hands-On-Large-Language-Models/blob/main/12.Fine_Tuning_Generation_Models.ipynb) |

All chapters are made for a GPU, and the free T4 in Google Colab is enough for each of them.

## Getting started

**Just reading?** Click a chapter title above. GitHub shows the notebook with all its outputs.

**Running it yourself:**

1. Click **Open in Colab** next to a chapter.
2. Choose **Runtime > Change runtime type > T4 GPU**.
3. Run the cells from top to bottom, or choose **Runtime > Run all**.

Each notebook installs what it needs. Chapters 10 to 12 train several models and take about an hour each, so start them and read along.

<details>
<summary><b>API keys (optional)</b></summary>

<br>

Four chapters have a part that uses an outside service. You can leave it out: those cells are skipped or replaced by an open model, and the rest still runs.

| Chapter | Service | Name of the Colab Secret | Cost |
|:-:|---|---|---|
| 4, 5, 7 | OpenAI | `OPENAI_API_KEY` | Paid, small amounts |
| 8 | Cohere | `COHERE_API_KEY` | Free trial key |

In Colab, click the key symbol on the left, add the secret under this name, and switch on access for the notebook. Never write a key into a cell.

</details>

<details>
<summary><b>Running on your own machine</b></summary>

<br>

The notebooks are built and tested on Google Colab. On your own machine you need an NVIDIA GPU with about 16 GB of memory, and you have to install the packages that Colab already brings along. Cells that read a key use `google.colab` and must be adapted.

```bash
git clone https://github.com/farrelrassya/Hands-On-Large-Language-Models.git
cd Hands-On-Large-Language-Models
jupyter lab
```

</details>

## Where to begin

```mermaid
flowchart LR
    A["<b>Part 1</b><br/>How do they work?<br/>Chapters 1-3"] --> B["<b>Part 2</b><br/>What can I do with them?<br/>Chapters 4-9"]
    B --> C["<b>Part 3</b><br/>How do I train my own?<br/>Chapters 10-12"]
```

New to language models? Read the chapters in order. If you have a goal in mind, take a shorter way:

| I want to... | Read |
|---|---|
| understand what happens inside a model | 1 → 2 → 3 |
| sort, group or label a pile of texts | 2 → 4 → 5 → 11 |
| write better prompts and build an agent | 3 → 6 → 7 |
| let a model answer questions about my documents | 2 → 6 → 8 → 10 |
| work with pictures and text together | 1 → 2 → 9 |
| fine-tune a language model on a small GPU | 3 → 6 → 11 → 12 |

You need basic Python. Everything else is explained when it first appears.

## What the experiments show

Every number below was measured in the notebooks. Run them and check.

| Question | What came out | Chapter |
|---|---|:-:|
| Does a real attention head know what "it" means? | In "Sarah fed the cat because it", one head of Phi-3 gives **90%** of its attention to "cat" | [3](03.Looking_Inside_LLMs.ipynb) |
| Are ten labeled examples better than none? | No. With ten labels the average F1 is **0.68**. Without any labels it is **0.78** | [4](04.Text_Classification.ipynb) |
| Does a model need to write down its steps? | Answering at once: **0 of 20** correct. Step by step: **20 of 20** | [6](06.Prompt_Engineering.ipynb) |
| What do you lose with a 4-bit model? | Nothing on 20 easy math problems, and it writes **49** instead of **27** tokens per second | [7](07.Advanced_Text_Generation.ipynb) |
| Can a sticky note fool CLIP? | Yes. With the wrong word on the photo, it drops from **100%** to **8%** correct | [9](09.Multimodal_LLMs.ipynb) |
| How far do 32 labeled reviews take you? | BERT reaches an F1 of **0.73**, SetFit **0.85** | [11](11.Fine_Tuning_Representation_Models.ipynb) |

These are small experiments, made for learning. They are not benchmarks.

## How a chapter is built

| Part | What it is for |
|---|---|
| **What you will learn** | The goals of the chapter in a few lines |
| **Main text** | The ideas in the order of the book, with its code, figures and results |
| **Going deeper** | Optional: the formula, the exact name, where an idea comes from |
| **Summary** | The chapter as a short story, and what comes next |
| **Under the hood** | Optional: small experiments that go beyond the book |

Three marks appear in the code: `# fix:` is a line that had to change, `# added:` is a line that was missing, and `# knob:` is a value you are invited to change.

## Repository layout

```text
.
├── 01.Introduction_to_LLMs.ipynb
├── ...
├── 12.Fine_Tuning_Generation_Models.ipynb
├── Folder-photos/        figures used in the notebooks, one folder per chapter
└── README.md
```

An earlier version of chapters 1 to 7 is kept on the branch [`v1-original`](https://github.com/farrelrassya/Hands-On-Large-Language-Models/tree/v1-original).

## FAQ

<details>
<summary><b>Do I need the book?</b></summary>
<br>
You can follow the notebooks without it. The book has more detail, better pictures and the authors' own voice, so it is worth having.
</details>

<details>
<summary><b>Why are my numbers a little different?</b></summary>
<br>
Another GPU or a newer version of a library can change the last digits. Outputs from a paid service or a web search can change with every run. The notebooks say so where it matters.
</details>

<details>
<summary><b>Colab says "No CUDA device" or runs out of memory. What now?</b></summary>
<br>
For the first one, choose <b>Runtime > Change runtime type > T4 GPU</b> and run all cells again. For the second one, choose <b>Runtime > Restart session</b> and start from the top. Running one notebook at a time also helps.
</details>

<details>
<summary><b>I found a mistake. Where do I report it?</b></summary>
<br>
Please open an <a href="https://github.com/farrelrassya/Hands-On-Large-Language-Models/issues">issue</a> with the chapter, the cell and the error message.
</details>

## Credits and licence

This is an independent learning project. It is not affiliated with or endorsed by the authors or O'Reilly Media.

- **The book:** [*Hands-On Large Language Models*](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/) by Jay Alammar and Maarten Grootendorst (O'Reilly, 2024). The ideas, the structure and the figures are theirs. The figures remain the property of their owners.
- **The original code:** [HandsOnLLM/Hands-On-Large-Language-Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models), published under Apache-2.0. Code taken from it stays under that licence.
- **Datasets and models** are credited at the end of the notebooks that need it, and keep their own licences.

If these notebooks help you, please support the authors and cite the book:

```bibtex
@book{alammar2024handsonllm,
  author    = {Jay Alammar and Maarten Grootendorst},
  title     = {Hands-On Large Language Models: Language Understanding and Generation},
  publisher = {O'Reilly Media},
  year      = {2024},
  isbn      = {978-1098150969}
}
```

---

<div align="center">

Notebooks by [Farrel Rassya](https://github.com/farrelrassya). If they helped you, a star helps others find them.

</div>
