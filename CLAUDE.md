# CLAUDE.md - AI Assistant Guide for charged-aldrin

This file provides guidance for AI assistants working with this codebase.

## Repository Overview

**Repository**: charged-aldrin
**Owner**: vantra-dang
**Status**: New project (initializing)

## Project Structure

```
charged-aldrin/
├── CLAUDE.md          # AI assistant guidance (this file)
└── (project files to be added)
```

*Note: This section should be updated as the project structure develops.*

## Getting Started

### Prerequisites

<!-- Update this section with actual requirements as they are determined -->
- To be determined based on project technology stack

### Setup Instructions

```bash
# Clone the repository
git clone <repository-url>
cd charged-aldrin

# Additional setup steps to be added
```

## Development Workflow

### Branch Naming Convention

- Feature branches: `feature/<description>`
- Bug fixes: `fix/<description>`
- AI-assisted work: `claude/<session-identifier>`

### Commit Guidelines

- Write clear, descriptive commit messages
- Use conventional commit format when applicable:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation changes
  - `refactor:` for code refactoring
  - `test:` for adding or updating tests
  - `chore:` for maintenance tasks

### Pull Request Process

1. Create a feature branch from main
2. Make changes and commit with clear messages
3. Push to remote and create a pull request
4. Ensure all checks pass before merging

## Code Conventions

<!-- Update this section based on the project's technology stack and coding standards -->

### General Principles

- Write clear, self-documenting code
- Keep functions focused and single-purpose
- Add comments only when the logic isn't self-evident
- Follow the principle of least surprise

### Testing

- Write tests for new functionality
- Ensure existing tests pass before committing
- Test edge cases and error conditions

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read before modifying**: Always read and understand existing code before making changes
2. **Minimal changes**: Make only the changes necessary to accomplish the task
3. **No over-engineering**: Avoid adding features, abstractions, or "improvements" beyond what's requested
4. **Security awareness**: Be cautious of introducing security vulnerabilities (OWASP top 10)
5. **Preserve style**: Match the existing code style and conventions

### Common Tasks

#### Adding New Features
1. Understand the existing architecture
2. Plan the implementation approach
3. Implement with minimal footprint
4. Add appropriate tests
5. Update documentation if needed

#### Fixing Bugs
1. Reproduce and understand the issue
2. Identify the root cause
3. Implement a focused fix
4. Verify the fix doesn't introduce regressions

#### Code Review Assistance
1. Check for logic errors
2. Verify edge case handling
3. Ensure consistent style
4. Look for potential security issues

## Build and Test Commands

<!-- Update these as the project develops -->

```bash
# Build commands (to be added)
# npm run build
# make build
# cargo build

# Test commands (to be added)
# npm test
# make test
# cargo test

# Lint commands (to be added)
# npm run lint
# make lint
```

## Project-Specific Notes

<!-- Add project-specific information, gotchas, and important notes here -->

*This section will be populated as the project develops.*

## Troubleshooting

<!-- Add common issues and solutions here -->

*This section will be populated as common issues are identified.*

---

*Last updated: 2026-02-04*
*This file should be updated as the project evolves to reflect current structure and conventions.*
