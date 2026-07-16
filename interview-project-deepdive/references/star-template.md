# STAR-T Answer and Mentor Templates

This reference defines the answer format, zero-basics explanation cards, logic-chain template, company-style differences, safe ownership phrasing, and mock-interview feedback signals.

## 1. STAR-T Answer Format

Use STAR-T for project and experience answers.

| Part | Share | Purpose | Requirements |
|---|---:|---|---|
| S - Situation | ~10% | Set project background and role | 1-2 sentences; state project context and candidate role. |
| T - Task | ~5% | State the core challenge | 1 sentence; name the problem to solve. |
| A - Action | ~50% | Explain implementation and decisions | 2-4 ordered steps; include code-level, config-level, or process-level evidence. |
| R - Result | ~15% | Prove impact | Use real metrics when available; otherwise describe verification method and avoid invented numbers. |
| T - Technical depth | ~20% | Show depth and trade-offs | Explain principle, edge cases, alternatives, and why the chosen design fit the project. |

### Field Names

Use these exact labels in generated answer files:

- **S-Background**
- **T-Task**
- **A-Actions**
- **R-Result**
- **T-Technical depth**
- **Evidence source**
- **Assumptions or safe wording**

### Example

This is a style example only. Do not copy its numbers unless they are supported by the user's evidence.

**S-Background**: In an API gateway project, the system needed to route requests to multiple backend services. My role was to work on the routing and configuration update path.

**T-Task**: The challenge was to update routes dynamically without adding visible latency or interrupting in-flight requests.

**A-Actions**:
1. Stored the routing table in an atomic read path so request handling did not need a lock.
2. Built new route snapshots with Copy-on-Write before replacing the active table.
3. Serialized configuration updates to avoid partial state.
4. Verified the behavior with latency measurements, update tests, and rollback checks.

**R-Result**: If real measurements exist, cite them directly. If not, say: "The design can be verified by comparing P95/P99 latency before and after route updates and checking whether in-flight requests fail during update windows."

**T-Technical depth**: The trade-off is higher temporary memory usage during Copy-on-Write in exchange for a fast read path. Compared with a coarse RWMutex, this is better when reads are frequent and configuration writes are rare.

**Evidence source**: `router/hotswap.go`, route update tests, or the user's project description.

**Assumptions or safe wording**: If the candidate did not personally implement the whole feature, use "I participated in / I was responsible for the part that..." rather than claiming full ownership.

## 2. Safe Ownership Phrasing

Use this section when the candidate is unsure, did not build the whole project, or only understands part of the implementation.

| Situation | Unsafe wording | Safer wording |
|---|---|---|
| Candidate did not implement the full module | "I designed the whole system." | "I participated in this module and focused on understanding/implementing {specific part}." |
| Candidate only read the code later | "I wrote this feature." | "I studied this implementation and can explain its design. My own work was {actual contribution}." |
| No real metrics | "Performance improved by 300%." | "We would verify this by measuring {metric}; I should not claim a number without test data." |
| Unclear technical detail | "It works because of the underlying principle." | "My current understanding is {explanation}; I would verify it by checking {source/test/log}." |
| Team contribution | "I did everything." | "The team delivered the project; my main contribution was {specific action/evidence}." |

When coaching, help the user sound prepared and honest. Do not encourage false ownership.

## 3. Company Style Differences

| Dimension | Big Tech Style | State-Owned / Structured Company Style |
|---|---|---|
| Opening | Start with the technical challenge quickly. | Start with background, goal, role, and delivery process. |
| Depth | Emphasize trade-offs, bottlenecks, failure modes, and alternatives. | Emphasize stability, maintainability, teamwork, and standardized process. |
| Metrics | Prefer concrete latency, throughput, cost, defect, or reliability numbers when real. | Prefer stable operation, acceptance, maintainability, and delivery quality when metrics are absent. |
| Tone | Confident and technically opinionated. | Steady, structured, modest, and team-aware. |
| English terms | Keep common terms such as Redis, MVCC, GC, React Fiber. | Use Chinese explanations first, with English technical terms when needed. |

## 4. Common Answer Pitfalls

- Situation and Task are too long: start with the project and challenge, then move quickly to actions.
- Actions are vague: add specific files, APIs, configs, tests, commands, or design decisions.
- Results are invented: use real numbers only; otherwise explain how to measure.
- Technical depth is memorized: connect principles to this project's actual scenario.
- Tool credit replaces candidate thinking: explain the candidate's analysis, decision, or verification.
- Team ownership is distorted: separate team delivery from personal contribution.

## 5. Zero-Basics Glossary Card

Use this exact field set in `answers/glossary.md`.

```markdown
### {term}

**Plain definition**: {one sentence in simple language}
**Why it matters**: {problem it solves}
**How it works**: {simple mechanism plus project context}
**Analogy**: {life analogy only if it clarifies the concept}
**Interview usage**: {when to mention it proactively}
**Common confusion**: {wrong understanding} vs {correct understanding}
**Related concepts**: Basic: {prerequisites} | Same level: {related terms} | Deeper: {advanced topics}
**Evidence source**: {resume bullet, code path, user statement, or assumption}
```

### Example: Redis Cache Penetration

**Plain definition**: Cache penetration means requests repeatedly ask for data that does not exist, so the cache cannot help and the database receives the traffic.

**Why it matters**: A large volume of nonexistent keys can overload the database.

**How it works**: Normal requests check cache first, then database. With penetration, every request misses the cache because the data does not exist. Common defenses include caching empty values and Bloom filters.

**Analogy**: Like many people asking a librarian for books that are not in the library; the librarian keeps walking to the shelves unless there is a quick "not available" list.

**Interview usage**: Mention it when discussing Redis, high concurrency, database protection, or API abuse.

**Common confusion**: Penetration means nonexistent data; breakdown means one hot key expires; avalanche means many keys expire together.

**Related concepts**: Basic: cache hit/miss | Same level: cache breakdown, cache avalanche | Deeper: Bloom filter false positives, RedisBloom.

**Evidence source**: Cite the project cache module, API design, or user statement if available.

## 6. Logic Chain Template

Use this exact field set in `answers/logic-chains.md`.

```markdown
### {knowledge point}

**Project location**: {module, file, feature, or user statement}
**Prerequisites**: {concepts the candidate should understand first}
**Related concepts**:

| Concept | Relationship | Explanation |
|---|---|---|
| {A} | Compare | {difference} |
| {B} | Depends on | {dependency} |
| {C} | Extends to | {extension} |

**Knowledge path**: {current topic} -> {prerequisite/parallel/advanced topics}
**Interview narrative**: If asked about {question}, answer {core point}, then extend to {deeper point}.
**Evidence source**: {resume bullet, code path, user statement, or assumption}
```

## 7. Mock Interview Feedback Signals

| Candidate signal | Interviewer follow-up |
|---|---|
| "We optimized it." | "What exactly did you optimize, and how did you measure it?" |
| "This solution is good." | "What alternatives did you compare, and what trade-off did you accept?" |
| "In theory..." | "Did you verify it in this project? With what test, metric, or log?" |
| "The framework handled it." | "How does the framework implement that behavior internally?" |
| "We added security protection." | "How might an attacker bypass it?" |
| Short or vague answer | Ask for a concrete file, interface, data flow, or example. |
| Strong answer | Probe deeper principles, edge cases, and redesign options. |
