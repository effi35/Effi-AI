# CLAUDE.md — AI Assistant Guide for Effi-AI

This file provides context and conventions for AI assistants (e.g., Claude Code) working in this repository.

---

## Repository Overview

**Effi-AI** is a newly initialized project. The repository currently contains a minimal skeleton (`README.md` only) and is ready for active development.

- **Repository**: `effi35/Effi-AI`
- **Default branch**: `main`
- **Development branch convention**: `claude/<description>-<sessionId>` (see Git Workflow below)

---

## Current State

The project is in its initial bootstrapping phase:

| Item | Status |
|------|--------|
| Source code | Not yet added |
| Dependencies | Not yet defined |
| Test suite | Not yet configured |
| CI/CD | Not yet configured |
| Tech stack | Not yet determined |

As the project evolves, update this file to reflect the actual structure, stack, and conventions.

---

## Git Workflow

### Branch Strategy

- **`main`** — stable, production-ready code
- **`master`** — legacy default (may be an alias for `main`)
- **`claude/<description>-<sessionId>`** — AI-driven feature/fix branches

When working as an AI assistant:
1. Always develop on the designated `claude/` branch for the session.
2. Never push directly to `main` or `master` without explicit user permission.
3. Commit with clear, descriptive messages (see below).
4. Push with: `git push -u origin <branch-name>`

### Commit Message Convention

Write commit messages that explain *why*, not just *what*:

```
<type>: <short summary>

<optional body explaining context or rationale>
```

**Types**: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`

**Examples**:
```
feat: add user authentication with JWT
docs: add CLAUDE.md with project conventions
fix: handle empty API response in data parser
```

---

## Development Guidelines for AI Assistants

### General Principles

- **Read before editing** — always read a file before modifying it.
- **Minimal changes** — only change what is necessary; avoid scope creep.
- **No speculative abstractions** — don't add helpers or utilities for hypothetical future use.
- **No unnecessary files** — prefer editing existing files over creating new ones.
- **No security vulnerabilities** — avoid command injection, XSS, SQL injection, and other OWASP Top 10 issues.

### Code Quality

- Keep solutions simple and focused on the stated task.
- Do not add comments, docstrings, or type annotations to code that wasn't changed.
- Do not add error handling for scenarios that cannot occur; trust internal framework guarantees.
- Validate only at system boundaries (user input, external APIs).

### Risky Actions — Always Confirm First

Before taking any of the following actions, communicate clearly and get user confirmation:

- Deleting files, branches, or data
- Force-pushing (`--force`) to any branch
- Resetting uncommitted work (`git reset --hard`, `git restore .`)
- Modifying CI/CD pipelines or shared infrastructure
- Pushing to `main`/`master`
- Sending messages to external services or APIs with side effects

---

## File & Directory Conventions

Once the project structure is established, document it here. Typical expectations:

```
Effi-AI/
├── CLAUDE.md          # This file — AI assistant context
├── README.md          # Human-facing project documentation
├── src/               # Application source code (to be created)
├── tests/             # Test suite (to be created)
├── .github/           # CI/CD workflows (to be created)
└── <config files>     # e.g., package.json, pyproject.toml, etc.
```

---

## Tech Stack (To Be Determined)

Once the technology stack is chosen, document the following here:

- **Language(s)**: e.g., Python 3.x, TypeScript, etc.
- **Framework(s)**: e.g., FastAPI, Next.js, etc.
- **Package manager**: e.g., `pip`, `npm`, `pnpm`, `uv`
- **Test runner**: e.g., `pytest`, `jest`, `vitest`
- **Linter/Formatter**: e.g., `ruff`, `eslint`, `prettier`

---

## Running the Project

> Commands will be added here once the project is set up.

```bash
# Install dependencies
# <command TBD>

# Run development server
# <command TBD>

# Run tests
# <command TBD>

# Lint / format
# <command TBD>
```

---

## Environment Variables

> Document required environment variables here once known.

Create a `.env` file at the project root (never commit it). Use `.env.example` as a template.

```
# Example .env.example (create this file when env vars are needed)
# API_KEY=your_api_key_here
```

---

## Testing Conventions

> Fill in once the test suite is established.

- Test files should be colocated in a `tests/` directory or alongside source files (depending on chosen convention).
- All new features should include corresponding tests.
- Run tests before committing changes.

---

## Updating This File

Keep this file current as the project evolves:

- When adding a new dependency or tool, document it in the Tech Stack section.
- When establishing directory structure, update the File & Directory layout.
- When adding environment variables, update the `.env.example` and the section above.
- When configuring CI/CD, document the pipeline steps.

This file is the primary context source for AI assistants — an accurate CLAUDE.md enables faster, safer, and more consistent contributions.
