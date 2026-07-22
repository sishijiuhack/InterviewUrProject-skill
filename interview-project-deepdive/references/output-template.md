# Interview Preparation Output Templates

This reference defines the full workspace structure and the 11 output files used for complete interview preparation.

Use full workspace mode only when the user asks for a complete preparation pack, provides multiple source materials, or needs resume/project analysis plus questions and answers. In quick mode, generate only the requested artifact.

When the user asks for a complete project analysis report, generate optional file `analysis/project-deep-analysis.md` using `references/project-analysis-report.md`. This file is not part of the default 11-file preparation pack unless explicitly requested.

When the user asks for resume review, resume polishing, resume rewriting, pass-rate improvement, JD/target-role matching, or resume updates based on project/mock-interview evidence, generate optional files under `review/` using `references/resume-review.md`. These files are not part of the default 11-file preparation pack unless explicitly requested.

When the user asks for technical fundamentals questions, bagu-style questions, common basics, 408-style basics, answer keys, or mock-interview variants, generate optional files `questions/fundamentals-questions.md` and `answers/fundamentals-q-and-a.md` using `references/fundamentals-qa.md`. These files are not part of the default 11-file preparation pack unless explicitly requested or included as an enhancement in a complete preparation pack.

## Workspace Structure

Use `interview-prep-{yyyyMMdd-HHmm}/` as the workspace folder name.

```text
interview-prep-{yyyyMMdd-HHmm}/
+-- README.md
+-- analysis/
|   +-- resume-analysis.md
|   `-- project-profile.md
+-- questions/
|   `-- interview-questions.md
+-- answers/
|   +-- full-q-and-a.md
|   +-- glossary.md
|   `-- logic-chains.md
+-- simulation/
|   +-- mock-interview-log.md
|   `-- evaluation-report.md
`-- review/
    +-- quick-review-cards.md
    `-- cheat-sheet.md
```

Use `YYYY-MM-DD HH:mm` for human-readable timestamps inside files.

## 1. README.md

```markdown
# {candidate_name} - Interview Preparation Workspace

> Generated at: {YYYY-MM-DD HH:mm}
> Target company style: {big tech / state-owned or structured company / mixed}
> Target role: {role}
> Target level: {campus / junior / mid / senior}

## Navigation

| Goal | File |
|---|---|
| Understand candidate positioning | `analysis/resume-analysis.md` |
| Understand project evidence and risks | `analysis/project-profile.md` |
| Read the optional complete project report | `analysis/project-deep-analysis.md` |
| Practice questions without answers | `questions/interview-questions.md` |
| Practice optional fundamentals questions | `questions/fundamentals-questions.md` |
| Study coached answers | `answers/full-q-and-a.md` |
| Study optional fundamentals answers | `answers/fundamentals-q-and-a.md` |
| Learn technical terms from basics | `answers/glossary.md` |
| Connect project facts to principles | `answers/logic-chains.md` |
| Review before interview | `review/quick-review-cards.md` |
| Use a one-page checklist | `review/cheat-sheet.md` |
| Review and rewrite the resume | `review/resume-review.md` |
| Use big-tech resume rewrite text | `review/resume-rewrite-bigtech.md` |
| Use state-owned resume rewrite text | `review/resume-rewrite-state-owned.md` |
| Review mock interview history | `simulation/mock-interview-log.md` |
| Review mock interview evaluation | `simulation/evaluation-report.md` |

## Suggested Use

1. Read `analysis/resume-analysis.md`.
2. Self-test with `questions/interview-questions.md`.
3. Study `answers/full-q-and-a.md`.
4. Check unfamiliar terms in `answers/glossary.md`.
5. Use `review/quick-review-cards.md` before the interview.
```

## 2. analysis/resume-analysis.md

