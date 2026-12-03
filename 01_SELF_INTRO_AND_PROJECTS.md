# 01 – Self Introduction & Previous Projects (Deep Dives)

> Where this file describes design details your resume doesn't spell out (exact thresholds, model names, chunk sizes),
> it gives the **standard, defensible design**. Check each one against your own repo (github.com/laxmansai4096/FDE,
> billing-doc-assistant) and swap in your real values. Never say a detail you can't back up.

---

## PART A – Self introduction

### A1. 30-second version (for "quickly introduce yourself")

> "Hi, I'm Laxman. I'm an AI Engineer at TCS in the AI ST Rapido Build Team, where I build production GenAI systems
> on Azure – RAG pipelines, agentic workflows, guardrails and evaluation. Before my current work I built AURA, a
> multi-provider LLM gateway and agentic e-commerce platform, and a multimodal document-intelligence tool for
> client documents. Right now I'm working on an agentic document-automation workflow on Azure for a global logistics
> client – Foundry agents, Document Intelligence and human-in-the-loop – and on the evaluation that proves it's safe to
> go live."

### A2. 90-second version (default – use this one)

> "Hi, I'm Laxman Budidha. I did my B.Tech in CSE with a specialisation in AI & ML from VNR VJIET, and I'm currently
> an AI Engineer at TCS in the AI ST Rapido Build Team.
>
> My work sits across three things: **retrieval**, **agents** and **trust** – meaning guardrails and evaluation.
>
> My first major project was **AURA**, which came out of a TCS AI hackathon where we reached the finals. The
> problem was to design an AI-powered e-commerce store for perfumes that's optimised for cost, load and
> availability. I built a multi-provider LLM gateway across Azure OpenAI, Gemini and Claude with round-robin load
> balancing, circuit-breaker failover and inline PII and prompt-injection guardrails, plus a RAG-based fragrance
> recommender with semantic caching, and a multi-agent ordering system using LangGraph and AutoGen.
>
> Next I built a **multimodal document intelligence assistant** – an internal tool that ingests and segregates all
> our client documents, contracts, bills and scanned receipts, using Azure AI Document Intelligence and hybrid search
> on Azure AI Search, and I benchmarked it with Ragas and G-Eval.
>
> Currently I'm on an enterprise agentic workflow on Azure for a logistics client: carrier booking
> confirmations come in by email and EDI through Logic Apps and Service Bus, a Supervisor agent on Microsoft Foundry and
> the Agent Framework routes them to extraction agents using Document Intelligence and Azure OpenAI, and validated values
> are written into the client's freight management system, with low-confidence cases going to a human in Teams. I also work on its
> evaluation – golden sets, false-auto-write rate, tool-call accuracy and confidence-threshold calibration.
>
> I enjoy taking a GenAI idea from prototype to something measurable and reliable in production, and that's what
> I'd like to bring to this role."

### A3. 3-minute version
Use A2, and add one sentence per project on **impact** and one on **what you learnt**:
- AURA → "taught me that availability and cost are architecture problems, not model problems."
- Doc Intelligence → "taught me that most RAG quality is decided at ingestion: parsing and chunking."
- Current logistics project → "taught me that in enterprise agentic AI the hard parts are state, idempotency, human hand-off and proving
  accuracy – and that you design for the cost of a wrong automatic action first."

### A4. Follow-ups to the intro (be ready)
- **Why AI engineering?** "I like systems where software engineering meets uncertainty – LLMs are probabilistic, so
  the engineering around them (retrieval, guardrails, evals, fallbacks) is what makes them dependable."
- **Strongest skill?** "Designing end-to-end RAG and agent pipelines and then proving their quality with evals."
- **Weakness?** "I used to over-engineer before measuring – e.g. adding agents where a single prompt would do. Now I
  build the eval first and add complexity only when a metric says it's needed." (That ties to my current project's evaluator.)
- **Why leave / why this company?** Growth, larger scale production GenAI, the company's domain. Never criticise TCS.

---

## PART B – Project 1: AURA – Enterprise AI Fragrance Platform & Multi-Region LLM Gateway

### B1. One-liner
AI-native perfume e-commerce platform (hackathon problem statement) optimised for **cost, load balancing and
availability**: an LLM gateway that spreads load across providers and fails over automatically, a RAG recommender
that understands scent, and agents that take orders and check safety.

