# 10 – Deep Algorithms Solutions: Company-Specific Prep (AI Engineer)

Source: the company's LinkedIn "About" (their website blocked automated reading, so open **deepalgorithms.io** yourself
the day before and note product names/clients/blog topics). Nothing below claims facts about them beyond that profile;
items marked **(confirm)** are things to ask, not assume.

---

## 1. Who they are (30-second recall)
- **AI-native Identity Security company**, Hyderabad, founded 2017, 11–50 people, backed by **Unicorn India Ventures**.
- Secure **Human Identities (HI), Non-Human Identities (NHI) and Agentic AI** through *continuous identity intelligence,
  governance and risk management*. Thesis: **"identity is the primary security perimeter."**
- Products:
  - **Agentic AI Security** – continuous identity validation, policy enforcement and lifecycle governance for AI agents.
  - **adapID AI** – **Continuous Identity Risk Management (CIRM)**: identity intelligence, adaptive trust, behavioural
    analytics, continuous authentication.
- Focus areas: HI security, NHI security, Agentic AI security & governance, CIRM, identity intelligence & behavioural
  analytics, **ITDR**, AI-powered identity fraud prevention, **DPDP compliance & privacy**.
- Specialties: AI-based adaptive authentication, **behavioural biometrics** for real-time fraud detection, real-time
  **bot attack prevention (anti-DoS)**, **I4C automation**.

**Why this matters for you:** a small startup → you'll own things end to end (data → model → API → deployment → eval).
Show **breadth + ownership + security mindset**.

---

## 2. Identity security basics you MUST know (they will test domain fit)

### 2.1 Core vocabulary
| Term | Meaning (one line) |
|---|---|
| **Identity** | A digital representation of a user, device, service or agent that can be authenticated and given access |
| **Authentication (AuthN)** | Proving who you are (password, OTP, biometrics, passkeys) |
| **Authorization (AuthZ)** | What you're allowed to do (RBAC, ABAC, policies) |
| **IAM** | Identity & Access Management – the overall discipline/tools |
| **MFA** | Two+ factors: know (password), have (phone/token), are (biometric) |
| **SSO** | One login for many apps (via SAML / OIDC) |
| **OAuth 2.0 / 2.1** | Delegated **authorization** – access tokens with scopes ("this app may read my calendar") |
| **OIDC** | Identity layer on top of OAuth – **ID token** (JWT) says who the user is |
| **SAML** | XML-based SSO, common in enterprises |
| **JWT** | Signed token (header.payload.signature) with claims; verify signature, issuer, audience, expiry |
| **RBAC / ABAC / PBAC** | Role-based / attribute-based / policy-based access (OPA, Cedar policies) |
| **Zero Trust** | "Never trust, always verify" – every request evaluated on identity, device, context; least privilege; assume breach |
| **IGA** | Identity Governance & Administration – joiner/mover/leaver lifecycle, access reviews/certifications, separation of duties |
| **PAM** | Privileged Access Management – vaulting admin creds, just-in-time elevation, session recording |
| **CIEM** | Cloud Infrastructure Entitlement Management – over-permissioned cloud roles |
| **ITDR** | Identity Threat Detection & Response – detect/respond to identity attacks (stolen creds, token theft, privilege escalation) |
| **UEBA** | User & Entity Behaviour Analytics – baseline normal behaviour, flag anomalies |
| **Adaptive / risk-based authentication** | Authentication strength adapts to risk (new device + new country → step-up MFA; normal → frictionless) |
| **Continuous authentication** | Keep verifying *during* the session (behaviour, device, context), not only at login |
| **CIRM** | Continuous Identity Risk Management – continuously score and reduce risk of every identity (their adapID positioning) |

### 2.2 Human identity attacks (know 6+)
Credential stuffing, password spraying, phishing/AiTM (adversary-in-the-middle stealing session cookies), **MFA fatigue /
push bombing**, SIM swap, session hijacking/token theft, account takeover (ATO), insider misuse, social engineering of
help-desk, deepfake voice/video for identity verification, synthetic identities, mule accounts (financial fraud).

