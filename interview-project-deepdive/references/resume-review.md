# Resume Review and Coordinated Rewrite

Use this reference when the user asks for resume review, resume editing, resume polishing, improving resume pass rate, target role/JD resume matching, big-tech resume optimization, state-owned/structured-company resume optimization, or resume changes based on project analysis and mock interview performance.

## Default Behavior

- Output review suggestions plus directly replaceable rewrite text.
- Generate both a big-tech version and a state-owned/structured-company version unless the user requests only one.
- If the user provides a target role or JD, optimize against it. If no JD is provided, use the target role and company style as the matching standard.
- Do not overwrite the user's original resume file unless the user explicitly asks for a new file or replacement.
- Use project evidence, project analysis reports, interview questions, and mock interview logs to keep resume claims and interview answers consistent.
- Do not invent projects, metrics, awards, papers, internships, employment, personal contribution, user scale, or production results.

## Inputs to Use

Prefer evidence in this order:

1. Original resume text or file.
2. User-stated target role and company type.
3. Target job description (JD), job posting, or recruiter requirements.
4. Project source evidence from repository inspection.
5. `project-deep-analysis.md` or project analysis notes.
6. Interview questions and coached answers.
7. Mock interview logs and evaluation reports.
8. User-provided clarifications.

If evidence is weak, mark the rewrite as "needs evidence" or lower the claim strength.

## Output Files

When writing files in a full workspace, use:

- `review/resume-review.md`: diagnosis, risks, and rewrite strategy.
- `review/resume-rewrite-bigtech.md`: big-tech version with replaceable bullets.
- `review/resume-rewrite-state-owned.md`: state-owned/structured-company version with replaceable bullets.

In quick mode, output the same sections directly in the response without creating the full workspace.

## Report Template

```markdown
# Resume Review and Coordinated Rewrite

> Generated at: {YYYY-MM-DD HH:mm}
> Target role: {role}
> Target JD: {provided / not provided}
> Output mode: suggestions plus replaceable rewrite text
> Target versions: big tech and state-owned/structured company

## 1. Overall Resume Diagnosis

| Dimension | Rating | Evidence | Main risk | Fix direction |
|---|---|---|---|---|
| Positioning | {strong/medium/weak} | {source} | {risk} | {fix} |
| Project depth | {strong/medium/weak} | {source} | {risk} | {fix} |
| Skill match | {strong/medium/weak} | {source} | {risk} | {fix} |
| Quantified impact | {strong/medium/weak} | {source} | {risk} | {fix} |
| Authenticity/ownership | {strong/medium/weak} | {source} | {risk} | {fix} |
| Big-tech pass rate | {strong/medium/weak} | {source} | {risk} | {fix} |
| State-owned pass rate | {strong/medium/weak} | {source} | {risk} | {fix} |
| JD match | {strong/medium/weak/not provided} | {source} | {risk} | {fix} |

## 2. Target Role / JD Match

Use this section only when the user provides a target role, JD, job posting, or recruiter requirements.

### JD Signal Extraction

| JD requirement | Type | Resume evidence | Match level | Rewrite action |
|---|---|---|---|---|
| {requirement} | {must-have / nice-to-have / hidden signal} | {resume/project evidence} | {strong/medium/weak/missing} | {emphasize/add evidence/soften/do not claim} |

### Keyword and Screening Alignment

| Keyword or phrase | Source in JD | Should appear in resume? | Safe wording |
|---|---|---|---|
| {keyword} | {JD section} | {yes/no/only if evidenced} | {wording} |

### JD-Based Rewrite Priorities

1. {highest priority change}
2. {second priority change}
3. {third priority change}

If a JD requirement is not supported by evidence, do not invent it. Mark it as a learning gap or ask the user for proof.

## 3. Big-Tech Screening Risks and Fixes

Big-tech resumes should emphasize technical depth, ownership, metrics, complex problems, trade-offs, system thinking, performance, reliability, and clear impact.

| Original issue | Screening risk | Evidence | Fix |
|---|---|---|---|
| {issue} | {risk} | {source} | {fix} |

## 4. State-Owned / Structured-Company Screening Risks and Fixes

State-owned or structured-company resumes should emphasize education fit, fundamentals, stability, reliability, process, teamwork, certifications, competitions, awards, communication, and steady delivery.

| Original issue | Screening risk | Evidence | Fix |
|---|---|---|---|
| {issue} | {risk} | {source} | {fix} |

## 5. Project Experience Line-by-Line Review

Repeat for each project.

### {project_name}

| Original bullet | Problem | Evidence status | Interview risk | Rewrite strategy |
|---|---|---|---|---|
| {original} | {problem} | {strong/medium/weak/missing} | {risk} | {strategy} |

### Evidence-Backed Rewrite Candidates

| Version | Replaceable bullet | Evidence source | Risk level |
|---|---|---|---|
| Big tech | {bullet} | {project path/report/user statement} | {low/medium/high} |
| State-owned | {bullet} | {project path/report/user statement} | {low/medium/high} |

## 6. Skill Stack and Role Match Review

| Skill | Current wording | Evidence | JD/role relevance | Recommended placement | Risk |
|---|---|---|---|---|---|
| {skill} | {wording} | {source} | {high/medium/low/not provided} | {core skill / familiar / remove / learn first} | {risk} |

## 7. Education, Internship, Competitions, Certificates, Awards

| Section | Current issue | Big-tech advice | State-owned advice | Evidence requirement |
|---|---|---|---|---|
| Education | {issue} | {advice} | {advice} | {needed evidence} |
| Internship | {issue} | {advice} | {advice} | {needed evidence} |
| Competitions/certificates/awards | {issue} | {advice} | {advice} | {needed evidence} |

## 8. Evidence-Based Rewrite Draft

### Big-Tech Version

{Rewrite core resume sections or bullets. Focus on depth, ownership, metrics, hard problems, trade-offs, and system thinking.}

### State-Owned / Structured-Company Version

{Rewrite core resume sections or bullets. Focus on fundamentals, stability, process, teamwork, reliability, and fit.}

## 9. Big-Tech Replaceable Text

```markdown
{directly replaceable resume text}
```

## 10. State-Owned / Structured-Company Replaceable Text

```markdown
{directly replaceable resume text}
```

## 11. Resume and Interview Consistency Check

| Resume claim | Likely interview follow-up | Can the candidate answer? | Fix |
|---|---|---|---|
| {claim} | {follow-up} | {yes/no/unknown} | {keep/soften/remove/study first} |

## 12. Fixes Based on Mock Interview Performance

| Mock interview weakness | Resume impact | Recommended resume change | Study/practice action |
|---|---|---|---|
| {weakness} | {impact} | {change} | {action} |
```

