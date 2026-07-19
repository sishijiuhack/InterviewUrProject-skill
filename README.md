# InterviewUrProject Skill

InterviewUrProject Skill is a Codex skill for Chinese technical interview preparation. It connects project understanding, resume improvement, interview questions, coached answers, mock interviews, and feedback-driven resume updates into one workflow.

In short: it helps turn real resumes, local projects, GitHub repositories, job descriptions, and mock interview performance into interview-ready materials.

## Core Capabilities

### 1. End-to-End Interview Preparation

- Analyze resumes, local projects, GitHub repositories, and user-provided project descriptions.
- Generate a full preparation workspace with resume analysis, project profiles, interview questions, coached answers, review cards, cheat sheets, mock interview logs, and evaluation reports.
- Support quick mode for narrow requests such as "generate project questions", "polish this answer", "review this resume", or "analyze this repository".
- Separate two roles:
  - **Interviewer**: asks targeted questions and follow-ups based on real evidence.
  - **Mentor**: explains concepts from first principles and helps organize strong answers.

### 2. Local / GitHub Project Deep Dive

- Inspect local folders or GitHub repositories.
- Identify technology stack, entry points, routes/APIs, core modules, data models, configs, tests, CI, and deployment files.
- Support front-end, back-end, Python/AI, security, DevOps, monorepo, and multi-project repositories.
- Require evidence for project claims: file paths, config keys, test results, README claims, command output, or user statements.

### 3. Complete Project Analysis Report

Generate an optional standalone `project-deep-analysis.md` report with:

- 30-second and 2-minute interview-ready project introductions.
- Project background, goals, users, and scenarios.
- Evidence-backed technology stack and architecture.
- Core module and core technology deep dives.
- Test/runtime results or explicit "not run" notes.
- Development logic chain: requirement -> design -> implementation -> testing -> deployment/review.
- Zero-basics explanations of key terms and prerequisite concepts.
- Optional learning paths and web links when systematic study is needed.
- Interview selling points, high-frequency follow-ups, and safe answers.
- Resume backflow signals: what can be promoted into the resume and what should be softened or removed.

### 4. Interview Question Generation

- Generate questions from real resume/project evidence rather than generic textbook prompts.
- Cover six categories:
  - Domain skills
  - Project deep dive
  - CS fundamentals
  - System design
  - Behavioral interview
  - Comprehensive quality
- Adapt weights by candidate background, target role, seniority, and company style.
- Distinguish big-tech interviews from state-owned/structured-company interviews.

### 5. Coached Answers and Zero-Basics Explanations

- Generate STAR-T answers:
  - Situation
  - Task
  - Actions
  - Result
  - Technical depth
- Explain technical terms for both zero-basics learners and normal developers.
- Build logic chains so the candidate knows how to extend an answer under follow-up pressure.
- Avoid fabricated metrics, fake ownership, and unsupported claims.

### 6. Resume Review and Coordinated Rewrite

- Review, polish, and rewrite resumes.
- Output both suggestions and directly replaceable rewrite text by default.
- Generate two resume styles:
  - **Big-tech version**: emphasizes technical depth, ownership, metrics, hard problems, trade-offs, performance, reliability, and system thinking.
  - **State-owned / structured-company version**: emphasizes education fit, fundamentals, stability, process, teamwork, reliability, certificates, competitions, awards, and steady delivery.
- Cross-check resume claims against:
  - Project source evidence
  - Project analysis reports
  - Interview questions
  - Coached answers
  - Mock interview logs
  - User clarifications

### 7. JD / Target Role Based Resume Optimization

- Optionally use a target role or job description (JD) to improve resume matching.
- Extract:
  - Must-have requirements
  - Nice-to-have requirements
  - Hidden screening signals
  - Keywords and role phrases
  - Missing evidence or learning gaps
- Mirror JD keywords only when supported by resume/project evidence.
- Move the strongest matching evidence into more prominent resume positions.
- Mark unsupported JD requirements as gaps instead of inventing experience.

### 8. Mock Interviews

- Start only when the user explicitly requests a mock interview.
- Support technical first round, second round, cross-functional round, HR round, big-tech style, state-owned style, or mixed style.
- Configure duration, pressure level, and whether mentor feedback appears after each question or only at the end.
- Record mock interview logs and generate evaluation reports.
- Score dimensions include project depth, fundamentals, domain skills, system thinking, communication, authenticity, and ownership.
- Feed mock interview weaknesses back into resume revision.

### 9. Safety and Authenticity Rules

- Do not invent projects, metrics, awards, papers, internships, employment, personal contribution, user scale, or production results.
- Mark weak evidence as:
  - `needs evidence`
  - `soften`
  - `remove`
  - `learn first`
- Separate team contribution from personal ownership.
- Keep resume wording, project stories, and interview answers consistent.

## Structure

```text
interview-project-deepdive/
+-- SKILL.md
+-- agents/
|   `-- openai.yaml
`-- references/
    +-- interview-taxonomy.md
    +-- source-inspection.md
    +-- project-analysis-report.md
    +-- resume-review.md
    +-- star-template.md
    +-- output-template.md
    `-- mock-interview-rubric.md
```

## Main Outputs

The default full preparation workspace contains 11 files:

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

Optional outputs include:

- `analysis/project-deep-analysis.md`
- `review/resume-review.md`
- `review/resume-rewrite-bigtech.md`
- `review/resume-rewrite-state-owned.md`

## Install

Copy the skill folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\interview-project-deepdive <codex-skills-dir>\interview-project-deepdive
```

Example destination:

```text
<codex-home>\skills\interview-project-deepdive
```

## Validate

Run the official skill validator from your local Codex skill-creator installation:

```powershell
python <skill-creator-dir>\scripts\quick_validate.py <repo-dir>\interview-project-deepdive
```

Expected result:

```text
Skill is valid!
```

## Example Prompts

- 帮我根据 `resume.pdf` 和 `./my-project` 准备 Java 后端技术面试。
- 阅读这个 GitHub 仓库，生成完整项目分析报告，并把关键技术按 0 基础讲清楚。
- 根据这个项目生成项目深挖面试题，不需要完整准备包。
- 帮我批阅并修改简历，分别生成大厂版和国企版优化稿。
- 结合这个岗位 JD、我的项目和简历，帮我提高简历匹配度。
- 开始模拟面试，按大厂二面风格追问我的项目。
- 根据刚才模拟面试暴露的问题，反向修改我的简历。
- 我这个项目不是自己完整做的，帮我整理诚实但有说服力的回答。

## Design Principles

- Keep `SKILL.md` lean and load references only when needed.
- Tie questions, answers, reports, and resume rewrites to evidence.
- Separate interviewer mode from mentor mode.
- Do not fabricate metrics, ownership, awards, or project impact.
- Support quick mode for narrow requests and full workspace mode for complete preparation packs.
- Keep project stories, resume bullets, and interview answers aligned.
