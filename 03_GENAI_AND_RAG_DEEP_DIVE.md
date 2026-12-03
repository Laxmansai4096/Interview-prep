# 03 – GenAI Fundamentals & RAG Deep Dive

---

## PART A – ML / DL foundations (asked as warm-ups – don't get caught here)

### A1. Core ML
- **Supervised / unsupervised / reinforcement / self-supervised** – LLM pre-training is *self-supervised* (next-token prediction).
- **Bias–variance:** high bias = underfitting; high variance = overfitting. Fix overfitting: more data, regularisation
  (L1/L2, dropout), early stopping, simpler model, augmentation.
- **Metrics:** precision = TP/(TP+FP), recall = TP/(TP+FN), F1 = 2PR/(P+R), accuracy misleading on imbalanced data,
  ROC-AUC vs PR-AUC (prefer PR-AUC for heavy imbalance), confusion matrix.
- **Train/val/test split**, cross-validation, **data leakage** (test information leaking into training – same as using
  your eval set to tune prompts!).
- **Gradient descent**, learning rate, Adam, batch vs mini-batch, vanishing/exploding gradients.
- **Loss:** cross-entropy for classification/LMs; MSE for regression.

### A2. Deep learning → Transformers
- **Why transformers beat RNN/LSTM:** parallel training (no sequential dependency), long-range dependencies via attention.
- **Self-attention:** each token creates Query, Key, Value vectors. `Attention(Q,K,V) = softmax(QKᵀ / √d_k) · V`.
  √d_k scaling keeps dot products from growing large and saturating softmax.
- **Multi-head attention:** several attention heads learn different relationships in parallel.
- **Positional encoding:** attention is order-agnostic, so position is injected (sinusoidal, learned, **RoPE** in modern LLMs).
- **Architectures:** encoder-only (BERT – understanding, embeddings, classification), decoder-only (GPT, Claude, Llama –
  generation, causal mask), encoder-decoder (T5, original Transformer – translation/summarisation).
- **Complexity:** attention is O(n²) in sequence length → long context is expensive; mitigations: FlashAttention,
  sliding window, sparse attention.
- **KV cache:** during generation, keys/values of earlier tokens are cached so each new token only computes its own →
  fast decoding, but memory grows with context length × batch.
- **Pre-training → SFT (instruction tuning) → RLHF / DPO (preference alignment).** RLHF: reward model from human
  preferences + PPO; DPO: directly optimises on preference pairs without a separate reward model.
- **Mixture of Experts (MoE):** router activates a subset of expert FFNs per token → more parameters, same compute per token.

### A3. LLM inference parameters
| Param | What it does | Use |
|---|---|---|
| temperature | Scales logits; 0 ≈ greedy/deterministic, higher = more random | 0–0.2 extraction/classification/RAG; 0.7+ creative |
| top_p (nucleus) | Sample only from the smallest token set whose cumulative prob ≥ p | Usually tune temp OR top_p, not both |
| top_k | Sample only from k most likely tokens | |
| max_tokens | Output cap | Cost/latency control |
| stop sequences | End generation | Structured outputs |
| frequency/presence penalty | Reduce repetition | |
| seed | Best-effort reproducibility | Evals |

**Note:** temperature 0 is *not* fully deterministic in practice (batching, floating point, MoE routing) – say this in eval discussions.

### A4. Tokens & cost
- Token ≈ ¾ of an English word (~4 characters). Cost = input tokens × input price + output tokens × output price; output
  tokens are usually several times pricier and slower (generated sequentially).
- **Latency = TTFT (time to first token, dominated by prompt processing/prefill) + output tokens × time per output token.**
- **Prompt caching** (Anthropic, Azure OpenAI/OpenAI): repeated prompt prefixes (system prompt, tools, documents) are
  cached → cheaper and faster. Put static content first, dynamic content last.

### A5. Embeddings
- Dense vector representation of meaning; produced by encoder models (e.g. `text-embedding-3-small` 1536-d,
  `text-embedding-3-large` 3072-d, can be shortened via `dimensions` param – Matryoshka-style).
