# AI Engineer Learning Path (2026)

## Tier 1: Non-Negotiable Foundations

### Python (deep mastery)

- Core language: async/await, generators, decorators, type hints
- Package management: `uv`, `pip`, virtual environments
- Data manipulation: pandas, numpy
- HTTP/API: `requests`, `httpx`, FastAPI
- Testing: pytest
- **Goal**: You should be able to read and modify any AI library's source code confidently

### Bash/Shell

- File manipulation, piping, `jq` for JSON
- Process management, environment variables
- Shell scripting for automation
- SSH, `tmux`/`screen` for remote work
- **Goal**: Comfortable on any Linux box without a GUI

### Git

- Branching strategies, rebasing, cherry-picking
- Resolving conflicts in notebooks and config files
- Working with monorepos and submodules
- **Goal**: Never lose work, collaborate cleanly

---

## Tier 2: AI/ML Core Skills

### LLM Fundamentals

- Transformer architecture (attention, tokenization, embeddings)
- Prompt engineering patterns (few-shot, chain-of-thought, tool use)
- Fine-tuning vs RAG vs in-context learning — when to use what
- Evaluation: benchmarks, human eval, LLM-as-judge
- Cost/latency/quality tradeoffs

### API-First AI Development

- Anthropic Claude API (tool use, streaming, vision, caching)
- OpenAI API
- Multi-model orchestration — routing between models by task
- Rate limiting, retries, error handling at scale

### Agentic Systems

- Agent frameworks: Claude Agent SDK, LangGraph, CrewAI
- Tool use design — giving LLMs the right capabilities
- Memory and state management
- Human-in-the-loop patterns
- Guardrails and safety layers

### RAG (Retrieval-Augmented Generation)

- Embedding models and vector stores (Pinecone, pgvector, Qdrant)
- Chunking strategies
- Hybrid search (semantic + keyword)
- Reranking
- Evaluation of retrieval quality

---

## Tier 3: Infrastructure & Deployment

### Containers & Orchestration

- Docker: write Dockerfiles, multi-stage builds
- Docker Compose for local dev
- Kubernetes basics (pods, deployments, services) — enough to debug, not to be a cluster admin

### Cloud Platforms (pick one primary)

- **Azure** (primary): AKS, Azure OpenAI, Azure AI Search, Azure Functions
- AWS: SageMaker, Bedrock, Lambda
- GCP: Vertex AI, Cloud Run

### CI/CD for AI

- GitHub Actions or Azure DevOps pipelines
- Model versioning and artifact management
- Automated testing for AI outputs (non-deterministic testing patterns)
- Feature flags for model rollouts

### Observability

- Logging LLM inputs/outputs (cost, latency, tokens)
- Tools: LangSmith, Helicone, Braintrust, or custom
- Monitoring for drift, degradation, safety violations

---

## Tier 4: Data Engineering (enough to be dangerous)

### SQL

- Complex queries, window functions, CTEs
- Database design basics

### Data Pipelines

- ETL basics: extracting, transforming, loading data for AI
- Structured vs unstructured data handling
- Data quality and validation

---

## Tier 5: Differentiators (pick based on interest)

| Path | Focus Areas |
|---|---|
| **Applied AI Engineer** | Product integration, UX of AI, prompt optimization, A/B testing AI features |
| **ML/AI Platform Engineer** | Model serving (vLLM, TGI), GPU infra, batch inference, cost optimization |
| **AI Safety/Eval** | Red teaming, alignment, evaluation frameworks, compliance |
| **Multimodal AI** | Vision, audio, video understanding, document processing |
| **AI Agents Specialist** | Complex multi-agent systems, code generation, autonomous workflows |

---

## What to Deprioritize

- **PowerShell (pwsh)** — learn just enough to read scripts if your org uses it
- **Frontend frameworks** — unless you're building AI-powered UIs, delegate this
- **Traditional ML** (sklearn, XGBoost) — still useful but not where the field is moving fastest
- **Training models from scratch** — unless you're at a frontier lab, you're using APIs and fine-tuning
- **Certifications** — build projects instead; a working demo beats a certificate

---

## How to Stay Current

This field moves in weeks, not years:

1. **Build constantly** — small projects that use new capabilities as they launch
2. **Read release notes** — Anthropic, OpenAI, and open-source model releases
3. **Follow practitioners** — not thought leaders. People shipping real AI products
4. **Contribute to open source** — even small PRs teach you how production AI tools work
5. **Use AI tools daily** — Claude Code, Cursor, Copilot. Be your own power user first

---

## Suggested 6-Month Timeline

| Month | Focus |
|---|---|
| 1-2 | Python deep dive + Claude/OpenAI APIs + prompt engineering |
| 3 | RAG systems + vector databases + first end-to-end project |
| 4 | Agentic systems + tool use + Agent SDK |
| 5 | Docker + cloud deployment + observability |
| 6 | Specialize + build a portfolio project that combines everything |

---

## Key Principle

**Ship working AI systems**, not just prototypes. The gap between a demo and production is where the real learning happens.
