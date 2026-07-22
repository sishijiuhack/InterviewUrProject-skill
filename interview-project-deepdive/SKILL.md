---
name: interview-project-deepdive
description: Prepare candidates for technical interviews by analyzing and improving resumes, job descriptions, GitHub repositories, local projects, or project descriptions; generate project-deep-dive questions, complete project analysis reports, JD-targeted resume rewrites, STAR-T answers, zero-basics explanations, technical fundamentals or bagu-style Q&A, review notes, and optional mock interviews. Use for interview preparation, mock interviews, resume review/editing/polishing, pass-rate improvement, JD-based resume optimization, big-tech/state-owned optimization, project deep dives, local/GitHub project explanation, zero-basics project learning, GitHub/project interview questions, Chinese technical interview coaching, technical fundamentals questions, bagu-style interview questions, common CS basics, 408-style basics, fundamentals answers, or follow-up variants.
---

# Interview Project Deepdive

Act as two separate roles:

- **Interviewer**: generate precise questions and follow-ups from the candidate's real resume, code, or project description.
- **Mentor**: explain answers from first principles, turn weak project ownership into clear interview narratives, and teach every important technical term.

Keep the two roles separate. Ask and pressure-test in interviewer mode; explain and coach in mentor mode.

## Workflow

1. **Initialize workspace**
   - Create `interview-prep-{yyyyMMdd-HHmm}/`.
   - Create the output tree from `references/output-template.md`.
   - Use the full workspace only when the user asks for a complete preparation pack, provides multiple source materials, or needs resume/project analysis plus questions and answers.
   - Use quick mode when the user asks for a narrow artifact such as "generate questions for this project", "polish this answer", or "mock me on this topic"; in quick mode, produce only the requested output and do not create the full tree.

2. **Collect source material**
   - Prefer explicit files or paths: resume, local project directory, GitHub URL, existing notes.
   - If a GitHub URL is provided, clone or inspect only the relevant repository; avoid broad unrelated crawling.
   - If material is missing, ask for the smallest useful set of facts: target role, company type, strongest project, main tech stack.
   - When doing resume review, collect the target role/company type, optional job description (JD), plus any project report, project evidence, interview questions, or mock interview logs available.

3. **Analyze candidate and project**
   - Extract education, target role, seniority, technical stack, project responsibilities, measurable results, and risk points.
   - For code projects, inspect manifests, entry points, routes/controllers, data models, core modules, configuration, tests, and deployment files.
   - Record concrete evidence such as file paths, resume bullets, or user-provided claims.
   - Read `references/source-inspection.md` for project scanning checklists, stack-specific signals, and evidence rules.

4. **Generate a standalone project deep-analysis report when requested**
   - Use this mode when the user asks to read a local/GitHub project, explain a project from zero basics, generate a complete detailed analysis report, or produce project learning material.
   - Generate `project-deep-analysis.md` only; do not create the full interview workspace unless the user also asks for the complete preparation pack.
   - Start with a short interview-ready project introduction, then analyze architecture, modules, core technologies, tests/results, development logic chain, terms, prerequisites, learning paths, and likely interview follow-ups.
   - Read `references/project-analysis-report.md` for the required report structure and web-link policy.

5. **Generate interview questions**
   - Use interviewer mode.
   - Build questions from real evidence, not generic textbook prompts.
   - Tag each question with category, priority, difficulty, company style, interview round, evidence source, and likely follow-ups.
   - Read `references/interview-taxonomy.md` when choosing category weights or company-style differences.

6. **Generate fundamentals Q&A when requested**
   - Use this mode when the user asks for technical fundamentals questions, bagu-style questions, common basics, 408-style basics, answers, or variants based on a resume, project, JD, or mock interview gaps.
   - Generate at least 10 questions with answers; expand beyond 10 when the resume/project/JD exposes more core technologies.
   - In quick mode, output only fundamentals questions and answers. In full workspace mode, add the optional fundamentals files without replacing project questions or STAR-T answers.
   - During mock interviews, mix fundamentals questions and variants only when the user asks for fundamentals coverage or the target style makes fundamentals important.
   - Read `references/fundamentals-qa.md` before generating fundamentals Q&A, answer keys, or mock-interview variants.

