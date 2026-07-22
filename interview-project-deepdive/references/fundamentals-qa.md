# Technical Fundamentals and Bagu-Style Q&A

Use this reference when the user asks for technical fundamentals questions, Chinese "bagu" questions, common basics, 408-style basics, answer keys, or mock-interview variants based on a resume, project, JD, or previous interview performance.

## Mode Selection

Use this mode when the user asks for:

- At least 10 common fundamentals questions and answers.
- Bagu-style questions based on resume skills or project technologies.
- JD-based basics questions.
- Mock interview questions that include fundamentals and variants.
- A study list for technologies written on the resume.

In quick mode, output only the fundamentals Q&A requested. In full workspace mode, generate the optional files under `questions/` and `answers/` without replacing project deep-dive questions or STAR-T coached answers.

## Input Priority

Prefer evidence in this order:

1. Resume skills, project bullets, and claimed responsibilities.
2. Project source evidence: manifests, imports, configs, modules, APIs, tests, and deployment files.
3. Project deep-analysis report or project profile.
4. Target role or JD requirements.
5. Interview questions, coached answers, and mock interview logs.
6. User-provided clarifications.

Every question must map to at least one evidence source or be marked as a JD/role-based suggestion.

## Quantity and Coverage

- Generate at least 10 questions by default.
- Expand beyond 10 when there are multiple core technologies, important JD requirements, or weak mock-interview fundamentals.
- Avoid padding with unrelated textbook questions. If evidence is thin, say which extra questions are role-based rather than project-proven.
- Prefer high-frequency basics before niche expert topics.

Recommended distribution:

| Source signal | Suggested coverage |
|---|---|
| Resume core skills | 30-40% |
| Project core technologies | 30-40% |
| JD/target role requirements | 10-20% |
| Mock interview weak points | 10-20% |

## Question Types

Cover a useful mix of:

- Definition: What is X?
- Principle: How does X work internally?
- Project use: Where did this project use X, and why?
- Comparison: X vs Y, or solution A vs B.
- Failure mode: What can go wrong and how to handle it?
- Edge case: What happens under concurrency, large data, timeout, invalid input, or dependency failure?
- Framework/source mechanism: What does the framework do behind the scenes?
- Variant follow-up: If the interviewer changes one condition, how should the answer change?

## Output Files

When writing files in a full workspace, use:

- `questions/fundamentals-questions.md`: question list, categories, difficulty, evidence, and variants.
- `answers/fundamentals-q-and-a.md`: answer key with zero-basics explanation, project link, traps, and safe wording.

In quick mode, provide the same structure directly in the response.

## Question List Template

```markdown
# Technical Fundamentals Questions

> Generated at: {YYYY-MM-DD HH:mm}
> Minimum requested: 10
> Total generated: {N}
> Source basis: {resume / project / JD / mock interview / mixed}

## Coverage Map

| Technology or topic | Evidence source | Question count | Risk level |
|---|---|---:|---|
| {tech} | {resume bullet / code path / JD / mock log} | {count} | {low/medium/high} |

## Questions

| # | Topic | Question | Type | Difficulty | Company style | Evidence source |
|---|---|---|---|---|---|---|
| 1 | {topic} | {question} | {definition/principle/project/comparison/failure/variant} | {basic/common/deep/challenge} | {big tech/state-owned/general} | {source} |

## Variants for Mock Interviews

| Original question | Variant follow-up | When to ask |
|---|---|---|
| {question} | {variant} | {after weak answer / after strong answer / big-tech depth / state-owned basics} |
```

## Answer Template

```markdown
# Technical Fundamentals Q&A

## Q{n}. {question}

**Topic**: {technology_or_concept}
**Question type**: {definition/principle/project/comparison/failure/variant}
**Difficulty**: {basic/common/deep/challenge}
**Company style**: {big tech/state-owned/general}
**Evidence source**: {resume bullet / code path / JD / mock log / role-based suggestion}

### Short Interview Answer

{A direct 30-60 second answer.}

### Deeper Explanation

{Principle, mechanism, edge cases, and trade-offs.}

### Zero-Basics Explanation

{Explain the term as if the learner has no background, then bridge to normal developer detail.}

### Project Connection

{Where it appears or why it matters in the candidate's project. If not verified, say "not verified in the project; role/JD-based preparation topic".}

### Common Traps

- {wrong answer or misconception}
- {missing edge case}

### Follow-Up Variants

- {variant question}
- {harder follow-up}
- {state-owned/structured version}

### Safe Answer If Unsure

{Honest wording that avoids pretending. Include how to verify or study it.}
```

## Company Style Guidance

### Big Tech

- Ask deeper internals, source/framework mechanisms, performance, concurrency, failure modes, and trade-offs.
- Prefer "why", "how", "what if", and "compare alternatives" questions.
- Reward answers that connect fundamentals to real project design and verification.

### State-Owned / Structured Company

- Ask accurate definitions, complete knowledge systems, 408-style basics, engineering process, stability, and teamwork relevance.
- Prefer clear, formal, step-by-step answers.
- Reward stable expression and correct basic terminology over flashy depth.

## Resume and Mock Interview Coordination

- Treat every resume skill as a possible fundamentals question source.
- If the candidate cannot answer a fundamentals question behind a resume claim, mark the resume claim as `soften`, `move to familiar`, `remove`, or `learn first`.
- If a fundamentals answer becomes strong and evidence-backed, it can strengthen the related resume bullet.
- During mock interviews, ask variants based on answer quality:
  - Strong answer: ask mechanism, edge case, or project trade-off.
  - Medium answer: ask for project evidence or a concrete example.
  - Weak answer: narrow to a basic definition and record the study gap.

## Safety Rules

- Do not claim the project used a technology unless repository evidence, resume text, or user statements support it.
- Do not invent performance metrics, test results, production scale, awards, or personal ownership.
- Mark unsupported but useful topics as role/JD-based preparation, not project evidence.
- Keep answer strength aligned with the candidate's likely ability; provide safe wording when knowledge is uncertain.
