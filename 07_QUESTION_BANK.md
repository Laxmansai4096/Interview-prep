# 07 – Question Bank: Likely & Toughest AI Engineer Questions with Answers

How to use: cover the answer, say yours aloud, then compare. ★ = very likely. 🔥 = trap/tough.

---

## SECTION 1 – Resume & project grilling

**★ Q1. Walk me through your most complex project end to end.**
Pick the current logistics project (Azure, agentic, enterprise) or AURA (if they want to hear about your own build). Structure: problem →
architecture (draw) → hardest decision → how you measured → what you'd change. (Files 01, 02.)

**★ Q2. What exactly was *your* contribution vs the team's?**
Be specific with "I" statements: "I designed the gateway's circuit-breaker and routing", "I built the extraction
evaluation and threshold calibration". Never claim the whole system if you didn't build it.

**🔥 Q3. "0ms PII masking" – that's impossible. Explain.**
"Fair point – it's not literally zero. It's in-process compiled regex and rules, sub-millisecond, no network hop and no
extra model call, so it's negligible next to an LLM call of hundreds of milliseconds. I'd write 'negligible-latency' today."

**🔥 Q4. "99.2% retrieval accuracy" – define accuracy.**
State metric (hit-rate@k or recall@k), k, dataset size, how labels were made, baseline (vector-only) and what drove the
gain (hybrid + HyDE + reranking). If the set was small, say so – honesty beats a challenged number.

**🔥 Q5. How did you measure "65% reduction in manual processing time"?**
Baseline: average manual handling time per document (timed sample); after: time with the assisted flow including human
review; same document mix. Mention it's an average over N docs.

**Q6. Why did you use three LLM providers in AURA? Isn't that over-engineering?**
The problem statement was explicitly availability and cost; a single provider is a single point of failure. In a real
enterprise I'd validate data-processing agreements and might use multi-region Azure OpenAI with APIM instead.

**Q7. How did the semantic cache avoid returning wrong answers?**
High threshold, include filters/price params in key, TTL, invalidate on inventory change, don't cache personalised or
stock-dependent responses, and evaluated cache precision on paraphrase vs near-miss pairs.

**Q8. How does your 6-D scent embedding work and why not just text embeddings?**
Text embeddings capture marketing wording, not olfactory similarity; a small interpretable vector of scent-family
intensities gives precise "similar but less sweet" queries and is combined with text embeddings in a hybrid score.

**Q9. Why AutoGen for the committee and LangGraph for the ordering flow?**
LangGraph for explicit, stateful, controllable flows with checkpoints (ordering must be deterministic and safe); AutoGen
for open-ended multi-specialist discussion. Trade-off: two frameworks to maintain – today I'd likely consolidate.

**Q10. How did you process 10,000-page contracts?**
Page-range batching (DI per-document limits), async parallel processing via queue + Functions, merge with page offsets,
idempotent retries, map-reduce summarisation.

**Q11. How did you segregate client documents securely?**
Classification + metadata (client id, doc type), per-client storage prefixes with RBAC, mandatory `client_id` filter at
query time from the user's Entra groups, leakage tests.

**Q12. In your current project, what is the most important metric and why?**
False auto-write rate – a wrong value written to the freight system without review is the costliest failure; it drives
the confidence threshold.

**Q13. Why is most of your current project's evaluation rule-based instead of LLM-judged?**
The fields are exact identifiers; string comparison is free, deterministic and reproducible. Judges only for semantic
fields (description) and attack analysis.

**Q14. What's the difference between your AURA agents and current-project agents?**
AURA: conversational, user-facing, real-time. Current project: back-office, event-driven, durable over hours/days, with
side-effects on an enterprise system, HITL and auditability – reliability and idempotency dominate.

**Q15. Tell me about a time your system failed.**
Prepare one real story (STAR). Example shapes: tables split across chunks gave wrong totals → layout-aware chunking;
circuit breaker flapping → added cooldown + half-open probes; judge disagreed with humans → rewrote rubric.

---

## SECTION 2 – RAG (most asked)

**★ Q16. What is RAG and why use it?** Retrieve relevant knowledge at query time and ground the LLM on it: fresh data,
citations, access control, fewer hallucinations, no retraining.

**★ Q17. Why hybrid RAG?** Dense = meaning; sparse BM25 = exact tokens (IDs, codes, names). Enterprise queries need
both; fuse with RRF; rerank for precision. (File 03 B8.)

