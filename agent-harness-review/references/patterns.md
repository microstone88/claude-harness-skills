# Agent Harness Patterns — Full Reference

All 42 named patterns across 6 dimensions. Each pattern includes:
- What it is and why it matters
- What to grep for
- Scoring rubric (0 = absent, 10 = production-hardened)

---

## Scoring Rubric (Applies to All Patterns)

| Score | Meaning |
|-------|---------|
| 0–3 | Pattern absent or fundamentally broken |
| 4–6 | Partial implementation, key gaps remain |
| 7–8 | Solid implementation with minor gaps |
| 9–10 | Production-hardened, all sub-requirements present |

---

## Dimension 1: Resilience (R1–R7)

**R1 — Exponential Backoff with Jitter**
Retries use exponentially increasing delays (`base * 2^attempt`) plus random jitter (`delay * random(0.5, 1.5)`) to prevent thundering herd on provider recovery. Flat delays are an anti-pattern.

Grep: `sleep`, `delay`, retry loop constants, backoff functions.
Score: 0 = flat/no delay | 5 = exponential without jitter | 10 = exponential + jitter + max cap.

---

**R2 — LLM-Adapted Circuit Breaker**
A circuit breaker that trips on *quality* signals, not just HTTP errors. Track: narration rate (LLM produces text instead of tool calls), schema validation failure rate, empty structured output rate. Trip to fallback provider when quality threshold is breached. Standard HTTP circuit breakers miss gray failures entirely.

Grep: narration detection, validation failure counters, consecutive failure tracking.
Score: 0 = no circuit breaker | 5 = HTTP-only | 10 = quality-aware circuit breaker.

---

**R3 — Cascading Fallback Chain**
Ordered provider list: Primary → Secondary → Tertiary → Deterministic fallback. Each level trades capability for reliability. The deterministic fallback (cached results, keyword search) must always be available as the floor.

Grep: provider routing, fallback keywords, cache fallback on error.
Score: 0 = single provider | 5 = manual failover | 10 = automatic cascading with deterministic floor.

---

**R4 — Timeout-Based Parallel Failover**
When the primary provider exceeds a latency threshold (e.g., 8s), start a secondary request in parallel. Use whichever responds first, cancel the other. Eliminates tail latency without waiting for full timeout expiry.

Grep: timeout configuration, parallel request patterns, race/select primitives (e.g., `Promise.race`, `asyncio.wait(FIRST_COMPLETED)`, `withTaskGroup`).
Score: 0 = sequential only | 5 = timeout with serial fallback | 10 = parallel failover.

---

**R5 — Graceful Degradation Tiers**
Explicit definition of what the application can do when the LLM is partially or fully unavailable:
- Tier 1 (LLM available): Full AI conversation
- Tier 2 (LLM slow): Cached responses + deterministic suggestions
- Tier 3 (LLM down): Manual filters + cached data
- Tier 4 (offline): Read-only cached state

Score: 0 = binary available/unavailable | 10 = all tiers defined and implemented.

---

**R6 — Multi-Provider Availability**
Using ≥2 LLM providers with automatic failover. Each provider must be integration-tested independently. One major provider had a 34-hour outage in 2025; multi-provider setups achieve 99.99%+ uptime.

Grep: provider list/config, health check, automatic failover logic.
Score: 0 = single provider | 5 = manual switch | 10 = automatic failover with health tracking.

---

**R7 — Risk-Based Guardrail Routing** *(2026)*
Dynamically adjust guardrail intensity based on query risk classification. Low-risk paths stream immediately with async validation in parallel; high-risk paths run full synchronous guardrails. Stacking all guardrails synchronously adds 500–1,300ms of latency; this pattern cuts that cost by 60–80% on a typical query distribution.

Grep: risk classification, guardrail routing, async validation, query tier.
Score: 0 = all guardrails synchronous | 5 = some async paths | 10 = explicit risk-tiered routing with async validation.

---

## Dimension 2: State Management (S1–S7)

**S1 — Dialog State Machine Completeness**
Every state in the FSM must have: (a) defined valid transitions, (b) a guard preventing invalid transitions, (c) at least one outgoing edge (no orphan states), (d) restore validation (post-serialization edge existence check).

Grep: state enum/type, transition function, `allowedTransitions`, restore/load logic.
Score: 0 = no FSM | 5 = FSM without guards | 10 = validated FSM with restore safety.

---

**S2 — PRAO Agentic Loop**
Plan → Reason → Act → Observe. Each agent turn should have explicit phases: understand current state (Plan), decide next action (Reason), execute tool calls (Act), process results (Observe). Mixing phases leads to non-deterministic behavior.

Score: 0 = unstructured loop | 5 = implicit phases | 10 = explicit phase separation with per-phase error handling.

