# knowledge-copilot

TODO

Teams waste time searching through scattered internal documents. `knowledge-copilot` will let them ask questions in plain language and get answers that cite their sources, using retrieval-augmented generation (RAG).

In planning. Nothing to run yet; `v0.1` is next.

## Roadmap

- [ ] [M1: LLM APIs in Java](https://github.com/hvmello/knowledge-copilot/issues/1) (`v0.1`): chat with Claude or OpenAI, switchable by config
- [ ] [M2: RAG with pgvector](https://github.com/hvmello/knowledge-copilot/issues/2) (`v0.2`): answers cite their sources
- [ ] [M3: Agents, MCP and memory](https://github.com/hvmello/knowledge-copilot/issues/3) (`v0.3`): an agent uses 3 tools, with step limits
- [ ] [M4: Evals, observability and guardrails](https://github.com/hvmello/knowledge-copilot/issues/4) (`v0.4`): a drop in answer quality fails the build
- [ ] [Cloud: AWS deployment](https://github.com/hvmello/knowledge-copilot/issues/5): running on Fargate, RDS and Bedrock
- [ ] [M5: Go version](https://github.com/hvmello/knowledge-copilot/issues/6) (`v0.5`): same evals, Java vs Go results