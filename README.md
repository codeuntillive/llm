# LLM Engineering: Fine-tuning & RAG

My notes and code from learning LLM engineering: running models locally, then fine-tuning a model and building RAG (Retrieval-Augmented Generation) pipelines.

## Goals

- [x] Run and chat with a local LLM (Ollama)
- [ ] Prompting, system prompts, multi-turn conversations
- [ ] Embeddings and vector databases
- [ ] Build a RAG pipeline over my own documents
- [ ] Prepare a dataset for fine-tuning
- [ ] Fine-tune a small open model (LoRA / QLoRA)
- [ ] Evaluate the fine-tuned model against the base model and RAG

## Progress Log

### Week 1

**Day 1: Local chat with Ollama** ([`week1/main.ipynb`](week1/main.ipynb))
- Set up the project with `uv` and the `ollama` Python client
- Basic chat call to `gemma3:270m` with `ollama.chat()`
- Streamed responses token by token with `stream=True`

## Project Structure

```
.
├── week1/
│   └── main.ipynb           # Day 1: Ollama basics (chat + streaming)
├── src/model_finetuning/    # Reusable code (package)
├── pyproject.toml
└── uv.lock
```

## Setup

Requirements: Python 3.12+, [uv](https://docs.astral.sh/uv/), [Ollama](https://ollama.com/)

```bash
# install dependencies
uv sync

# pull the model used in the notebooks
ollama pull gemma3:270m

# open the notebooks
uv run --with jupyter jupyter lab
```

## Tech Stack

- **Ollama**: runs LLMs locally
- **uv**: Python package and project manager
- *(coming soon)* Hugging Face Transformers, PEFT, a vector DB for RAG