- **Similarity:** cosine = (a·b)/(|a||b|) – angle only; dot product – angle + magnitude; Euclidean – distance. For
  **normalised** vectors cosine = dot product and ranking by Euclidean is equivalent.
- **Bi-encoder:** query and doc embedded separately → fast, precomputable (retrieval).
  **Cross-encoder:** query + doc fed together → much more accurate relevance, slow (reranking only top-N).
- Choosing an embedding model: MTEB leaderboard, domain, language support, dimensions (storage cost), max input tokens,
  hosting (data residency). **Changing the embedding model = re-embedding the whole corpus.**

### A6. Prompt engineering (know the vocabulary)
- Zero-shot, few-shot (examples), **chain-of-thought** ("think step by step" / reasoning models do it internally),
  self-consistency (sample several reasoning paths, majority vote), ReAct (reason + act), role/system prompts,
  delimiters (XML tags), **structured output / JSON schema**, prompt chaining, guard instructions ("if not in context, say I don't know").
- Good prompt = role + task + context + constraints + output format + examples + what to do when unsure.
- Prompts are code: **version them**, test them with evals, record `prompt_version` with every run.

### A7. Prompting vs RAG vs fine-tuning (very common question)
| Need | Best tool |
|---|---|
| Change behaviour/format/tone, small task | Prompt engineering |
| Inject **knowledge** that changes often, needs citations, access control | **RAG** |
| Teach a **style/format/skill** consistently, shorten prompts, specialise a small model, lower latency/cost | **Fine-tuning** |
| Both knowledge and behaviour | RAG + fine-tuning |
**Fine-tuning is bad for facts:** it's expensive to update, can't cite sources, can't enforce per-user permissions, and
can still hallucinate. **Rule of thumb:** prompt → RAG → fine-tune, in that order.
- **LoRA:** freeze base weights, train small low-rank matrices (W + BA) → far fewer trainable params.
  **QLoRA:** LoRA on a 4-bit quantised base model → fine-tune big models on one GPU.
- **Quantisation:** FP16 → INT8/INT4 weights → less memory, faster, small quality loss. **Distillation:** small student
  model learns from a big teacher.

### A8. Hallucination
- **Causes:** model fills gaps with plausible text; missing/irrelevant context; ambiguous question; long context noise;
  high temperature; training data errors.
- **Mitigations:** RAG with grounding instructions, citations, "say I don't know", lower temperature, structured output,
  verification step (self-check or second model), groundedness detection (Azure Content Safety), deterministic
  validation in code, human review for high-stakes actions (e.g. HITL in my current project).

---

## PART B – RAG end to end

### B1. What is RAG?
**Retrieval-Augmented Generation:** at query time, retrieve relevant external knowledge and put it in the prompt so the
LLM answers grounded on it. Benefits: up-to-date knowledge without retraining, citations, access control, fewer
hallucinations, cheaper than fine-tuning.

### B2. Two pipelines
```
INDEXING (offline):  load → parse (OCR/layout) → clean → chunk → enrich metadata → embed → index (vector + keyword)
QUERY (online):      query → (rewrite / HyDE / decompose) → retrieve (hybrid) → filter (security) → rerank
                     → select top-k / compress → prompt assembly → LLM generate (+ citations) → guardrails → answer
                     → log/trace → evaluate
```

### B3. Parsing (garbage in, garbage out)
- Native PDFs vs scanned PDFs (need OCR); tables; headers/footers; multi-column layouts; images/charts.
- Tools: Azure AI Document Intelligence (layout → markdown), Unstructured, PyMuPDF, LlamaParse, Docling.
- **Most RAG failures start here** – e.g. a table flattened into gibberish can't be answered from.

