# CLAUDE.md - AI Assistant Guidelines

This file provides guidance for AI assistants (like Claude) working with this repository. It documents the codebase structure, development workflows, and conventions to follow.

---

## Repository Overview

**Repository**: vinodwa/vinod
**Status**: New repository (under development)
**Last Updated**: 2026-02-01

### Purpose
<!-- Describe the main purpose and goals of this project -->
*To be documented as the project develops.*

### Tech Stack
<!-- List main technologies, frameworks, and languages -->
*To be documented as the project develops.*

---

## Project Structure

```
/home/user/vinod/
├── CLAUDE.md          # AI assistant guidelines (this file)
└── ...                # Project files to be added
```

<!-- Update this structure as the codebase grows. Example:
├── src/               # Source code
│   ├── components/    # UI components
│   ├── services/      # Business logic
│   ├── utils/         # Utility functions
│   └── index.ts       # Entry point
├── tests/             # Test files
├── docs/              # Documentation
├── package.json       # Dependencies and scripts
└── tsconfig.json      # TypeScript configuration
-->

---

## Development Workflows

### Getting Started
```bash
# Clone the repository
git clone <repository-url>
cd vinod

# Install dependencies (update when applicable)
# npm install / yarn install / pip install -r requirements.txt
```

### Common Commands
<!-- Document build, test, and run commands as they are established -->
| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run build` | Build the project |
| `npm test` | Run tests |
| `npm run lint` | Run linter |
| `npm start` | Start the application |

*Update these commands based on actual project setup.*

### Branch Strategy
- **Main branch**: Production-ready code
- **Feature branches**: Use `feature/<name>` for new features
- **Bug fix branches**: Use `fix/<name>` for bug fixes
- **Claude branches**: AI-assisted work uses `claude/` prefix

---

## Code Conventions

### General Guidelines
1. **Keep it simple**: Avoid over-engineering. Only add complexity when necessary.
2. **Consistency**: Follow existing patterns in the codebase.
3. **Documentation**: Add comments only where logic isn't self-evident.
4. **Testing**: Write tests for new functionality.
5. **Security**: Never commit secrets, credentials, or sensitive data.

### File Naming
<!-- Document naming conventions as they are established -->
- Use lowercase with hyphens for files: `my-component.ts`
- Use PascalCase for component files: `MyComponent.tsx`
- Use camelCase for utility files: `myUtils.ts`

### Code Style
<!-- Document linting and formatting rules -->
- Follow the project's linter configuration
- Use consistent indentation (spaces/tabs as configured)
- Keep functions small and focused
- Prefer descriptive variable names

---

## Testing

### Test Structure
<!-- Document test organization -->
```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
└── e2e/            # End-to-end tests
```

### Running Tests
```bash
# Run all tests
npm test

# Run specific test file
npm test -- path/to/test

# Run with coverage
npm test -- --coverage
```

---

## AI Assistant Instructions

### When Working on This Repository

1. **Read before modifying**: Always read files before making changes. Understand existing code and patterns.

2. **Stay focused**: Only make changes that are directly requested. Avoid adding unrequested features or "improvements".

3. **Respect existing patterns**: Follow the conventions already established in the codebase.

4. **Security first**: Never introduce security vulnerabilities. Be cautious with:
   - User input handling
   - SQL queries (prevent injection)
   - Authentication/authorization
   - Sensitive data exposure

5. **Test your changes**: Ensure existing tests pass and add tests for new functionality.

6. **Commit practices**:
   - Use clear, descriptive commit messages
   - Stage specific files rather than using `git add -A`
   - Never commit secrets or credentials

### Things to Avoid
- Over-engineering solutions
- Adding unnecessary dependencies
- Making changes outside the requested scope
- Creating documentation files unless explicitly requested
- Using emojis unless requested
- Guessing at missing information (ask instead)

### Key Files to Know
<!-- List important files AI assistants should be aware of -->
| File | Purpose |
|------|---------|
| `CLAUDE.md` | AI assistant guidelines (this file) |
| `README.md` | Project documentation |
| `package.json` | Dependencies and scripts |
| `.env.example` | Environment variable template |

---

## Architecture Notes

### Design Patterns
<!-- Document key architectural patterns used -->
*To be documented as the architecture develops.*

### Data Flow
<!-- Describe how data flows through the application -->
*To be documented as the architecture develops.*

### External Dependencies
<!-- List and describe key external services/APIs -->
*To be documented as integrations are added.*

---

## Troubleshooting

### Common Issues
<!-- Document common problems and solutions -->

| Issue | Solution |
|-------|----------|
| Build fails | Check Node.js version, clear node_modules and reinstall |
| Tests fail | Ensure test database is running, check environment variables |
| Lint errors | Run `npm run lint:fix` to auto-fix |

### Getting Help
- Check existing documentation in `/docs`
- Review related issues in the repository
- Consult the team's communication channels

---

## Changelog

### 2026-02-01
- Initial CLAUDE.md created
- Established baseline structure for AI assistant guidelines

---

*This document should be updated as the project evolves. Keep it current with the latest conventions and workflows.*