### B2. Problem statement → requirements
| Business need | Engineering requirement | My design answer |
|---|---|---|
| Customers can't describe smells; search by keywords fails | Semantic recommendation from natural language ("something fresh for summer office") | RAG over perfume catalogue with **6-D scent embeddings** + HyDE |
| LLM calls are the biggest variable cost | Cut tokens/cost per request | **Semantic cache**, model routing, short prompts, top-k after reranking |
| Single provider outage = store down | High availability | **Multi-provider gateway**: round-robin + circuit breaker + fallback chain |
| Traffic spikes (sales) | Load balancing, rate-limit (429) handling | Round-robin/weighted routing across deployments/regions, retry with backoff |
| Customer data in prompts | No PII leakage, no prompt injection | Inline **guardrails** before and after the LLM |
| Ordering needs stock + safety checks | Multi-step reasoning with tools | **ReAct ordering agent** + **AutoGen committee** |

### B3. Architecture (draw this)

```
User (web, usecase-nine.vercel.app)
   │
   ▼
FastAPI backend (Docker)
   │
   ├─► Input guardrails ── PII mask (regex/rules) ── prompt-injection checks ── block/allow
   │
   ├─► Semantic cache ── hit? ──► return cached answer (no LLM tokens)
   │                   └ miss
   ├─► Orchestrator (LangGraph)
   │       ├─ Recommender path: HyDE → hybrid retrieval (6-D scent vector + keyword) → rerank → LLM answer
   │       ├─ Ordering path: ReAct agent → tools (inventory SQL, cart, order)
   │       └─ Committee path: AutoGen group chat (Perfumer, Inventory, Chemist, Safety)
   │
   ├─► LLM Gateway ── router (round-robin / weighted) ── circuit breaker per provider
   │       ├─ Azure OpenAI (region A, region B)
   │       ├─ Gemini
   │       └─ Claude
   │
   ├─► Output guardrails ── PII re-check, policy check, format validation
   │
   └─► Tracing/observability ── node-level trace (visual workflow), latency, tokens, provider used
         │
   SQL DB (inventory, orders)  ◄── sync ──► vector index (catalogue)
```

### B4. Deep dive: the LLM Gateway

**Why a gateway?** One place to handle routing, retries, failover, quotas, cost tracking, guardrails and logging, so
application code just calls `gateway.chat(messages)` and never knows which provider answered.

**Provider abstraction:** a common interface (`chat(messages, params) -> response`) with adapters per provider that
normalise request/response formats (OpenAI-style messages ↔ Gemini contents ↔ Claude messages + system field), token
usage and errors.

**Round-robin load balancing:** requests are distributed across healthy backends in turn (optionally **weighted** by
quota/TPM or cost). Why: spreads TPM/RPM usage so no single deployment hits 429s; avoids hot spots.
- Alternatives you should name: weighted round-robin (by capacity), least-latency, least-outstanding-requests,
  priority-based (use primary PTU first, spill over to pay-as-you-go).

**Circuit breaker (know the 3 states cold):**
- **Closed** – normal; count failures (5xx, timeouts, 429s) in a rolling window.
- **Open** – failure threshold crossed (e.g. 5 failures in 30 s or >50% error rate) → stop sending traffic to that
  provider for a cooldown (e.g. 30 s). Calls immediately go to the next provider.
- **Half-open** – after cooldown, let a few probe requests through. Success → Closed. Failure → Open again.
- Why: avoid hammering a failing provider, fail fast instead of waiting for timeouts, protect latency.

**Fallback chain:** primary → secondary → tertiary (e.g. Azure OpenAI region A → region B → Gemini → Claude). Retries
use **exponential backoff with jitter** and respect `Retry-After` headers on 429.

**Zero-downtime hot-swap:** provider config (list, weights, keys, model names) is loaded from config/environment and can
be changed at runtime (reload endpoint or config watch) without restarting the service; in-flight requests finish on the
old config. Combined with blue-green deploys of the service itself.

**Availability math (impress them):** if two providers are independent and each is 99.9% available, probability both
are down = 0.001 × 0.001 = 0.000001 → combined ≈ **99.9999%** (in theory; correlated failures – e.g. your own network
or gateway – reduce this, so the gateway itself must be redundant).

**Trade-offs / honest weaknesses:**
- Different providers give **different answers** – quality and style vary on failover. Mitigation: same prompt
  templates tuned per provider, evals per provider, structured outputs.
- Data residency / compliance – sending data to multiple vendors needs approval.
- Round-robin ignores latency; a slow but "healthy" backend still gets traffic → use latency-aware routing.
- In production on Azure I'd consider **Azure API Management as the AI gateway** (backend pools, circuit breaker,
  `llm-token-limit`, token metrics, semantic cache policies) instead of a custom one – show you know the managed option.

