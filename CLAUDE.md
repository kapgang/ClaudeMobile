# CLAUDE.md - AI Assistant Guide for ClaudeMobile

This document provides essential context for AI assistants working on the ClaudeMobile project.

## Project Overview

**ClaudeMobile** is a mobile application project. This repository is currently in its initial setup phase.

### Repository Status
- **Current State**: New repository (initial setup)
- **Primary Branch**: `main` (to be created)
- **Development Branch Pattern**: `claude/<feature-name>-<session-id>`

## Project Structure

As the project develops, follow this recommended structure:

```
ClaudeMobile/
├── CLAUDE.md              # This file - AI assistant guide
├── README.md              # Project documentation
├── .gitignore             # Git ignore rules
├── src/                   # Source code
│   ├── components/        # Reusable UI components
│   ├── screens/           # Application screens
│   ├── services/          # API and business logic
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom hooks
│   ├── types/             # Type definitions
│   └── constants/         # Constants and configuration
├── assets/                # Static assets (images, fonts)
├── tests/                 # Test files
└── docs/                  # Additional documentation
```

## Development Workflows

### Git Workflow

1. **Branch Naming**: Use `claude/<feature-description>-<session-id>` format
2. **Commit Messages**: Write clear, descriptive commit messages
   - Use imperative mood: "Add feature" not "Added feature"
   - Keep subject line under 50 characters
   - Reference issues when applicable
3. **Push Strategy**: Always use `git push -u origin <branch-name>`

### Code Review Checklist

Before committing, ensure:
- [ ] Code follows project style conventions
- [ ] No security vulnerabilities introduced
- [ ] Tests pass (when applicable)
- [ ] No console.log or debug statements left in code
- [ ] Types are properly defined (for TypeScript projects)

## Key Conventions

### Code Style

1. **Naming Conventions**
   - Components: PascalCase (`UserProfile.tsx`)
   - Utilities/Hooks: camelCase (`useAuth.ts`, `formatDate.ts`)
   - Constants: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)
   - Types/Interfaces: PascalCase with descriptive names

2. **File Organization**
   - One component per file
   - Co-locate related files (component, styles, tests)
   - Keep files focused and single-purpose

3. **Import Order**
   - External dependencies first
   - Internal absolute imports
   - Relative imports
   - Type imports last

### Best Practices

1. **Security**
   - Never commit secrets or API keys
   - Validate all user inputs
   - Use environment variables for configuration
   - Follow OWASP mobile security guidelines

2. **Performance**
   - Optimize images and assets
   - Implement lazy loading where appropriate
   - Minimize unnecessary re-renders
   - Profile and optimize critical paths

3. **Accessibility**
   - Include proper accessibility labels
   - Ensure adequate color contrast
   - Support screen readers
   - Test with accessibility tools

## AI Assistant Guidelines

### When Working on This Codebase

1. **Read Before Writing**: Always read existing files before making modifications
2. **Minimal Changes**: Only make changes directly requested or clearly necessary
3. **Avoid Over-Engineering**: Keep solutions simple and focused
4. **Security First**: Never introduce security vulnerabilities
5. **Consistency**: Follow existing patterns and conventions

### Task Approach

1. **Exploration**: Use TodoWrite to plan complex tasks
2. **Implementation**: Make incremental, focused changes
3. **Verification**: Test changes when possible
4. **Documentation**: Update relevant docs when needed

### Common Commands

```bash
# Git operations
git status                    # Check repository status
git add .                     # Stage all changes
git commit -m "message"       # Commit with message
git push -u origin <branch>   # Push to remote

# Project-specific commands (to be added as project develops)
# npm install                 # Install dependencies
# npm run dev                 # Start development server
# npm run test                # Run tests
# npm run build               # Build for production
```

## Environment Setup

### Prerequisites (Planned)
- Node.js (v18 or later recommended)
- npm or yarn
- Mobile development environment (iOS/Android SDKs as needed)

### Getting Started

```bash
# Clone the repository
git clone <repository-url>
cd ClaudeMobile

# Install dependencies (when package.json exists)
npm install

# Start development (when configured)
npm run dev
```

## Testing Strategy

### Test Categories (Planned)
1. **Unit Tests**: Individual component and function testing
2. **Integration Tests**: Feature and flow testing
3. **E2E Tests**: Full application testing

### Running Tests
```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Run tests with coverage
npm run test:coverage
```

## Troubleshooting

### Common Issues

| Issue | Solution |
|-------|----------|
| Git push fails | Ensure branch name follows `claude/*` pattern |
| Dependency conflicts | Delete `node_modules` and reinstall |
| Build failures | Check for TypeScript errors first |

## Resources

- [React Native Documentation](https://reactnative.dev/docs/getting-started) (if applicable)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Mobile Security Guidelines](https://owasp.org/www-project-mobile-security/)

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-03 | 1.0.0 | Initial CLAUDE.md creation |

---

*This document should be updated as the project evolves. AI assistants should reference this file at the start of each session for the most current project context.*
