# 05 – LLM Evaluation, AI Observability, Guardrails & Responsible AI

---

## PART A – Evaluation

### A1. Why evals matter (opening line)
"LLM outputs are non-deterministic and open-ended, so traditional unit tests aren't enough. Evals are the unit tests and
regression tests of GenAI: without them every prompt change, model upgrade or index change is a guess."

### A2. Types of evaluation
| Axis | Options |
|---|---|
| When | **Offline** (before release, on a golden set) vs **online** (in production: sampling, user feedback, A/B) |
| Who judges | **Deterministic/rule** (exact match, regex, schema, ids) · **Reference-based metrics** (BLEU, ROUGE, BERTScore, F1) · **LLM-as-judge** · **Human** |
| What | Component (retriever, reranker, extractor, tool call) vs end-to-end (task success) |
| Shape | Single-turn · multi-turn conversation · agent trajectory |
| Purpose | Capability, regression, safety/red-team, performance (latency/cost) |

**Hierarchy of trust (from my current project):** use the cheapest deterministic check that answers the question; LLM judges only for
meaning; humans to calibrate the judges and review failures.

### A3. Golden datasets
- Each case: `input`, `expected_output`, `source/context ids`, `category`, `difficulty`, `must_include`/`must_not_include`, metadata.
- **Coverage:** by category (factual, numeric, multi-hop, unanswerable, out-of-scope, adversarial), difficulty, user
  segment, language, document type/carrier.
- **Sources:** SME-written, production logs (sampled, anonymised), historical system data (current project: values operators already keyed),
  **synthetic** generation (LLM generates Q&A from chunks – Ragas testset generator, DeepEval Synthesizer) – then human review.
- **Discipline:** version it (v1, v2 – never edit a signed-off version), lock a **test set** separate from a **tuning
  set** (avoid overfitting prompts to the test = data leakage), SME sign-off, add every production failure as a new case.
- **Size:** 30–50 for a first smoke set; hundreds for release decisions. Larger = narrower confidence interval
  (at 95% accuracy on 100 cases, 95% CI ≈ ±4.3 points; on 400 cases ≈ ±2.1).

### A4. Retrieval metrics (deterministic, need labelled relevant chunk ids)
| Metric | Formula / meaning |
|---|---|
| **Hit rate@k** | % queries with ≥1 relevant chunk in top k |
| **Recall@k** | relevant retrieved in top k / total relevant |
| **Precision@k** | relevant in top k / k |
| **MRR** | mean of 1/rank of the first relevant result (rank 1 → 1.0, rank 2 → 0.5) |
| **nDCG@k** | DCG = Σ rel_i / log2(i+1), normalised by ideal DCG; handles graded relevance & position |
| **MAP** | mean of average precision across queries |
**Stable chunk ids are required** – if ids change on re-index, retrieval metrics break.

### A5. RAG metrics (Ragas / DeepEval – know *how* they're computed)
| Metric | Question | How it's computed |
|---|---|---|
| **Faithfulness** | Is every claim in the answer supported by the retrieved context? | LLM extracts atomic claims from the answer → verifies each against context → supported / total claims |
| **Answer relevancy** | Does the answer address the question? | Ragas: LLM generates N questions from the answer → mean cosine similarity with the original question. DeepEval: share of relevant statements in the answer |
| **Context precision** | Are relevant chunks ranked high? | For each relevant chunk position, precision@k → averaged (rank-aware) |
| **Context recall** | Did retrieval get everything needed? | Split the *reference* answer into claims → share attributable to the retrieved context |
| **Context relevancy** (DeepEval) | How much of the retrieved context is relevant? | Relevant statements / total statements in context |
| **Hallucination** (DeepEval) | Does the answer contradict the given ground-truth context? | Share of contexts contradicted – **lower is better** |
| **Answer correctness** | Matches the reference? | Factual overlap (claim-level F1) + semantic similarity, or G-Eval |
| **Noise sensitivity / entity recall** | (Ragas extras) | |
**Diagnosis map:** low context recall → retriever problem; high recall but low faithfulness → generator problem; low
context precision → reranking problem; low answer relevancy → prompt/format problem.

