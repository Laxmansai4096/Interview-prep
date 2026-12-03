# 04 – Agentic AI, Multi-Agent Systems & MCP

---

## PART A – Agents

### A1. Definition
An **agent** is an LLM that **decides its own next steps** in a loop: it observes state, reasons, chooses an action
(usually a tool call), observes the result, and repeats until the goal is met.
**Agent = LLM (reasoning) + tools (actions) + memory/state + control loop + guardrails.**

**Workflow vs agent (Anthropic's framing – very good answer):**
- *Workflow* – LLM calls orchestrated through **predefined code paths** (chains, routing, parallelisation, orchestrator-workers,
  evaluator-optimiser). Predictable, cheap, testable.
- *Agent* – the LLM **dynamically directs** its own process and tool use. Flexible but costlier, less predictable.
- **Start with the simplest thing that works** (single call → workflow → agent). Add autonomy only when the task needs it.
My current logistics project is a good example: a durable **workflow** with an agentic Supervisor making bounded decisions.

### A2. Common workflow patterns (Anthropic "Building effective agents")
1. **Prompt chaining** – step outputs feed the next step, with gates/checks.
2. **Routing** – classify input → specialised prompt/model (cheap model for easy queries).
3. **Parallelisation** – sectioning (independent subtasks) or voting (same task multiple times).
4. **Orchestrator–workers** – central LLM breaks down the task dynamically and delegates.
5. **Evaluator–optimiser** – one LLM generates, another critiques, loop until good.

### A3. Reasoning patterns
- **ReAct** (Reason + Act): Thought → Action → Observation → … → Final Answer. Grounds reasoning in tool results.
- **Plan-and-Execute:** planner writes a full plan, executor runs steps, re-planner adjusts. Fewer LLM calls for long tasks.
- **Reflexion / self-reflection:** agent critiques its failed attempt and retries with the lesson in memory.
- **Tree of Thoughts:** explore multiple reasoning branches with evaluation/backtracking.
- **ReWOO:** plan all tool calls up front with variable placeholders → fewer LLM calls.
- **Reasoning models** (o-series, Claude extended thinking): built-in long CoT; good for planning, costlier/slower.

### A4. Tool / function calling – the exact flow
1. You send messages + **tool definitions** (name, description, JSON schema of parameters).
2. Model returns a **tool call** (name + JSON arguments) instead of text (it does *not* execute anything).
3. **Your code** validates arguments, executes the tool, returns the result as a tool message.
4. Model continues – another tool call or the final answer.
**Good tool design:** clear names and descriptions (the model reads them like docs), few well-typed parameters, enums
instead of free text, informative errors ("date must be YYYY-MM-DD") so the model can self-correct, idempotent tools,
return concise results (not 10k-token dumps). Parallel tool calls when independent.

### A5. Memory
| Type | What | Implementation |
|---|---|---|
| Short-term / working | Current conversation & scratchpad | Messages in context, LangGraph state |
| Long-term semantic | Facts about user/domain | Vector store, key-value store |
| Episodic | Past interactions/experiences | Logs summarised, retrieved when relevant |
| Procedural | How to do things | Prompts, tools, learned rules |
Context management: summarise old turns, trim, sliding window, store and retrieve instead of keeping all in context.
In my current project: case state + agent memory/context in **Cosmos DB**.

### A6. Multi-agent patterns
| Pattern | How | Example |
|---|---|---|
| **Supervisor / orchestrator** | One agent routes tasks to workers and aggregates | **Supervisor agent (current project)** |
| Hierarchical | Supervisors of supervisors | Large enterprise flows |
| Sequential / pipeline | Fixed order of agents | Extract → validate → write |
| **Group chat** | Agents converse; a manager/selector picks the next speaker | **AURA AutoGen committee** |
| Handoff / swarm | Agents transfer control to each other directly | Customer support triage |
| Debate / critic | Agents argue or one critiques another | Safety reviewer agent |
| Blackboard | Shared state all agents read/write | |
**When multi-agent helps:** distinct expertise/tools, separation of permissions (least privilege per agent), parallel
work, independent verification. **When it hurts:** more tokens, latency, error compounding (0.95 per step ^ 10 steps ≈
0.60), harder to debug. **Default to one agent with good tools; split when there's a clear reason.**

### A7. Frameworks – know the differences
**LangGraph** (LangChain team)
- Model the app as a **graph**: `StateGraph(State)`; nodes = functions/agents; edges; **conditional edges** for routing;
  `START`/`END`.
- **State** is a typed dict with **reducers** (e.g. `add_messages` appends instead of overwriting).
- **Checkpointers** (MemorySaver, SQLite, Postgres) persist state per `thread_id` → memory, resume, time-travel.
- **Human-in-the-loop:** `interrupt()` pauses the graph, resume with `Command(resume=...)`.
- `Send` API for map-reduce fan-out; subgraphs; streaming of tokens/steps; `create_react_agent` prebuilt.
- Strength: fine-grained control, cycles, durable state. Weakness: more code; learning curve.

**AutoGen** (Microsoft Research)
- Conversation-centric multi-agent. v0.4+ redesign: `autogen-core` (event-driven actor model) and `autogen-agentchat`
  (`AssistantAgent`, `UserProxyAgent`, teams: `RoundRobinGroupChat`, `SelectorGroupChat`, `Swarm`, `MagenticOneGroupChat`),
  termination conditions (`MaxMessageTermination`, `TextMentionTermination`), code execution in Docker.
- Strength: quick multi-agent conversations. Weakness: conversations can wander; less explicit control.

**Microsoft Agent Framework** (used in my current project) – Microsoft's open-source framework that **unifies Semantic Kernel and
AutoGen**: agents + **graph-based workflows** with checkpointing, HITL, type-safe messages, OpenTelemetry tracing, MCP/A2A
support, and deployment onto **Microsoft Foundry Agent Service**. Say: "it's the enterprise-ready successor to AutoGen
and Semantic Kernel".

**CrewAI** – role-based: `Agent(role, goal, backstory, tools)`, `Task(description, expected_output, agent)`,
`Crew(agents, tasks, process=sequential|hierarchical)`; Flows for event-driven control. Strength: fast to prototype
role-play teams. Weakness: less low-level control.

**Others to name:** OpenAI Agents SDK (agents, handoffs, guardrails, tracing), Claude Agent SDK, Google ADK, LlamaIndex
agents/workflows, Semantic Kernel, Pydantic AI, smolagents.

**"Which would you pick?"** – Microsoft/Azure enterprise → Agent Framework + Foundry; complex custom control flow/state →
LangGraph; quick multi-agent conversation prototype → AutoGen/CrewAI. Justify with control, observability, team skills,
hosting and governance.

### A8. Agent reliability engineering (senior topic)
- **Bounded loops:** max iterations, max tool calls, timeouts, token/cost budget per task.
- **Structured outputs** + schema validation on every tool argument (Pydantic).
- **Idempotent tools** + idempotency keys for side effects (orders, system-of-record writes).
- **Human approval** for irreversible/high-impact actions (payments, writes, emails).
- **Least privilege:** each agent only gets the tools it needs (OWASP "Excessive Agency").
- **Deterministic code** for deterministic things (maths, validation, formatting) – don't make the LLM do arithmetic.
- **Durable execution:** checkpoint state, resume after crash (LangGraph checkpointers, Durable Functions, Temporal, Agent Framework workflows).
- **Fallbacks:** model fallback, tool fallback, graceful "hand to human".
- **Observability:** trace every step, tool call, input/output, tokens, latency.
- **Evaluation:** see file 05 (task success, tool correctness, trajectory).

### A9. Agent failure modes
Infinite loops / repeated tool calls; wrong tool or hallucinated arguments; tool errors not handled; context overflow;
goal drift; prompt injection via tool outputs (indirect injection); cost explosions; compounding errors across agents;
agents "agreeing" with each other without verification.

---

## PART B – MCP (Model Context Protocol) – in depth

### B1. What & why
**MCP** is an open protocol (introduced by Anthropic, Nov 2024, now broadly adopted – OpenAI, Microsoft, Google, IDEs)
that standardises how AI applications connect to **tools, data and prompts**. "USB-C for AI apps."
**Problem it solves:** M apps × N tools = M×N custom integrations → with MCP it's M + N: each tool exposes one MCP server,
every MCP-capable app can use it.

### B2. Architecture
- **Host** – the AI application the user uses (Claude Desktop, Claude Code, VS Code/Copilot, your agent app).
- **Client** – a connector inside the host; **one client per server**, 1:1 stateful session.
- **Server** – a program exposing capabilities (GitHub server, Postgres server, your internal freight-system server…).
- Protocol: **JSON-RPC 2.0** messages (requests, responses, notifications).

### B3. Primitives
**Server → client (what servers offer):**
| Primitive | Controlled by | Example |
|---|---|---|
| **Tools** | **Model** decides to call | `create_issue`, `query_db`, `get_booking(ref)` |
| **Resources** | **Application** decides what to attach as context (read-only data, URIs) | `file:///contract.pdf`, DB schema |
| **Prompts** | **User** selects (templates / slash commands) | `/summarise-contract` |

**Client → server (what clients offer):**
| Primitive | What |
|---|---|
| **Sampling** | Server asks the host's LLM to generate a completion (server needs no API key of its own) |
| **Roots** | Client tells the server which filesystem/URI boundaries it may work in |
| **Elicitation** | Server asks the user for extra input mid-operation (structured form) |

Also: logging, progress notifications, cancellation, `list_changed` notifications, pagination.

### B4. Lifecycle
1. `initialize` request – client sends protocol version + its capabilities; server replies with its capabilities.
2. `initialized` notification.
3. Discovery: `tools/list`, `resources/list`, `prompts/list`.
4. Use: `tools/call`, `resources/read`, `prompts/get`.
5. Shutdown.

### B5. Transports
- **stdio** – server runs as a local subprocess; messages over stdin/stdout. Local tools, simplest, secure by locality.
- **Streamable HTTP** – remote servers; single HTTP endpoint, client POSTs JSON-RPC, server may respond with JSON or an
  SSE stream; session IDs. (Replaced the older **HTTP + SSE** transport in the 2025-03-26 spec revision.)

### B6. Auth & security
- Remote servers: **OAuth 2.1**-based authorization (server acts as an OAuth resource server; PKCE; tokens scoped to the server).
- **Threats:** tool poisoning (malicious instructions hidden in tool descriptions), prompt injection through tool
  results, **confused deputy**, token passthrough, over-privileged servers, rug-pull (tool definitions changing after
  approval), data exfiltration via chained tools, untrusted third-party servers (supply chain).
- **Mitigations:** only trusted/pinned servers, least-privilege scopes, user consent for tool calls (especially
  writes), validate tool inputs/outputs, sandbox local servers, log all calls, review tool descriptions, separate read
  vs write tools.

### B7. MCP vs function calling vs A2A vs plugins
- **Function calling** = the model capability to emit structured tool calls *inside one app*; you hard-code the tools.
- **MCP** = a standard *protocol* for *discovering and invoking* tools/resources across apps; tools are defined once in a
  server and reused by any MCP host. MCP uses function calling under the hood (host converts MCP tools into the model's tool format).
- **A2A (Agent2Agent, Google → Linux Foundation)** = protocol for **agents talking to agents** (agent cards, tasks,
  messages, artifacts), whereas MCP connects an agent to **tools/data**. Complementary.
- **OpenAPI** = describes REST APIs; MCP servers often wrap REST APIs.

### B8. Minimal MCP server (Python, official SDK – be able to write this)
```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("booking-tools")

@mcp.tool()
def get_booking(booking_ref: str) -> dict:
    """Return the booking record for a carrier booking reference."""
    return {"booking_ref": booking_ref, "bol": "MAEU123", "status": "confirmed"}

@mcp.resource("schema://tms/shipment")
def shipment_schema() -> str:
    """Field schema of a shipment record."""
    return "booking_ref:str, bol:str, sailing_date:date, description:str"

@mcp.prompt()
def review_booking(booking_ref: str) -> str:
    return f"Review booking {booking_ref} for missing or inconsistent fields."

if __name__ == "__main__":
    mcp.run()          # stdio by default; mcp.run(transport="streamable-http") for remote
```

### B9. How you'd use MCP in your projects (good to volunteer)
- Current project: wrap freight-system lookups and carrier APIs as MCP servers so any agent (Foundry agents, Copilot, internal tools) reuses
  them with central auth and logging; write tools require approval.
- AURA: inventory and order tools as an MCP server → the ordering agent and the AutoGen committee share one implementation.
- Doc Intelligence: a `search_client_docs` MCP tool with client-id scoping enforced server-side.

---

## PART C – Agent & MCP interview Q&A

1. **Agent vs chain?** Chain = fixed code path; agent = LLM chooses the path at runtime.
2. **How do you stop an agent looping forever?** Max steps, timeouts, budget, detect repeated identical tool calls, termination conditions.
3. **How do you evaluate agents?** Task success, tool-call correctness (name + args), trajectory vs expected, efficiency (steps, tokens), safety (no unauthorised actions), HITL routing – plus traces.
4. **What if a tool fails?** Return a structured error to the model to retry/adjust; retry with backoff for transient errors; circuit breaker; escalate to human after N failures.
5. **How do agents share state?** Shared state object (LangGraph state / blackboard), message passing, or external store (Cosmos/Redis) keyed by case/thread ID.
6. **Single vs multi-agent?** Single by default; multi when tools/permissions/expertise separate cleanly or verification needs independence.
7. **Why is MCP important?** Standard integration layer, reuse, ecosystem, separation between tool owners and agent builders, consistent auth/logging.
8. **What does an MCP client do vs host?** Host = app/UX + LLM; client = protocol connection to one server inside the host.
9. **Can an MCP server call an LLM?** Yes, via **sampling** – it requests completions through the client, with user approval.
10. **Biggest MCP security risk?** Tool poisoning / indirect prompt injection and over-privileged tokens; mitigate with trusted servers, scoped OAuth, human approval for writes.
11. **How does an agent decide which tool to use?** From tool names/descriptions/schemas in the prompt + its reasoning; improve with better descriptions, fewer overlapping tools, few-shot examples, routing.
12. **Too many tools (50+)?** Accuracy drops and tokens grow → group tools by agent, tool retrieval (search tools by description), hierarchical routing.
13. **How do you make agents deterministic enough for production?** Temperature 0, structured outputs, constrained next-action enums, deterministic code for validation, workflows around agents, evals with repeats (consistency metric).
14. **Human-in-the-loop design?** Pause before irreversible actions or on low confidence; show evidence; approve/edit/reject; resume from checkpoint; SLA/escalation; log decisions for audit and future training data.
