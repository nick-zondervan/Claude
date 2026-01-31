# CLAUDE.md - AI Assistant Guide

This document provides guidance for AI assistants working with this repository.

## Project Overview

**Repository:** Claude
**Status:** New repository (initial setup phase)
**Primary Language:** Not yet established

This is a newly initialized repository. As the project develops, this document should be updated to reflect the current state of the codebase.

## Repository Structure

```
/home/user/Claude/
├── .git/           # Git repository
├── CLAUDE.md       # This file - AI assistant guidance
└── README.md       # Project readme
```

## Current State

This repository is in its initial setup phase with minimal content:
- Single README.md file with project title
- No source code or configuration files yet
- No build system or dependencies configured

## Development Guidelines

### For AI Assistants

When working on this repository:

1. **Read before modifying** - Always read files before making changes
2. **Prefer edits over new files** - Modify existing files when possible
3. **Keep changes focused** - Only make requested changes, avoid over-engineering
4. **Maintain conventions** - Follow established patterns in the codebase
5. **Security awareness** - Avoid introducing vulnerabilities (XSS, injection, etc.)

### Git Workflow

- **Main branch:** `main` (or as specified)
- **Feature branches:** Use descriptive branch names
- **Commits:** Write clear, descriptive commit messages
- **Push:** Always use `git push -u origin <branch-name>`

### Commit Message Format

```
<type>: <short description>

<optional longer description>
```

Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

## Build & Development Commands

*To be documented when build system is configured.*

```bash
# Placeholder - update when dependencies are added
# npm install      # Install dependencies
# npm run build    # Build project
# npm run test     # Run tests
# npm run lint     # Run linter
```

## Testing

*To be documented when test framework is configured.*

## Code Style & Conventions

*To be established as the project develops.*

General principles to follow:
- Write clean, readable code
- Use meaningful variable and function names
- Add comments only where logic isn't self-evident
- Keep functions small and focused
- Follow the principle of least surprise

## Architecture

*To be documented as the project architecture is defined.*

## Key Files

| File | Purpose |
|------|---------|
| `README.md` | Project documentation |
| `CLAUDE.md` | AI assistant guidance (this file) |

## Dependencies

*None currently configured.*

## Environment Setup

*To be documented when environment requirements are established.*

## Common Tasks

### Adding New Features
1. Create a feature branch
2. Implement the feature with tests
3. Update documentation if needed
4. Commit and push changes

### Fixing Bugs
1. Identify and understand the issue
2. Write a test that reproduces the bug
3. Fix the bug
4. Verify the fix passes tests

## Troubleshooting

*To be documented as common issues are identified.*

## Notes for Future Updates

When updating this CLAUDE.md, include:
- [ ] Technology stack details once chosen
- [ ] Build and test commands
- [ ] Directory structure as it evolves
- [ ] API documentation if applicable
- [ ] Deployment procedures
- [ ] Environment variables and configuration
- [ ] CI/CD pipeline information

---

*Last updated: 2026-01-31*
*This document should be updated as the project evolves.*