### B4. Chunking strategies
| Strategy | How | Pros / cons |
|---|---|---|
| Fixed-size | N tokens with overlap | Simple; can cut mid-sentence/table |
| Recursive character | Split by paragraphs → sentences → words until size fits (LangChain default) | Good default |
| Sentence / paragraph | Natural boundaries | Variable sizes |
| **Structure / layout-aware** | Split by headings, sections, tables (from DI markdown) | Best for documents; needs a good parser |
| Semantic | Split where embedding similarity between adjacent sentences drops | Topic-coherent; costlier |
| **Parent–child / small-to-big** | Index small chunks, return the parent section | Precise retrieval + enough context |
| Sentence-window | Retrieve a sentence, expand ±N sentences | Similar idea |
| Late chunking | Embed the whole doc with a long-context model, then pool per chunk | Chunks keep document context |
| **Contextual retrieval** (Anthropic) | Prepend an LLM-generated 1–2 sentence context ("This chunk is from X's 2024 contract, section Fees") to each chunk before embedding + BM25 | Big recall gains; costs LLM calls at index time (cheap with prompt caching) |
| Agentic/propositional | LLM splits into atomic propositions | High quality, expensive |
**Size trade-off:** small chunks → precise but lose context; big chunks → context but diluted embeddings, more tokens.
Typical start: ~300–800 tokens, 10–20% overlap; **tune with retrieval evals**, don't guess.

### B5. Metadata
source, title, section, page, date, author, client/tenant, doc type, language, version, ACL groups. Used for
**filtering** (pre-filter before vector search), **citations**, **freshness boosting**, **security trimming**.

### B6. Vector databases & ANN indexes
- **Flat / exhaustive kNN** – exact, O(N) – fine up to ~100k vectors or for ground-truth evaluation.
- **HNSW** (Hierarchical Navigable Small World) – multi-layer proximity graph; search greedily from top sparse layer down.
  Params: `m` (links per node – memory/recall), `efConstruction` (build quality), `efSearch` (query recall vs latency).
  Default in Azure AI Search, pgvector, Qdrant, Weaviate, Chroma.
- **IVF** (inverted file) – cluster vectors (k-means); search only the nearest `nprobe` clusters.
- **PQ** (product quantisation) – compress vectors into codes → much less memory, some recall loss. IVF-PQ in FAISS.
- **Scalar/binary quantisation** – float32 → int8/1-bit; rescore with full vectors.
- **ANN = approximate:** trade a little recall for big speed. Measure recall vs exact kNN.
- **Options:** FAISS (library, not a DB), ChromaDB (simple, local), Azure AI Search, pgvector (Postgres), Qdrant, Weaviate,
  Milvus, Pinecone, Elasticsearch/OpenSearch, Cosmos DB vector search, MongoDB Atlas Vector Search.
- **Pre-filter vs post-filter:** post-filtering after ANN can return fewer than k results; pre-filtering (or filtered
  HNSW) is correct for security filters.

### B7. Sparse retrieval – BM25 (know the formula intuitively)
```
score(D,Q) = Σ_{q in Q} IDF(q) · f(q,D)·(k1+1) / ( f(q,D) + k1·(1 − b + b·|D|/avgdl) )
```
- **IDF:** rare terms matter more. **f(q,D):** term frequency, with **saturation** controlled by k1 (~1.2–2.0) – the
  10th occurrence adds less than the 2nd. **b (~0.75):** length normalisation – long docs don't win just by being long.
- Strengths: exact terms, IDs, codes, names, rare words, no training needed, explainable.
- Weaknesses: no synonyms/paraphrase ("car" ≠ "automobile"), vocabulary mismatch.
- **Learned sparse:** SPLADE – neural model produces sparse term weights with expansion.

### B8. Hybrid search – "Why hybrid RAG?" (asked almost every time)
**Answer:** "Dense and sparse retrieval fail in different ways. Dense vectors capture meaning and paraphrase but blur
exact tokens – IDs, invoice numbers, product codes, names, acronyms, numbers. BM25 nails exact terms but misses
synonyms. Real enterprise queries contain both ('termination clause in contract PO-4471'). Combining them improves
recall; then a reranker restores precision. In my billing project, exact identifiers like invoice and PO numbers were
exactly where vector-only search failed."