```markdown
# Resume Analysis

## Candidate Profile

- Education: {school, major, degree, graduation_time}
- Target role: {inferred_or_user_provided_role}
- Experience: {internship_or_work_experience}
- Target company style: {big tech / state-owned or structured company / mixed}

## Evidence Sources

| Source | Evidence | Notes |
|---|---|---|
| {resume path / user statement / GitHub profile} | {specific bullet or fact} | {confidence or caveat} |

## Technical Stack Matrix

| Layer | Skills | Proficiency | Interview Risk | Evidence source |
|---|---|---|---|---|
| Language | {skills} | {strong / familiar / basic} | {low / medium / high} | {resume/code/user statement} |
| Framework | {skills} | {strong / familiar / basic} | {low / medium / high} | {evidence} |
| Database | {skills} | {strong / familiar / basic} | {low / medium / high} | {evidence} |
| Tooling | {skills} | {strong / familiar / basic} | {low / medium / high} | {evidence} |

## Project Experience Assessment

| Project | Technical complexity | Interview value | Recommended preparation share | Evidence source |
|---|---|---|---:|---|
| {project} | {low / medium / high} | {why it matters} | {percentage} | {resume/code/user statement} |

## Strengths

- {strength with evidence}

## Risks

- {risk with evidence and mitigation}

## Recommended Interview Strategy

- Main story: {one-sentence positioning}
- Differentiators: {points to emphasize}
- Big tech notes: {depth and trade-offs to prepare}
- State-owned / structured company notes: {fundamentals, stability, teamwork, process}
```

## 3. analysis/project-profile.md

```markdown
# Project Profile: {project_name}

## Basic Information

- Project type: {web app / CLI / microservice / library / security project / AI project / other}
- Code scale: about {file_count} files, about {line_count} lines
- Tech stack: {languages, frameworks, databases, middleware}
- Candidate role: {actual role or safe assumption}

## Evidence Sources

| Source | Evidence | Interview relevance |
|---|---|---|
| `{path_or_resume_bullet}` | {specific fact} | {why it matters} |

## Architecture Overview

{Plain-text architecture and data flow. Use ASCII arrows: Client -> API -> Service -> Database/Cache -> Response.}

## Core Modules

| Module | Responsibility | Key files | Interview angle |
|---|---|---|---|
| {module} | {responsibility} | `{path}` | {why this design / risk / trade-off} |

## Technical Decisions

| Decision | Why it may be asked | Trade-off | Evidence source |
|---|---|---|---|
| {decision} | {question angle} | {benefit and cost} | `{path_or_statement}` |

## Code Highlights

- {specific implementation detail with evidence source}

## Likely Follow-Ups

- {question tied to a code path, resume bullet, or user statement}
```

## Optional: analysis/project-deep-analysis.md

Generate this optional file only when the user asks for a complete project analysis report, project explanation, zero-basics project walkthrough, or learning guide based on a local/GitHub repository.

Use `references/project-analysis-report.md` for the full structure. The report must include:

- Interview-ready project introduction.
- Project background and goals.
- Evidence-backed tech stack and architecture.
- Core module and technology deep dives.
- Test/runtime results or explicit "not run" notes.
- Development logic chain.
- Terms and key concepts explained for zero-basics and normal developer readers.
- Optional learning links when systematic study is needed.
- Interview selling points, likely follow-ups, and safe answers.

## Optional: questions/fundamentals-questions.md

Generate this optional file only when the user asks for technical fundamentals questions, bagu-style questions, common basics, 408-style basics, or fundamentals coverage in a full preparation pack.

Use `references/fundamentals-qa.md` for the full structure. The question set must include:

- At least 10 questions by default.
- More questions when the resume, project, or JD exposes more core technologies.
- Question types such as definition, principle, project use, comparison, failure mode, edge case, framework/source mechanism, and variants.
- Evidence source for each question: resume claim, code path, JD requirement, mock-interview weakness, or role-based suggestion.

## Optional: answers/fundamentals-q-and-a.md

Generate this optional file with `questions/fundamentals-questions.md`.

