# Alexandre Magno

**AI Engineer** · Brazil (Remote)

I build AI systems that hold up in production — LLM applications, hybrid retrieval pipelines, cost and observability controls, and the data platforms underneath them. Most of my work is the unglamorous part: the streaming pipeline that does not lose a turn, the cost model that reflects the actual bill, the agent that structurally cannot do the dangerous thing.

[LinkedIn](https://www.linkedin.com/in/alexandre-mbf) · [Email](mailto:alexmagno.contato@gmail.com)

---

### What I Build

- **LLM Applications & Agents** — Vendor-agnostic SSE streaming chat, tool calling, sub-agent delegation, and structural human-in-the-loop guardrails.
- **Retrieval & Search Systems** — Hybrid vector search (dense + BM25 + ColBERTv2 reranking), Elasticsearch query engines, permissioned collections, and traceable citations.
- **LLM FinOps & Observability** — Per-turn token accounting, prompt-cache economics, sub-agent cost attribution, and request-time budgets.
- **Data Platforms & Automation** — ETL and orchestration with Dagster, document AI pipelines, web scraping, and spreadsheet-parity calculation engines.
- **Full-Stack Delivery** — FastAPI and React/TypeScript end to end, Docker, path-selective CI/CD, and migrations that survive production.

---

### Featured Open-Source & Public Work

| Repository | Focus | Stack |
| --- | --- | --- |
| **[gpt-finance](https://github.com/Alexandre-Magno/gpt-finance)** | Multi-stream equity research analyst (10-K fundamental, 10-Q momentum, news sentiment) over Qdrant 3-tier hybrid search (dense + BM25 + ColBERTv2) with typed Pydantic contracts and ONNX embeddings. | `Python` `FastAPI` `Qdrant` `Groq` `Next.js` `Docker` |
| **[ai-engineering](https://github.com/Alexandre-Magno/ai-engineering)** | Implementations of core LLM workflow patterns (prompt chaining, routing, parallelization) and tool-using agents. | `Python` `OpenAI SDK` `uv` |
| **[otimizacao_numerica](https://github.com/Alexandre-Magno/otimizacao_numerica)** | Numerical optimization algorithms and applied mathematical modeling experiments. | `Python` `SciPy` `Matplotlib` |
| **[url-shortening](https://github.com/Alexandre-Magno/url-shortening)** | RESTful URL shortening service with typed schemas and relational persistence. | `Python` `FastAPI` `SQLAlchemy` `Pydantic` |

---

### Selected Production Systems *(Client Work — Private)*

- **Multi-Vendor LLM Chat Engine** — Unified streaming transport seam across Azure OpenAI, Anthropic, and Google Gemini with a pure-reducer SSE pipeline, declarative tool registry, and sandboxed code execution.
- **LLM Cost Control Plane** — Per-turn token and cache-write accounting, prompt-cache stabilization, sub-agent spend attribution, and request-time user/group budgets.
- **Traceable Knowledge Retrieval** — Hard-isolated per-project and global knowledge bases with collection-level permissions and source-labelled citations.
- **Human-in-the-Loop Agents** — Structural capability isolation (agents draft proposals; separate human-confirmed endpoints execute actions) and job-backed document analysis pipelines.

---

### Engineering Principles

- **Remove the capability, don't forbid it** — A guardrail in a prompt is a suggestion. If an agent must not do something, the tool should not exist in its registry.
- **Parity buys the right to innovate** — Replacing a trusted workflow starts by matching its numbers exactly before adding new capabilities.
- **Ship in vertical slices** — Every increment should be usable and verifiable on its own.
- **Delete the code nobody calls** — The cheapest system to maintain is the one that does less.

---

### Stack

| Area | Technologies |
| --- | --- |
| **Languages** | `Python` · `TypeScript` · `SQL` |
| **AI & Retrieval** | `Azure OpenAI` · `Anthropic` · `Gemini` · `Groq` · `LangGraph` · `CrewAI` · `MCP` · `Qdrant` · `Elasticsearch` · `FastEmbed` |
| **Backend & Data** | `FastAPI` · `SQLAlchemy` · `Pydantic` · `MySQL` · `SQL Server` · `Dagster` · `pandas` |
| **Frontend** | `React` · `Next.js` · `Vite` · `Tailwind CSS` |
| **Infrastructure** | `Docker` · `Azure` · `Azure DevOps` · `GitHub Actions` · `Nginx` · `uv` |

---

<sub>Available for **Build**, **Rescue**, and **Advise** engagements in AI engineering, retrieval systems, and data platforms — reach out via [LinkedIn](https://www.linkedin.com/in/alexandre-mbf) or [alexmagno.contato@gmail.com](mailto:alexmagno.contato@gmail.com).</sub>