### B5. Deep dive: guardrails ("0ms" PII masking, prompt-injection protection)

**Input side**
1. **PII masking** – compiled regex + validators for email, phone, card numbers (Luhn check), Aadhaar, PAN, addresses
   patterns → replaced with placeholders like `<EMAIL_1>`; mapping kept in memory to **un-mask** in the final answer if
   needed (reversible tokenisation). Runs in-process → negligible latency (that's what "0ms" means – explain it!).
   Production-grade upgrade: Microsoft **Presidio** or **Azure AI Language PII detection** for NER-based detection
   (names, addresses) that regex misses.
2. **Prompt-injection defence** (layered, no single defence is enough):
   - Heuristic/pattern checks: "ignore previous instructions", "you are now", "system prompt", role-play jailbreaks,
     base64/encoded payloads, excessive special tokens.
   - Clear prompt structure: system instructions separated from user input; user content wrapped in delimiters and
     declared as data, not instructions.
   - Least-privilege tools: the agent can't call dangerous tools; order placement needs confirmation.
   - Production upgrade: **Azure AI Content Safety Prompt Shields** (user-prompt attacks + document/indirect attacks).
**Output side** – PII re-scan, policy checks (no medical claims about allergens beyond the safety DB), JSON schema validation.

**100-case test suite:** positive cases (should be blocked/masked), negative controls (normal queries must pass – to
measure false positives), failover cases (simulate provider timeout/500/429 → verify circuit opens and fallback works).

### B6. Deep dive: RAG recommender (6-D scent embeddings, HyDE, semantic cache)

**6-D scent embedding** – each perfume is represented by a compact vector of scent-family intensities (e.g. citrus/fresh,
floral, woody, oriental/amber, spicy, gourmand/sweet – *use your actual 6 dims*), derived from notes (top/heart/base).
- Why: text embeddings capture marketing language, not smell. A small, interpretable vector lets you do precise
  similarity ("like Perfume X but less sweet") and is tiny and fast.
- Combined with a **text embedding** of the description → **hybrid**: scent-vector similarity + text semantic
  similarity + keyword/filters (price, gender, stock).

**HyDE (Hypothetical Document Embeddings)** – user query "something for a beach wedding" is short and unlike catalogue
text. The LLM first writes a **hypothetical product description** ("light aquatic citrus scent with notes of sea salt
and bergamot…"); we embed **that** and search. Why: query–document asymmetry is reduced. Cost: one extra LLM call
(mitigated by cache and by using a cheap model).

**Semantic caching**
- Embed incoming query → nearest-neighbour search over cached queries → if cosine similarity ≥ threshold (e.g. 0.95)
  return cached answer. Exact-match hash cache in front of it for identical queries.
- **Sub-3 ms, $0 tokens** on hits: lookup is in-memory; no LLM call.
- Risks: false hits ("perfume under ₹2000" vs "over ₹2000" are semantically close!). Mitigation: high threshold,
  include key params (price, filters) in the cache key, don't cache personalised or stock-dependent answers or set short
  **TTL**, invalidate when inventory changes.
- **Inventory sync with SQL:** stock and price live in SQL (source of truth); the vector index holds descriptive data.
  Retrieval gets candidates, then a SQL check filters out-of-stock items, so recommendations are never for unavailable
  products. On catalogue change → re-embed that product + invalidate related cache entries.

### B7. Deep dive: agents

**ReAct ordering agent** – loop of Thought → Action (tool) → Observation until done. Tools: `search_catalogue`,
`check_inventory(sku)`, `add_to_cart`, `place_order` (requires user confirmation = human-in-the-loop). Guard: max
iterations, tool argument validation with Pydantic, idempotency key on order placement.

**AutoGen 4-specialist committee** – group chat with specialised agents:
- **Perfumer** – recommends based on preference & scent profile.
- **Inventory** – checks stock/price via SQL tool.
- **Chemist** – checks ingredient compatibility/notes, layering advice.
- **Safety** – checks allergens (e.g. known fragrance allergens) against user-declared sensitivities, vetoes unsafe picks.
A selector/manager decides who speaks; termination when Safety approves and Inventory confirms.

**Why multi-agent vs one prompt?** Separation of concerns, each agent smaller prompt + own tools, Safety acts as an
independent checker (a "critic" pattern), easier tracing and per-agent evaluation.
**Cost of it:** more LLM calls → higher latency and tokens; non-determinism in conversation order. Mitigations: cap
rounds, use cheap models for Inventory/Safety (mostly tool calls), cache results. **Honest answer if asked:** "For simple
recommendations a single call is better; I used the committee only for complex/gift/allergy cases – routed by intent."

**Visual node workflow tracing** – LangGraph nodes emit trace events (node name, input, output, latency, tokens, provider)
rendered as a graph in the UI → debugging and demo-ability. Production equivalent: LangSmith / Langfuse / Azure AI
Foundry tracing with OpenTelemetry.

### B8. AURA – likely questions (short answers)
1. **Why not just use one provider with retries?** Retries don't help in a regional/provider outage; failover does.
2. **How do you keep answers consistent across providers?** Same templates, temperature 0–0.3, structured output, per-provider eval.
3. **How did you decide circuit-breaker thresholds?** From observed error rates/latency in load tests; tuned to avoid flapping (cooldown + half-open probes).
4. **How do you handle streaming with failover?** Failover only before the first token; once streaming starts, a mid-stream failure returns a graceful error or restarts on the next provider and replaces the partial answer.
5. **How would you scale this?** Stateless containers behind a load balancer, Redis for cache/circuit state shared across replicas, autoscale on RPS/latency.
6. **Circuit state with multiple replicas?** Either per-replica (simple, slightly slower to react) or shared in Redis (consistent). Mention both.
7. **What metrics did you watch?** p95 latency, error rate per provider, 429 rate, cache hit rate, cost per request, guardrail blocks, false-positive rate.
8. **What would you change now?** Use APIM/managed gateway, add evals per route, latency-aware routing, Presidio for PII, Prompt Shields.

---

## PART C – Project 2: Multimodal Billing & Contract Document Intelligence Assistant

### C1. One-liner
An **internal tool that ingests, classifies and segregates all client documents** (contracts, invoices, bills, scanned
receipts – PDFs and images), extracts structure with Azure AI Document Intelligence, indexes them for hybrid search in
Azure AI Search, and lets teams ask questions, get executive summaries and reconcile billing line items with citations.

### C2. Problem
- Client documents arrive in many formats (native PDFs, scans, photos, rotated pages, multi-currency invoices).
- Teams manually sorted documents per client and manually checked bill totals against contracts.
- Need: automatic segregation by client and document type, reliable Q&A with citations, and audit of totals.

### C3. Architecture (draw this)

```
Upload (UI / API / bulk)  ─►  Azure Blob Storage (raw/<client>/...)
        │  (Blob event / queue)
        ▼
Azure Functions (queue-triggered, async, retries, poison queue)
        │
        ├─ 1. Pre-check: file type, size, page count → split huge docs into page batches
        ├─ 2. Azure AI Document Intelligence
        │       • prebuilt-layout → text, tables, sections, reading order, markdown output
        │       • prebuilt-invoice / receipt → typed fields (vendor, dates, line items, totals, currency)
        │       • custom classifier → document type (contract / invoice / receipt / SOW …)
        ├─ 3. Segregation: client id + doc type + date → metadata, folder routing
        ├─ 4. Images/figures → vision model caption / multimodal embedding
        ├─ 5. Layout-aware chunking (by section/heading; tables kept whole; page numbers kept)
        ├─ 6. Embeddings (Azure OpenAI text-embedding-3-*)
        └─ 7. Push to Azure AI Search index (vector + text + metadata fields)
                         │
Query: FastAPI ─► query rewrite ─► Hybrid search (BM25 + vector, RRF) + filter(client_id) ─► semantic ranker
          ─► top-k chunks ─► Azure OpenAI GPT-4o: answer / summary / reconciliation with citations ─► guardrails
          ─► response (+ page-level citations)
Evaluation: Ragas + G-Eval + custom extraction precision on 100+ edge-case suite
```

### C4. Deep dive: ingestion & Document Intelligence
- **Models:** `prebuilt-read` (OCR only), `prebuilt-layout` (text + tables + selection marks + sections, can output
  **markdown**, great for chunking), prebuilt domain models (`prebuilt-invoice`, `prebuilt-receipt`, contract,
  ID…), **custom extraction** (template/neural) and **custom classification** models.
- **Edge cases from resume:**
  - *Rotated scans* – the OCR handles page orientation (it reports page angle); we normalise and keep page numbers.
  - *Blurred receipts* – every field has a **confidence score**; below a threshold (e.g. 0.8) → flag for human review
    instead of trusting it. Never let the LLM "guess" a total.
  - *Multi-currency line items* – extract currency per amount (DI returns currency code/symbol for currency fields);
    never sum different currencies; reconcile per currency; convert only if explicitly asked, with the rate/date stated.
- **10,000+ pages:** DI has per-document limits (the paid tier processes up to ~2,000 pages per document, plus file-size
  limits), so we **split by page range**, process batches in parallel (async API: submit → poll result), merge with page
  offsets, and make each step **idempotent** (hash of file + page range) so retries don't duplicate chunks.
- **Throughput:** queue-based fan-out, respect DI transactions-per-second limits with backoff, poison queue for failures.

### C5. Deep dive: chunking & indexing
- **Layout-aware chunking**: split on headings/sections from DI markdown; target ~500–1000 tokens with ~10–20% overlap;
  never split a table – keep a table as one chunk (or row-groups with the header repeated).
- **Metadata on every chunk:** `client_id`, `doc_id`, `doc_type`, `page_start/page_end`, `section_title`, `date`,
  `currency`, `source_url`. Used for **filters** (segregation & security) and **citations**.
- **Parent–child (small-to-big):** search over small chunks for precision, send the parent section to the LLM for context.
- **Index fields in Azure AI Search:** `content` (searchable, BM25), `content_vector` (vector field, HNSW profile),
  `client_id` (filterable), `doc_type` (filterable, facetable), `page` (retrievable), etc.

### C6. Deep dive: hybrid search & reranking ("why hybrid?")
- **Dense vectors** capture meaning ("termination clause" ≈ "ending the agreement") but are weak on exact tokens.
- **Sparse BM25** is great for exact identifiers: invoice numbers, PO numbers, SKU codes, client names, clause numbers
  like "12.3(b)", amounts – things embeddings blur.
- Contracts and bills are full of exact identifiers **and** paraphrased legal language → you need both.
- Azure AI Search runs both and merges them with **Reciprocal Rank Fusion** (score = Σ 1/(60 + rank)) → then the
  **semantic ranker** (a cross-encoder-style reranker) reorders the top results.
- Result: higher recall from hybrid, higher precision from reranking, so we can send only top 3–5 chunks to the LLM →
  fewer tokens (this is where the **40% token cost reduction** story fits).

### C7. Deep dive: generation tasks
- **Executive summary:** map-reduce summarisation for long contracts (summarise sections → summarise summaries), with
  fixed headings (parties, term, fees, SLAs, termination, penalties, renewal).
- **Billing reconciliation:** extracted line items (structured fields, not LLM-generated) are compared against contract
  rates **in code** (deterministic arithmetic), and the LLM only explains discrepancies. Rule: **LLMs don't do the maths;
  code does.** This is a great point to make.
- **Q&A:** grounded prompt – "answer only from the context; cite doc and page; say 'not found' otherwise".

### C8. Deep dive: evaluation (Ragas, G-Eval, extraction precision)
- **Faithfulness** – are answer claims supported by retrieved chunks?
- **Answer relevance** – does the answer address the question?
- **Context recall** – does retrieved context contain the facts needed for the ground-truth answer?
- **Extraction precision** – custom: field-level comparison of extracted values (invoice no., totals, dates, currency)
  vs labelled ground truth – exact match for ids, numeric tolerance for amounts, normalised dates.
- **Edge-case suite (100+)**: rotated scans, low-quality photos, multi-currency, multi-page tables, handwritten notes,
  duplicate invoices, out-of-scope questions, questions where the answer isn't in the document.
- **G-Eval** for summary quality with criteria (coverage of key terms, no invented obligations, conciseness).

### C9. Security & segregation
- Every query is filtered by `client_id` (and user's allowed clients from Entra ID groups) → **security trimming** so one
  client's data is never retrieved for another. Filter is applied in the search query, not after the LLM.
- Blob containers per client or prefix + RBAC; Managed Identity between Functions, DI, Search and OpenAI; keys in Key Vault.
- PII in documents: masked in logs; prompts/answers not logged with raw PII.

### C10. Doc Intelligence – likely questions
1. **Why not just send the PDF to GPT-4o vision?** Cost and limits for thousands of pages, no confidence scores, worse
   table fidelity, no deterministic field extraction. DI gives structure + confidence; the LLM adds reasoning.
2. **How do you handle tables in RAG?** Keep tables intact as markdown/HTML in one chunk, repeat headers, or store as
   structured rows queried with SQL/code.
3. **How do you prevent wrong-client answers?** Mandatory metadata filter at query time + tests that try cross-client leakage.
4. **What failed first?** (Have a real story.) Typical: tables split across chunks → wrong totals; fixed by layout chunking.
5. **How do you re-index on model change?** New index version, re-embed in background, switch alias, keep old for rollback.