**★ Q18. Types of RAG?** Naive, advanced, modular, hybrid, agentic, corrective (CRAG), Self-RAG, adaptive, GraphRAG,
multimodal, conversational, Text-to-SQL. Give one line each + when. (File 03 Part C.)

**★ Q19. Explain RRF.** `Σ 1/(k + rank)`, k = 60. Rank-based so no score normalisation; robust; used by Azure AI Search.

**★ Q20. How do you choose chunk size?** Depends on document structure, embedding model limit, question type. Start
~500 tokens + overlap or structure-aware; tune with recall@k and faithfulness on a golden set.

**★ Q21. What is HyDE and when does it fail?** Embed an LLM-generated hypothetical answer instead of the query → bridges
query/doc asymmetry. Fails when the LLM's guess is wrong/off-domain, adds latency/cost; mitigate by combining with the
raw query and caching.

**★ Q22. Bi-encoder vs cross-encoder?** Bi: independent embeddings, fast, precomputable, used for retrieval. Cross:
joint encoding, accurate, slow, used to rerank top-N.

**Q23. HNSW parameters?** `m` (graph degree), `efConstruction` (build quality), `efSearch` (query breadth). Higher =
better recall, more memory/latency.

**🔥 Q24. Your RAG answers are wrong. How do you debug?** Split retrieval vs generation. Check if the gold chunk was
retrieved (recall@k / context recall). Not retrieved → parsing/chunking/embedding/hybrid/query rewrite. Retrieved but
wrong answer → too much noise, ordering, prompt, model; check faithfulness. Use traces of failing cases.

**🔥 Q25. Long context models have 1M tokens. Is RAG dead?** No: cost per query, latency, lost-in-the-middle, access
control, citations, corpora far bigger than 1M tokens. Combine both.

**Q26. How do you handle tables in RAG?** Layout extraction to markdown/HTML, keep whole tables or row groups with
headers, table summaries for retrieval, or store as structured data queried via SQL tools.

**Q27. How do you keep the index fresh?** Incremental indexing with change detection, delete handling, scheduled
indexers, event-driven updates, versioned indexes with alias swap for re-embedding.

**Q28. Multi-tenant RAG security?** Pre-filter by tenant/ACL at retrieval (never rely on the LLM), separate indexes for
strict isolation, per-tenant caches, tests for cross-tenant leakage (OWASP LLM08).

**Q29. What is GraphRAG and when is it better?** Entity-relationship graph + community summaries; better for global
("what are the main themes") and multi-hop relational questions; expensive indexing.

**Q30. Agentic RAG vs normal RAG?** Agent decides whether/where/how often to retrieve, can use multiple tools and iterate,
self-check. Better for complex questions; costlier and slower.

**Q31. What is contextual retrieval?** Prepend chunk-specific context (doc/section summary) before embedding and BM25
indexing → fewer retrieval failures.

**Q32. How do you reduce RAG cost?** Fewer/better chunks via reranking, caching, small models for rewrite/routing, prompt
caching, shorter system prompts, max output tokens.

**Q33. What is "lost in the middle"?** LLMs underuse information in the middle of long contexts; put the most relevant
chunks first/last and send fewer chunks.

**Q34. What metadata do you store and why?** Source, page, section, date, tenant, ACL, doc type, version → filters,
citations, freshness, security.

**Q35. Embedding model changed – what now?** Re-embed the entire corpus into a new index, evaluate, swap alias; you can't
mix vectors from different models.

---

## SECTION 3 – LLM fundamentals

**★ Q36. Explain self-attention.** Q·Kᵀ/√d → softmax → weights on V; every token attends to every other; multi-head for
different relations. O(n²).

**Q37. Encoder vs decoder models?** Encoder (BERT): bidirectional, understanding/embeddings. Decoder (GPT): causal,
generation. Encoder-decoder (T5): seq2seq.

**★ Q38. Temperature vs top-p?** Temperature reshapes the distribution; top-p truncates to nucleus. Low temperature for
factual/extraction tasks.

**🔥 Q39. Is temperature 0 deterministic?** Not guaranteed – batching, floating-point non-associativity, MoE routing,
provider changes. Use seeds where available, run repeats in evals.

**★ Q40. RAG vs fine-tuning?** Knowledge → RAG; behaviour/format/style/latency → fine-tune. (File 03 A7.)