### 2.3 Non-Human Identities (NHI)
- **What:** service accounts, API keys, OAuth apps/tokens, certificates, SSH keys, secrets, cloud workload identities
  (managed identities, IAM roles), bots/RPA, CI/CD tokens – and now **AI agents**.
- **Why a big problem:** they **far outnumber humans** in modern enterprises, often over-privileged, never rotated,
  hard-coded in code/config, no owner when the creator leaves (**orphaned**), no MFA, used from anywhere.
- **Controls:** discovery/inventory, ownership assignment, least privilege, **short-lived credentials**, rotation,
  secret scanning (in Git, CI logs), vaults (Key Vault/HashiCorp Vault), workload identity federation (OIDC instead of
  static keys – exactly what you used in GitHub Actions → Azure), behavioural baselines per NHI, decommissioning.
- **Your link:** "In my projects I replaced keys with **managed identities** and **OIDC federated credentials**, kept
  secrets in **Key Vault**, and Semgrep scanned for hard-coded secrets – those are NHI hygiene controls."

### 2.4 Agentic AI identity & security (their newest product line – prepare deeply)
**Problem:** AI agents act autonomously, call tools/APIs, often **on behalf of a user**, chain across systems (MCP, A2A).
Traditional IAM assumes either a human or a static service account – agents are neither.
**Key questions an agent-identity platform answers:**
1. **Who/what is this agent?** – unique identity per agent (registry; Microsoft Entra Agent ID is an example of the
   industry direction), owner, purpose, model, version.
2. **On whose behalf is it acting?** – **delegation**: user → agent with scoped, short-lived tokens (OAuth
   on-behalf-of / token exchange RFC 8693), so the agent never has more rights than the user and the task.
3. **What may it do right now?** – **least privilege + just-in-time access**, policy enforcement at every tool call
   (policy engine/gateway), human approval for high-risk actions.
4. **Is it behaving normally?** – behavioural baseline per agent: tools used, call rates, data volumes, destinations;
   anomaly detection (sudden bulk export, new tool, unusual hours) → **continuous validation**.
5. **Can we stop it?** – kill switch, token revocation, quarantine.
6. **Can we prove what happened?** – full audit trail linking user → agent → tool call → resource.
7. **Lifecycle governance** – onboarding/approval, periodic access review, decommission orphaned agents.
**Threats:** prompt injection leading to tool misuse (confused deputy), excessive agency, credential/token leakage via
prompts or logs, agent impersonation, MCP tool poisoning/rug-pull, data exfiltration, privilege escalation through
chained agents, shadow agents (unregistered).
**Your link (strong!):** your LLM gateway = a **policy enforcement point**; your guardrails = input/output controls;
your current project = **least-privilege tools per agent, HITL for risky actions, audit trail in Cosmos DB, managed
identities, correlation IDs**; your evaluator = **red-teaming agents** with hidden instructions and measuring tool-call
correctness. Say: *"I've built the agent side; I understand exactly where identity controls must sit in an agent's loop."*

### 2.5 Behavioural biometrics & adaptive authentication (their specialty)
- **Signals:** keystroke dynamics (dwell time, flight time between keys), mouse dynamics (speed, curvature,
  acceleration), touchscreen (swipe pressure, angle, area), device handling (gyroscope/accelerometer), navigation
  patterns, typing of known fields (copy-paste vs typing), session timing.
- **Context signals:** device fingerprint, IP reputation, geolocation, **impossible travel**, velocity (logins per minute),
  time of day, network (VPN/TOR), new device.
