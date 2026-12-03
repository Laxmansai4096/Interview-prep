# AI Engineer Interview – Master Checklist (Laxman Budidha)

Files in this folder, in study order:

| # | File | What it covers |
|---|---|---|
| 00 | this file | Checklist, 7-day plan, resume claims you MUST be able to defend |
| 01 | 01_SELF_INTRO_AND_PROJECTS.md | Self intro (30s / 90s / 3 min), AURA deep dive, Multimodal Doc Intelligence deep dive |
| 02 | 02_CURRENT_PROJECT_LOGISTICS_AGENTIC_WORKFLOW.md | Current project: agentic freight-document workflow on Azure + its evaluator; Q&A |
| 03 | 03_GENAI_AND_RAG_DEEP_DIVE.md | LLM fundamentals, RAG end-to-end, all RAG types, hybrid search, reranking, chunking, caching |
| 04 | 04_AGENTS_AND_MCP.md | Agentic AI, ReAct, LangGraph/AutoGen/CrewAI, multi-agent patterns, MCP in depth |
| 05 | 05_EVALS_OBSERVABILITY_SAFETY.md | LLM evals (Ragas, DeepEval, G-Eval), observability, guardrails, OWASP LLM Top 10 |
| 06 | 06_AZURE_SYSTEM_DESIGN_ENGINEERING.md | Azure AI stack, LLM gateway design, system design rounds, FastAPI/Docker/CI-CD |
| 07 | 07_QUESTION_BANK.md | 97 likely questions with model answers, incl. tough/trap questions, coding snippets, behavioral |
| 08 | 08_FOLLOW_UP_QUESTIONS.md | Follow-up drill-downs: why Docker, why CI/CD, 10k-page ingestion, 2-page incremental update |
| 09 | 09_FRAMEWORKS_REVISION_WITH_ANALOGIES.md | Every framework/concept with a real-world analogy to remember it |
| 10 | 10_DEEP_ALGORITHMS_COMPANY_PREP.md | Deep Algorithms: identity security basics, how your work maps, domain Q&A, questions to ask them |

---

## 1. The story you are telling (memorise this framing)

> "I'm an AI Engineer at TCS in the AI ST Rapido Build Team. I build production GenAI systems end to end:
> retrieval, agents, guardrails and evaluation, mostly on Azure.
> **Previous project 1 – AURA:** a hackathon problem statement to design an AI-driven e-commerce site for a perfume
> store, optimised for **cost, load balancing and availability**. I built a multi-provider LLM gateway, a RAG
> recommender and a multi-agent ordering system.
> **Previous project 2 – Multimodal Document Intelligence:** an internal tool that ingests and **segregates all client
> documents** (contracts, bills, scans) and lets teams query them with hybrid RAG.
> **Current project – logistics agentic workflow:** an agentic workflow on Azure (Foundry, Agent Framework, Document Intelligence,
> Service Bus, Cosmos DB) that reads carrier booking confirmations and writes them into the client's freight
> management system, with human-in-the-loop for low-confidence cases – and the evaluator that proves it's safe to go live."

The arc: **build (AURA) → scale & multimodal (Doc Intelligence) → enterprise agentic automation + proving it (current logistics project)**. That is exactly the
maturity curve interviewers want from a senior-leaning AI engineer.

---

## 2. Resume claims you WILL be probed on – prepare a defensible answer for each

Interviewers love to attack precise numbers. For every number, know: **what was measured, on what dataset, how, and
compared to what baseline.** If a number can't be defended, soften the wording in the interview (not lie, not inflate).