**Q41. LoRA vs QLoRA?** LoRA trains low-rank adapters on a frozen model; QLoRA does that on a 4-bit quantised base.

**Q42. What is RLHF / DPO?** Align with human preferences: RLHF uses a reward model + PPO; DPO optimises directly on
preference pairs.

**Q43. KV cache?** Stores keys/values of previous tokens during generation to avoid recomputation; memory grows with context.

**Q44. What causes hallucinations and how do you reduce them?** See file 03 A8.

**Q45. What is prompt caching?** Provider caches a repeated prompt prefix → lower cost and latency; put static content first.

**Q46. Structured outputs – how do you guarantee JSON?** JSON-schema constrained decoding (structured outputs), Pydantic
validation, retry with error message, function calling.

**Q47. Context window exceeded – options?** Summarise, retrieve instead of stuffing, trim history, map-reduce, larger model.

**Q48. Tokenization – why does it matter?** Cost, limits, non-English languages use more tokens, numbers/IDs split oddly
(why LLMs are bad at arithmetic and exact IDs → use code).

---

## SECTION 4 – Agents & MCP

**★ Q49. What is an AI agent?** LLM + tools + memory + loop deciding its own next action toward a goal.

**★ Q50. Explain ReAct.** Interleaved Thought → Action → Observation steps, grounding reasoning in tool results.

**★ Q51. When would you NOT use an agent?** When the path is known – a workflow/chain is cheaper, faster, more testable.

**★ Q52. Single vs multi-agent?** File 04 A6.

**★ Q53. LangGraph vs AutoGen vs CrewAI vs Microsoft Agent Framework?** File 04 A7.

**★ Q54. What is MCP? Host, client, server?** File 04 Part B.

**★ Q55. MCP tools vs resources vs prompts?** Model-controlled actions / app-controlled context data / user-selected templates.

**Q56. MCP transports?** stdio (local) and Streamable HTTP (remote; replaced HTTP+SSE).

**🔥 Q57. MCP vs function calling – isn't it the same?** Function calling is the model capability inside one app; MCP is a
standard protocol for discovering/invoking tools across apps, with lifecycle, capabilities, auth – it uses function
calling underneath.

**Q58. MCP vs A2A?** MCP: agent ↔ tools/data. A2A: agent ↔ agent (tasks, agent cards).

**🔥 Q59. How do you secure an agent that reads emails and can write to a system of record?** Current-project answer: treat content
as data, Prompt Shields, structured extraction only, grounding checks, least-privilege tools per agent, HITL for low
confidence/anomalies, sender allow-list, write guard, audit log, red-team suite.

**Q60. How do you handle long-running agent tasks?** Durable workflow with checkpoints, external events for human input,
idempotent steps, resume after failure.

**Q61. How do agents handle errors from tools?** Structured errors back to the model, bounded retries, fallback, escalate.

**Q62. How do you evaluate tool calling?** Expected tool + arguments per case; exact/normalised argument match; order
checks; Azure Tool Call Accuracy evaluator; DeepEval ToolCorrectness.

**Q63. What's human-in-the-loop and where do you put it?** Before irreversible or low-confidence actions; show evidence;
approve/edit; resume. Teams flow in current project.

**Q64. How do you control agent cost?** Step/token budgets, cheap models for simple agents, caching tool results,
fewer agents, early termination.

---

## SECTION 5 – Evaluation & observability

**★ Q65. How do you evaluate a RAG system?** Golden set → retrieval metrics (recall@k, MRR) + generation metrics
(faithfulness, relevancy, correctness) per category → human calibration → CI gate → online monitoring.

**★ Q66. Explain faithfulness computation.** Extract claims → verify each against retrieved context → supported/total.

**★ Q67. Explain context precision vs recall.** Precision: relevant chunks ranked high (rank-aware); recall: reference
facts covered by retrieved context.

**★ Q68. What is G-Eval?** Criteria → auto CoT evaluation steps → score with probability weighting. (File 05 A6.)

**🔥 Q69. How do you know your LLM judge is right?** Human-labelled sample, agreement ≥ 80% / Cohen's kappa, pinned
judge, rubric, disagreement review.

**Q70. Biases in LLM judges?** Position, verbosity, self-preference, leniency.

**Q71. Offline vs online eval?** Golden-set pre-release vs production sampling/feedback/A-B.

**Q72. How to build a golden set quickly?** SMEs + production logs + historical system data (current project: values operators already keyed) +
synthetic generation with review; categories incl. unanswerable/out-of-scope; versioned; locked test split.

