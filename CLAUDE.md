# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Project Overview

**Effi-AI** is a project currently in its initial setup stage. The repository contains only a minimal README and no source code yet. This file will be updated as the project grows.

## Repository State

- **Status**: Early-stage / skeleton — no source code exists yet
- **Primary branch**: `main` (on remote), `master` (local alias)
- **Only commit**: Initial commit (`e9bd5f2`) with a bare `README.md`

## Git Workflow

### Branch Naming

Feature branches created by Claude must follow this pattern:

```
claude/<short-description>-<session-id>
```

Example: `claude/add-claude-documentation-Vg7aD`

**Never push to `main` or `master` directly.** Always develop on a feature branch and open a pull request.

### Commit Messages

Use the imperative mood, present tense:

```
Add authentication module
Fix null pointer in user service
Update README with setup instructions
```

Avoid vague messages like "fix bug" or "update code."

### Push Command

Always include the upstream flag when pushing a new branch:

```bash
git push -u origin <branch-name>
```

If the push fails due to network errors, retry with exponential backoff: 2s, 4s, 8s, 16s.

### Pull Requests

- Keep PRs focused on a single concern
- Include a clear description of what changed and why
- Reference any related issues

## Development Setup

> This section will be updated once the technology stack is decided.

Placeholder steps:

1. Clone the repository
2. Install dependencies (language/framework TBD)
3. Copy `.env.example` to `.env` and fill in required values
4. Run the development server

## Testing

> No tests exist yet. This section will be updated once a testing framework is chosen.

General expectations:

- Write tests alongside new features, not after
- All tests must pass before merging
- Aim for meaningful coverage of business logic, not 100% line coverage

## Code Conventions

> These will be refined once the technology stack is chosen. The following are default expectations.

- **Formatting**: Use the project's configured formatter (Prettier, Black, gofmt, etc.) — do not manually adjust whitespace
- **Linting**: Fix all linter warnings before committing
- **Comments**: Only comment non-obvious logic; self-documenting code is preferred
- **Error handling**: Handle errors explicitly; do not swallow exceptions silently
- **Security**: Never commit secrets, API keys, or credentials — use environment variables

## Environment Variables

> No `.env` file or secrets are defined yet.

When variables are added, document them here in the format:

| Variable | Required | Description |
|----------|----------|-------------|
| `EXAMPLE_API_KEY` | Yes | API key for the example service |

Never commit real values; use a `.env.example` file with placeholder values.

## File Structure

> Will be populated as the project grows.

```
Effi-AI/
├── CLAUDE.md          # This file
├── README.md          # Project overview for humans
└── ...                # Source code (TBD)
```

## Notes for AI Assistants

- **Do not invent structure**: Only add files and directories that are explicitly requested or clearly necessary
- **Read before editing**: Always read a file before modifying it
- **Minimal changes**: Make only the changes needed; avoid refactoring unrelated code
- **No speculative features**: Do not add error handling, abstractions, or utilities for hypothetical future needs
- **Ask before destructive actions**: Deleting files, force-pushing, or resetting history requires explicit user approval
- **Keep this file current**: Update `CLAUDE.md` whenever significant conventions, tooling, or structure changes are introduced