---

**S3 — Slot Filling**
The agent tracks which parameters are collected vs still needed. When missing slots remain, the agent prompts specifically for them rather than re-asking everything. Prevents conversation loops.

Grep: parameter tracking, slot filling, required fields validation, partial match handling.
Score: 0 = no tracking | 10 = explicit slot registry with targeted prompts.

---

**S4 — State Checkpointing**
Before any destructive or AI-driven operation, save the current state. On failure, restore to the checkpoint. Users should always be able to return to a known-good decision point.

Grep: `save*`, `restore*`, checkpoint patterns before API calls.
Score: 0 = no rollback | 5 = global rollback | 10 = per-operation checkpoints with typed recovery.

---

**S5 — Context Rewind**
Ability to undo the last N conversation turns (both UI messages and LLM history). Enables users to correct the conversation trajectory without starting over. LangGraph's time-travel debugging implements this at the framework level.

Score: 0 = no undo | 5 = new chat only | 10 = per-turn rewind.

---

**S6 — Handoff Contracts**
Typed interfaces between: agent and deterministic code, agent and sub-agents, agent and tool execution layer. Prevents implicit coupling through untyped strings or dictionaries.

Grep: tool schemas, typed enums for actions, protocol/interface boundaries.
Score: 0 = string-based routing | 10 = typed enums/interfaces with compile-time exhaustiveness.

---

**S7 — Rainbow Deployments for Agent Versions** *(2026)*
Because agents are stateful and long-running, standard blue/green deployments disrupt in-flight sessions. Rainbow deployments gradually shift traffic between versions while letting existing sessions run to completion on their current version. Standard CI/CD tooling assumes stateless services; agentic systems need version-aware traffic management.

Grep: session version tracking, version-aware routing, in-flight session handling.
Score: 0 = disruptive deployments | 5 = blue/green with session drain | 10 = rainbow deployment with session version pinning.

---

## Dimension 3: Context Engineering (C1–C6)

**C1 — Sliding Window**
Oldest messages evicted first when approaching token limit. Eviction must preserve: system prompt (never evict), most recent user message (never evict), tool schemas (never evict). Configurable window size.

Grep: history truncation, max history constants, oldest-first eviction.
Score: 0 = no limit | 5 = hard truncation | 10 = sliding window with protected segments.

---

**C2 — Summary+Buffer Hybrid**
Compress old turns into a running summary while keeping recent N turns verbatim. Prepend summary to context. More nuanced than sliding window alone — preserves thematic continuity while bounding token spend.

Grep: history summary, rolling history builder, summary injection.
Score: 0 = no summary | 5 = one-shot summary | 10 = rolling summary with verbatim buffer.

---

**C3 — Observation Masking**
After extracting relevant data from a tool response, strip the raw response from conversation history and replace with a compact observation record. Observation masking cuts costs ~50% and outperforms LLM summarization for context management.

Grep: tool result handling; whether raw tool outputs are preserved in history.
Score: 0 = full tool outputs in history | 10 = extracted observations replace raw outputs.

---

**C4 — Three-Layer Memory**
- Working memory: current turn data (volatile)
- Episodic memory: session-level history (session-scoped)
- Semantic memory: cross-session preferences (persistent)

Each layer has different eviction policies and access patterns.
Score: 0 = single flat history | 10 = explicit three-layer separation.

---

**C5 — Minimum Viable Context**
Send only what the model needs for the current decision. Audit context before each API call: is every item necessary? LLM performance degrades continuously as input grows (39% drop observable at turn 9; degradation continues with scale). Contexts above 100k tokens can degrade reasoning quality measurably.

Grep: context assembly logic, whether all history is passed unconditionally.
Score: 0 = all history every call | 5 = some filtering | 10 = per-turn context audit with targeted injections.

---

**C6 — Agent-Authored External Memory** *(2026)*
For long-horizon tasks (multi-hour agents), the agent maintains an external scratch file (`NOTES.md` or structured JSON) that it writes and reads across context resets. After compaction, the agent reads its own notes. This enables coherence beyond any context window size. Different from C4's memory layers — this is *agent-authored* episodic memory that survives full context resets.

Grep: external notes file, agent self-write/read, scratch buffer, context-reset recovery.
Score: 0 = no cross-reset coherence | 5 = manual checkpoints | 10 = agent-authored notes with structured schema.

---

## Dimension 4: Output Quality (Q1–Q5)

**Q1 — Schema-Constrained Generation**
Use JSON Schema with `strict: true` (OpenAI) or equivalent structured output mode. Every field the agent can return must be typed, required or optional, and range-validated. No free-form JSON parsing. Write the Pydantic/JSON Schema spec *before* the tool implementation — schema as spec.