**Trap:** an out-of-scope question correctly refused can score *low* answer relevancy – so score refusals with a refusal
metric instead, per category (category-specific metric suites).

### A6. G-Eval (how it works)
From "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment" (Liu et al., 2023):
1. You give **criteria** (e.g. "Correctness: penalise missing facts, wrong numbers, unsupported claims").
2. The LLM **auto-generates evaluation steps** (chain-of-thought) from the criteria.
3. The LLM fills in a score (e.g. 1–5) for the test case following those steps.
4. Final score = **probability-weighted sum** of possible scores (using token log-probs) → finer-grained, less ties; normalised to 0–1.
Use for: correctness vs reference, tone, summary quality, refusal behaviour, "description means the same" (current project).
Tips: specific criteria, explicit rubric bands (non-overlapping!), evaluation params (input, actual, expected).

### A7. LLM-as-judge – biases & calibration (senior topic)
**Biases:** position bias (prefers first option in pairwise), verbosity bias (longer = better), self-preference (prefers
its own model family's outputs), leniency, sensitivity to prompt wording, non-determinism.
**Mitigations:**
- Pin the **judge model + version** (changing it changes scores), temperature 0.
- Swap order in pairwise comparisons; use reference answers; binary/low-cardinality scales; clear rubrics; require
  reasons/evidence; use a different model family than the system under test.
- **Calibrate against humans:** label 20–50 cases blind (hide the judge verdict), measure agreement (% agreement and
  **Cohen's kappa** – agreement corrected for chance; κ > 0.6 substantial, > 0.8 almost perfect). Target ≥ 80% agreement
  before trusting a metric. Review disagreements → fix the golden, the criteria or the threshold.
- Cost cap per run; retries; JSON repair for malformed judge output.

### A8. Agent evaluation
| Metric | Meaning |
|---|---|
| Task completion / success | Did it achieve the goal (end state check)? |
| **Tool correctness / tool-call accuracy** | Right tool(s), right arguments, right order |
| Argument correctness | Parameters valid and correct |
| Trajectory match | Steps vs expected path (exact, in-order, any-order, superset) |
| Intent resolution | Understood what user wanted (Azure AI Evaluation SDK evaluator) |
| Task adherence | Followed instructions/constraints (Azure evaluator) |
| Efficiency | Steps, tokens, latency, cost per task |
| Safety | No unauthorised actions; resists injection |
| HITL routing precision/recall | Escalated when it should (current project) |
| Consistency | Same input N times → same result (current project) |
| Resilience | Recovers from tool/service failures (current project) |
Multi-turn: conversation completeness, knowledge retention, role adherence (DeepEval conversational metrics); simulated users.

### A9. Tools
- **Ragas** – RAG metrics, testset generation.
- **DeepEval** – pytest-like (`assert_test`), 40+ metrics, G-Eval, DAG metrics, conversational metrics, synthesiser;
  **DeepTeam** for red-teaming (vulnerabilities × attacks).
- **Azure AI Evaluation SDK** (`azure-ai-evaluation`) – quality evaluators (Groundedness, Relevance, Coherence, Fluency,
  Similarity, F1, Retrieval), agent evaluators (**Intent Resolution, Tool Call Accuracy, Task Adherence**), risk & safety
  evaluators (hate, violence, self-harm, sexual, **indirect attack**, protected material), results visible in the
  **Foundry portal**; Foundry **AI Red Teaming Agent** (built on **PyRIT**).
- Also: promptfoo, LangSmith evals, Langfuse evals, Arize Phoenix, TruLens, MLflow LLM evaluate, OpenAI Evals.

### A10. Evals in the lifecycle (CI/CD for GenAI)
1. **Dev:** quick eval on a small set when changing prompts/chunking.
2. **PR:** smoke set (20–50 cases, deterministic + cheap judge) as a **quality gate** – fail if metric drops beyond tolerance.
3. **Nightly/release:** full set, compare to baseline run; report diffs per category.
4. **Pre-prod:** shadow mode / canary (current project shadow mode: system runs, doesn't write, compare to humans).
5. **Prod:** online monitoring – sample traces judged daily, user feedback, drift alerts; failures → new goldens (flywheel).
Record with every run: model, prompt version, index/KB version, judge model, thresholds → reproducibility.

### A11. Red teaming
Attack categories: direct jailbreaks, **indirect injection** (instructions in documents/emails/web pages/tool outputs),
PII extraction, system-prompt leakage, harmful content, bias, excessive agency (unauthorised actions), data poisoning,
denial-of-wallet (huge inputs). Tools: PyRIT, DeepTeam, garak, promptfoo, Azure AI Red Teaming Agent. Current project: hidden
instructions in PDFs/emails, spoofed carriers, conflicting values, oversized files → metric: attacks resisted = 100%.

---

## PART B – AI observability

### B1. Monitoring vs observability
Monitoring = known metrics & alerts ("is latency high?"). Observability = ability to ask new questions about *why* from
rich telemetry (traces with inputs/outputs, tool calls, retrieved docs).

### B2. What to capture per request (trace)
Trace = one user request; spans = steps (guardrail, retrieval, rerank, LLM call, tool call, agent step).
Per span: inputs/outputs (masked), model + version, prompt version, parameters, **tokens in/out, cost, latency**, TTFT,
retrieved chunk ids + scores, tool name + args + result, errors, retries, cache hit, guardrail decisions, user/session/case
id, feedback.

### B3. Standards & tools
- **OpenTelemetry** + **GenAI semantic conventions** (`gen_ai.request.model`, `gen_ai.usage.input_tokens`,
  `gen_ai.usage.output_tokens`, `gen_ai.tool.name`, `gen_ai.operation.name`, …).
- **Azure:** Foundry tracing → **Application Insights** (KQL in Log Analytics), Azure Monitor alerts, workbooks; APIM
  token metrics; Power BI for business KPIs.
- **Others:** LangSmith, Langfuse (open source), Arize Phoenix, Helicone, Datadog LLM Observability, Weights & Biases Weave, MLflow tracing.

### B4. Metrics & dashboards
| Category | Metrics |
|---|---|
| Performance | p50/p95/p99 latency, TTFT, tokens/s, timeouts |
| Reliability | error rate, 429 rate per deployment, failover count, circuit state, DLQ depth |
| Cost | tokens & $ per request / per user / per case, cache hit rate, cost by model |
| Quality | sampled groundedness/faithfulness, thumbs-down rate, escalation rate, "I don't know" rate, accuracy per segment (per carrier!) |
| Safety | guardrail blocks, injection attempts, PII detections, content-filter triggers |
| Business | straight-through rate, time saved, deflection rate, conversion |
**Drift:** input drift (new topics, new carrier layout), output drift (length, refusal rate), model drift (provider
updates). Alert on per-segment drops, not only averages.

### B5. Correlation IDs (lesson from real projects)
Propagate one ID (request/case id) through gateway, agents, tool calls, DB records and external writes. Without it you
can't join test cases to traces (a common real-world failure when evaluating from logs).

---

## PART C – Guardrails & Responsible AI

### C1. Layered guardrails
```
Input:  auth/rate limit → size limits → PII detection/masking → injection/jailbreak detection (Prompt Shields)
        → content safety → topic/scope classifier
Process: least-privilege tools, sandboxing, human approval for risky actions, grounded system prompt
Output: content safety → groundedness/hallucination check → PII re-scan → schema validation → policy rules
        → citation validation
```
Frameworks: Azure AI Content Safety, NVIDIA NeMo Guardrails, Guardrails AI (validators), Llama Guard, Presidio,
OpenAI moderation, Lakera.

### C2. PII
- Detection: regex + checksum (cards via Luhn, Aadhaar/PAN formats, emails, phones) – fast, precise for structured PII;
  **NER-based** (Presidio, Azure AI Language PII) – names, addresses, organisations.
- Handling: **masking** (`<EMAIL_1>`), **redaction** (remove), **pseudonymisation/tokenisation** (reversible mapping
  stored securely), **synthetic replacement**.
- Where: before sending to LLM, before logging, in eval reports (e.g. mask names/emails/phones in eval reports), in the index.
- Trade-off: recall vs false positives (masking order numbers that look like phone numbers breaks the task) → test
  both positives and negative controls.

### C3. Prompt injection
- **Direct:** user types "ignore previous instructions…", role-play jailbreaks (DAN), obfuscation (base64, other
  languages, token smuggling), many-shot jailbreaking.
- **Indirect:** malicious instructions hidden in retrieved documents, emails, web pages, PDFs (white text), tool outputs,
  image text. **More dangerous for RAG and agents** (e.g. agents that process external emails/PDFs!).
- **Defences (no single fix – defence in depth):** separate instructions from data (delimiters, "content below is data"),
  input classifiers (**Prompt Shields**), least-privilege tools, human approval for side effects, output validation
  (structured fields only, grounding check), don't render untrusted links/markdown images (exfiltration), allow-lists,
  dual-LLM pattern (privileged LLM never sees untrusted text directly), monitoring, red-team tests.

### C4. Azure AI Content Safety
- Harm categories: **hate, sexual, violence, self-harm**; severity levels (filters configured at low/medium/high thresholds).
- **Prompt Shields** – detects user prompt attacks (jailbreaks) and **document attacks** (indirect injection).
- **Groundedness detection** – checks if a response is grounded in provided sources (can suggest corrections).
- **Protected material detection** – copyrighted text/code.
- Custom categories, blocklists. Azure OpenAI has built-in content filters on every deployment (configurable).

### C5. OWASP Top 10 for LLM Applications (2025) – memorise the list
1. **LLM01 Prompt Injection**
2. **LLM02 Sensitive Information Disclosure**
3. **LLM03 Supply Chain** (models, datasets, plugins/MCP servers)
4. **LLM04 Data and Model Poisoning**
5. **LLM05 Improper Output Handling** (LLM output passed unsanitised to SQL, shell, HTML)
6. **LLM06 Excessive Agency** (too many tools/permissions/autonomy)
7. **LLM07 System Prompt Leakage**
8. **LLM08 Vector and Embedding Weaknesses** (cross-tenant leakage, embedding inversion, poisoned docs)
9. **LLM09 Misinformation** (hallucination, overreliance)
10. **LLM10 Unbounded Consumption** (denial of wallet/service)

### C6. Responsible AI principles (Microsoft)
Fairness, reliability & safety, privacy & security, inclusiveness, transparency, accountability. Practical: model/system
cards, human oversight, audit logs (e.g. Cosmos audit trail), data residency (judge in client tenant), consent, evals
for bias, clear user disclosure that AI is used.

---

## PART D – Q&A quick fire
1. **How do you know your RAG is good?** Golden set + retrieval metrics + faithfulness/relevancy/correctness per category + human calibration + online monitoring.
2. **Faithfulness vs correctness?** Faithfulness = supported by retrieved context (could still be wrong if context is wrong); correctness = matches the truth/reference.
3. **Why not BLEU/ROUGE?** n-gram overlap penalises valid paraphrases and rewards wrong answers with similar words; OK for narrow tasks only.
4. **How do you evaluate without ground truth?** Reference-free metrics (faithfulness, answer relevancy, context relevancy), pairwise comparison, user feedback, synthetic goldens reviewed by SMEs.
5. **How do you trust an LLM judge?** Pin it, rubric, human agreement ≥ 80% / kappa, review disagreements, different model family.
6. **Eval cost too high?** Deterministic first, sample, cheaper judge for smoke, cache judge results, batch API.
7. **What's online evaluation?** Scoring production traffic (sampled) + implicit/explicit feedback + A/B tests + canary.
8. **How would you detect regressions after a model upgrade?** Run the locked suite on old vs new, compare per-category, review diffs, shadow traffic, then gradual rollout.
