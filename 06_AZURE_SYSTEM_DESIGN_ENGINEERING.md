# 06 – Azure AI Stack, System Design & Software Engineering

---

## PART A – Azure for AI engineers

### A1. Azure OpenAI (Foundry Models)
- You create a **resource** (region) → deploy models as **deployments** (you call the *deployment name*, not the model name).
- **Deployment types:** Standard (regional, pay-per-token), **Global Standard** (routes across Azure global
  capacity – higher quota), **Data Zone Standard** (US/EU data zone residency), **Provisioned (PTU)** – reserved
  throughput, predictable latency, pay per hour, **Global/Data Zone Provisioned**, **Batch** (async, ~50% cheaper, 24 h turnaround).
- **Quota:** TPM (tokens per minute) and RPM per deployment/region. Exceeding → **HTTP 429** with `retry-after`.
  Handle with exponential backoff + jitter, spread across deployments/regions, PTU for baseline + PAYG spillover.
- **Auth:** API key or **Microsoft Entra ID** (managed identity + RBAC role *Cognitive Services OpenAI User*) – prefer
  managed identity, no keys.
- **API:** `api-version` parameter (and the newer v1 API); Chat Completions + Responses API; structured outputs; function
  calling; embeddings; Assistants/Agents moved into Foundry Agent Service.
- **Content filters** on every deployment (configurable); abuse monitoring; data **not used to train** models.
- **Private networking:** private endpoints, VNet, disable public access.

### A2. Microsoft Foundry (formerly Azure AI Foundry / AI Studio)
- Unified platform: **projects**, model catalog (OpenAI, Llama, Mistral, DeepSeek, Claude, Phi…), deployments,
  playgrounds, prompt flow (legacy), **evaluations** (quality, safety, agent evaluators), **tracing** (OpenTelemetry →
  App Insights), **Foundry Agent Service** (hosted agents: threads, tools – file search, code interpreter, Azure AI
  Search, Bing grounding, OpenAPI, MCP, Logic Apps; connected agents/multi-agent), content safety, red teaming agent.
- My current project uses **Foundry agent runtime + Microsoft Agent Framework**.

### A3. Azure AI Search
- **Index** (fields: searchable, filterable, facetable, sortable, retrievable; vector fields with dimensions + vector
  profile), **indexers** (pull from Blob, SQL, Cosmos on schedule, change tracking), **skillsets** (enrichment: OCR,
  entity extraction, **text split + embedding skill = integrated vectorization**), **data sources**.
- **Query types:** full-text (BM25, Lucene syntax), vector (HNSW or exhaustive kNN), **hybrid** (both, fused with RRF),
  **semantic ranker** (reranks top 50 with a Microsoft cross-encoder-style model; semantic captions & answers), filters
  (OData `$filter`), facets, **scoring profiles** (boost freshness/fields).
- **Vector compression:** scalar/binary quantisation, oversampling + rescoring.
- **Security trimming:** filter by group ids field (or newer document-level ACL support with Entra).
- **Scaling:** replicas (QPS + availability – 2 for read SLA, 3 for read/write SLA), partitions (storage + indexing).
- **Agentic retrieval** (newer): LLM-planned sub-queries over the index.

### A4. Azure AI Document Intelligence
- Models: **Read** (OCR), **Layout** (tables, selection marks, paragraphs, sections, **markdown output**), prebuilt
  (invoice, receipt, ID, business card, contract, tax forms, bank statements…), **custom extraction** (template / neural),
  **custom classification** (split & classify multi-doc files), composed models.
- Output: fields with **confidence**, bounding regions (page + polygon), spans.
- Async API: submit → poll operation; batch analysis for many docs. Page and size limits per document → split big files.
- Used in **both** your Doc Intelligence project and your current project.

### A5. Compute & integration
| Service | Use | Key concepts |
|---|---|---|
| **Azure Functions** | Event-driven serverless code | Triggers (HTTP, Blob, Queue, Service Bus, Timer, Event Grid); Consumption/Flex/Premium plans; cold starts; **Durable Functions** (orchestrator, activity, entity; fan-out/fan-in; human interaction with `waitForExternalEvent`; checkpointing via event sourcing) |
| **App Service** | Host web apps/APIs (FastAPI) | Plans, **deployment slots** (staging → warm-up → **swap** = zero downtime), autoscale, health check |
| **Container Apps** | Serverless containers | KEDA autoscale (e.g. on queue length), revisions, Dapr |
| **AKS** | Kubernetes | Full control, GPU nodes, complex ops |
| **Logic Apps** | Low-code workflows/connectors | Outlook, Teams, EDI (B2B), SAP connectors |
| **Service Bus** | Enterprise messaging | Queues vs topics/subscriptions, peek-lock, **dead-letter queue**, sessions (FIFO per key), duplicate detection, scheduled messages |
| **Event Grid** | Event routing (push, reactive) | Blob created events → Function |
| **Event Hubs** | High-throughput streaming | Telemetry ingestion |
| **APIM** | API gateway / **AI gateway** | Backend pools (round-robin, weighted, priority), circuit breaker, `llm-token-limit` (formerly `azure-openai-token-limit`), `llm-emit-token-metric`, semantic cache lookup/store policies, managed identity to OpenAI, MCP server exposure |