Use `references/fundamentals-qa.md` for the full answer format. Each answer must include:

- Short interview answer.
- Deeper explanation.
- Zero-basics explanation.
- Project connection.
- Common traps.
- Follow-up variants.
- Safe answer if unsure.
- Evidence source.

## Optional: review/resume-review.md

Generate this optional file only when the user asks for resume review, resume editing, resume polishing, pass-rate improvement, or resume changes based on project/mock-interview evidence.

Use `references/resume-review.md` for the full structure. The review must include:

- Overall resume diagnosis.
- Optional target role/JD match analysis.
- Big-tech screening risks and fixes.
- State-owned/structured-company screening risks and fixes.
- Project experience line-by-line review.
- Skill stack and role match review.
- Education, internship, competition, certificate, and award review.
- Evidence-backed rewrite candidates.
- Resume and interview consistency check.
- Mock-interview weakness to resume-fix mapping.

## Optional: review/resume-rewrite-bigtech.md

Generate this optional file when the user wants directly replaceable big-tech resume text.

```markdown
# Big-Tech Resume Rewrite

> Generated at: {YYYY-MM-DD HH:mm}
> Evidence rule: no unsupported metrics, awards, ownership, or project claims.

## Replacement Text

{directly replaceable resume sections or bullets}

## Evidence and Risk Map

| Bullet | Evidence source | Risk level | Interview follow-up to prepare |
|---|---|---|---|
| {bullet} | {source} | {low/medium/high} | {question} |
```

## Optional: review/resume-rewrite-state-owned.md

Generate this optional file when the user wants directly replaceable state-owned/structured-company resume text.

```markdown
# State-Owned / Structured-Company Resume Rewrite

> Generated at: {YYYY-MM-DD HH:mm}
> Evidence rule: no unsupported metrics, awards, ownership, or project claims.

## Replacement Text

{directly replaceable resume sections or bullets}

## Evidence and Risk Map

| Bullet | Evidence source | Risk level | Interview follow-up to prepare |
|---|---|---|---|
| {bullet} | {source} | {low/medium/high} | {question} |
```

## 4. questions/interview-questions.md

```markdown
# Interview Questions

> Total: {N} questions
> Big tech focus: {X}
> State-owned / structured company focus: {Y}
> General: {Z}
> Target company style: {style}

## Question Overview

| # | Category | Question | Priority | Difficulty | Company style | Evidence source |
|---|---|---|---|---|---|---|
| 1 | {category} | {question} | {must-prepare / bonus} | {basic / common / deep / challenge / expert} | {style} | {source} |

## 1. Domain Skills

### Q1.1 [{priority}] [{difficulty}] [{company_style}]

**Question**: {interviewer question}
**Evidence source**: {resume bullet, code path, or user statement}
**Tests**: {knowledge, reasoning, trade-off, ownership}
**Likely follow-ups**:
- {follow-up 1}
- {follow-up 2}

## 2. Project Deep Dive

{same format}

## 3. CS Fundamentals

{same format}

## 4. System Design

{same format}

## 5. Behavioral

{same format}

## 6. Comprehensive Quality

{same format}
```

## 5. answers/full-q-and-a.md

```markdown
# Full Interview Q&A

## Q1. {question}

**Category**: {category}
**Priority**: {must-prepare / bonus}
**Difficulty**: {basic / common / deep / challenge / expert}
**Company style**: {big tech / state-owned or structured company / general}
**Evidence source**: {resume bullet, code path, or user statement}

### Interview Answer (STAR-T)

**S-Background**: {1-2 sentences}
**T-Task**: {1 sentence}
**A-Actions**:
1. {specific action with evidence}
2. {specific action with evidence}
3. {specific action with evidence}
**R-Result**: {real metric, observed outcome, or measurement plan}
**T-Technical depth**: {principle, trade-off, edge case, alternative}

### Assumptions or Safe Wording

- {state assumptions and avoid unsupported claims}

### Related Glossary

- See `answers/glossary.md`: {terms}

### Related Logic Chain

- See `answers/logic-chains.md`: {knowledge points}

### Company Style Variation

- Big tech: {more depth, trade-offs, edge cases}
- State-owned / structured company: {stability, process, teamwork, fundamentals}
```

