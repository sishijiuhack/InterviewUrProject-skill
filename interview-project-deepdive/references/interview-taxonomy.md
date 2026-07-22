# Interview Taxonomy

Use this reference when selecting question categories, adapting weights, or matching big-tech versus state-owned/company-style interview expectations.

## Categories

| # | Category | Default Weight | Evaluates | Typical Rounds |
|---|---|---:|---|---|
| 1 | Domain Skills | 30% | Depth in the candidate's main direction | Technical rounds |
| 2 | Project Deep Dive | 25% | Architecture, ownership, decisions, trade-offs, retrospection | First and second rounds |
| 3 | CS Fundamentals | 20% | Data structures, OS, networking, databases, language basics | First round, written tests |
| 4 | System Design | 10% | Scalability, reliability, performance, observability | Second and later rounds |
| 5 | Behavioral | 10% | Communication, teamwork, problem solving, learning | Cross-functional and HR rounds |
| 6 | Comprehensive Quality | 5% | Stability, values, motivation, professionalism | HR and state-owned/company-style rounds |

## Adaptive Weights

Adjust weights from the defaults rather than using a fixed distribution.

| Candidate Signal | Adjustment |
|---|---|
| Campus/new grad | Raise CS Fundamentals to 25-30%; lower System Design to 5-8%. |
| 3+ years experience | Raise Project Deep Dive to 30-35%; reduce pure fundamentals to 10-15%. |
| Security, AI, infra, or other specialist track | Raise Domain Skills to 35-40%. |
| Back-end or full-stack target | Raise System Design to 15-20%. |
| Targeting state-owned/company-style interviews | Raise Comprehensive Quality to 10-15%; include fundamentals and stability questions. |
| Targeting big tech | Raise Domain Skills, Project Deep Dive, and System Design; keep Comprehensive Quality low. |
| Strong project evidence | Ask more project-specific depth and trade-off questions. |
| Weak project evidence | Use fundamentals and guided project reconstruction to avoid overclaiming. |

Example for a 2026 security new grad targeting both big tech and state-owned companies:

| Category | Weight |
|---|---:|
| Domain Skills: Security | 35% |
| CS Fundamentals | 25% |
| Project Deep Dive | 20% |
| Behavioral | 10% |
| Comprehensive Quality | 8% |
| System Design | 2% |

Example for a 3-year Java back-end candidate targeting big tech:

| Category | Weight |
|---|---:|
| Project Deep Dive | 30% |
| Domain Skills: Back-end | 25% |
| System Design | 15% |
| CS Fundamentals | 15% |
| Behavioral | 10% |
| Comprehensive Quality | 5% |

## Company Style Differences

| Dimension | Big Tech | State-Owned / Structured Company |
|---|---|---|
| Technical basics | Bottom-up principles, implementation details, edge cases | Accurate concepts, complete knowledge system, 408-style fundamentals |
| Project deep dive | "Why this design? What trade-off? What if traffic grows 100x?" | "What was the background? What did you do? What technology was used?" |
| System design | High concurrency, availability, distributed systems, scaling | Stability, security, compliance, maintainability |
| Algorithms | LeetCode Medium-Hard, optimal solution, complexity | Core data structures and common algorithms |
| Behavioral | Technical conflict, ownership, learning under pressure | Motivation, stability, teamwork, career plan |
| Follow-up style | Sharp, chained, stress-testing | Structured, warmer, breadth-oriented |
| Language | Chinese with English technical terms | Mostly Chinese, clearer and more formal |
| Comprehensive quality | Rarely central | Often important |

## Domain Topic Map

### Back-end

- Java: JVM memory model, GC algorithms, synchronized, volatile, AQS, Spring Boot auto-configuration, IOC/AOP.
- Go: goroutine scheduling, GMP, channel internals, context cancellation, memory escape, GC.
- Python: GIL, asyncio, decorators, generators, memory model, FastAPI/Django internals.
- Databases: MySQL B+Tree indexes, MVCC, transactions, locks, isolation levels, query plans.
- Cache and middleware: Redis data structures, persistence, cache penetration/breakdown/avalanche, distributed locks, message queues.
- API and networking: HTTP/TLS, gateway design, authentication, idempotency, rate limiting.

