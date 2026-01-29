# CLAUDE.md - AI Assistant Guidelines for LA-Sales

This document provides guidance for AI assistants working with the LA-Sales codebase.

## Project Overview

**LA-Sales** is a project repository owned by Stucker000. This is a new repository currently in initial setup phase.

## Repository Structure

```
LA-Sales/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── .git/              # Git configuration
```

*Note: This structure will be updated as the project develops.*

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI-assisted work: `claude/<description>-<session-id>`

### Commit Messages

Follow conventional commit format:
- `feat:` for new features
- `fix:` for bug fixes
- `docs:` for documentation changes
- `refactor:` for code refactoring
- `test:` for adding/updating tests
- `chore:` for maintenance tasks

### Git Operations

1. Always work on feature branches, not main/master
2. Fetch before starting work: `git fetch origin`
3. Push with upstream tracking: `git push -u origin <branch-name>`

## Code Conventions

*To be defined as the project develops. Common conventions to establish:*

- [ ] Programming language(s) and versions
- [ ] Code style guide / linter configuration
- [ ] Testing framework and coverage requirements
- [ ] Documentation standards
- [ ] Dependency management approach

## Build & Development Commands

*To be documented as tooling is set up.*

```bash
# Placeholder for common commands
# npm install / pip install / etc.
# npm run dev / python manage.py runserver / etc.
# npm test / pytest / etc.
```

## Testing Guidelines

*To be defined when testing infrastructure is established.*

## Key Files & Directories

*To be documented as the codebase structure is established.*

## AI Assistant Instructions

When working on this repository:

1. **Read before modifying** - Always read files before making changes
2. **Minimal changes** - Only modify what's necessary for the task
3. **Preserve style** - Match existing code style and conventions
4. **Test changes** - Run relevant tests after modifications
5. **Clear commits** - Write descriptive commit messages
6. **Update docs** - Keep this file updated when adding significant features or changing workflows

## Notes for Future Updates

This CLAUDE.md should be updated to include:
- Specific technology stack details once chosen
- API documentation and endpoints (if applicable)
- Database schema information (if applicable)
- Deployment procedures
- Environment variables and configuration
- Third-party integrations

---

*Last updated: 2026-01-29*
*Repository status: Initial setup*