**Q73. What would you put in a CI quality gate?** Smoke set, deterministic checks + key judged metrics, thresholds/tolerance
vs baseline, per-category, fail build on regression.

**★ Q74. What do you monitor in production?** Latency (TTFT, p95), errors, 429s, tokens/cost, cache hit, guardrail
triggers, sampled groundedness, feedback, per-segment accuracy, drift.

**Q75. What is OpenTelemetry's role in GenAI?** Vendor-neutral traces/metrics/logs with GenAI semantic conventions;
Foundry/App Insights, Langfuse, Phoenix consume it.

**Q76. How do you evaluate multi-turn conversations?** Conversation-level metrics (completeness, retention, role
adherence), simulated users, scripted turns, grouped by conversation id.

**Q77. How do you choose a confidence threshold?** Calibration curve on labelled data: automation rate vs error rate;
pick the business-acceptable risk point (current-project calibration table).

---

## SECTION 6 – Safety & Responsible AI

**★ Q78. Direct vs indirect prompt injection?** User-typed vs hidden in retrieved/processed content; indirect is worse for RAG/agents.

**★ Q79. How do you defend against prompt injection?** Defence in depth (file 05 C3).

**Q80. How do you mask PII?** Regex + checksum for structured PII; NER (Presidio/Azure AI Language) for names/addresses;
reversible tokenisation; test false positives.

**Q81. Azure AI Content Safety features?** Harm categories with severity, Prompt Shields, groundedness detection,
protected material, blocklists.

**★ Q82. OWASP LLM Top 10?** Recite the 10 (file 05 C5).

**Q83. What is excessive agency?** Agent has more tools/permissions/autonomy than needed → least privilege + approvals.

**Q84. How do you prevent system prompt leakage?** Don't put secrets in prompts; output filters; accept prompts may leak;
enforce security outside the LLM.

**Q85. Responsible AI principles?** Fairness, reliability & safety, privacy & security, inclusiveness, transparency, accountability.

---

## SECTION 7 – Azure

**★ Q86. How do you handle Azure OpenAI 429s?** Backoff + jitter honoring retry-after, multiple deployments/regions via
APIM backend pools, PTU for baseline, request queuing, reduce tokens, batch API for offline.

**Q87. PTU vs pay-as-you-go?** PTU: reserved capacity, predictable latency, fixed cost – for steady high volume.
PAYG: elastic, pay per token – variable traffic. Often combine (PTU first, spill to PAYG).

**Q88. Azure AI Search hybrid + semantic ranker – explain.** BM25 + vector in parallel → RRF → semantic ranker reranks top 50.

**Q89. Integrated vectorization?** Indexer + skillset chunk and embed automatically during indexing and vectorise queries at search time.

**Q90. Document Intelligence: layout vs prebuilt vs custom?** Layout = generic structure; prebuilt = known doc types with
fields; custom = your layouts (template or neural) and classifiers.

**★ Q91. Durable Functions / durable workflows – why?** Stateful orchestration over serverless: checkpoints, long waits,
human interaction, fan-out/fan-in.

**Q92. Service Bus vs Event Grid vs Event Hubs?** Commands/work with guaranteed processing vs reactive event notification
vs high-throughput streaming.

**Q93. Cosmos DB partition key for workflow case state?** Case id – even distribution, all reads/writes for a case in one
partition, point reads.

**Q94. Managed identity – why?** No secrets in code/config, automatic rotation, RBAC least privilege.

**Q95. How do you achieve zero-downtime deploys on App Service?** Deployment slots: deploy to staging, warm up, swap;
swap back to roll back.

**Q96. What's in Microsoft Foundry?** Projects, model catalog & deployments, agents service, evaluations, tracing,
content safety, red teaming.

**Q97. APIM as an AI gateway – features?** Backend pools/load balancing, circuit breaker, token limits per consumer,
token metrics, semantic caching, managed identity auth, MCP exposure.

---

## SECTION 8 – Coding round (practise writing these from scratch)

**C1. Cosine similarity & top-k with NumPy**
```python
import numpy as np
def top_k(query, matrix, k=3):
    q = query / np.linalg.norm(query)
    m = matrix / np.linalg.norm(matrix, axis=1, keepdims=True)
    scores = m @ q
    idx = np.argsort(-scores)[:k]
    return list(zip(idx.tolist(), scores[idx].tolist()))
```