| Claim on resume | Likely attack | Safe, defensible answer pattern |
|---|---|---|
| "0ms PII masking" | "Nothing is 0 ms. How did you measure?" | "Negligible – in-process compiled regex + rules, sub-millisecond per request, so it adds no measurable latency vs the LLM call (hundreds of ms). '0ms' is shorthand for 'no network hop / no extra model call'." **Never argue it is literally zero.** |
| "99.2% retrieval accuracy" | "Accuracy of what? Hit rate? Recall@k? On how many queries?" | Define it: e.g. "hit-rate@5 on a labelled golden set of N queries – the correct chunk appeared in the top 5 for 99.2% of them." Know N, k, and the baseline (e.g. vector-only was lower). |
| "cut token costs by 40%" | "How?" | Smaller chunks + reranking → fewer, better chunks in the prompt (top-3 instead of top-10), semantic cache hits, cheaper model for simple routes. Know which contributed most. |
| "reduced manual processing by 65%" | "Measured how?" | Time-per-document before vs after (manual review baseline vs assisted flow), averaged over a sample. |
| "sub-3ms latency on cached queries, $0 token cost" | "Embedding the query costs money and time" | True – cache **lookup** is a local vector similarity check; if the query embedding is computed locally (or exact-match hash hit), no LLM tokens are spent. Be ready to say a remote embedding call adds ~10–50 ms, so sub-3 ms applies to exact/local-embedding hits. |
| "100-case automated test suite" | "What did the cases cover?" | PII patterns (email, phone, Aadhaar/PAN, card), injection prompts (ignore previous instructions, role-play jailbreaks, encoded payloads), failover scenarios (provider down, 429, timeout), and benign controls to check false positives. |
| "10,000+ page enterprise contracts" | "Doc Intelligence has page limits" | Yes – split into page-range batches, process asynchronously (queue + Azure Functions), merge results with page offsets, idempotent re-tries. |
| "Ragas and G-Eval, 100+ edge cases" | "Explain how faithfulness is computed" | See file 05 – claim extraction → verification against context → supported/total. |
| "zero-downtime deployment" | "How exactly?" | App Service deployment slots (staging → warm-up → swap), health checks, rolling restarts; Functions with slots / blue-green; DB migrations backward-compatible. |
| "AutoGen 4-specialist committee" | "Why 4 agents and not one prompt?" | Separation of concerns, each agent has its own tools/data (inventory DB, chemistry/allergen DB, safety rules); easier to evaluate/trace each; but more cost/latency – trade-off discussion in file 01. |
| "Anthropic Certified Claude Developer/Associate" | "What's different about Claude?" | Tool use, prompt caching, extended thinking, long context, MCP (Anthropic created MCP), constitutional/safety focus. |

**Golden rule:** if you don't remember a number, say "roughly", give the method, and move on. Confident method > fake precision.

---

## 3. Topic checklist (tick when you can explain it on a whiteboard without notes)

### GenAI fundamentals
- [ ] Transformer, self-attention, why it scales, KV cache
- [ ] Tokens, context window, temperature / top-p / top-k, max tokens, stop sequences
- [ ] Embeddings, cosine vs dot vs Euclidean, normalisation
- [ ] Prompt engineering: zero/few-shot, CoT, system prompts, structured output / JSON schema
- [ ] Prompt vs RAG vs fine-tuning – when each (and LoRA/QLoRA basics)
- [ ] Hallucination causes and mitigations

### RAG
- [ ] Ingestion pipeline: parse → clean → chunk → embed → index (+ metadata)
- [ ] Chunking strategies (fixed, recursive, semantic, layout/structure-aware, parent-child, late chunking)
- [ ] Vector indexes: HNSW, IVF, PQ, flat; recall vs latency trade-off
- [ ] BM25 formula; why sparse + dense; RRF formula (k = 60)
- [ ] Bi-encoder vs cross-encoder reranking; Azure semantic ranker
- [ ] Query transforms: HyDE, multi-query, step-back, decomposition, RAG-Fusion
- [ ] RAG types: naive, advanced, modular, agentic, corrective (CRAG), Self-RAG, GraphRAG, multimodal, adaptive
- [ ] Long context vs RAG; "lost in the middle"
- [ ] Semantic caching: threshold, TTL, invalidation, risk of wrong hits
- [ ] Security trimming / multi-tenant filters

### Agents & MCP
- [ ] Agent = LLM + tools + memory + loop; ReAct; plan-and-execute; reflection
- [ ] Function/tool calling flow end-to-end
- [ ] LangGraph: state, nodes, edges, conditional edges, checkpointer, interrupts (HITL)
- [ ] AutoGen group chat, CrewAI crew/tasks – when to use which
- [ ] Multi-agent patterns: supervisor, hierarchical, handoff/swarm, group chat, sequential
- [ ] MCP: host/client/server, tools/resources/prompts, sampling/roots/elicitation, stdio vs Streamable HTTP, JSON-RPC, OAuth
- [ ] MCP vs function calling vs A2A
- [ ] Agent failure modes: loops, tool misuse, excessive agency, cost blow-ups

