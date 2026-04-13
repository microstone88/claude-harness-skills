# Harness Design Review — Dimension Reference

Detailed checklists, scoring rubrics, and the 11 Engineering Excellence Pillars for the harness design review.

---

## Scoring Rubric (Applies to All Dimensions)

| Score | Meaning |
|-------|---------|
| 0–3 | Dimension absent or fundamentally broken |
| 4–6 | Partial implementation, key gaps remain |
| 7–8 | Solid implementation with minor issues |
| 9–10 | Production-hardened, all checks pass |

---

## Dimension 1: Architecture Fitness — Detailed Checks

### Layer Boundary Verification

For each layer transition, check that the calling layer only references the interface/protocol, never the concrete implementation:

| Transition | What to Verify |
|------------|----------------|
| Presentation → Business Logic | No direct instantiation of service classes in views/controllers |
| Business Logic → Data Layer | Repository pattern used; no raw DB queries in business logic |
| Data Layer → External | All external calls through typed client interfaces, not raw HTTP |

### Dependency Injection Patterns

| Anti-Pattern | Correct Pattern |
|-------------|-----------------|
| `new ServiceImpl()` inside class | Constructor/parameter injection |
| Service locator `Container.resolve(ServiceType)` | Explicit dependency in constructor signature |
| Singleton accessed directly (`Service.shared`) as default param | Protocol-typed parameter with injectable default |
| Circular dependency between modules | Introduce interface/event boundary |

### File Size and Cohesion

- **Flag:** Files >300 lines (default threshold — adjust to project convention)
- **Flag:** Files with names ending in `Manager`, `Utils`, `Helper` — these often indicate mixed responsibilities
- **Flag:** Classes with >10 public methods — candidate for decomposition
- **Check:** Each file's responsibility can be stated in a single sentence

### Concurrency / Thread Safety (when applicable)

- Mutable shared state accessed from multiple threads uses appropriate synchronization
- Async functions do not block the main/UI thread
- Race conditions identified and documented where they exist by design

---

## Dimension 2: Maintainability — Detailed Checks

### Naming Quality Rubric

| Score | Criteria |
|-------|----------|
| 0–3 | Single-letter variables outside closures, cryptic abbreviations, inconsistent casing |
| 4–6 | Mostly consistent but some vague names (`data`, `info`, `temp`, `stuff`) |
| 7–8 | Consistent, descriptive names; minor exceptions in test code |
| 9–10 | Every name communicates intent; no disambiguation needed from context |

### Complexity Thresholds

| Metric | Warning | Critical |
|--------|---------|----------|
| Function length (lines) | >50 | >100 |
| Nesting depth | >3 | >5 |
| Parameters per function | >4 | >7 |
| Cyclomatic complexity | >10 | >20 |
| Class/file length (lines) | >300 | >500 |

### Comment Quality Checks

- **Correct:** `// Normalize scores to [0,1] before weighted average — raw values are on different scales`
- **Incorrect (redundant):** `// Increment counter` above `counter++`
- **Correct for API boundary:** `/// Returns the nearest matching item, or nil if the collection is empty`
- **Flag:** Any `// TODO` or `// FIXME` older than 30 days — either address or convert to tracked issue

### Dead Code Identification

To find dead code across language ecosystems:

```bash
# JavaScript/TypeScript
npx ts-prune            # Unused exports
npx knip                # Unused files, deps, exports

# Python
python -m vulture .     # Unused code

# Go
staticcheck ./...       # Includes unused analysis

# Ruby
bundle exec debride .

# Java/Kotlin
# Use IntelliJ's "Analyze > Run Inspection by Name > Unused declaration"
```

---

## Dimension 3: Behavior / Testability — Detailed Checks

### Test Pyramid Shape

A healthy test suite has roughly:
- 70–80% unit tests (fast, isolated, many)
- 15–20% integration tests (test boundaries between components)
- 5–10% E2E/contract tests (test full user flows)

Flag if the pyramid is inverted (more E2E than unit) or if integration tests are absent.

### Test Quality Checklist

For each test file spot-checked:

- [ ] Test names describe behavior, not implementation (`test_returns_empty_when_no_results` not `test_method_1`)
- [ ] Each test has a single assertion focus (Arrange → Act → Assert)
- [ ] No `sleep()` / `time.sleep()` / `Thread.sleep()` — use async testing primitives or time injection
- [ ] No hardcoded timestamps or randomness without seeding
- [ ] Mocks reset between tests (no test order dependencies)
- [ ] Tests do not share mutable global state

### Coverage Gap Table Template

| Module/Class | Has Tests | Coverage | Notes |
|--------------|-----------|----------|-------|
| `src/auth/AuthService` | ✅ | ~80% | Missing error path for expired tokens |
| `src/payment/PaymentProcessor` | ❌ | 0% | Critical path, no tests |
| `src/utils/DateFormatter` | ✅ | ~95% | |

### Integration Test Isolation

Verify that:
- Unit tests do not make real network calls (mock all external I/O)
- Integration tests that hit real databases/APIs are in a separate test suite
- Integration tests are excluded from default `npm test` / `pytest` / `go test ./...` runs, or use build tags/marks to gate them

---

## Dimension 4: Security — Detailed Checks

### Secrets Discipline

