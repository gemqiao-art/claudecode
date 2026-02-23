# CLAUDE.md

This file provides guidance to AI assistants (including Claude Code) working in this repository.

## Repository Overview

- **Name:** claudecode
- **Owner:** gemqiao-art
- **Status:** Initial setup — the project is in its early stages.

## Project Structure

```
claudecode/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (additional files to be added)
```

As the codebase grows, update this section to reflect the directory layout and module responsibilities.

## Development Workflows

### Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd claudecode
```

### Branching

- Feature branches should follow the pattern: `feature/<description>`
- Bug-fix branches: `fix/<description>`
- Keep commits focused and atomic with clear messages.

### Commit Messages

- Use imperative mood ("Add feature" not "Added feature").
- Keep the subject line under 72 characters.
- Include context in the body when the change isn't self-explanatory.

## Code Conventions

> Update this section as the project adopts languages, frameworks, and tooling.

- Prefer simplicity and readability over cleverness.
- Follow the established patterns already present in the codebase.
- Write tests for new functionality.
- Do not introduce unnecessary dependencies.

## Build & Test

> Fill in once build tooling and test frameworks are configured.

```bash
# Example placeholders — replace with actual commands
# npm install / pip install -r requirements.txt
# npm test / pytest
# npm run build / make build
```

## Key Files

| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidance |

## Notes for AI Assistants

- **Read before writing.** Always read existing files before proposing changes.
- **Stay focused.** Only make changes that are directly requested or clearly necessary.
- **Don't over-engineer.** Keep solutions simple; avoid adding features or abstractions beyond what's needed.
- **Respect existing patterns.** Match the style and conventions already in use.
- **Security matters.** Avoid introducing vulnerabilities (injection, XSS, etc.).
- **Test your changes.** Run the project's test suite after making modifications and fix any failures.
