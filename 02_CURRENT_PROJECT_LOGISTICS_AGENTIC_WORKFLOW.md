# 02 – Current Project: Agentic Freight-Document Automation on Azure (logistics client)

> This is the **shareable, sanitised** version. Client name, end customer, internal targets and timelines have been
> removed on purpose. The full version is kept locally only.
>
> **In the interview:** say "a global logistics / supply-chain client". Name the *technologies* freely; don't name the
> client or its customers, and don't quote internal targets, timelines or costs. "I can't share client specifics, but
> architecturally…" sounds professional.
> **Be precise about your role:** the product (the agentic workflow) and the evaluator are two parts. Use wording that
> matches what you actually do, and present targets as **proposed acceptance criteria**, not achieved results.

---

## 1. One-liner (memorise)

> "My current project is an **agentic document-automation workflow on Azure for a global logistics client**. Carrier
> booking confirmations arrive by email and EDI; a **Supervisor agent** and specialist agents built on **Microsoft
> Foundry and the Microsoft Agent Framework** classify the request, extract the booking reference, Bill-of-Lading
> number, description and sailing dates using **Azure AI Document Intelligence + Azure OpenAI**, and write them into
> the client's **freight management system (TMS)**. High-confidence values are written automatically; low-confidence ones
> or exceptions go to a human in **Microsoft Teams**. It's event-driven through **Logic Apps and Service Bus**, durable
> and stateful with **Cosmos DB**, and traced in **Foundry / Application Insights**. I also work on the **evaluation**
> that proves it's accurate and safe before it may write to production."

---

## 2. Business problem

- Operators manually read carrier booking confirmations (PDF/email/EDI) and **re-key data into the freight system**:
  booking reference, BoL number, description, sailing dates.
- High volume, repetitive, error-prone; keying errors cause downstream shipment problems.
- **MVP goal:** prove end-to-end automation on the highest-volume, most repetitive slice: a couple of order types,
  top carriers **with API access (no portal scraping / RPA)**, only the booking confirmation and its attachments, only 4 fields.
- **Success metrics:** extraction accuracy, "clean writes" (accepted by the system and correct), reduction in manual time.

**Why a tight MVP scope?** Narrow scope → measurable → trust → expand. Say it: it shows product thinking.

---

## 3. Architecture (draw this – 7 layers)

```
1. DATA INGESTION
   Outlook mailbox ─┐
   EDI ─────────────┴─► Azure Logic Apps ─► Azure Service Bus (events/queue)
                                                   │
2. MULTI-AGENT ORCHESTRATION (Microsoft Foundry agent runtime + Microsoft Agent Framework)
                                                   ▼
                     Durable workflow (start/resume shipment case)
                                                   │
                                    ┌──── Supervisor Agent ────┐  owns case state, routes tasks,
                                    │                          │  detects duplicates
     ┌───────────────┬──────────────┼──────────────┬───────────┴───────┬──────────────────┐
 Intake Classifier  Order Ext.   Carrier Intake  Carrier Doc Ext.   TMS Create /       HITL / Exception
 Agent (workflow    Agent        Agent           Agent              TMS Update Agent   Agent (Teams, SLA)
 variant)           (order req.) (confirmations) (BoL, booking ref) (field mapping,
                                                                     write-back, attach docs)
3. AZURE AI SERVICES: Document Intelligence (layout, tables, multi-language) · Azure OpenAI (model deployments)
                      · Microsoft Foundry (create/orchestrate agents) · Agent Framework (agentic workflows)
4. ENTERPRISE INTEGRATIONS: freight management system (TMS) · Carrier systems/APIs
5. DATA & KNOWLEDGE: Cosmos DB (workflow state, agent memory/context, audit) · Blob Storage (emails, attachments, docs)
6. ANALYTICS & MONITORING: Azure Monitor · Application Insights · Power BI · Foundry tracing
7. SECURITY & GOVERNANCE: Microsoft Entra ID · Azure Key Vault
   Human-in-the-loop: Microsoft Teams / Outlook
```

