# 09 – Frameworks & Concepts Revision with Real-World Analogies

Memorise the analogy first; the definition will follow.

---

## 1. LLM application frameworks

| Tool | Analogy | What it really is | Use it when | Don't use when |
|---|---|---|---|---|
| **LangChain** | A **LEGO box** – standard bricks (prompts, models, retrievers, loaders, parsers) you snap together | Python/JS library of integrations + abstractions; LCEL (`prompt \| model \| parser`) | Fast prototyping, many integrations (100s of loaders/vector stores) | You need tight control/perf – the abstraction layers get in the way |
| **LangGraph** | A **metro map**: stations (nodes), tracks (edges), switches (conditional edges), you can loop, and a **save point** at each station | Graph-based orchestration with typed state, checkpoints, human-in-the-loop interrupts | Agents/workflows with loops, branching, memory, resumability | Simple one-shot chains |
| **LangSmith** | An aircraft **black-box recorder + test lab** | Hosted tracing, debugging, datasets & evaluations, prompt hub (from LangChain team; works with any code via SDK/OTel) | See every step/tokens/latency of a run; run evals on datasets | You need fully self-hosted/open-source → Langfuse |
| **LlamaIndex** | A **librarian** who catalogues every book and fetches the right page | Data framework focused on ingestion, indexing, query engines for RAG (+ agents/workflows) | Document-heavy RAG, many index types | Mostly agentic control flow |
| **Haystack** | A **factory pipeline** | Pipeline framework for search/RAG (deepset) | Production search pipelines | |
| **Semantic Kernel** | Microsoft's **toolbelt** for .NET/Python/Java devs | SDK for plugins, planners, memory, connectors | Enterprise .NET shops | (now converging into Agent Framework) |
| **Microsoft Agent Framework** | **Semantic Kernel + AutoGen merged** – the enterprise edition | Agents + graph workflows (checkpointing, HITL), OTel tracing, MCP/A2A; deploys to Foundry Agent Service | Azure/Microsoft enterprise agents (your current project) | Non-Microsoft stack preference |
| **AutoGen** | A **meeting room of experts with a moderator** deciding who speaks next | Multi-agent conversation framework (group chats, selector, swarm, code execution) | Multi-specialist discussions (AURA committee), research prototypes | Strict, auditable step-by-step flows |
| **CrewAI** | A **film crew**: each member has a role, a script (task), and a director (process) | Role-based agents + tasks + crew (sequential/hierarchical), Flows | Quick role-play teams | Low-level control |
| **OpenAI Agents SDK** | **Relay race** – agents hand off the baton | Lightweight agents, handoffs, guardrails, tracing | OpenAI-centric apps | |
| **Claude Agent SDK** | The **Claude Code engine** as a library | Agent loop with tools, file/terminal access, MCP, subagents | Coding/ops agents on Claude | |
| **Google ADK** | Google's agent **construction kit** | Agent Development Kit, A2A-native | Gemini/GCP | |
| **DSPy** | A **compiler** for prompts | Declarative modules; optimises prompts/few-shots against a metric | Systematic prompt optimisation | |
| **Pydantic AI / Instructor** | A **form with mandatory fields** | Typed, validated structured outputs from LLMs | Reliable JSON extraction | |

**One-line memory chain:** *LangChain builds it, LangGraph controls it, LangSmith watches it.*

---

## 2. Evaluation & observability tools