**Fusion methods**
- **Reciprocal Rank Fusion (RRF):** `RRF(d) = Σ_r 1 / (k + rank_r(d))`, k usually 60. Uses only ranks, so no need to
  normalise incompatible scores (BM25 unbounded vs cosine 0–1). Used by Azure AI Search hybrid.
- **Weighted score fusion:** normalise scores (min-max) then `α·dense + (1−α)·sparse`; needs tuning; sensitive to score distributions.

### B9. Reranking
- Retrieve top 50–100 with fast retrievers → **cross-encoder** reranker scores (query, chunk) pairs → keep top 3–10.
- Options: Azure AI Search **semantic ranker** (reranks top 50; scores 0–4), Cohere Rerank, BGE-reranker, ColBERT
  (late interaction – token-level embeddings, MaxSim; between bi- and cross-encoder), LLM-as-reranker (expensive).
- Why: better precision@k → fewer chunks in prompt → **lower cost, less noise, less "lost in the middle"**.

### B10. Query transformations
| Technique | Idea | When |
|---|---|---|
| Query rewriting | LLM rewrites a conversational/vague query into a standalone search query | Chatbots with history ("what about its price?") |
| **HyDE** | Generate a hypothetical answer, embed it, search with it | Short/abstract queries vs long docs (query–doc asymmetry) |
| Multi-query | Generate N paraphrases, retrieve for each, union | Ambiguous queries; improves recall |
| **RAG-Fusion** | Multi-query + RRF across result lists | |
| Step-back prompting | Ask a more general question first ("what are the principles of X?") | Reasoning questions |
| Decomposition / sub-questions | Split multi-hop questions into sub-queries | "Compare A's and B's refund policy" |
| Routing | Classify query → choose index/tool/no-retrieval | Multiple sources |
| Self-query / metadata extraction | LLM extracts filters ("2024", "client X") from the question | Structured metadata |
**HyDE risks:** the hypothetical doc can drift/hallucinate a wrong direction → it's used only for *retrieval*, never shown
as the answer; costs an extra LLM call; can be combined with the original query embedding.

### B11. Context assembly & generation
- Order chunks by relevance; put the best at **start and end** (**"Lost in the Middle"** – LLMs use information at the
  beginning/end of long contexts better than the middle).
- Deduplicate, compress (LLMLingua, extractive compression), respect token budget.
- Prompt: system role + rules ("answer only from context; cite [doc, page]; if missing say you don't know") + context in
  delimiters + question.
- Citations: ask for chunk IDs, validate that cited IDs exist.

### B12. Semantic caching
- Cache answers keyed by **query embedding**; return cached answer if similarity ≥ threshold.
- Layers: exact-match cache (hash) → semantic cache → (provider-side) prompt cache.
- Tools: Redis (vector search), GPTCache, Azure APIM `azure-openai-semantic-cache-lookup/store` policies.
- Risks: false hits (negation, numbers, entities differ), stale data, personalised answers leaking between users
  (scope cache per user/tenant), wrong answer cached forever. Mitigate: high threshold (0.95+), TTL, invalidation on data
  change, cache only non-personalised answers, include filters/params in key, evaluate cache precision.

---

## PART C – Types of RAG (expect "what are the types of RAG?")