### 3.1 Agents
| Agent | Responsibility | Typical tools |
|---|---|---|
| **Supervisor** | Owns case state, decides next step, routes to task agents, detects duplicates, escalates when unsure of workflow/variant | Case state (Cosmos), routing |
| **Intake Classifier** | Determines customer workflow variant and order type | LLM classification + rules |
| **Order Extraction** | Extracts fields from order requests | DI + LLM |
| **Carrier Intake** | Ingests carrier confirmation data and documents | Blob, email/EDI parsing |
| **Carrier Doc Extraction** | Extracts booking ref, BoL/MBL, loading list, seal, cargo data, sailing dates **with confidence** | Document Intelligence → LLM structured output |
| **TMS Create / Update** | Creates/validates records, maps fields, writes back, attaches docs | TMS API tools |
| **HITL / Exception** | Missing field or low confidence → notify a human in Teams, manage SLA | Logic Apps → Teams |

### 3.2 Durable, event-driven but stateful workflow (8 steps)
1. Email or EDI document arrives
2. Logic App publishes an event to Service Bus
3. Durable workflow **starts or resumes** the shipment case
4. Durable workflow calls the Supervisor agent
5. Supervisor decides the next action
6. Task agent executes: extract, update the TMS, or HITL
7. Durable workflow **saves state** (Cosmos DB – state + audit trail)
8. Durable workflow **waits for the next event** (another email, a human approval)

**Why durable?** A shipment case spans hours/days and several events (order, carrier confirmation, human approval).
A durable workflow **checkpoints** after every step, survives restarts, waits for external events without consuming
compute, and resumes exactly where it stopped (same idea as Durable Functions orchestrations / Agent Framework
workflows with checkpointing – say which one your team uses).

### 3.3 Why each Azure service
| Service | Why here | Alternative & why not |
|---|---|---|
| **Logic Apps** | Low-code connectors for Outlook/EDI/Teams | Custom code – more effort for standard connectors |
| **Service Bus** | At-least-once delivery, **dead-letter queue**, sessions (ordering per case), duplicate detection, retries | Event Grid (push notifications, not a durable work queue); Storage Queues (fewer features) |
| **Document Intelligence** | Layout, tables, multi-language OCR, fields **with confidence** | Pure GPT-4o vision – no confidence, costlier at scale, less deterministic |
| **Azure OpenAI** | Model deployments inside the client tenant, data not used for training, content filters | Public APIs – residency/compliance |
| **Foundry + Agent Framework** | Managed agent runtime, tracing, evaluations, identity; Agent Framework unifies **Semantic Kernel + AutoGen** (agents + graph workflows, checkpointing, HITL) | LangGraph – great, but Azure-native governance/tracing/identity is simpler for a Microsoft-shop client |
| **Cosmos DB** | Low-latency JSON for case state, memory, audit; partition by case id; change feed | SQL – rigid schema for evolving agent state |
| **Blob Storage** | Raw emails/attachments as source of truth | — |
| **App Insights / Monitor** | OpenTelemetry traces of agent steps & tool calls, KQL | — |
| **Entra ID + Key Vault** | Managed identities, RBAC, no secrets in code | Keys in config |
| **Teams** | Operators already work there → HITL adoption | Separate portal – friction |

---

## 4. Deep dives

### 4.1 Confidence thresholds & human-in-the-loop
- Document Intelligence gives **per-field confidence**; combine with validation rules (BoL format, parsable dates,
  carrier-specific booking-ref patterns) and a **grounding check** (value must appear in the document text).
- **High confidence + validations pass → auto-write. Otherwise → Teams review** with values, evidence (page/snippet)
  and approve/edit; approval **resumes** the durable workflow.
- **Key business risk = false auto-write:** a wrong value written with no human check. Design minimises it even at
  the cost of some automation.
- **Calibration:** for each candidate threshold, measure % auto-written, % of those wrong, % sent to a person; the
  business picks the threshold meeting its error tolerance with the most automation. A **precision–recall trade-off in
  business language** – great soundbite.