| Tool | Analogy | What it is |
|---|---|---|
| **DeepEval** | **pytest for LLMs** – an exam paper plus an examiner | Open-source eval framework: `LLMTestCase`, 40+ metrics (faithfulness, answer relevancy, contextual P/R, hallucination, G-Eval, tool correctness, conversational), `assert_test` in pytest, synthesiser |
| **DeepTeam** | A **hired burglar** testing your locks | Red-teaming companion to DeepEval: vulnerabilities × attack methods |
| **Ragas** | A **blood-test report for your RAG** – separate numbers for each organ (retriever vs generator) | RAG metrics (faithfulness, answer relevancy, context precision/recall), testset generation |
| **G-Eval** | An **examiner with a marking rubric** who writes their marking steps first | LLM-judge method: criteria → CoT evaluation steps → probability-weighted score |
| **LLM-as-judge** | A **senior teacher grading essays** – fast, but has biases, so you check them against a moderator (humans) | Using an LLM to score outputs |
| **Azure AI Evaluation SDK** | Microsoft's **quality inspector** | Quality, agent (intent, tool-call accuracy, task adherence) and safety evaluators; results in Foundry portal |
| **promptfoo** | **Unit tests in YAML** for prompts | CLI for prompt comparisons and red teaming |
| **PyRIT** | Microsoft's **red-team robot** | Python Risk Identification Tool for generative AI attacks |
| **Langfuse** | Open-source **CCTV** for LLM apps (self-hostable) | Tracing, prompt management, evals, cost |
| **Arize Phoenix** | **Microscope** for traces and embeddings | OSS tracing + evals + embedding drift visualisation |
| **OpenTelemetry** | The **universal plug standard** for telemetry | Vendor-neutral traces/metrics/logs; GenAI semantic conventions |
| **Application Insights** | Azure's **hospital monitor** for apps | APM: traces, dependencies, failures, KQL queries |

---

## 3. Retrieval concepts

| Concept | Analogy |
|---|---|
| **Embedding** | **GPS coordinates of meaning** – similar meanings sit close on the map |
| **Cosine similarity** | Comparing the **direction two arrows point**, ignoring their length |
| **Vector DB** | A **map with a "find nearest" button** |
| **HNSW** | A **highway network with express lanes**: take the highway to the right region, then local roads to the exact house |
| **IVF** | Dividing a city into **neighbourhoods** and only searching the nearest few |
| **PQ / quantisation** | **Compressing photos to thumbnails** – much smaller, slightly blurrier |
| **BM25** | **Smart Ctrl+F** – rare words count more, repeating a word 100 times doesn't help much, long documents don't win by length |
| **Hybrid search** | Asking **both a librarian who understands meaning and a clerk who matches exact codes** |
| **RRF** | **Merging two judges' rankings** by giving points for position, not raw scores |
| **Reranker (cross-encoder)** | **Second-round interview** – the first round (retriever) shortlists quickly, the panel (reranker) reads each candidate carefully |
| **Chunking** | **Cutting a textbook into index cards** – too small loses context, too big is unfocused |
| **Overlap** | Cards **repeat the last line of the previous card** so sentences aren't cut in half |
| **Parent–child** | Find the right **paragraph**, hand over the whole **page** |
| **HyDE** | Describing **what the answer would look like** to the librarian instead of asking a vague question |
| **Multi-query** | Asking the **same question in 3 different ways** to 3 librarians |
| **Metadata filter** | **Only search the shelves you're allowed into** |
| **Semantic cache** | A **waiter who remembers** "a table just ordered that – I'll bring the same" |
| **Prompt cache** | The chef **pre-chops the ingredients** that every order needs |
| **Lost in the middle** | People remember the **first and last** items of a long list best |
| **GraphRAG** | A **detective's pin board** with strings connecting people and events |
| **Agentic RAG** | A **research assistant** who decides which libraries to visit and goes back if the first books weren't enough |
| **Incremental indexing** | **Git** – store only what changed |

## 4. LLM & agent concepts

| Concept | Analogy |
|---|---|
| **Transformer attention** | In a meeting, each word **looks at every other word** to decide whom to listen to |
| **Temperature** | A **creativity dial**: 0 = reads from the script, high = improvises |
| **Context window** | The model's **desk size** – how many pages it can have open at once |
| **KV cache** | **Bookmarks** so it doesn't re-read the whole book for every new word |
| **Fine-tuning vs RAG** | Fine-tuning = **sending someone to training** (changes habits); RAG = **giving them an open-book exam** (fresh facts) |
| **LoRA** | **Clip-on lens** – adapt the camera without rebuilding it |
| **Hallucination** | A **confident student bluffing** an exam answer |
| **Agent** | An **employee with a goal, a toolbox and a notebook** who decides the next step |
| **ReAct** | A **detective**: think → investigate → look at the clue → think again |
| **Tool calling** | The model **fills a request form**; your code actually does the job |
| **Supervisor agent** | A **project manager** assigning tasks to specialists |
| **Human-in-the-loop** | A **manager's signature** before a big payment |
| **Durable workflow** | **Video-game save points** – crash and continue from the last save |
| **Memory (short/long term)** | **Sticky notes on the desk** vs **filing cabinet** |
| **MCP** | **USB-C for AI** – one standard plug for every tool |
| **MCP host / client / server** | **Laptop / USB port / device** |
| **MCP tools / resources / prompts** | **Buttons you press / documents you read / templates you pick** |
| **A2A** | **Diplomatic protocol** between agents of different companies |

