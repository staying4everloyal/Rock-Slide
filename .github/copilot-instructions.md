<!-- Generated: concise agent guidance for initial repo inspection -->
# Copilot / AI Agent Instructions

Purpose: Help an AI coding agent become productive quickly in this repository. This file is intentionally short and factual — follow the checklist below and ask clarifying questions when the repo contents are missing or ambiguous.

1) Repo status
- Detected workspace path: `c:/Users/Rocky/git-practice` — no source files detected at time of generation. If files appear later, re-run the discovery checklist in section (2).

2) Quick discovery checklist (what to look for first)
- Root indicators: `README.md`, `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`, `Cargo.toml`, `pom.xml`, `build.gradle`, `setup.py`, `Makefile`, `Dockerfile`, `.github/workflows/`.
- Source layout: look for `src/`, `app/`, `cmd/`, `pkg/`, `lib/`, `server/`, `client/`, or language-specific conventional dirs.
- Test layout: look for `tests/`, `spec/`, `__tests__`, or files named `*_test.*`.
- CI: check `.github/workflows/*.yml` for build and test commands.

3) How to build/run/tests (how to discover)
- If `package.json` exists: run `npm ci` then `npm test` / `npm run build` as defined in `scripts`.
- If `pyproject.toml` or `requirements.txt`: prefer `python -m venv .venv` then `pip install -r requirements.txt` or `pip install .` then run `pytest` if present.
- If none present: open the `README.md` for project-specific commands. If README is missing, ask the human for the preferred build/test commands.

4) Merge strategy for existing AI guidance files
- If an existing `.github/copilot-instructions.md` is present, preserve original content. Add new entries under a header `### AI AGENT GUIDANCE (generated)` and explain that the additions were automated.

5) Project-specific conventions (how to infer)
- Naming: prefer detecting filename patterns (e.g., `handler.go`, `app.py`, `index.ts`) and follow the style already used.
- Tests: if tests import from `src/` or use repo-root imports, follow that import layout when adding code or tests.
- Configuration: prefer existing config files (e.g., `.env.example`, `config/*.yaml`) rather than introducing new formats.

6) Integration points & external dependencies (how to find)
- Look for `Dockerfile`, `docker-compose.yml`, `k8s/` or `helm/` for containerization and infra assumptions.
- Look for SDK keys or external service config in `config/` or `.env.example` — do not assume access; request secrets from maintainers.

7) When editing code or creating files
- Keep changes minimal and local to a single concern. Follow existing formatting tools (prettier, black, rustfmt) if present — run the repo's formatter if available.
- Add unit tests alongside behavior changes using the project's test runner.

8) What to ask the maintainer (priority questions)
- Which commands build and run the project locally? (If missing from README)
- Any private services or credentials required to run integration tests?
- Preferred branch and commit message format for automated changes?

9) If you (the agent) are blocked
- Provide a short summary of what was attempted, the files inspected, and the exact command/output that failed. Prefer to ask a single, concrete question.

-- End of file

### AI AGENT GUIDANCE (generated)

Below are concise, actionable practices an agent should follow when contributing changes or preparing PRs for this repository.

- **PR Title**: Use `type(scope): short description` (e.g. `feat(.github): add copilot instructions`).
- **Branch name**: `feature/<short-desc>` or `fix/<issue-number>-<short-desc>`.
- **Commit messages**: Follow Conventional Commits. Single-line header, optional body. Example:

	- `fix(ci): restore tests on Windows`
	- Body: Brief explanation + `Closes #<issue>` if applicable.

- **PR scope**: Keep changes to a single concern. Include tests and docs in the same PR when adding or changing behavior.
- **Testing before PR**: If project has `package.json`, run:

```powershell
npm ci
npm test
```

If Python project, run:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate
pip install -r requirements.txt
pytest
```

- **CI checks**: Ensure any `.github/workflows/*.yml` steps pass (lint, tests, build). If workflows are missing, note this in the PR and request guidance.

- **Small PR checklist**:
	- **Scope**: Single concern changed.
	- **Tests**: Added/updated if behavior changed.
	- **Docs**: Update `README.md` or `docs/` for visible changes.
	- **Formatting**: Run repo formatter if present (e.g., `prettier`, `black`).
	- **Describe**: In PR description explain intent, testing steps, and any credentials or external services required.

### Quick agent tasks (practical commands)

- Discover project manifests:

```powershell
Get-ChildItem -Recurse -File -Include package.json,pyproject.toml,requirements.txt,go.mod,Cargo.toml,pom.xml,Makefile
```

- List CI workflows:

```powershell
Get-ChildItem -Recurse -File -Filter *.yml -Path .github\workflows\
```

### Concrete patterns observed in this workspace

- Current repo state: This repository contains only `.github/copilot-instructions.md` at the moment. Use the discovery checklist above when source files are added.

If you add a language stack (Node, Python, Go, etc.), I will re-scan and insert concrete file examples (entry points, test runners, typical folder layout) into this file.

-- End of generated guidance