**C2. Reciprocal Rank Fusion**
```python
from collections import defaultdict
def rrf(result_lists, k=60):
    scores = defaultdict(float)
    for results in result_lists:            # each: list of doc ids in rank order
        for rank, doc in enumerate(results, start=1):
            scores[doc] += 1 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)
```

**C3. Chunker with overlap (by words)**
```python
def chunk(text, size=200, overlap=40):
    words, out, step = text.split(), [], size - overlap
    for start in range(0, len(words), step):
        out.append(" ".join(words[start:start + size]))
        if start + size >= len(words):
            break
    return out
```

**C4. Recall@k and MRR**
```python
def recall_at_k(relevant, retrieved, k):
    return len(set(relevant) & set(retrieved[:k])) / len(relevant) if relevant else None
def mrr(relevant, retrieved):
    for i, d in enumerate(retrieved, 1):
        if d in relevant:
            return 1 / i
    return 0.0
```

**C5. Circuit breaker**
```python
import time
class CircuitBreaker:
    def __init__(self, threshold=5, cooldown=30):
        self.threshold, self.cooldown = threshold, cooldown
        self.failures, self.state, self.opened_at = 0, "closed", 0.0
    def allow(self):
        if self.state == "open" and time.time() - self.opened_at >= self.cooldown:
            self.state = "half_open"
        return self.state != "open"
    def success(self):
        self.failures, self.state = 0, "closed"
    def failure(self):
        self.failures += 1
        if self.state == "half_open" or self.failures >= self.threshold:
            self.state, self.opened_at = "open", time.time()
```

**C6. Retry with exponential backoff + jitter (async)**
```python
import asyncio, random
async def with_retry(fn, retries=5, base=0.5):
    for attempt in range(retries):
        try:
            return await fn()
        except Exception as e:                       # catch only transient errors in real code
            if attempt == retries - 1:
                raise
            await asyncio.sleep(base * 2 ** attempt + random.uniform(0, base))
```

**C7. Round-robin over healthy providers with failover**
```python
import itertools
class Gateway:
    def __init__(self, providers):                   # {name: (call_fn, CircuitBreaker)}
        self.providers = providers
        self._rr = itertools.cycle(list(providers))
    async def chat(self, messages):
        for _ in range(len(self.providers)):
            name = next(self._rr)
            call, cb = self.providers[name]
            if not cb.allow():
                continue
            try:
                out = await call(messages)
                cb.success()
                return name, out
            except Exception:
                cb.failure()
        raise RuntimeError("all providers unavailable")
```

**C8. Simple semantic cache**
```python
import numpy as np
class SemanticCache:
    def __init__(self, embed, threshold=0.95):
        self.embed, self.t, self.keys, self.vals = embed, threshold, [], []
    def get(self, q):
        if not self.keys:
            return None
        v = self.embed(q); v = v / np.linalg.norm(v)
        sims = np.array(self.keys) @ v
        i = int(sims.argmax())
        return self.vals[i] if sims[i] >= self.t else None
    def put(self, q, answer):
        v = self.embed(q); self.keys.append(v / np.linalg.norm(v)); self.vals.append(answer)
```

**C9. PII masking with reversible placeholders**
```python
import re
PATTERNS = {"EMAIL": r"[\w.+-]+@[\w-]+\.[\w.]+", "PHONE": r"\b(?:\+91[- ]?)?[6-9]\d{9}\b",
            "PAN": r"\b[A-Z]{5}\d{4}[A-Z]\b"}
def mask(text):
    mapping = {}
    for label, pat in PATTERNS.items():
        for i, m in enumerate(dict.fromkeys(re.findall(pat, text)), 1):
            ph = f"<{label}_{i}>"; mapping[ph] = m; text = text.replace(m, ph)
    return text, mapping
def unmask(text, mapping):
    for ph, val in mapping.items():
        text = text.replace(ph, val)
    return text
```

**C10. Minimal ReAct loop (pseudo-real)**
```python
def run_agent(llm, tools, question, max_steps=6):
    messages = [{"role": "user", "content": question}]
    for _ in range(max_steps):
        resp = llm(messages, tools=[t.schema for t in tools.values()])
        if not resp.tool_calls:
            return resp.content
        messages.append(resp.message)
        for call in resp.tool_calls:
            try:
                result = tools[call.name](**call.arguments)
            except Exception as e:
                result = f"ERROR: {e}"
            messages.append({"role": "tool", "tool_call_id": call.id, "content": str(result)})
    return "Stopped: step limit reached"
```