- **Modelling:**
  - Per-user **profile** (enrolment) vs session features → similarity/anomaly score.
  - Models: one-class (Isolation Forest, One-Class SVM, autoencoders), Gaussian/statistical baselines, gradient-boosted
    trees when labelled fraud exists, **sequence models** (LSTM/Transformer) on event sequences, Siamese networks for
    "same person?" comparison, **graph ML** for linked fraud rings/mule networks.
  - **Risk score → policy:** allow / step-up (OTP, passkey) / block / review.
- **Hard problems to mention:** cold start (new users), concept drift (behaviour changes, injury, new device), class
  imbalance (fraud is rare), **false positives = customer friction**, real-time latency (tens of ms), privacy (biometric
  data is sensitive under DPDP), adversarial bots mimicking humans, explainability for analysts.
- **Metrics:** FAR (false accept rate), FRR (false reject rate), EER (equal error rate where FAR = FRR), precision/recall,
  PR-AUC, alert volume per analyst, detection latency.

### 2.6 Bot detection & anti-DoS
Rate limiting (token bucket), behavioural signals (no mouse movement, perfect timing), headless-browser fingerprints,
JS challenges, CAPTCHA (last resort), IP reputation, device attestation, ML classifiers on request patterns, WAF/CDN.
Credential-stuffing detection: many failed logins across many accounts from distributed IPs.

### 2.7 ITDR (Identity Threat Detection & Response)
Detects: anomalous logins, token replay, privilege escalation, new admin role assignments, MFA method changes, Kerberos
attacks (Kerberoasting, golden/silver ticket), OAuth consent phishing, dormant account reactivation, NHI used from new
location. Response: revoke sessions/tokens, force reset, disable account, step-up, ticket to SOC. **LLMs help** in
triage: summarise the incident timeline, explain why it's risky, suggest response steps, answer analyst questions over logs (RAG).

### 2.8 DPDP (India's Digital Personal Data Protection Act, 2023) – must know basics
- Roles: **Data Principal** (the person), **Data Fiduciary** (decides purpose/means – like GDPR controller), **Data
  Processor**, **Significant Data Fiduciary** (extra duties: DPO, audits, DPIA), **Consent Manager**, **Data Protection
  Board of India** (enforcement).
- Principles: lawful processing on **consent** (free, specific, informed, unambiguous, withdrawable) or legitimate uses;
  **purpose limitation**, data minimisation, accuracy, storage limitation, security safeguards, **breach notification**
  (to the Board and affected principals), children's data needs verifiable parental consent.
- Rights: access, correction/erasure, grievance redressal, nominate.
- Penalties: up to **₹250 crore** per instance for failing to take reasonable security safeguards.
- DPDP Rules (2025) operationalise it with phased timelines **(confirm current status before the interview)**.
- **AI implications (great to say):** PII masking before LLM calls, no personal data in training/eval sets without
  basis, retention limits on prompts/logs, data residency in-tenant, right to erasure → must delete from **vector
  indexes and caches too**, audit trails, consent-aware retrieval filters.

### 2.9 I4C
**Indian Cyber Crime Coordination Centre** under the Ministry of Home Affairs – runs the national cybercrime reporting
portal (cybercrime.gov.in) and the **1930** financial-fraud helpline. "I4C automation" in their specialties likely
means automating fraud/cybercrime reporting or fund-freeze workflows between banks/agencies **(confirm – ask them)**.
This is a strong place for **document AI + agents** (complaint intake, entity extraction, routing, case tracking –
very similar to your current logistics workflow!).

---

## 3. Map YOUR experience to THEIR needs (use these bridges in answers)