### Front-end

- React: Fiber, hooks, closure traps, reconciliation, rendering performance, concurrent features.
- Vue: reactivity, Proxy/defineProperty, VNode, compiler optimization, lifecycle.
- Browser: event loop, rendering pipeline, reflow/repaint, memory leaks, security.
- Build tools: Vite, Webpack, HMR, tree shaking, code splitting.
- Engineering: component design, state management, testability, accessibility, monitoring.

### Security

- OWASP Top 10: root cause, exploitation path, prevention, bypass thinking.
- SSRF: URL parser differences, DNS rebinding, redirects, cloud metadata risks.
- SQL injection: boolean/time blind injection, prepared statements, second-order injection.
- XSS: reflected/stored/DOM XSS, CSP, rich text sanitization.
- Auth: JWT pitfalls, session fixation, OAuth/OIDC flow risks.
- CTF to enterprise: explain what transfers to real security work and what does not.

### AI / ML

- Model basics: overfitting, regularization, optimization, evaluation metrics.
- Deep learning: Transformer, attention, embeddings, fine-tuning, LoRA, RLHF.
- LLM engineering: prompt design, retrieval, chunking, evaluation, deployment, latency and cost.
- MLOps: data leakage, monitoring, model drift, A/B testing, rollback.

## Project Deep-Dive Question Patterns

- Architecture: Why choose this language/framework/database? What alternatives did you compare?
- Ownership: Which module did you personally design or implement? What exact files or interfaces changed?
- Difficulty: What was the hardest bug or bottleneck? How did you locate and verify it?
- Trade-off: What did you sacrifice? Why was it acceptable in this context?
- Reliability: What happens if a dependency fails, traffic spikes, or data becomes inconsistent?
- Observability: Which metrics, logs, traces, or tests prove the solution works?
- Retrospection: If rebuilding today, what would you change and why?

## Fundamentals / Bagu-Style Question Patterns

Use `references/fundamentals-qa.md` when the user asks for fundamentals Q&A, bagu-style questions, common basics, 408-style basics, answer keys, or mock-interview variants.

- Generate at least 10 fundamentals questions when requested; expand when multiple core technologies appear in the resume, project, or JD.
- Map every question to a resume skill, project evidence source, JD requirement, mock-interview weakness, or clearly marked role-based suggestion.
- Prefer high-frequency basics tied to the candidate's direction over unrelated textbook lists.
- Include variants that can be used in mock interviews.

Common patterns:

- Definition: What is {concept}, and what problem does it solve?
- Principle: How does {concept} work internally?
- Project use: Where did this project use {concept}, and why was it appropriate?
- Comparison: Compare {concept A} and {concept B}; when would you choose each?
- Failure mode: What can go wrong with {technology}, and how would you troubleshoot it?
- Edge case: What happens under concurrency, timeout, large data, invalid input, or dependency failure?
- Framework mechanism: What does {framework} do behind the scenes?
- Variant: If the interviewer changes {condition}, how should the answer change?

## Difficulty Labels

| Label | Meaning | Expected Pass Rate |
|---|---|---:|
| Basic | Should answer fluently | ~100% |
| Common | Good preparation is enough | ~80% |
| Deep | Requires real understanding and practice | ~50% |
| Challenge | Strong answer becomes a highlight | ~20% |
| Expert | Only deep specialists usually answer well | ~5% |

## Scoring Dimensions

| Dimension | Big Tech Emphasis | State-Owned / Structured Company Emphasis |
|---|---:|---:|
| Technical depth | Very high | Medium |
| Project ownership | Very high | Medium-high |
| Fundamentals | High | Very high |
| Communication | High | Very high |
| Engineering discipline | High | High |
| System thinking | High for experienced roles | Medium |
| Stability and values | Medium | Very high |
