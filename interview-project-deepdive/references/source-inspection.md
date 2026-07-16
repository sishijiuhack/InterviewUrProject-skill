# Source Inspection Guide

Use this reference when analyzing a local project, cloned repository, GitHub project, or any code-derived interview evidence.

## Inspection Order

1. **Map the repository**
   - List top-level files and directories.
   - Ignore generated or dependency directories such as `.git`, `node_modules`, `dist`, `build`, `.next`, `.venv`, `venv`, `target`, `coverage`, and `__pycache__`.
   - Identify whether the repository is a single app, monorepo, library, service, security challenge, AI project, or deployment bundle.

2. **Identify the stack**
   - Read manifest and lock files before reading random source files.
   - Record language, framework, runtime, package manager, database, middleware, test tools, and deployment tools.
   - Treat missing manifests as a risk and use file extensions plus directory names as weaker evidence.

3. **Find entry points and request flow**
   - Locate app bootstrap, CLI entry, HTTP router, job worker, model training entry, exploit runner, or deployment entry.
   - Trace one representative flow from input to core logic to output.
   - Record file paths for each step.

4. **Inspect core modules**
   - Find modules that implement business logic, algorithms, security checks, data processing, model logic, or infrastructure orchestration.
   - Prefer code that explains project decisions and interview depth.
   - Note complexity, trade-offs, dependencies, failure modes, and tests.

5. **Inspect data and configuration**
   - Read database schema, ORM models, migrations, environment examples, config files, Docker files, CI files, and deployment manifests.
   - Identify secrets handling, environment assumptions, observability, and rollback or resilience signals.

6. **Inspect tests and quality signals**
   - Look for unit tests, integration tests, fixtures, CI workflows, lint configs, benchmark files, and documentation examples.
   - If tests are absent, record that as an interview risk and suggest safe wording.

7. **Inspect report-level proof**
   - Compare README claims with code evidence.
   - Identify runnable commands from manifests, Makefiles, package scripts, test configs, Docker/Compose files, or CI workflows.
   - Inspect sample data, demo files, screenshots, API examples, notebooks, or seed data when present.
   - Record whether each claim is proven by source code, tests, documentation, command output, or only inference.

8. **Handle monorepos and multi-project repositories**
   - Identify each subproject by manifest files, app directories, service names, packages, or deployment units.
   - Analyze each subproject separately when it has its own stack, entry point, test command, or deployment unit.
   - Explain the relationship between subprojects with an ASCII flow such as `web -> api -> worker -> database`.
   - Do not merge unrelated subprojects into one story unless evidence shows they are part of the same system.

9. **Convert findings into interview evidence**
   - Every claim should cite a resume bullet, file path, config key, test name, or user statement.
   - Mark assumptions explicitly.
   - Do not infer personal ownership from repository contents alone.

## Common Stack Signals

| Signal | What to inspect | Interview angles |
|---|---|---|
| `package.json`, `pnpm-lock.yaml`, `yarn.lock` | scripts, dependencies, framework, build/test commands | front-end architecture, state, API integration, performance, build tooling |
| `pom.xml`, `build.gradle` | Spring modules, dependencies, plugins, test setup | Java back-end, layered architecture, transactions, JVM, deployment |
| `go.mod` | module path, framework, database/client libs | Go concurrency, HTTP services, context, error handling, deployment |
| `requirements.txt`, `pyproject.toml`, `setup.py` | framework, ML/security libs, tooling | Python services, AI pipelines, async, packaging, reproducibility |
| `Dockerfile`, `docker-compose.yml` | runtime, services, ports, volumes, health checks | deployment, dependencies, environment isolation, reliability |
| `.github/workflows/*`, `.gitlab-ci.yml` | test/build/deploy steps | engineering discipline, automation, quality gates |
| `README.md`, docs | claimed features and usage | compare claims with code evidence |

## Front-End Checklist

- Identify framework: React, Vue, Next.js, Nuxt, Vite, Webpack, or other.
- Inspect routes/pages, state management, API clients, component structure, styling system, auth flow, and error handling.
- Look for performance signals: lazy loading, code splitting, memoization, image optimization, caching, bundle config.
- Interview questions should connect UI behavior to concrete components, hooks, stores, or API calls.

## Back-End Checklist

- Identify framework: Spring Boot, Gin, Express, FastAPI, Django, Rails, or other.
- Inspect routes/controllers, services, repositories/DAO, models/entities, middleware/interceptors, auth, validation, and error handling.
- Inspect database access, transactions, caching, queues, scheduled jobs, logging, tracing, and rate limiting.
- Interview questions should connect design choices to request flow, data consistency, performance, and failure modes.

## Python / AI Checklist

- Identify task type: training, inference, RAG, evaluation, data processing, model serving, or automation.
- Inspect data loading, preprocessing, model definition, training loop, evaluation metrics, prompt/RAG pipeline, and deployment entry.
- Check reproducibility: seeds, config files, dataset paths, dependency pins, checkpoints, and experiment logging.
- Interview questions should connect model choices to data, metrics, latency, cost, failure cases, and evaluation.

## Security Project Checklist

- Identify whether the project is defensive tooling, vulnerability research, CTF, scanner, exploit demo, log analysis, or incident response.
- Inspect threat model, input handling, parsing, auth/session logic, sandboxing, exploit path, detection rules, and reports.
- Separate CTF technique from production security practice.
- Interview questions should test root cause, exploitation path, prevention, bypasses, and safe disclosure mindset.

## DevOps / Deployment Checklist

- Inspect Docker, Compose, Kubernetes, Terraform, Ansible, CI/CD, environment files, monitoring configs, and release scripts.
- Identify service dependencies, ports, health checks, scaling assumptions, secrets management, and rollback strategy.
- Interview questions should test reliability, observability, incident handling, and operational trade-offs.

## Evidence Quality Levels

| Level | Evidence | How to use it |
|---|---|---|
| Strong | Source file path plus function/module, test, config, or resume bullet | Use directly in questions and answers. |
| Medium | Manifest dependency, directory naming, README claim, or user statement | Use with cautious wording. |
| Weak | File extension pattern or inferred architecture | Mark as assumption and ask for confirmation if important. |

## Test Result Rules

- If a test/build/lint command is actually run, cite the command and summarize the observed result.
- If a command is not run, do not claim it passed. Explain why it was not run and provide the suggested command.
- If CI exists, summarize what it checks, but do not claim the latest CI passed unless evidence is available.
- If tests are absent, mark this as a quality risk and suggest practical tests the candidate could add.
- If running a command requires secrets, paid services, production access, or destructive setup, do not run it; document the constraint.

## Report-Level Analysis Checklist

Use this checklist before writing a complete project analysis report:

- Project purpose is stated in interview-ready language.
- Tech stack is supported by manifests or source files.
- Architecture is tied to entry points, routes, modules, data models, and deployment/config files.
- Core technologies are explained with project-specific evidence and underlying principles.
- Test results are actual observed results, repository evidence, or clearly marked as not run.
- Development logic chain explains requirement -> design -> implementation -> testing -> deployment/review.
- Key terms are explained for zero-basics and normal developer readers.
- Learning links, if searched, are marked as external learning resources rather than project evidence.

## Output Rules

- Prefer specific evidence: `src/api/user.ts`, `internal/router/router.go`, `app/services/auth.py`, `.github/workflows/ci.yml`.
- Avoid unsupported claims such as "high concurrency", "microservice", or "optimized" unless evidence supports them.
- When code quality is weak, frame it as interview preparation risk, not personal criticism.
- If a project is not fully authored by the candidate, separate "candidate can explain" from "candidate personally implemented".
