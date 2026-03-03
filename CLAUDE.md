# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Name:** ClaudeCode_test
**Owner:** thara7400
**Purpose:** A test repository for exploring Claude Code CLI functionality.
**State:** Minimal — currently contains only a README and this documentation file.

## Directory Structure

```
ClaudeCode_test/
├── README.md       # Project title and top-level description
└── CLAUDE.md       # This file — guidance for AI assistants
```

As the project grows, new directories and files should be added here.

## Git Workflow

### Branches

| Branch | Purpose |
|--------|---------|
| `main` | Stable, production-ready code |
| `master` | Legacy default branch (maps to origin) |
| `claude/<description>-<session-id>` | AI-generated feature branches |

### Branch Naming Convention

- Human-created features: `feature/<short-description>`
- Bug fixes: `fix/<short-description>`
- AI-generated work: `claude/<short-description>-<session-id>`

### Commit Conventions

- Use clear, imperative-mood commit messages (e.g., `Add user authentication`)
- Keep subject line under 72 characters
- Reference issues or PRs where applicable
- GPG/SSH commit signing is enabled — do not bypass with `--no-gpg-sign`

### Push Workflow

```bash
# Always push with tracking:
git push -u origin <branch-name>

# Branch names for AI sessions must follow:
# claude/<description>-<session-id>
# Otherwise the push will fail with HTTP 403.
```

On network failure, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

## Development Workflow

Since the repository currently has no build system, tests, or linting:

1. Make changes on a feature branch (never directly on `main`/`master`)
2. Commit with a descriptive message
3. Push to the remote branch
4. Open a pull request for review

### When Adding a Build System

Update this section with:
- How to install dependencies
- How to run the build
- How to run tests
- How to run linting/formatting

## AI Assistant Guidelines

### What to Do

- Read existing files before modifying them
- Keep changes minimal and focused on the stated task
- Commit and push changes to the designated branch
- Update `CLAUDE.md` whenever significant conventions or structure changes

### What to Avoid

- Never push directly to `main` or `master`
- Do not use `--no-verify` or `--no-gpg-sign` flags on git commands
- Avoid creating files unless clearly required by the task
- Do not add over-engineered abstractions for simple one-off tasks
- Do not add speculative features or refactors beyond what was requested

### Git Identity

The repository is configured with:
- **User:** Claude (`noreply@anthropic.com`)
- **Signing:** SSH-based commit signing enabled by default

## Future Development Notes

As this repository evolves, consider adding:

- **Language/framework:** Document the primary language and framework once chosen
- **Dependency management:** Add relevant package manager instructions
- **Testing:** Document test runner commands (e.g., `npm test`, `pytest`, `cargo test`)
- **Linting:** Document linter setup (e.g., ESLint, Ruff, Clippy)
- **CI/CD:** Document any GitHub Actions or other pipeline configurations
- **Environment variables:** Document required env vars and provide an `.env.example`