| Type | What it is | When to use |
|---|---|---|
| **Naive RAG** | Chunk → embed → top-k → stuff into prompt | Prototypes |
| **Advanced RAG** | Adds pre-retrieval (query rewrite, HyDE), better indexing (hybrid, metadata), post-retrieval (rerank, compress) | Production default |
| **Modular RAG** | Pipeline as swappable modules (router, retrievers, rerankers, memory), possibly loops | Complex platforms |
| **Hybrid RAG** | Dense + sparse (+ sometimes knowledge graph) retrieval fused | Enterprise docs with IDs and jargon |
| **Agentic RAG** | An agent decides *whether*, *where* and *how many times* to retrieve, using tools (search, SQL, APIs), iterates until it has enough | Multi-hop, multi-source questions |
| **Corrective RAG (CRAG)** | A grader evaluates retrieved docs; if poor → rewrite query / web search / fallback | When retrieval quality varies |
| **Self-RAG** | Model is trained/prompted to decide when to retrieve and to critique its own output with reflection tokens (relevant? supported? useful?) | Research; prompt-based variants in practice |
| **Adaptive RAG** | Route by query complexity: no retrieval / single-step / multi-step | Cost optimisation |
| **GraphRAG** | Build a knowledge graph (entities + relations) from docs; community summaries; retrieve via graph traversal (local) or community summaries (global) | "Global" questions across a corpus ("main themes?"), multi-hop relations |
| **Multimodal RAG** | Retrieve across text, tables, images (captions or multimodal embeddings like CLIP / vision embeddings), audio | Scanned docs, diagrams, product images |
| **Speculative RAG** | Small model drafts multiple answers from subsets; big model verifies | Latency |
| **Long-context / "RAG-less"** | Put the whole doc in a 200k–1M context window | Small corpora; costly at scale |
| **Conversational RAG** | Adds chat history → query condensation | Chatbots |
| **SQL / structured RAG (Text-to-SQL)** | LLM generates SQL over structured data | Numbers, aggregates |

### C1. Long context vs RAG (trap question)
Long context: simpler, no retrieval misses, but cost scales with tokens per request, higher latency, "lost in the
middle", no access control per chunk, limit still exists. RAG: cheap per query, scalable to millions of docs, citations,
permissions. **Best: combine** – RAG to select, long context to include whole relevant sections; prompt caching for
repeated documents.

### C2. Multimodal RAG approaches
1. **Text-ify everything:** OCR + captions for images/charts (vision LLM) → text embeddings. Simple, works with any index.
2. **Multimodal embeddings** (CLIP-like / Azure AI Vision multimodal embeddings): images and text in the same vector space.
3. **Page-image retrieval** (ColPali-style: embed page screenshots directly) → send page images to a vision LLM.
Trade-offs: (1) is cheapest and most debuggable; (2)/(3) keep visual information (charts, layouts) but cost more.

---

## PART D – RAG failure modes & debugging (senior-level question)

| Symptom | Likely cause | Fix |
|---|---|---|
| Right answer exists but not retrieved | Bad chunking, vocabulary mismatch, embedding model weak on domain | Hybrid, query rewrite, better chunking, domain embedding/fine-tuned embedding, contextual retrieval |
| Retrieved but answer wrong | Too many noisy chunks, lost in the middle, conflicting docs | Rerank, fewer chunks, order, dedupe, version metadata |
| Hallucinated facts | Weak grounding instructions, missing context | "Answer only from context", groundedness check, refusal path |
| Incomplete answers | Info spread across chunks | Parent-child, larger k, multi-query, decomposition |
| Stale answers | Index not refreshed, cache stale | Incremental indexing, TTL, freshness metadata |
| Wrong tenant data | Missing filter | Mandatory security filter at retrieval, tests |
| Slow | Too many chunks, big model, no cache | Cache, smaller model for routing, streaming, fewer tokens |
**Debug method:** separate retrieval from generation. First check retrieval metrics (recall@k / context recall). If the
right chunk isn't retrieved, no prompt will fix it. If retrieved but answer wrong → generation problem (faithfulness).

---

## PART E – Production RAG checklist
- Incremental indexing (change detection, deletes!), index versioning + alias swap, embedding model versioning
- Security trimming, PII handling in index and logs
- Eval set + CI regression gate; online monitoring (thumbs, groundedness sampling)
- Cost controls: caching, top-k tuning, model routing, token budgets
- Latency: streaming, parallel retrieval, async I/O, warm connections
- Observability: trace each step (retrieve, rerank, generate) with latency and tokens
- Fallbacks: if retrieval returns nothing → graceful "I don't know" or human hand-off
