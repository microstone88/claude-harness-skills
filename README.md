# Claude Code Harness Skills

Two production-grade [Claude Code](https://claude.ai/code) skills for engineering teams building AI-powered applications and maintaining high-quality codebases.

---

## Skills

### 1. `agent-harness-review` — AI Agent Harness Engineering Review

> **"Agent = Model + Harness."** Two teams using the same LLM see 60% vs 98% task completion rates based purely on harness quality. Token usage explains 80% of performance variance. Model selection matters far less than harness engineering.

Audits any production codebase that wraps LLM calls across **6 dimensions and 42 named patterns**:

| Dimension | Patterns | What It Covers |
|-----------|----------|----------------|
| Resilience | R1–R7 | Retry, circuit breakers, fallbacks, timeouts, multi-provider, risk-based guardrails |
| State Management | S1–S7 | FSMs, slot filling, checkpointing, rainbow deployments |
| Context Engineering | C1–C6 | Token management, memory layers, observation masking, agent-authored memory |
| Output Quality | Q1–Q5 | Schema validation, guardrails, LLM-as-judge, failure-to-test |
| UX Patterns | U1–U8 | Streaming, TTFT, error UX, streaming/schema two-phase protocol |
| Architecture | A1–A9 | Routing, multi-provider, config-driven models, feedforward/feedback separation |

**Use when:** shipping AI features, adding LLM providers, post-incident review, or periodic fitness checks.

---

### 2. `harness-design-review` — General Software Harness Design Review

A language/framework-agnostic structured review for any software project. Based on Martin Fowler's harness engineering principles and Ford/Parsons/Kua's fitness function-driven development.

Evaluates across **6 dimensions**:

| Dimension | What It Measures |
|-----------|-----------------|
| Architecture Fitness | Layering, DI, module boundaries, circular deps |
| Maintainability | Naming, complexity, dead code, comment quality |
| Behavior / Testability | Coverage, test quality, error path coverage |
| Security | Secrets, input validation, OWASP Top 10, CVEs |
| Observability | Structured logging, tracing, metrics, alerting |
| Deployment Fitness | CI/CD pipeline, rollback, DORA proxy metrics |

**Use when:** before major refactors, after large PRs, onboarding to a module, or periodic codebase fitness checks.

---

## Installation

### Option 1: Copy to your Claude skills directory

```bash
cp -r agent-harness-review ~/.claude/skills/
cp -r harness-design-review ~/.claude/skills/
```

### Option 2: Install via Claude Code plugin system

If you use a plugin marketplace (e.g., everything-claude-code), drop these skill directories into your plugin's `skills/` folder.

---

## Usage

Once installed, invoke from Claude Code:

```
/agent-harness-review                        # Audit full AI agent codebase
/agent-harness-review src/llm               # Scope to a specific module

/harness-design-review                       # Full codebase review
/harness-design-review src/auth             # Scope to a module
/harness-design-review --quick              # Architecture + Security only (5 min)
```

Both skills produce a scored report with findings classified by user-visible leverage (HIGH / MEDIUM / LOW) and sprint-sized recommended next steps.

---

## Skill Structure

Each skill follows the [Claude Code skill specification](https://claude.ai/code):

```
skill-name/
├── SKILL.md              # Core workflow, trigger conditions, output template
└── references/
    └── *.md              # Detailed patterns/checklists (loaded on demand)
```

The `SKILL.md` body is kept lean (<5k words). Detailed pattern references are loaded only when needed, following the progressive disclosure principle.

---

## Research Basis

### agent-harness-review
- [Building Effective AI Agents — Anthropic](https://resources.anthropic.com/building-effective-ai-agents)
- [Effective Context Engineering — Anthropic Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- [How we built our multi-agent research system — Anthropic Engineering](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Harness engineering for coding agent users — Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- [Retries, Fallbacks, and Circuit Breakers in LLM Apps — Maxim AI](https://www.getmaxim.ai/articles/retries-fallbacks-and-circuit-breakers-in-llm-apps-a-production-guide/)
- [Your Agent Needs a Harness, Not a Framework — Inngest](https://www.inngest.com/blog/your-agent-needs-a-harness-not-a-framework)

### harness-design-review
- [Harness Engineering for Coding Agents — Martin Fowler / Birgitta Böckeler](https://martinfowler.com/articles/harness-engineering.html)
- [Building Evolutionary Architectures — Ford, Parsons, Kua, Sadalage (O'Reilly)](https://nealford.com/books/buildingevolutionaryarchitectures.html)
- [Fitness Function-Driven Development — Thoughtworks](https://www.thoughtworks.com/en-us/insights/articles/fitness-function-driven-development)
- [DORA Four Keys](https://dora.dev/guides/dora-metrics-four-keys/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## Contributing

Improvements, new patterns, and language-specific grep targets are welcome. Open a PR with:
- A clear description of the pattern or improvement
- Source/research backing for any new statistics
- Scoring rubric if adding a new named pattern

---

## License

MIT