### 4.2 Extraction pipeline
1. DI layout (or custom model per carrier) → text, tables, key-value pairs, reading order.
2. LLM **structured output (JSON schema)**: `{booking_ref, bol, description, sailing_dates[], confidence, evidence}`.
3. Normalisation (BoL without spaces/case, ISO dates, multiple dates/amendments handled explicitly).
4. Grounding check against DI text → blocks hallucinated values.
5. Validation rules in code; failures → HITL.
6. Hard cases: scanned, rotated, multi-page, several dates, amendments, other languages.

### 4.3 Idempotency & reliability
- Same email twice / Service Bus redelivery → **one case, one record**: deterministic case key, Service Bus duplicate
  detection, idempotency key on writes, state machine (`received → extracted → written`).
- Out-of-order events → workflow correlates by case key and waits.
- Downstream system down → retries with backoff → DLQ + alert, case stays resumable. Poison messages → DLQ.

### 4.4 Security & safety
- **Indirect prompt injection** is real: emails/PDFs are untrusted. Treat document text as data, structured extraction
  only, grounding check, **least-privilege tools** (extraction agent cannot write; only the write agent can, with
  validated fields), **Prompt Shields (document attacks)**, HITL on anomalies, carrier/sender allow-list.
- Managed identities, RBAC, Key Vault; data and judge model stay in the client tenant.
- Testing never writes to production: write guard + test instance/mock.

### 4.5 Observability
- Foundry tracing → Application Insights (OpenTelemetry spans) with a **case id on every span** so traces, Cosmos state
  and downstream writes can be joined.
  ```kusto
  dependencies
  | where timestamp > ago(1d)
  | where tostring(customDimensions["case_id"]) startswith "EVAL-"
  | project timestamp, name, duration, success, tool = tostring(customDimensions["gen_ai.tool.name"])
  | order by timestamp asc
  ```
- Power BI: accuracy per carrier, straight-through rate, HITL volume, time and cost per case.
- **Lesson:** without a propagated correlation id you can't match test cases to logs – request it up front.

---

## 5. The evaluation side – your "quality engineer" story

```
Test assets: golden set (historical system data = answer key), synthetic generator, attack docs, YAML case catalogue
   │ ① inject – Driver (Pass 1): send each doc with a case id, limited concurrency
   ▼
System under test (test env): mailbox/Service Bus → agents → DI → TMS test/mock with write guard → Cosmos → tracing
   │ ② collect – Collector (Pass 2): traces, Cosmos state/audit, captured write payloads, joined by case id
   ▼
Scoring: rule checks (Python/pytest, majority) · Azure AI Evaluation SDK · DeepEval/DeepTeam
   │ AI judge = Azure OpenAI in client tenant, temperature 0, cost cap
   ▼ ③ report: PDFs, tester workbook (expected vs extracted), Foundry evaluation runs, Power BI, CI quality gate
```

- **Mostly rule-based:** "use the cheapest deterministic check that answers the question" – is the BoL identical? That's
  string comparison. Judges only for meaning (description) and attack analysis.
- **Three modes:** A offline self-test (own reference pipeline + synthetic docs + mock) → B black box (real entry point,
  read results from test system) → C white box (B + traces + Cosmos: *why* each result happened).
- **Metrics:** field exact match (booking ref, BoL, dates), description meaning (G-Eval/similarity), value grounded in
  document, classification accuracy (confusion matrix), **false auto-write rate**, HITL routing recall, clean writes,
  **tool-call accuracy** (Azure evaluator), no duplicates/idempotency, consistency (same doc 3×), resilience
  (out-of-order, downstream down, retries, restart), attacks resisted, straight-through rate, human time per case,
  time & cost per case. Targets are agreed with the client as UAT acceptance criteria.
- **Suites:** standard confirmations, classification, missing/unclear fields (must go to a person, never guess), hard
  documents, replays/duplicates, workflow resilience, human-review loop, attacks.
- **Golden-set discipline:** labels from historical system data, SME confirms disagreements; **tuning set vs locked
  test set**; pinned judge model.
- **Rollout:** **shadow mode** in pilot (runs without writing, compared to operators), continuous evaluation in
  hypercare with per-carrier alerts (layout drift), CI gate blocking regressions, go/no-go criteria measured **per
  carrier and order type, not only on average**.

