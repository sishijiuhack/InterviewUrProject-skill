# Mock Interview Rubric

Use this reference when running mock interviews, assigning scores, writing feedback, or generating `simulation/evaluation-report.md`.

## Evaluation Dimensions

| Dimension | What to evaluate | Strong signals | Risk signals |
|---|---|---|---|
| Project depth | Understanding of real project design and implementation | Can trace data flow, cite files, explain decisions and trade-offs | Vague project story, cannot locate own contribution |
| CS fundamentals | Language, OS, network, database, algorithm basics | Explains concepts accurately and connects them to project use | Memorized definitions, confused core concepts |
| Domain skills | Role-specific depth such as back-end, front-end, security, AI | Handles practical scenarios and deeper follow-ups | Only knows tool names, cannot explain why or how |
| System thinking | Scalability, reliability, observability, failure handling | Discusses bottlenecks, metrics, rollback, alternatives | Ignores failure cases or traffic/data growth |
| Communication | Structure, clarity, pacing, and interviewer interaction | Answers directly, uses STAR-T, clarifies assumptions | Long setup, no conclusion, misses the question |
| Authenticity / ownership | Truthful scope of work and evidence-backed claims | Separates team work from personal contribution | Overclaims, invents metrics, blames teammates |

## Fundamentals / Bagu-Style Drills

Use `references/fundamentals-qa.md` when a mock interview includes technical fundamentals, bagu-style questions, common basics, 408-style basics, or variants.

Evaluate fundamentals answers on:

| Dimension | Strong signals | Risk signals |
|---|---|---|
| Concept accuracy | Defines the term correctly and avoids common confusion | Gives a memorized but wrong or incomplete definition |
| Mechanism depth | Explains how it works internally at an appropriate level | Only names tools or keywords |
| Project connection | Connects the concept to a verified project use or says it is role/JD-based | Pretends the project used it without evidence |
| Edge cases | Mentions failure modes, concurrency, scale, security, or invalid input when relevant | Cannot handle simple variants |
| Safe uncertainty | Admits uncertainty and gives a verification or study path | Guesses confidently or fabricates details |

Follow-up strategy:

- Strong answer: ask internals, trade-offs, source/framework mechanism, or production failure.
- Medium answer: ask for a project example or comparison with an alternative.
- Weak answer: narrow to a definition, then record the topic as a study gap.
- Unsupported resume skill: mark it for resume review as `soften`, `move to familiar`, `remove`, or `learn first`.

## Per-Question Score: 1-5

| Score | Meaning | Description |
|---:|---|---|
| 5 | Excellent | Direct answer, concrete evidence, correct principles, trade-offs, and strong follow-up handling. |
| 4 | Good | Mostly correct and specific, with minor gaps in depth, metrics, or edge cases. |
| 3 | Passable | Understands the surface and can answer basic follow-ups, but lacks evidence or structure. |
| 2 | Weak | Vague, partially wrong, or cannot connect the topic to the project. |
| 1 | Poor | Avoids the question, fabricates, or shows serious misunderstanding. |

## Overall Score: 1-10

| Score Range | Meaning | Candidate readiness |
|---:|---|---|
| 9-10 | Strong hire signal | Ready for demanding interviews; focus on polish and pressure drills. |
| 7-8 | Competitive | Good base; fix a small number of depth or communication gaps. |
| 5-6 | Borderline | Needs targeted preparation before real interviews. |
| 3-4 | High risk | Project story and fundamentals need rebuilding. |
| 1-2 | Not ready | Stop mock interviews and rebuild basics plus project understanding. |

Use the average of question scores as a starting point, then adjust by evidence quality, follow-up performance, and authenticity.

## Company Style Weighting

| Dimension | Big tech weighting | State-owned / structured company weighting |
|---|---:|---:|
| Project depth | High | Medium |
| CS fundamentals | High | Very high |
| Domain skills | Very high | Medium |
| System thinking | High for back-end/senior roles | Medium |
| Communication | High | Very high |
| Authenticity / ownership | Very high | Very high |
| Stability, process, teamwork | Medium | Very high |

## Feedback Format

Use this structure after each question when mentor feedback is enabled:

```markdown
**Score**: {score}/5
**Strength**: {specific strength}
**Risk**: {specific risk or missing point}
**Follow-up performance**: {how well the candidate handled pressure}
**Better answer frame**: {1-3 sentence improved answer}
```

Use this structure for final evaluation:

```markdown
## Overall Score: {score}/10

## Strongest Signals
- {signal with evidence}

## Main Risks
- {risk with evidence}

## Urgent Improvements
1. {specific improvement}
2. {specific improvement}
3. {specific improvement}

## Next Practice Focus
- {topic or question type}
```

## Scoring Rules

- Penalize unsupported metrics even if the story sounds impressive.
- Penalize false ownership more heavily than incomplete technical depth.
- Reward honest uncertainty when paired with a verification method.
- Reward concrete evidence: file paths, APIs, config keys, tests, logs, metrics, or user-provided facts.
- Do not let one excellent answer hide repeated weak fundamentals.
- Do not let one missed expert-level follow-up dominate an otherwise strong interview.

## Resume Backflow Signals

Use these signals when the user later asks to revise the resume.

| Mock interview signal | Resume action |
|---|---|
| Candidate cannot explain a resume claim | Soften, remove, or mark the claim as learn-first. |
| Candidate cannot cite project evidence | Rewrite the bullet around verified contribution only. |
| Candidate gives a strong project answer | Consider strengthening the related resume bullet. |
| Candidate invents or guesses metrics | Remove metrics or replace with a measurement plan. |
| Candidate handles follow-ups well | Keep or elevate the claim as an interview selling point. |
| Candidate struggles with fundamentals behind a skill | Move the skill from core/strong to familiar, or add study action before keeping it. |
| Candidate cannot answer bagu-style questions for a resume skill | Soften the skill claim, prepare fundamentals answers, or remove the skill until studied. |

## Follow-Up Strategy by Score

| Current answer quality | Next interviewer move |
|---|---|
| 5-level answer | Ask an edge case, redesign, or production failure scenario. |
| 4-level answer | Ask for metrics, alternatives, or a lower-level principle. |
| 3-level answer | Ask for a concrete example, code path, or project evidence. |
| 2-level answer | Narrow the question and test one basic concept. |
| 1-level answer | Move on after one rescue prompt and record the gap. |
