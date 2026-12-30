# Applied AI Journey

My public log of learning to build and run AI in production. Each week gets a folder with the code I wrote and short notes on what I learned.

I'm [Harshit Shukla](https://github.com/harshitduttshukla), a full-stack developer moving deeper into AI engineering. I use what I learn here in two larger projects: [RankFix AI](https://github.com/harshitduttshukla/RankFix-AI) and [Voide](https://github.com/harshitduttshukla/voide-ai-memory).

## Projects so far

| Folder | What it is | What it shows |
|---|---|---|
| [00-tool-calling-agent](00-tool-calling-agent) | A small agent in plain Python that picks a tool, runs it and answers | LLM function calling without a framework |

## Roadmap

| Stage | Topics | Project | Status |
|---|---|---|---|
| Starting point | LLM API calls, tool calling | [Tool-calling agent](00-tool-calling-agent) | Done |
| Month 1 | Async Python, Pydantic, FastAPI, PostgreSQL, Docker | A containerised FastAPI service | Not started |
| Month 2, week 5 | Tokens, prompting, structured outputs, streaming, context engineering | Streaming chat app with tools | Not started |
| Month 2, week 6 | Embeddings, chunking, vector databases, hybrid search | Semantic search API over 1,000+ documents | Not started |
| Month 2, weeks 7–8 | Reranking, query rewriting, citations, RAG evaluation | Production RAG for Voide | Not started |
| Months 3–4 | Agent loops, LangGraph, MCP, memory, guardrails | MCP server for RankFix AI | Not started |
| Month 5 | Evals, tracing, caching, security, deployment | Evals and tracing for RankFix AI | Not started |
| Month 6 | Voice AI, fine-tuning, system design | RankFix AI as the flagship project | Not started |

## How this repo is organised

```text
00-tool-calling-agent/   Where I started
week-NN-topic/           One folder per week: code and a README with notes
_template/               The notes template I copy each week
```

Each folder has its own README and dependencies, so you can run any project on its own.