| Their need | Your evidence | Bridge sentence |
|---|---|---|
| Agentic AI security | Guardrails, prompt-injection defence, least-privilege agents, HITL, audit, red-team evals | "I've built agents and attacked them; I know where controls must sit in the loop." |
| Policy enforcement for agents | LLM gateway (central routing, circuit breaker, inline guardrails) | "A gateway is a natural policy enforcement point for every model and tool call." |
| Continuous trust / behavioural analytics | Observability, per-segment monitoring, anomaly alerts, evaluations | "Same mindset: baseline normal behaviour, detect drift, act on it." |
| NHI hygiene | Managed identity, OIDC federation, Key Vault, Semgrep secret scanning | "I've removed static secrets from pipelines and services." |
| Privacy / DPDP | PII masking, tenant-level data segregation, in-tenant judge models, masked reports | "Privacy by design in RAG: mask before the LLM, filter at retrieval, delete from index and cache." |
| Fraud / document workflows (I4C) | Doc Intelligence pipeline, confidence-based HITL, idempotent event-driven workflow | "Event-driven, auditable, human-in-the-loop automation is exactly what fraud workflows need." |
| Small startup | Hackathon finalist, end-to-end ownership, client-facing | "I'm comfortable owning a feature from data to deployment to evaluation." |

**Gap honesty:** you haven't built behavioural-biometrics models in production. Say: *"My production work is LLM/agent
systems; I have the ML foundation (anomaly detection, classification, evaluation) and I'd ramp up on the biometric
signal side quickly – here's how I'd approach it…"* then outline 2.5.

---

## 4. Likely domain questions + answers

**Q1. How would you secure an AI agent's identity?** Unique registered identity with owner; delegated, scoped,
short-lived tokens (on-behalf-of/token exchange); policy check at every tool call; JIT elevation with approval for risky
actions; behaviour baseline + anomaly detection; full audit chain user→agent→tool→resource; kill switch; lifecycle reviews.

**Q2. Difference between human and non-human identity security?** Humans: MFA, behaviour biometrics, phishing.
NHIs: no MFA, huge volume, static secrets, ownership gaps → discovery, rotation, least privilege, short-lived creds,
behaviour baselines. Agents: NHI that *reasons* and acts on behalf of humans → delegation + intent + dynamic risk.

**Q3. Design a system to detect a compromised service account.** Inventory + owner; baseline features (source IPs,
APIs called, call volume, time patterns, resources touched); streaming events → feature store → anomaly model (Isolation
Forest/autoencoder per account or peer-group) + rules (new geography, privilege change); risk score → alert/auto-revoke
token; LLM triage summary for SOC; feedback loop from analyst verdicts.

**Q4. Design risk-based (adaptive) authentication.** Collect signals (device, IP, geo, velocity, behaviour) → real-time
risk engine (rules + ML, <50–100 ms) → policy (allow/step-up/block) → feedback labels from confirmed fraud/chargebacks
→ retrain; monitor FAR/FRR and friction rate.

**Q5. How do you reduce false positives in fraud/ITDR?** Per-user & peer-group baselines instead of global thresholds,
combine weak signals into a calibrated score, step-up instead of block, analyst feedback loop, threshold tuning on
precision–recall curve by business cost (same as your confidence-threshold calibration!), suppress known benign patterns.

**Q6. Class imbalance in fraud detection?** Use PR-AUC/recall at fixed precision not accuracy; class weights, focal loss,
under/over-sampling (SMOTE with care), anomaly detection, time-based splits (no leakage from the future).

**Q7. Concept drift?** Monitor feature/score distributions (PSI, KL), performance on labelled feedback, scheduled
retraining, champion/challenger models.

