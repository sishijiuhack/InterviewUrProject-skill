# Project Deep-Analysis Report

Use this reference when the user asks Codex to read a local or GitHub repository and produce a complete, detailed project analysis report. The report is a standalone artifact named `project-deep-analysis.md`.

## Mode Selection

Use this standalone report mode when the user asks for:

- A complete project analysis report.
- A local or GitHub project explanation.
- A zero-basics project walkthrough.
- A project learning guide based on repository code.
- A detailed project introduction for interviews.

Do not create the full interview workspace unless the user also asks for resume analysis, question sets, answers, review cards, or a complete interview preparation pack.

## Evidence Rules

- Bind every project claim to evidence: file path, function/module, config key, test result, README claim, commit/user statement, or observed command output.
- Separate **Project evidence**, **Learning resources**, and **Inference or advice**.
- Do not invent test results, metrics, personal contribution, user scale, deployment status, or business impact.
- If something cannot be verified, write "not verified from the repository" and provide a suggested verification command or question.
- If the project is a monorepo or contains multiple apps, analyze each subproject separately and then explain their overall relationship.

## Web Link Policy

Use browsing only when a technology needs systematic learning, the user asks for links, or current learning resources are needed.

Prioritize links in this order:

1. Official documentation.
2. Authoritative tutorials, books, or courses.
3. High-quality interview experience posts or question collections.
4. Ecosystem docs directly related to the project stack.

For each link, provide:

- Title
- URL
- Why it helps
- Recommended reading order if multiple links are provided

Do not copy long webpage content. Summarize briefly and cite sources.

## Report Template