### A6. Data & storage
- **Blob Storage** – raw docs; tiers hot/cool/cold/archive; lifecycle policies; SAS tokens; immutability.
- **Cosmos DB** – multi-model NoSQL; **partition key** choice is critical (e.g. `/caseId`); RU/s throughput;
  consistency levels (strong, bounded staleness, session (default), consistent prefix, eventual); change feed; TTL;
  **vector search** support; global distribution. Current project: case state, agent memory, audit.
- **Azure SQL / PostgreSQL (pgvector)** – relational + vectors. **Redis (Azure Managed Redis)** – cache, semantic cache, rate limiting.

### A7. Security & ops
- **Microsoft Entra ID** – identities; **managed identity** (system/user-assigned) for service-to-service; **RBAC** least privilege.
- **Key Vault** – secrets, keys, certificates; reference from App Service/Functions settings.
- **Private endpoints / VNet integration**, Defender for Cloud, Azure Policy.
- **Azure Monitor + App Insights + Log Analytics (KQL)**; alerts; workbooks.
- **IaC:** Bicep / Terraform; **CI/CD:** GitHub Actions or Azure DevOps (OIDC federated credentials – no stored secrets).

### A8. Azure soundbites to use
- "I always use managed identity instead of keys between Functions, Search, Document Intelligence and OpenAI."
- "For 429s I spread load across deployments with APIM backend pools and use PTU for the baseline."
- "For durable multi-step workflows with human approval, I use a durable orchestration that checkpoints state and waits
  for an external event – in my current project the state and audit live in Cosmos DB."
- "Service Bus over Event Grid when I need guaranteed processing, retries and a dead-letter queue."

---

## PART B – System design for GenAI (35–45 min rounds)

### B1. Framework to answer any design question
1. **Clarify** (3–5 min): users, use cases, scale (QPS, docs, users), latency SLA, accuracy/risk tolerance, data
   sensitivity, languages, budget, cloud constraints.