### Evaluation & observability
- [ ] Offline vs online eval; golden datasets; categories & difficulty
- [ ] Retrieval metrics: recall@k, precision@k, MRR, nDCG, hit rate
- [ ] Ragas/DeepEval metrics: faithfulness, answer relevancy, context precision/recall/relevancy, hallucination
- [ ] G-Eval mechanism; LLM-as-judge biases and how to calibrate (human agreement, Cohen's kappa)
- [ ] Agent eval: task success, tool correctness, trajectory, argument correctness
- [ ] Observability: traces/spans, OpenTelemetry GenAI conventions, LangSmith/Langfuse/Phoenix, Azure AI Foundry tracing + App Insights
- [ ] Metrics: TTFT, p50/p95/p99 latency, tokens, cost/request, cache hit rate, guardrail trigger rate, thumbs-down rate

### Safety
- [ ] Direct vs indirect prompt injection; defences (layered)
- [ ] PII detection: regex, Presidio, Azure AI Language PII; masking vs redaction vs tokenisation
- [ ] Azure AI Content Safety: categories, severity, Prompt Shields, groundedness detection
- [ ] OWASP Top 10 for LLM apps (2025)

### Azure
- [ ] Azure OpenAI: deployments, Standard vs Global vs Provisioned (PTU) vs Batch, TPM/RPM, 429 + retry-after
- [ ] Azure AI Search: index, indexer, skillset, vector profile, hybrid, semantic ranker, filters
- [ ] Document Intelligence: read/layout/prebuilt/custom models, markdown output, page limits
- [ ] Azure AI Foundry: projects, model catalog, evaluations, tracing, Agent Service
- [ ] APIM as AI gateway: backend pools, circuit breaker, token-limit, semantic cache policies
- [ ] Functions, App Service slots, Blob, Key Vault, Managed Identity, Container Apps

### Engineering
- [ ] FastAPI: async, Pydantic, dependency injection, streaming (SSE), background tasks
- [ ] Docker: multi-stage build, layer caching, non-root, health checks
- [ ] GitHub Actions CI/CD: build → test → eval gate → deploy to slot → swap
- [ ] Resilience: retries w/ exponential backoff + jitter, timeouts, circuit breaker, bulkhead, idempotency

---

## 4. 7-day prep plan

| Day | Morning (2–3 h) | Evening (1–2 h) |
|---|---|---|
| 1 | Self intro (say it aloud 10×, record yourself). File 01 AURA section | Draw AURA architecture from memory |
| 2 | File 01 Doc Intelligence section + file 06 Azure services | Draw Doc Intelligence pipeline from memory |
| 3 | File 02 current project – draw the 7-layer architecture and the 8-step durable workflow from memory | Explain the current project in 2 min aloud |
| 4 | File 03 RAG deep dive | Q&A RAG section in file 07 – answer aloud before reading |
| 5 | File 04 Agents & MCP | Build a tiny LangGraph ReAct agent + tiny MCP server (1 h each) |
| 6 | File 05 Evals/observability/safety + file 06 system design | Do 2 system design questions on paper, 35 min each |
| 7 | File 10 (company + identity security) and file 08 follow-ups; then file 07 mock quiz | Rest. Re-read section 2 of this file + file 09 analogies |

---

## 5. Interview-day rules

1. **Answer structure:** definition (1 line) → how it works → trade-off → "in my project I…". Always land on your experience.
2. **When you don't know:** "I haven't used X in production, but here's how I'd reason about it…" – then reason. Never bluff a tool you haven't used.
3. **Numbers:** always state method + dataset + baseline.
4. **Trade-offs win interviews.** Every design choice: what you gained, what you paid, what you'd change.
5. **Draw.** For any architecture question, ask "may I sketch it?" and draw boxes left-to-right: client → gateway → orchestrator → retriever/tools → LLM → guardrails → response, with observability underneath.
6. **Questions to ask them at the end:**
   - "How do you evaluate your GenAI systems before release – do you have golden sets and judge calibration?"
   - "What's the split between building new agents and hardening existing ones?"
   - "Which model providers and which Azure services are you standardised on?"
   - "What does a typical failure in production look like for your team?"