```markdown
# Project Deep Analysis: {project_name}

> Generated at: {YYYY-MM-DD HH:mm}
> Source: {local path / GitHub URL / user-provided archive}
> Report mode: standalone project deep-analysis

## 1. Interview-Ready Project Introduction

### 30-Second Version

{A concise project introduction the candidate can say directly in an interview. Include background, goal, tech stack, role/scope, and one technical highlight.}

### 2-Minute Version

{A more complete interview story: background -> problem -> architecture -> implementation highlights -> result or verification -> what the candidate learned.}

### Safe Ownership Wording

{If personal contribution is unclear, provide honest phrasing such as "I studied and can explain..." or "My main contribution was..."}

**Project evidence**:
- {file path / README claim / user statement}

## 2. Project Background and Goal

- Problem solved: {what the project is trying to solve}
- Target users or scenario: {who uses it or what scenario it supports}
- Core value: {why this project matters}
- Verified scope: {what the repository proves}
- Unverified claims: {anything not proven by code or docs}

**Project evidence**:
- {source}

## 3. Tech Stack and Evidence Map

| Layer | Technology | Evidence | What it means for interviews |
|---|---|---|---|
| Language/runtime | {tech} | `{path}` | {interview angle} |
| Framework | {tech} | `{path}` | {interview angle} |
| Data/storage | {tech} | `{path}` | {interview angle} |
| Testing/quality | {tech} | `{path or command}` | {interview angle} |
| Deployment/devops | {tech} | `{path}` | {interview angle} |

## 4. Architecture and Core Modules

### Overall Architecture

{Use plain text and ASCII arrows. Example: Client -> API -> Service -> Database -> Response.}

### Core Modules

| Module | Responsibility | Key files | Data/control flow | Interview depth |
|---|---|---|---|---|
| {module} | {responsibility} | `{path}` | {flow} | {question angle} |

### Key Data Flow

1. {input or trigger}
2. {processing step with file path}
3. {storage/external call/model/security logic}
4. {output}

## 5. Core Technology Deep Dive

Repeat this section for each important technology or design decision.

### {technology_or_decision}

**Where it appears**: `{path}`
**Why the project needs it**: {project-specific reason}
**How it works in this project**: {concrete flow or implementation}
**Underlying principle**: {deeper technical explanation}
**Trade-offs**: {benefits, costs, alternatives}
**Failure modes**: {what can go wrong}
**Interview questions**:
- {likely question}
- {follow-up}

## 6. Tests, Runtime Results, and Quality Signals

| Area | Evidence | Result | Interpretation |
|---|---|---|---|
| Test command | `{command}` | {actual result or not run} | {meaning} |
| Test files | `{path}` | {coverage/scope if known} | {meaning} |
| CI | `{path}` | {workflow summary} | {quality signal} |
| Sample data/demo | `{path}` | {what it proves} | {meaning} |

If tests were not run, state why and provide suggested commands:

```text
{command}
```

Do not report a pass/fail result unless the command was actually run or the repository provides verifiable evidence.

## 7. Development Logic Chain

Explain how the project could be built or explained from first principles:

```text
Requirement -> Design -> Module split -> Core implementation -> Testing -> Deployment/Review
```

| Step | Explanation | Evidence | Interview expression |
|---|---|---|---|
| Requirement | {why this was needed} | {source} | {how to say it} |
| Design | {architecture/design choice} | {source} | {how to say it} |
| Implementation | {core logic} | {source} | {how to say it} |
| Testing | {verification} | {source} | {how to say it} |
| Review | {future improvement} | {source/inference} | {how to say it} |

## 8. Terms and Key Concepts by Section

For each report section, explain all important technical terms. Treat the user as both:

- A zero-basics learner who needs plain-language explanations.
- A normal developer who needs accurate engineering detail.

### {term}

**Plain explanation**: {simple definition}
**Developer explanation**: {accurate technical explanation}
**Why it appears in this project**: {project-specific reason}
**Prerequisites**: {more basic concepts needed first}
**Common misunderstanding**: {pitfall}
**Interview wording**: {how to say it in an interview}

## 9. Zero-Basics Prerequisite Knowledge

| Prerequisite | Why it is needed | Quick explanation | Learn before |
|---|---|---|---|
| {concept} | {reason} | {plain explanation} | {next concept} |

If a prerequisite requires systematic learning, include it in the learning path section.

## 10. Learning Path and Optional Web Links

### Learning Path

1. {basic concept}
2. {project stack concept}
3. {advanced project-specific concept}
4. {interview practice topic}

### Links

| Topic | Link | Type | Why it helps |
|---|---|---|---|
| {topic} | {URL} | {official docs / tutorial / interview experience} | {reason} |

Only include links that were requested or needed for systematic learning. Clearly mark links as learning resources, not project evidence.

## 11. Interview Expression and Follow-Ups

### Best Project Selling Points

- {selling point with evidence}

### Resume Backflow Signals

| Signal | Resume action | Evidence | Risk |
|---|---|---|---|
| {strong project highlight} | {promote into resume bullet} | {source} | {risk} |
| {technical uncertainty} | {soften/remove/study first} | {source} | {risk} |
| {unsupported claim} | {do not use in resume yet} | {source} | {risk} |

### High-Frequency Questions

| Question | What the interviewer tests | Answer direction | Evidence |
|---|---|---|---|
| {question} | {test point} | {answer frame} | {source} |

### Fundamentals / Bagu-Style Backflow

| Core technology | Fundamentals questions to prepare | Project evidence | Resume risk |
|---|---|---|---|
| {technology} | {definition/principle/project-use/failure-mode variants} | {source} | {keep/soften/learn first} |

### Risks and Safe Answers

| Risk | Why it matters | Safe answer |
|---|---|---|
| {risk} | {reason} | {honest wording} |
```

## Quality Checklist

Before delivering the report, verify:

- The first section can be spoken directly in an interview.
- Every technical claim has evidence or is marked as inference.
- Every important term is explained for zero-basics and developer readers.
- Tests/results are not invented.
- Learning links are clearly separated from project evidence.
- Strong project highlights and weak/unsafe claims are marked for possible resume review.
- Core technologies can be converted into fundamentals or bagu-style Q&A when requested.
- The report does not create the full interview workspace unless requested.