2. **High-level architecture** – draw it.
3. **Deep dive** into the 2–3 hardest parts (retrieval quality, agent control, safety, scale).
4. **Evaluation & observability** (most candidates forget – you won't).
5. **Scale, cost, reliability, security.**
6. **Trade-offs & what you'd do in v2.**

### B2. Design: Enterprise RAG assistant over 10M documents, 50k employees
- Ingestion: connectors → Blob → event → Functions/Container Apps workers (queue fan-out) → DI layout → layout-aware
  chunking + contextual headers → embeddings (batch) → Azure AI Search (multiple partitions/replicas), incremental via
  change feed, deletes propagated, index versioning + alias.
- Query: Entra auth → APIM (rate limits, token quotas) → orchestrator → query rewrite (history) → router (which
  index / no retrieval) → hybrid search + **ACL filter** → semantic rerank → top 5 → GPT-4o-class model with citations
  → output guardrails → streamed answer.
- Cost: semantic cache, small model for routing/rewriting, prompt caching, top-k tuning, batch embeddings.
- Scale numbers: 10M docs × ~10 chunks = 100M vectors × 1536 dims × 4 bytes ≈ **600 GB raw** → quantisation, or
  `dimensions=512–1024`, partitioning. (Being able to do this arithmetic impresses.)
- Eval: golden set per department, CI gate, online sampling of groundedness, feedback buttons.
- Observability: traces, per-department quality dashboards.

### B3. Design: Highly available, cost-optimised LLM gateway (your AURA story)
Requirements: multi-provider/region, 99.99%, quotas per team, cost tracking, PII guardrails, caching.
Components: stateless gateway pods behind a load balancer; provider adapters; router (weighted/latency-aware/priority:
PTU first then PAYG); per-backend circuit breakers (state in Redis); retries with backoff + `retry-after`; token-bucket
rate limiting per tenant (Redis); exact + semantic cache; input/output guardrails; streaming passthrough; usage metering
to a DB → cost dashboards; config hot-reload; OpenTelemetry. Managed alternative: **APIM AI gateway**.

### B4. Design: Document-processing agent with HITL (your current-project story)
Event-driven intake (Logic Apps → Service Bus) → durable workflow per case → supervisor + task agents → DI + LLM
structured extraction with confidence → validation & grounding → threshold → auto-write vs Teams approval → idempotent
writes → Cosmos state/audit → tracing → evaluator with golden set, shadow mode, calibration.

### B5. Design: Customer-support chatbot with actions (refunds, order status)
RAG for policies + tools for order APIs; intent router; auth-bound tools (user can only see own orders); confirmation
before refunds; limits (max refund auto-approved); escalation to human with summary; multi-turn memory; evals:
task success, tool correctness, policy adherence, CSAT; guardrails against injection ("refund me $10,000").

### B6. Classic design trade-off questions
- **Reduce latency by 50%?** Streaming (perceived), smaller/faster model for easy routes, fewer input tokens (rerank →
  fewer chunks), prompt caching, parallel retrieval/tool calls, semantic cache, region closer to users, PTU for stable
  latency, avoid sequential agent steps.
- **Reduce cost by 50%?** Model routing/cascades (cheap model first, escalate on low confidence), caching (exact,
  semantic, prompt cache), shorter prompts, fewer chunks, batch API for offline jobs, limit output tokens, distil/fine-tune
  a small model for high-volume narrow tasks.
- **Improve accuracy?** Measure first (where does it fail: retrieval or generation?), then fix that stage.

---

## PART C – Python, FastAPI, Docker, CI/CD (engineering round)

### C1. Python must-knows
- **GIL:** only one thread executes Python bytecode at a time → threads fine for **I/O-bound** (LLM/API calls),
  `multiprocessing` for CPU-bound. **asyncio** – single-threaded concurrency with `async/await`, ideal for many
  concurrent LLM calls (`asyncio.gather`, semaphores for rate limits).
- Generators/`yield` (streaming tokens, large files), decorators (retry, timing), context managers (`with`),
  type hints, dataclasses vs **Pydantic** (runtime validation, JSON schema – used for structured LLM outputs and tool
  args), list/dict comprehensions, `*args/**kwargs`, mutable default argument pitfall, shallow vs deep copy.
- Testing: pytest, fixtures, mocking LLM calls, parametrised tests.

### C2. FastAPI
- Built on Starlette (ASGI) + Pydantic; async endpoints; automatic OpenAPI docs; **dependency injection** (`Depends`)
  for auth, DB sessions, clients; request/response models; `BackgroundTasks`; middleware (logging, correlation id);
  exception handlers; **streaming**: `StreamingResponse` / SSE for token streaming; lifespan events to create clients once.
- `async def` with a blocking call (e.g. sync SDK) blocks the event loop → use async clients or `def` (runs in threadpool) / `run_in_threadpool`.
- Run with Uvicorn (and multiple workers / Gunicorn). Health endpoints (`/health`, `/ready`).

```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.responses import StreamingResponse
from pydantic import BaseModel

app = FastAPI()

class Ask(BaseModel):
    question: str
    client_id: str

def get_user():            # dependency: auth
    return {"id": "u1", "clients": ["c1"]}

@app.post("/ask")
async def ask(body: Ask, user=Depends(get_user)):
    if body.client_id not in user["clients"]:
        raise HTTPException(403, "forbidden")
    async def gen():
        for tok in ["Hello", " world"]:     # replace with LLM stream
            yield f"data: {tok}\n\n"
    return StreamingResponse(gen(), media_type="text/event-stream")
```

### C3. Docker
- Image layers & caching (copy `requirements.txt` and install **before** copying code), **multi-stage builds** (build
  deps in one stage, slim runtime), `python:3.12-slim`, non-root user, `.dockerignore`, `HEALTHCHECK`, env vars for
  config (no secrets baked in), one process per container, `CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]`.
- Image vs container; volumes; docker compose for local multi-service (API + Redis + vector DB).

### C4. CI/CD with GitHub Actions
`on: push/pull_request` → lint (ruff) → unit tests (pytest) → **static analysis (Semgrep)** → build Docker image → push to
ACR → **eval gate** (smoke golden set) → deploy to **staging slot** → smoke test → **swap** to production → monitor →
rollback by swapping back. Auth to Azure via **OIDC federated credentials** (no stored secrets). Environments with
required reviewers for prod.

### C5. Resilience patterns
Retries with exponential backoff + jitter (only for transient errors: 429, 5xx, timeouts), timeouts everywhere, circuit
breaker, bulkhead (isolate pools), fallback, idempotency keys, rate limiting (token bucket), dead-letter queues,
graceful degradation (cached/simpler answer).

### C6. REST & microservices
HTTP verbs/status codes (200, 201, 204, 400, 401, 403, 404, 409, 422 (FastAPI validation), 429, 500, 503), idempotent
methods (GET, PUT, DELETE), pagination, versioning (`/v1`), statelessness, sync vs async communication (REST vs
queues), API gateway, service discovery, saga pattern for distributed transactions.

### C7. SQL & databases quick list
Joins (inner/left/right/full), GROUP BY/HAVING, window functions (ROW_NUMBER, RANK, LAG), indexes (B-tree), normalisation,
ACID, transactions/isolation levels; NoSQL vs SQL; MongoDB documents & aggregation pipeline; CAP theorem.