**Q8. Where do LLMs fit in identity security?** Analyst copilot (explain alerts, summarise identity timelines), natural-
language querying of entitlements/logs (text-to-KQL/SQL with guardrails), access-review summarisation ("why does this
user have this role?"), policy authoring/validation, phishing/social-engineering content detection, triage agents with
HITL. **Not** for the real-time scoring path (latency/cost/determinism) – use classical ML there.

**Q9. How would you build an "identity copilot" with RAG?** Sources: IAM configs, entitlements, logs, policies, threat
intel; strict tenant isolation + RBAC-aware retrieval; text-to-query tools with read-only scopes; citations; evals on
analyst questions; prompt-injection defence (logs can contain attacker-controlled strings!).

**Q10. Prompt injection via logs?** Attacker puts instructions in a username/user-agent field → analyst LLM reads logs →
treat log content as data, escape/delimit, read-only tools, no auto-actions without approval.

**Q11. How does MCP change identity risk?** Every MCP server is a new NHI/tool endpoint; needs OAuth-scoped tokens,
registration, allow-listing, monitoring of tool calls, protection against tool poisoning – an agent-identity platform
should govern MCP connections.

**Q12. DPDP for an AI product?** Consent & purpose, minimisation, masking before LLM, retention limits on prompts/logs,
breach process, erasure across DB + vector index + caches + backups, audit.

**Q13. JWT security pitfalls?** `alg: none`, not verifying signature/audience/issuer/expiry, long-lived tokens, storing
in localStorage (XSS), no revocation strategy.

**Q14. OAuth flows?** Authorization Code + PKCE (users/SPAs/mobile), Client Credentials (service-to-service/NHI), Device
Code (TVs/CLIs), Token Exchange / On-Behalf-Of (delegation – relevant for agents). Implicit flow is deprecated.

---

## 5. Questions to ask THEM at the end (pick 4–5; ask the role questions first)

### About the role & projects
1. "What AI projects would I work on in the first 3–6 months – the Agentic AI Security product, adapID's behavioural
   analytics, or the LLM features across the platform?"
2. "Is the AI Engineer role more on classical ML (behavioural biometrics, risk scoring) or on LLM/agent systems – or
   both? How is the split today?"
3. "For Agentic AI Security, are you mainly *securing customers' agents* (discovery, policy, monitoring), or also
   *building your own AI agents* inside the product, for example for ITDR triage?"
4. "What does success look like for this role after one year? What would I have shipped and owned by then?"
5. "After a year here, what experience would someone in this role typically have – owning a product module end to end,
   working directly with enterprise customers, publishing/research?"

### About the product & tech
6. "How do you handle the real-time constraint for continuous authentication – what latency budget does adapID scoring
   work within, and where do LLMs fit versus classical models?"
7. "What's the data story – do models train per customer (tenant-specific behaviour baselines) or on pooled data, and
   how does DPDP shape that?"
8. "How are customers deploying – SaaS, on-prem or in their cloud? Which cloud stack do you build on?" (good opening for your Azure strength)
9. "How do you evaluate detection quality before a release – labelled attack datasets, red teaming, customer feedback loops?"
10. "Which standards are you aligning with for agent identity – OAuth token exchange, MCP authorization, SPIFFE, or
    vendor ecosystems like Entra Agent ID?"
11. "What's the I4C automation work – is it fraud-reporting workflows with banks and agencies? Is there an AI component there?"

### About team & growth
12. "How big is the AI/engineering team, and who would I work with most closely?"
13. "How do engineers here stay current – time for research, conferences, certifications?"
14. "What's the biggest technical challenge the team is facing this quarter?"
15. "What's the next milestone for the company after the Unicorn India Ventures funding – new markets, products,
    enterprise customers?"

**Avoid asking:** salary/leave in the technical round (save for HR), anything clearly on their website/LinkedIn.

**Closing line:** *"Identity becoming the perimeter for AI agents is exactly where my work has been heading – I've built
agents, gateways and guardrails, and I'd love to work on securing them at the identity layer."*

---

## 6. Day-before checklist for this company
- [ ] Read their website: product names, any blog posts, customers/sectors, careers page JD
- [ ] Re-read the job description you applied to; map every line to a story
- [ ] Revise sections 2.3–2.5 of this file (NHI, agentic identity, behavioural biometrics)
- [ ] Revise OAuth flows + JWT, Zero Trust, DPDP basics
- [ ] Prepare a 1-minute answer: "Why identity security? Why a startup? Why Deep Algorithms?"
  > "Because AI agents are becoming the new insiders – they hold credentials and act autonomously. I've built agentic
  > systems and their guardrails, and I want to work where securing them is the core product, in a team small enough
  > that I own real pieces of it."
