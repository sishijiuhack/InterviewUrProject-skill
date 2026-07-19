# InterviewUrProject Skill

InterviewUrProject Skill is a Codex skill for technical interview preparation. It helps an agent analyze resumes, GitHub repositories, local projects, or project descriptions, then generate project deep-dive questions, coached STAR-T answers, zero-basics explanations, review notes, and optional mock interviews.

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
- 根据这个 GitHub 仓库生成项目深挖面试题，不需要完整准备包。
- 开始模拟面试，按大厂二面风格追问我的项目。
- 我这个项目不是自己完整做的，帮我整理诚实但有说服力的回答。

## Design Principles

- Keep `SKILL.md` lean and use references only when needed.
- Tie questions and answers to evidence: resume bullets, code paths, configs, tests, or user statements.
- Separate interviewer mode from mentor mode.
- Do not fabricate metrics or ownership.
- Support quick mode for narrow requests and full workspace mode for complete preparation packs.
