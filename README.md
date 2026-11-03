# AI Engineer Field Guide

An interactive, self-paced course on building with large language models. Each topic comes with diagrams, runnable code and a browser lab you can experiment with.

**12 tracks · 42 lessons · 24 interactive labs · quizzes for every lesson**

| Track | Topics |
|---|---|
| T1 Foundations | The AI engineer role, Python for AI, async and concurrency, vectors and softmax |
| T2 ML & deep learning | Loss, gradient descent, neural networks, the PyTorch training loop |
| T3 How LLMs work | Tokens, embeddings, transformers and attention, sampling, model choice |
| T4 Building with LLM APIs | Anthropic / OpenAI / Ollama APIs, streaming, prompting, structured output, tool calling, cost |
| T5 RAG & vector search | Chunking, vector databases, hybrid search, reranking, retrieval metrics, advanced RAG |
| T6 LangChain & LangGraph | LCEL, RAG chains, memory, tools, `create_agent`, state graphs, human-in-the-loop |
| T7 AI agents | The agent loop, an agent from scratch, design patterns, memory, frameworks |
| T8 Model Context Protocol | Architecture, primitives, JSON-RPC lifecycle, building servers and clients |
| T9 Fine-tuning | When to fine-tune, LoRA / QLoRA with TRL and PEFT |
| T10 Evals & observability | LLM-as-judge, evals in CI, tracing |
| T11 Production & safety | Serving, cloud delivery pipelines, production incidents and fixes, guardrails, prompt injection |
| T12 Capstone | Five portfolio projects, skills checklist, glossary |

## Run it

It's a single self-contained HTML file. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000. Syntax highlighting loads Prism from cdnjs, so the code blocks are plain text when offline; everything else works offline.

Progress, quiz answers and the skills checklist are saved in your browser's localStorage.

## Notes

- The labs run in the browser and simulate behaviour to build intuition. The code blocks are what you run on your own machine.
- Library APIs (LangChain, MCP SDKs, model names) change quickly. Check current docs before copying a sample into production.
