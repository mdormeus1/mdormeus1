# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is newly initialized and currently empty. This CLAUDE.md was created as the first file to establish conventions and workflows for future development.

## Git Conventions

### Branch Naming

- AI-assisted feature branches follow the pattern: `claude/<session-slug>`
  - Example: `claude/claude-md-mm8bxes416aa7fg0-4yuSv`
- Human-authored feature branches should use: `feature/<short-description>`, `fix/<short-description>`, or `chore/<short-description>`
- Never push directly to `main` or `master` without a pull request.

### Commit Messages

Use clear, imperative-mood commit messages:

```
Add user authentication module
Fix off-by-one error in pagination logic
Refactor database connection pooling
```

- First line: 50 characters or fewer, imperative mood, no period
- Blank line, then optional body with context/reasoning if needed
- Reference issue numbers where applicable: `Fixes #42`

### Remote

- Origin: `mdormeus1/mdormeus1`
- Always push AI-authored branches with: `git push -u origin <branch-name>`

## Development Workflow

Since the project is in its earliest stage, the following workflow should be adopted as code is added:

1. **Understand before modifying** — Read existing files before suggesting or making changes.
2. **Minimal changes** — Only change what is necessary to complete the task. Avoid refactoring or cleanup unless explicitly requested.
3. **Test before committing** — Run all available tests and linters before committing (commands will be documented here as the project grows).
4. **One concern per commit** — Each commit should represent a single logical change.

## Project Structure (To Be Populated)

As files are added, update this section to reflect the layout:

```
mdormeus1/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Project overview (to be created)
└── src/               # Source code (to be created)
```

## Code Conventions

Document language-specific conventions here as the project stack is established. Typical things to capture:

- **Language & runtime version** (e.g., Node 20, Python 3.12, Go 1.22)
- **Formatter / linter** (e.g., Prettier, ESLint, Black, golangci-lint)
- **Test framework** (e.g., Jest, pytest, Go test)
- **How to run tests**: `<command>`
- **How to build**: `<command>`
- **How to lint**: `<command>`

## AI Assistant Guidelines

### Do

- Read files before editing them.
- Prefer editing existing files over creating new ones.
- Keep solutions simple — avoid over-engineering.
- Use the established branch naming convention for all work.
- Commit with descriptive messages and push to the correct branch.
- Ask for clarification when requirements are ambiguous.

### Do Not

- Push to `main`/`master` directly.
- Add unnecessary comments, docstrings, or boilerplate.
- Introduce features or abstractions not explicitly requested.
- Delete or overwrite files without confirming the action with the user.
- Use `--no-verify` to skip git hooks.
- Introduce security vulnerabilities (SQL injection, XSS, command injection, etc.).

## Updating This File

This file should be updated whenever:

- A new language, framework, or major dependency is added.
- Build, test, or lint commands change.
- New conventions are agreed upon.
- The project structure changes significantly.

Keep this file accurate and concise — it is the first thing an AI assistant reads when starting work in this repository.
