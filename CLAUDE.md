# CLAUDE.md — AI Assistant Guide for Effi-AI

This file provides context, conventions, and workflows for AI assistants (Claude and others) working in this repository.

---

## Project Overview

**Effi-AI** is an early-stage project. At the time of this writing, the repository contains only a placeholder README. This document will evolve as the project grows.

- **Repository**: `effi35/Effi-AI`
- **Primary branch**: `main` / `master`
- **Current state**: Initial setup — no source code, dependencies, or build system yet

---

## Repository Structure

```
Effi-AI/
├── README.md        # Project overview (currently a placeholder)
└── CLAUDE.md        # This file — AI assistant guide
```

As the project grows, this section should be updated to reflect the actual directory layout, e.g.:

```
Effi-AI/
├── src/             # Source code
├── tests/           # Test files
├── docs/            # Documentation
├── .github/         # CI/CD workflows
├── README.md
└── CLAUDE.md
```

---

## Development Workflows

### Branch Strategy

- Feature branches should follow the pattern: `<prefix>/<short-description>`
- Claude-generated branches use the pattern: `claude/<short-description>-<session-id>`
- Never push directly to `main` or `master` without a pull request

### Making Changes

1. Always work on a feature branch, never directly on `main`
2. Keep commits atomic and descriptive
3. Write a clear commit message summarizing *what* changed and *why*
4. Open a pull request for review before merging

### Commit Message Convention

Use the imperative mood and keep the subject line under 72 characters:

```
Add initial project scaffolding
Fix off-by-one error in pagination logic
Update CLAUDE.md with new directory structure
```

For larger changes, add a body after a blank line:

```
Refactor authentication module

Replace the custom JWT library with a well-maintained OSS alternative.
This reduces our attack surface and simplifies token validation logic.
```

---

## Code Conventions

> This section should be updated once the primary language(s) and frameworks are chosen.

### General Principles

- Prefer clarity over cleverness — code is read far more than it is written
- Keep functions small and focused on a single responsibility
- Avoid premature abstractions — add them when duplication clearly warrants it
- Do not add unnecessary comments; let the code speak for itself where possible
- Add comments only where the *why* is not obvious from the code

### Security

- Never commit secrets, API keys, or credentials
- Use environment variables for all sensitive configuration
- Validate all external input at system boundaries
- Prefer well-maintained libraries over rolling custom implementations for cryptography and auth

---

## Testing

> Update this section once a testing framework is chosen.

### Principles

- Tests should be co-located with or close to the code they test
- Each test should be independent and reproducible
- Prefer unit tests for pure logic; use integration tests for external dependencies
- Run the full test suite before opening a PR

---

## Environment Setup

> This section should be updated once the project stack is defined.

Until the stack is established, the only prerequisite is:

- Git (any recent version)

Once a language/runtime is chosen, document:

1. Required runtime versions (e.g., Node 20+, Python 3.12+)
2. How to install dependencies
3. How to configure environment variables (provide a `.env.example`)
4. How to run the project locally
5. How to run tests

---

## CI/CD

> This section should be updated once CI/CD is configured.

Intended pipeline stages (to be implemented):

1. **Lint** — enforce code style
2. **Test** — run all unit and integration tests
3. **Build** — compile or bundle the project
4. **Deploy** — ship to staging/production on merge to `main`

---

## AI Assistant Guidelines

When working in this repository, AI assistants (Claude and others) should:

### Always

- Read existing files before proposing or making changes
- Keep changes minimal and focused on what was requested
- Follow the branch and commit conventions described above
- Update this CLAUDE.md file when new conventions, structures, or workflows are established
- Confirm before taking destructive actions (deleting files, force-pushing, dropping data)

### Never

- Push directly to `main` or `master`
- Commit secrets, credentials, or environment-specific values
- Add unnecessary boilerplate, comments, or abstraction layers
- Introduce breaking changes without discussion
- Skip or bypass CI checks (e.g., `--no-verify`)

### When Uncertain

- Ask a clarifying question rather than guessing
- Prefer doing less and confirming scope over doing too much
- Leave a comment in the PR or commit message describing any assumptions made

---

## Updating This File

This CLAUDE.md should be treated as a living document. Update it whenever:

- The project stack or directory structure changes significantly
- New conventions or tooling are adopted
- Workflows (testing, CI/CD, deployment) are established or modified
- Recurring issues arise that AI assistants should be aware of

The goal is to keep this file accurate enough that an AI assistant starting fresh can orient itself quickly and work effectively without requiring extensive back-and-forth.