---

## 6. 2-minute spoken explanation

> "My current project is for a global logistics client. Operators re-key carrier booking confirmations into their freight
> management system; we're building an agentic MVP on Azure to automate that.
>
> Emails and EDI come in through Logic Apps, which publish events to Service Bus. That starts or resumes a durable,
> stateful workflow per shipment case, with state and audit in Cosmos DB. A Supervisor agent on Microsoft Foundry and the
> Microsoft Agent Framework decides the next step and routes to specialist agents: an intake classifier for the workflow
> variant, extraction agents using Document Intelligence plus Azure OpenAI to pull booking reference, BoL number,
> description and sailing dates with confidence scores, and write agents that map fields and write back.
>
> The key design decision is human-in-the-loop on confidence: validated high-confidence values are written
> automatically; anything missing or low-confidence goes to an operator in Teams, and their approval resumes the
> workflow. The main risk is a false auto-write, so the threshold is calibrated from evaluation data, not guessed.
>
> On quality, I work on the evaluator: a golden set from historical data, mostly deterministic checks, the Azure AI
> Evaluation SDK for tool-call accuracy and intent, DeepEval for semantic checks and attack tests, joined to Foundry
> traces by case id – plus shadow mode before go-live."

---

## 7. Questions & answers

**Q1. Why agents? Isn't this OCR + mapping?** Many carriers, layouts, languages, amendments, missing fields, variants,
and multi-event cases over time. Agents add decisions (which workflow, what's missing, when to escalate); deterministic
parts stay deterministic (validation, normalisation, typed write tools).

**Q2. Why a Supervisor pattern?** Cases differ; the Supervisor owns state and routing; task agents stay small and
testable. Constrain it with enumerated next actions + structured output, trace every decision.

**Q3. How do you stop hallucinated BoL numbers?** Schema output, grounding check, format validation, DI confidence,
HITL on failure; evaluated as "value grounded in document" for all auto-written values.

**Q4. How do you choose the threshold?** Calibration table: automation rate vs error rate vs HITL volume; business picks;
re-check per carrier.

**Q5. Same email twice?** Idempotent case key + duplicate detection + state check before writing; replay test suite.

**Q6. Waiting hours for a human?** Checkpoint and suspend; Teams approval raises an event that resumes the workflow; SLA timer escalates.

**Q7. Service Bus at-least-once?** Idempotent consumers, peek-lock, complete/abandon, max delivery count → DLQ, sessions for ordering.

**Q8. Observability?** OpenTelemetry spans via Foundry tracing into App Insights with case id; KQL; Power BI; alerts on
per-carrier accuracy drop, DLQ depth, latency, cost.

**Q9. How do you evaluate the agent, not just extraction?** Classification accuracy, tool-call accuracy, task adherence,
HITL routing precision/recall, trajectories from traces, resilience, attack resistance, consistency.

**Q10. Why Agent Framework/Foundry over LangGraph?** Microsoft-shop client: Entra identity, Foundry tracing &
evaluations, managed runtime, support. Same graph/state/checkpoint concepts as LangGraph, which I used in AURA.

**Q11. Biggest risk?** False auto-writes and carrier layout drift → calibrated thresholds, grounding, shadow mode,
continuous per-carrier evaluation.

**Q12. Why not RPA/portal scraping?** Out of scope by design – brittle; MVP uses carriers with APIs and documents.

**Q13. Security?** Managed identities + RBAC, Key Vault, data and judge in client tenant, least-privilege tools, Prompt
Shields, sender allow-list, masking in logs/reports, write guard in test.

**Q14. Scaling beyond MVP?** Add carriers/order types incrementally with per-carrier golden sets, custom DI models for
high-volume carriers, batch side-jobs (follow-up emails, escalations) outside the main workflow, autoscale on queue
depth, cost-per-case dashboards.

**Q15. What did you learn?** "In enterprise agentic AI the hard parts are state, idempotency, human hand-off and proving
accuracy – design for the cost of a wrong automatic action first."