**What to search for (adapt patterns to your language/framework):**

```bash
# General patterns to flag
grep -rn "password\s*=\s*['\"]" src/
grep -rn "api_key\s*=\s*['\"]" src/
grep -rn "sk-\|AIza\|ghp_\|xoxb-" src/
grep -rn "Bearer [A-Za-z0-9]" src/
grep -rn "-----BEGIN" src/          # Private keys
```

**Correct approach by secret type:**

| Secret Type | Correct Storage |
|-------------|----------------|
| API keys | Environment variables, AWS Secrets Manager, Vault |
| Database passwords | Environment variables, never in config files |
| JWT secrets | Environment variables, rotated regularly |
| OAuth client secrets | Environment variables, gitignored |
| SSH keys | System keychain, never in source |

### Input Validation Checklist

- [ ] SQL queries use parameterized statements / ORM (no string concatenation)
- [ ] User input is length-bounded before storage or processing
- [ ] File paths from user input are canonicalized and validated against allowlisted directories
- [ ] HTML output is escaped (no raw user content inserted into templates)
- [ ] JSON/XML from external sources is validated against a schema before use
- [ ] Command-line arguments never passed directly to shell execution functions

### OWASP Top 10 Quick Check

| # | Category | Quick Check |
|---|----------|-------------|
| A01 | Broken Access Control | Auth checks before every protected operation; no IDOR |
| A02 | Cryptographic Failures | TLS everywhere; no MD5/SHA1 for security; secrets not in logs |
| A03 | Injection | Parameterized queries; no `eval()`; no shell injection paths |
| A04 | Insecure Design | Threat model exists; trust boundaries documented |
| A05 | Security Misconfiguration | Debug mode off in prod; default credentials changed; no unused ports |
| A06 | Vulnerable Components | `npm audit` / `pip audit` / `govulncheck` clean |
| A07 | Auth Failures | MFA available; session timeout; rate limiting on login |
| A08 | Software Integrity | Dependencies pinned with lock files; supply chain checks |
| A09 | Logging Failures | Sensitive data not logged; security events logged with context |
| A10 | SSRF | URL allowlist for outbound requests; no user-controlled URLs to internal services |

---

## Dimension 5: Observability — Detailed Checks

### Structured Logging

- [ ] All log statements use structured format (JSON or key=value), not bare string interpolation
- [ ] Log levels used consistently: DEBUG for diagnostic, INFO for events, WARN for recoverable issues, ERROR for failures
- [ ] No sensitive data (passwords, tokens, PII) in log output
- [ ] Request/correlation ID present in all logs for a given request lifecycle

### Tracing

- [ ] Distributed trace context propagated across service calls (W3C TraceContext or equivalent)
- [ ] Database queries appear as spans in traces (not hidden "black boxes")
- [ ] External API calls instrumented with outcome (success/failure, latency)
- [ ] Background jobs/queue workers propagate trace context from producer to consumer

### Metrics and Alerting

The minimum viable metrics set for any service:

| Metric | Type | Why |
|--------|------|-----|
| Request rate (RPS) | Counter | Baseline for anomaly detection |
| Error rate (4xx, 5xx) | Counter | Primary health signal |
| Request latency (p50, p95, p99) | Histogram | User experience proxy |
| Queue depth (if applicable) | Gauge | Backpressure signal |
| DB/cache latency (p95) | Histogram | Dependency health |

---

## Dimension 6: Deployment Fitness — Detailed Checks

### CI/CD Pipeline Audit

| Gate | Passing | Notes |
|------|---------|-------|
| Unit tests | | |
| Integration tests | | |
| Linting / formatting | | |
| Type checking | | |
| Dependency vulnerability scan | | |
| Secret scan | | |
| Coverage threshold enforcement | | |
| Docker build (if applicable) | | |

### Rollback Readiness

- [ ] Rollback procedure documented (not just "revert the deploy")
- [ ] Database migrations are reversible (down migrations exist and are tested)
- [ ] Feature flags available for high-risk changes
- [ ] Previous artifact/image retained for at least 2 deploys
- [ ] Rollback tested in staging within the last quarter

### DORA Proxy Metrics

| Metric | Target | Current |
|--------|--------|---------|
| Deployment frequency | ≥1/week | |
| Lead time for change | <1 day | |
| Change failure rate | <15% | |
| Mean time to recovery | <1 hour | |

---

## The 11 Engineering Excellence Pillars

Use this as a harness fitness gap checklist. For each pillar, identify whether the current state is a **Guide** (documented convention), a **Sensor** (automated enforcement), both, or neither.

| Pillar | Guide Exists? | Sensor Exists? | Gap |
|--------|--------------|----------------|-----|
| Planning & Requirements | | | |
| Discoverability & Docs | | | |
| Developer Environment | | | |
| Development Process (TDD, PR workflow) | | | |
| Build Process | | | |
| Quality & Resilience Testing | | | |
| Deployment Process | | | |
| Security & Governance | | | |
| Metrics & Insights | | | |
| Incident Management | | | |
| Learning & Development | | | |

For each "neither" cell, recommend either:
- A **Guide** to add: architecture decision record (ADR), CONVENTIONS.md section, CLAUDE.md rule
- A **Sensor** to add: CI check, pre-commit hook, custom linting rule, scheduled audit script