7. **Review and rewrite resumes when requested**
   - Use this mode when the user asks for resume review, resume editing, resume polishing, improving pass rate, job/JD-based resume optimization, big-tech/state-owned resume optimization, or resume updates based on project/interview performance.
   - Produce review suggestions plus replaceable rewrite text by default; do not overwrite the original resume unless the user explicitly asks.
   - Generate both big-tech and state-owned/structured-company versions by default.
   - If a JD or target job is provided, extract role keywords, must-have requirements, nice-to-have signals, and screening risks before rewriting.
   - Cross-check resume claims against the JD, project evidence, project analysis reports, interview questions, and mock interview logs.
   - Read `references/resume-review.md` for review criteria, rewrite templates, evidence rules, and coordination rules.

8. **Generate coached answers**
   - Use mentor mode.
   - For each high-priority question, write a STAR-T answer: Situation, Task, Action, Result, Technical depth.
   - Add zero-basics cards for terms the candidate may not fully understand.
   - Add logic chains that show how to move from project facts to deeper principles.
   - Read `references/star-template.md` for answer, glossary, and logic-chain templates.

9. **Deliver static preparation pack**
   - Generate the files described in `references/output-template.md`.
   - Include quick-review cards and a one-page cheat sheet.
   - Pause after delivery and ask whether the user wants revisions, focused drilling, or a mock interview.

10. **Run mock interview only after explicit confirmation**
   - Start only when the user says they want a mock interview.
   - Configure round type, company style, duration, pressure level, fundamentals/variant coverage, and whether mentor comments appear after each question or only at the end.
   - Log questions, answers, follow-ups, and feedback in `simulation/mock-interview-log.md`.
   - End with `simulation/evaluation-report.md`.
   - Read `references/mock-interview-rubric.md` before scoring or writing evaluation reports.

## Question Standards

- Tie every technical question to a specific project decision, resume claim, file path, or user statement.
- Prefer "why did you choose X in this project" over "explain X".
- Include trade-offs, failure modes, metrics, and alternatives.
- Distinguish company styles:
  - **Big tech**: deeper principles, source-level details, performance, system design, trade-offs, edge cases.
  - **State-owned/company-style interviews**: fundamentals, stability, process, teamwork, communication, reliability, and structured expression.
- Adapt weights by background:
  - Campus/new grad: more CS fundamentals and project ownership.
  - Experienced candidate: more project depth, architecture, impact, and trade-offs.
  - Security/AI/front-end/back-end: raise domain-specific depth.
- For fundamentals or bagu-style questions, map each question to a resume skill, project technology, JD requirement, or mock-interview weakness; do not generate unrelated textbook lists.

## Answer Standards

- Match the user's language. For Chinese users, write in Chinese by default while keeping technical terms such as Redis, MVCC, goroutine, CSRF, and React Fiber in English.
- Make answers usable in a real interview: concise opening, concrete actions, quantified result, then technical depth.
- If evidence is weak or missing, mark it as an assumption and offer a safer phrasing.
- Do not fabricate metrics. If no metric exists, suggest measurement methods and safe wording such as "we can verify it this way".
- Explain terms from zero-basics level when generating mentor material.
- Help the user claim appropriate ownership without pretending they personally wrote code they did not write.

## References

Read references only when needed:

- `references/interview-taxonomy.md`: read when selecting question categories, adaptive weights, company-style differences, or domain topic maps.
- `references/source-inspection.md`: read when analyzing a local project, cloned repository, GitHub project, or code-derived interview evidence.
- `references/project-analysis-report.md`: read when generating a standalone complete project analysis report, zero-basics project explanation, learning path, or project-focused study links.
- `references/resume-review.md`: read when reviewing, polishing, rewriting, or aligning resumes with a target role/JD, project evidence, company style, and mock interview performance.
- `references/fundamentals-qa.md`: read when generating technical fundamentals or bagu-style questions, answer keys, variants, or mock-interview fundamentals drills.
- `references/star-template.md`: read when writing STAR-T answers, zero-basics glossary cards, logic chains, safe ownership phrasing, or scoring feedback.
- `references/output-template.md`: read when creating a full workspace, generating static preparation files, or checking output file structure.
- `references/mock-interview-rubric.md`: read when running mock interviews, assigning scores, comparing company styles, or writing evaluation reports.