Grep: JSON schema definitions, structured output config, `strict: true`, Pydantic models.
Score: 0 = free-form text parsing | 5 = JSON without schema | 10 = strict schema enforcement.

---

**Q2 — Fallback Extraction Pipeline (5-stage)**
When the primary parser fails, cascade through:
1. Strict schema parse
2. Markdown fence stripping → re-parse
3. First-JSON-brace extraction → re-parse
4. Regex field extraction
5. Default values with error flag (graceful fabrication)

Never crash on malformed output; always return something actionable.

Grep: JSON parsing fallbacks, fence stripping, brace extraction, error tiers.
Score: 0 = crash on parse failure | 5 = one fallback | 10 = all 5 stages implemented.

---

**Q3 — Layered Guardrails**
Three independently configurable layers:
- Input guardrail: classify user intent before sending to LLM
- Intent guardrail: validate extracted intent against deterministic baseline
- Output guardrail: validate structured response against business rules

Stack multiple independent layers — no single guardrail catches everything. EU AI Act (in force 2025) requires auditable, logged, versioned guardrail layers for high-risk AI systems.

Score: 0 = no validation | 5 = output-only validation | 10 = all three layers, independently logged.

---

**Q4 — LLM-as-Judge**
Use a second, cheaper LLM call to evaluate quality of the primary response before showing it to users. Particularly effective for catching gray failures (plausible but incorrect outputs). Reserve for final output or async quality checks — inferential sensors are expensive; run computational validators first.

Score: 0 = no quality check | 5 = rule-based check | 10 = LLM-as-judge with async feedback loop.

---

**Q5 — Failure-to-Test Pipeline**
Every production AI failure automatically generates a regression test case. Requires: (a) failure logging with full context (prompt, response, expected), (b) a mechanism to replay failures as unit/integration tests, (c) a test corpus that grows with production incidents.

Grep: failure logging, test corpus files, benchmark tests.
Score: 0 = no logging | 5 = logging without tests | 10 = automated failure-to-test conversion.

---

## Dimension 5: UX Patterns (U1–U8)

**U1 — Token-by-Token Streaming**
Stream LLM output tokens directly to the UI. First token appears in <500ms (TTFT — Time to First Token). Requires: (a) SSE or WebSocket, (b) progressive text rendering, (c) streaming-compatible format. Note: streaming is incompatible with JSON Schema strict mode — see U8.

Score: 0 = full response wait | 5 = chunked response | 10 = token-level streaming with TTFT <500ms.

---

**U2 — TTFT Bridge**
When full streaming isn't possible (e.g., structured output mode), show the typing indicator immediately, then use a typewriter animation to reveal the complete response progressively. Eliminates the jarring typing→wall-of-text transition. Perceived TTFT is a design variable, independent of infrastructure TTFT.

Score: 0 = instant full render | 5 = typing indicator only | 10 = progressive reveal animation.

---

**U3 — Layout Stability for Streaming**
Reserve vertical space for incoming content before it arrives. Prevents layout jumps as tokens stream in. Use minimum-height placeholders, skeleton views, or fixed-height message containers.

Score: 0 = layout jumps on each token | 10 = stable layout throughout streaming.

---

**U4 — Optimistic UI for AI**
Append user messages to the UI immediately, before the API call starts. Show action results optimistically before server confirmation. Roll back on failure with clear explanation.

Score: 0 = wait for round-trip | 10 = immediate UI update with rollback on failure.

---

**U5 — Progressive Disclosure of Capabilities**
On first load and empty states, show 3–4 tappable/clickable starter prompts within the chat area itself — not just placeholder text in the input. Reduces blank-page anxiety, teaches capabilities, gives an immediate on-ramp.

Score: 0 = empty state with no guidance | 5 = input placeholder only | 10 = tappable starter prompts in chat.

---

**U6 — Error Category Differentiation**
Distinct UX for each error category:
- **Provider error** (LLM down): "Our AI is temporarily unavailable. Your input is saved."
- **Policy violation** (usage limit, content policy): "You've reached your session limit." + upgrade CTA
- **Network error** (connectivity): "Check your connection and tap Retry."
- **Input error** (invalid user input): Inline validation, field-level feedback
- **Timeout** (slow response): "This is taking longer than usual..." with cancel option

Each must include: error summary, context detail, recovery action, preserved input, escalation path.

Score: 0 = generic "Something went wrong" | 5 = 2–3 categories | 10 = all 5 categories with full 5-component error UX.

---

**U7 — Typing→Content Bridge**
The transition from typing indicator to rendered content should be smooth: fade the indicator out, fade the message in, auto-scroll to bottom in one fluid motion. No jarring reflows or scroll jumps.

Score: 0 = abrupt swap | 5 = opacity transition | 10 = coordinated fade + scroll animation.