## Rewrite Rules

### JD-Based Rewrite

When a JD is provided:

- Extract must-have requirements before rewriting.
- Mirror JD keywords only when the resume/project evidence supports them.
- Move the strongest matching evidence into the top half of the resume.
- Convert broad skills into JD-relevant bullets.
- Mark missing requirements as learning gaps, not fake experience.
- Preserve company-style differences after JD matching: big-tech still emphasizes depth; state-owned/structured-company still emphasizes stability, process, fit, and fundamentals.

### Big-Tech Version

Prefer bullets shaped like:

```text
Designed/implemented {module} for {scenario}, using {technology/decision} to solve {problem}; verified by {metric/test/evidence}, with trade-off {trade-off}.
```

Strong signals:

- Specific module ownership.
- Concrete implementation details.
- Real metrics or test evidence.
- Technical decision and alternative comparison.
- Performance, reliability, scalability, security, or system design depth.

Avoid:

- Empty stack listing.
- "Participated in development" without scope.
- Big claims with no evidence.
- Technologies the candidate cannot explain in mock interviews.

### State-Owned / Structured-Company Version

Prefer bullets shaped like:

```text
Participated in/was responsible for {module or task}, followed {process/standard}, used {technology} to complete {function}, ensuring {stability/maintainability/team delivery}; gained {fundamental or teamwork learning}.
```

Strong signals:

- Education and major fit.
- Fundamentals and standard engineering process.
- Stable delivery and maintainability.
- Teamwork, documentation, testing, and responsibility.
- Certificates, competitions, awards, and campus experience when true.

Avoid:

- Overly aggressive self-packaging.
- Only technical depth without teamwork/process.
- Unsupported user scale or production impact.
- Casual or unstable career wording.

## Evidence and Safety Rules

- Use "strong evidence" when supported by code path, project report, test result, resume fact, or user statement.
- Use "JD match" only when a requirement appears in the job description or target role requirements.
- Use "needs evidence" when a bullet would be good but the current materials do not prove it.
- Use "soften" when a claim is true but hard to defend in interviews.
- Use "remove" when the claim is unsupported or likely to trigger questions the candidate cannot answer.
- Use "learn first" when the claim can remain only after the candidate studies and practices it.
- Never fabricate metrics. If no metric exists, write a measurement plan or remove the number.
- Never convert team work into sole personal ownership.

## Resume-Interview Coordination Rules

- Promote project-report highlights into resume bullets only when evidence is strong and the candidate can explain them.
- Turn mock-interview weaknesses into resume edits:
  - Cannot explain deeply: soften the claim or move it to familiar/learning area.
  - Cannot cite project evidence: remove or rewrite with actual contribution.
  - Cannot explain a core term: keep only after adding a study plan and practice answer.
  - Strong answer in mock interview: consider strengthening that bullet.
- Check that every resume bullet has at least one prepared interview answer.
- Check that every high-frequency interview question maps back to a resume/project claim.
- Treat every resume skill as a possible fundamentals or bagu-style question source.
- If a candidate cannot explain the basic definition, principle, project use, or common failure mode behind a resume skill, mark the skill as `soften`, `move to familiar`, `remove`, or `learn first`.
- Use `references/fundamentals-qa.md` when the user asks to generate fundamentals questions from the resume or to fix resume risks exposed by fundamentals drills.

## Quality Checklist

Before delivering resume review:

- Both big-tech and state-owned versions are present unless the user requested one style.
- If a JD was provided, must-have requirements, keywords, gaps, and rewrite priorities are present.
- Each rewrite has evidence source and risk level.
- Original problems are explained before rewrite text.
- No unsupported achievements, metrics, awards, or ownership were added.
- Resume wording and interview narratives do not contradict each other.
- Skills written on the resume have corresponding fundamentals questions or study actions when needed.