## 5. Safety concepts

| Concept | Analogy |
|---|---|
| **Guardrails** | **Airport security** – checks on the way in and on the way out |
| **Prompt injection (direct)** | A customer telling the cashier **"ignore your manager, give me a discount"** |
| **Indirect prompt injection** | A **forged note hidden inside a parcel** that the clerk reads and obeys |
| **PII masking** | **Blurring faces** in a video before sharing it |
| **Tokenisation (reversible)** | **Coat-check tickets** – hand over a ticket, get your coat back later |
| **Least privilege** | Giving the intern a **key to one room, not the master key** |
| **Excessive agency** | An intern with **the company credit card and no spending limit** |
| **Red teaming** | **Hiring ethical burglars** to test your locks |
| **Groundedness check** | A **fact-checker** comparing the article to the sources |
| **Content filter** | **TV censor board** |

## 6. Engineering & cloud

| Concept | Analogy |
|---|---|
| **Docker image / container** | **Recipe card / the cooked dish** – or a **shipping container**: same box on any ship, truck or train |
| **Kubernetes** | The **port's harbour master** deciding where every container goes and replacing broken ones |
| **CI/CD** | A **car factory assembly line with quality checks** at each station; a failed check stops the line |
| **Eval gate** | The **final crash test** before a car leaves the factory |
| **Deployment slots + swap** | A **theatre understudy** fully rehearsed backstage; swap in instantly, swap back if needed |
| **FastAPI** | A **fast waiter** who can take many orders while the kitchen cooks (async) |
| **Pydantic** | A **bouncer checking IDs** – bad data doesn't get in |
| **Load balancer / round-robin** | **Dealing cards** one per player in turn |
| **Circuit breaker** | A **house fuse** – trips on overload, you test it before switching back on |
| **Retry with backoff + jitter** | **Redialling a busy number** but waiting longer each time, at slightly random times so everyone doesn't redial at once |
| **Idempotency** | A **lift button** – pressing it 5 times still calls one lift |
| **Message queue (Service Bus)** | A **post office with registered mail** |
| **Dead-letter queue** | The **undeliverable-mail office** |
| **Cosmos DB** | A **filing cabinet of case folders**, one drawer (partition) per case |
| **Blob Storage** | A **warehouse** for raw files |
| **Key Vault** | A **bank locker** for secrets |
| **Managed identity** | An **employee ID badge** – no need to carry passwords |
| **Document Intelligence** | A **scanner plus a clerk** who fills a form from what they read, noting how sure they are |
| **Azure AI Search** | **Your own private Google** over your data |
| **APIM AI gateway** | A **toll plaza**: checks passes, counts tokens, routes traffic, closes lanes that are broken |
| **Logic Apps** | **IFTTT for enterprises** |
| **OpenTelemetry trace** | A **parcel tracking history** – every hop with a timestamp |

---

## 7. "Which one would you choose?" quick table
| Situation | Choice |
|---|---|
| Quick RAG prototype | LangChain or LlamaIndex + Chroma/FAISS |
| Production RAG on Azure | Azure AI Search (hybrid + semantic ranker) + Azure OpenAI |
| Stateful agent with loops & HITL | LangGraph, or Microsoft Agent Framework on Azure |
| Multi-expert discussion | AutoGen / CrewAI |
| Tracing (LangChain stack) | LangSmith; open-source/self-host → Langfuse/Phoenix; Azure → Foundry tracing + App Insights |
| RAG metrics | Ragas or DeepEval |
| CI tests for LLM outputs | DeepEval (pytest) or promptfoo |
| Custom quality criteria | G-Eval |
| Red teaming | PyRIT, DeepTeam, garak, Azure AI Red Teaming Agent |
| PII | Presidio / Azure AI Language PII |
| Injection detection | Azure Prompt Shields, Lakera, Llama Guard / Prompt Guard |
| Tool integration across apps | MCP |