---

**U8 — Streaming + Structured Output Two-Phase Protocol** *(2026)*
JSON Schema strict mode and token-level streaming are mutually exclusive in current provider APIs (OpenAI, Anthropic). Production systems require an explicit two-phase strategy: (a) stream raw text to satisfy TTFT requirements, then (b) parse structured output from the completed response. Teams that skip this end up with either broken streaming or broken structured output. Document the trade-off explicitly and make the mode switchable per call.

Grep: streaming config alongside structured output, two-phase response handling, per-call mode switching.
Score: 0 = unaddressed incompatibility | 5 = one mode chosen globally | 10 = explicit two-phase protocol with per-call switching.

---

## Dimension 6: Architecture (A1–A9)

**A1 — Two-Agent Architecture (Init + Worker)**
Separate system prompt initialization (done once per session) from per-turn reasoning (lightweight worker). The init agent loads heavy context (tool schemas, user profile, session history); the worker agent receives a minimal prompt per turn. Reduces per-turn token cost.

Score: 0 = full context every turn | 10 = explicit init/worker split.

---

**A2 — Router + Gateway**
Centralized routing layer handles: provider selection, authentication, rate limiting, logging, cost tracking. No view, controller, or view model should call an LLM directly. All LLM calls flow through a typed router.

Grep: LLM client interface, router/gateway class, direct API call sites outside the gateway.
Score: 0 = direct calls from UI layer | 10 = all calls through typed router with logging.

---

**A3 — Task-Based Model Routing**
Different tasks use different models: cheap/fast for classification (intent detection, slot filling), expensive for generation (main response), on-device for privacy-sensitive (user preference extraction).

Score: 0 = same model for all tasks | 10 = explicit per-task model selection.

---

**A4 — Budget-Aware Routing**
Track per-session and per-user token spend. Route cheaper tasks to smaller models as budget is consumed. Enforce hard stops with graceful UX before hitting provider limits.

Grep: cost tracker, token counting, usage limits, budget enforcement.
Score: 0 = no tracking | 5 = tracking without routing | 10 = budget-aware model selection.

---

**A5 — Hybrid Cloud + On-Device**
Use on-device models for: latency-sensitive classification, privacy-sensitive inference, offline fallback. Use cloud models for: complex reasoning, long context, tool calling. The boundary should be explicit and configurable.

Score: 0 = cloud-only | 5 = on-device for one task | 10 = explicit hybrid with configurable boundary.

---

**A6 — Parallel Tool Execution**
When the agent returns multiple independent tool calls in one response, execute them concurrently rather than sequentially. Reduces total latency proportionally to the number of parallel tools. Parallelization cuts research time up to 90% for complex queries.

Grep: tool call execution loop, concurrent execution primitives (e.g., `Promise.all`, `asyncio.gather`, `withTaskGroup`).
Score: 0 = always sequential | 5 = some parallel paths | 10 = all independent tools executed concurrently.

---

**A7 — Idempotent Tools**
Tool calls are safe to retry without side effects. For write operations, use idempotency keys. For read operations, cache aggressively. Tools that mutate state must be explicitly marked as non-idempotent and excluded from automatic retry.

Score: 0 = non-idempotent tools in retry paths | 10 = all tools idempotent or explicitly guarded.

---

**A8 — Feedforward vs. Feedback Control Separation** *(Martin Fowler, 2026)*
Distinguish two categories of harness controls:
- **Guides (feedforward):** Steer agent behavior preemptively — documentation injected into context, rule files, templates, output format constraints, system prompts.
- **Sensors (feedback):** Monitor outputs and enable self-correction — linters, type checkers, test runners, custom validators. Most effective when producing *LLM-consumable output* (error messages formatted as self-correction instructions), not just human-readable logs.

Computational sensors (deterministic, fast, cheap) should run on every iteration. Inferential sensors (LLM-based, slow, expensive) should be reserved for final output or async quality checks.

Grep: system prompt injection patterns, linter/validator output format, computational vs inferential validation split.
Score: 0 = no explicit separation | 5 = some guides or sensors but not both | 10 = explicit feedforward/feedback split with LLM-consumable sensor output.

---

**A9 — Configuration-Driven Model Routing** *(2026)*
Multi-provider and task-based routing should be driven by configuration, not hardcoded in application logic. Switching providers or optimizing cost should require only a config change, not a deployment. This enables A/B testing models in production and continuous cost optimization as new models release. Portkey and LiteLLM implement this at the infrastructure level.

Grep: hardcoded model names in source (flag each one), config files for model selection, feature flags for provider routing.
Score: 0 = all model names hardcoded | 5 = some config-driven routing | 10 = fully config-driven with zero hardcoded model names.