**C11. LangGraph skeleton**
```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END

class S(TypedDict):
    question: str
    docs: list
    answer: str

def retrieve(s): return {"docs": ["chunk1", "chunk2"]}
def grade(s):    return "generate" if s["docs"] else "rewrite"
def rewrite(s):  return {"question": s["question"] + " (rephrased)"}
def generate(s): return {"answer": f"Answer from {len(s['docs'])} docs"}

g = StateGraph(S)
for name, fn in [("retrieve", retrieve), ("rewrite", rewrite), ("generate", generate)]:
    g.add_node(name, fn)
g.add_edge(START, "retrieve")
g.add_conditional_edges("retrieve", grade, {"generate": "generate", "rewrite": "rewrite"})
g.add_edge("rewrite", "retrieve")
g.add_edge("generate", END)
app = g.compile()
print(app.invoke({"question": "What is the refund policy?"}))
```

**Also practise (DSA basics are still asked):** two-sum (hash map), sliding window (longest substring without repeats),
top-k frequent (heap), LRU cache (OrderedDict), merge intervals, BFS/DFS on a graph, binary search, reverse a linked list,
valid parentheses (stack). Say time/space complexity for each.

---

## SECTION 9 – Behavioral (STAR: Situation, Task, Action, Result – 90 s each)

Prepare **one real story** for each; outlines below:

| Question | Story to use |
|---|---|
| ★ Tell me about a challenging technical problem | Doc Intelligence: tables split across chunks → wrong totals → layout-aware chunking + code-based reconciliation → accuracy up |
| ★ A time you disagreed with a teammate/lead | E.g. "use an LLM judge for everything" vs "rule checks for exact fields" → you proposed a small experiment, data decided |
| ★ A time you failed / made a mistake | Over-engineered multi-agent where one call sufficed → latency/cost up → measured, simplified, learnt to eval first |
| Working with an ambiguous requirement | Current project: scope locked to a couple of order types, 4 fields → narrowed MVP, defined measurable success metrics |
| Client-facing communication | Onboarding 5+ enterprise teams: translated business needs into roadmap; explained confidence thresholds in business terms (automation vs risk table) |
| Tight deadline | Hackathon AURA: prioritised gateway + recommender, cut scope, reached finals |
| Leadership | Kabaddi captain → team under pressure; tech summit organiser → logistics, delegation |
| Learning something fast | Microsoft Agent Framework / Foundry for the current project, or Azure AI Search hybrid |
| Handling production incident | Provider outage / 429 storm → circuit breaker + failover; post-mortem |
| Ethical concern | PII in prompts/logs → masking + log scrubbing; prompt injection in emails → guardrails |

**"Why should we hire you?"** "I've built the full GenAI stack in practice – retrieval, agents, gateways, guardrails – and
I'm now working on the part most teams skip: proving it's accurate and safe enough for an enterprise system of record.
I can take something from prototype to production with measurement built in."

**"Where do you see yourself in 3–5 years?"** "Leading the design of agentic platforms – owning architecture and the
evaluation/safety standards that let a company ship AI confidently."

---

## SECTION 10 – Rapid-fire one-liners (last-hour revision)
- Embedding = dense vector of meaning. Cosine = angle.
- BM25 = TF saturation + IDF + length norm. RRF k = 60.
- HNSW = layered graph ANN; m / efConstruction / efSearch.
- Cross-encoder = rerank; bi-encoder = retrieve.
- HyDE = embed hypothetical answer.
- Faithfulness = supported claims / total claims.
- Context recall = reference claims covered by context.
- MRR = 1/rank of first hit.
- G-Eval = criteria → CoT steps → prob-weighted score.
- Cohen's kappa = agreement corrected for chance.
- ReAct = Thought → Action → Observation.
- MCP = host/client/server, JSON-RPC, tools/resources/prompts, stdio/Streamable HTTP.
- Circuit breaker = closed → open → half-open.
- 429 = rate limit → backoff + retry-after.
- PTU = reserved throughput.
- Durable workflow = checkpoint + wait for external event.
- Service Bus = DLQ, sessions, duplicate detection.
- False auto-write = the key risk metric in the current project.
- OWASP LLM01 = prompt injection; LLM06 = excessive agency; LLM08 = vector/embedding weaknesses.