## 6. answers/glossary.md

```markdown
# Zero-Basics Technical Glossary

> Terms collected: {N}

## Index

- Programming language: {terms}
- Database/cache: {terms}
- Networking/security: {terms}
- Operating system: {terms}
- Architecture: {terms}
- Tools/deployment: {terms}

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

## 7. answers/logic-chains.md

```markdown
# Knowledge Logic Chains

## Project Logic Chain: {project_name}

### {knowledge_point}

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

## 8. simulation/mock-interview-log.md

```markdown
# Mock Interview Log

- Time: {YYYY-MM-DD HH:mm}
- Configuration: {technical first round / second round / cross-functional / HR} | {company_style} | {duration} | {pressure_level}

## Round 1 [{category}] [{difficulty}]

**Interviewer ({HH:mm})**: {question}
**Evidence source**: {question source}
**Candidate ({HH:mm})**: {answer}
**Follow-up ({HH:mm})**: {follow-up question}
**Candidate ({HH:mm})**: {answer}
**Mentor feedback**: Strength: {point} | Improve: {point} | Note: {point}

## Summary

- Total questions: {N}
- Average performance: {score}/5
- Best answer: Round {N}
- Most urgent improvement: Round {N}
```

## 9. simulation/evaluation-report.md

```markdown
# Mock Interview Evaluation Report

## Overall Score: {score}/10

| Dimension | Score | Evidence | Comment |
|---|---:|---|---|
| Project depth | {score}/10 | {round/source} | {comment} |
| Fundamentals | {score}/10 | {round/source} | {comment} |
| Domain skills | {score}/10 | {round/source} | {comment} |
| System thinking | {score}/10 | {round/source} | {comment} |
| Communication | {score}/10 | {round/source} | {comment} |

## Round-Level Performance

| Round | Question | Initial answer | Follow-up handling | Score |
|---|---|---|---|---:|
| 1 | {question} | {summary} | {summary} | {score}/5 |

## Urgent Improvements

1. {specific improvement with practice method}

## Strengths

1. {specific strength with evidence}

## Study Suggestions

- Knowledge to fill: {topics}
- Practice next: {question type}
- Next mock interview focus: {focus}
```

## 10. review/quick-review-cards.md

```markdown
# Quick Review Cards

> Use this for the final 30 minutes before an interview. Each card should be answerable in about 30 seconds.

## Must-Prepare Questions

| # | Question | 30-second answer points | Bonus keywords | Evidence source |
|---|---|---|---|---|
| 1 | {question} | {point1; point2; point3} | {keywords} | {source} |

## Bonus Questions

| # | Question | 30-second answer points | When to mention proactively | Evidence source |
|---|---|---|---|---|
| 1 | {question} | {points} | {timing} | {source} |

## Three Highlight Stories

1. **{story name}**: {3-4 sentence answer frame} - shows {ability}
```

## 11. review/cheat-sheet.md

```markdown
# One-Page Interview Cheat Sheet

## Positioning

> I am a {role/direction} candidate whose strongest evidence is {project/experience}. My main strengths are {skills}.

## Three Abilities to Show

1. {ability} - show through {question/story}
2. {ability} - show through {question/story}
3. {ability} - show through {question/story}

## Five Terms to Explain Accurately

1. {term}: {plain definition}

## Three Evidence Points to Remember

1. {metric, file path, project detail, or delivery result}

## Three Questions to Ask the Interviewer

1. {question showing technical curiosity}
2. {question showing learning attitude}
3. {question showing team awareness}

## Easy-to-Forget Details

- {detail}
```
