# CLAUDE.md - AI Assistant Guide

> **Last Updated:** 2025-11-26
> **Repository Status:** Newly initialized, no project files yet

This document provides comprehensive guidance for AI assistants (like Claude) working with this codebase. It outlines the project structure, development workflows, coding conventions, and best practices.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Repository Structure](#repository-structure)
- [Development Workflow](#development-workflow)
- [Coding Conventions](#coding-conventions)
- [Git Practices](#git-practices)
- [Testing Guidelines](#testing-guidelines)
- [AI Assistant Guidelines](#ai-assistant-guidelines)
- [Common Tasks](#common-tasks)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Project Overview

### Current Status
**This is a newly initialized repository with no project files yet.**

### Project Type
- **Language:** _To be determined_
- **Framework:** _To be determined_
- **Purpose:** _To be determined_
- **Target Platform:** Linux (development environment)

### Key Technologies
_To be populated as project develops_

### Project Goals
_To be populated as project develops_

---

## 📁 Repository Structure

### Current Structure
```
claude-code-test/
├── .git/               # Git repository metadata
└── CLAUDE.md          # This file
```

### Planned Structure
_Update this section as the project structure evolves. Example template:_

```
project-root/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── config/            # Configuration files
├── scripts/           # Build and utility scripts
├── .gitignore         # Git ignore patterns
├── README.md          # Project documentation
└── CLAUDE.md          # AI assistant guide (this file)
```

### Important Directories
_To be populated with descriptions of key directories and their purposes_

### Configuration Files
_List and describe important configuration files as they are added_

---

## 🔄 Development Workflow

### Git Branch Strategy

**Current Development Branch:**
- Branch: `claude/claude-md-mifliste2ys1qy7b-01Sk8N52cZiY5232SPZu87Qd`
- Remote: `http://local_proxy@127.0.0.1:50076/git/slaufer/claude-code-test`

**Branch Naming Conventions:**
- Claude-created branches: `claude/<session-id>`
- Feature branches: `feature/<feature-name>`
- Bug fixes: `bugfix/<issue-description>`
- Hotfixes: `hotfix/<issue-description>`

### Development Process

1. **Starting Work**
   - Ensure you're on the correct branch
   - Pull latest changes if collaborating
   - Review any open issues or tasks

2. **Making Changes**
   - Write clear, focused commits
   - Test changes before committing
   - Follow coding conventions (see below)

3. **Committing**
   - Write descriptive commit messages
   - Use conventional commit format (recommended)
   - Example: `feat: add user authentication module`

4. **Pushing Changes**
   - Use: `git push -u origin <branch-name>`
   - Retry on network errors (up to 4 times with exponential backoff: 2s, 4s, 8s, 16s)
   - Ensure branch name starts with 'claude/' for Claude-created branches

5. **Code Review** _(if applicable)_
   - Create pull request with clear description
   - Address review comments
   - Ensure CI/CD passes

### Build Process
_To be documented when build system is established_

---

## 💻 Coding Conventions

### General Principles

1. **Simplicity First**
   - Avoid over-engineering
   - Only implement what's requested
   - Don't add unnecessary features or abstractions

2. **Code Quality**
   - Write clear, self-documenting code
   - Add comments only when logic isn't self-evident
   - Keep functions small and focused

3. **Security**
   - Prevent command injection vulnerabilities
   - Avoid XSS, SQL injection, and other OWASP Top 10 issues
   - Validate input at system boundaries
   - Don't validate internal code that can be trusted

4. **Error Handling**
   - Only add error handling for scenarios that can actually occur
   - Trust internal code and framework guarantees
   - Validate at system boundaries (user input, external APIs)

### Language-Specific Conventions
_To be populated based on the primary language(s) used_

### File Naming
_To be documented based on project conventions_

### Code Organization
_To be documented based on project architecture_

---

## 🔀 Git Practices

### Commit Messages

**Format:** Use conventional commits format

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Test additions or changes
- `chore`: Build process or auxiliary tool changes

**Examples:**
```
feat(auth): add JWT token validation

fix(api): resolve null pointer exception in user endpoint

docs: update installation instructions
```

### Commit Guidelines

1. **What to Commit**
   - Logical, atomic changes
   - Complete, working features
   - Bug fixes with tests

2. **What NOT to Commit**
   - Secrets or credentials (.env files, API keys)
   - Large binary files (unless necessary)
   - Debug code or commented-out code
   - Temporary files

3. **Pre-Commit Checks**
   - Run tests
   - Check for linting errors
   - Verify no secrets are included
   - Ensure code builds successfully

### Branch Management

1. **Creating Branches**
   - Use descriptive names
   - Follow naming conventions
   - Branch from the appropriate base branch

2. **Merging**
   - Keep branches up to date with base branch
   - Resolve conflicts carefully
   - Use pull requests for code review

3. **Cleanup**
   - Delete merged branches
   - Keep branch list manageable

---

## 🧪 Testing Guidelines

### Testing Strategy
_To be documented when testing framework is established_

### Test Structure
_To be documented with examples_

### Running Tests
_Commands and procedures to be documented_

### Test Coverage
_Coverage goals and measurement tools to be documented_

---

## 🤖 AI Assistant Guidelines

### Core Principles

1. **Read Before Writing**
   - ALWAYS read files before modifying them
   - Understand existing code and patterns
   - Don't propose changes to unread code

2. **Task Planning**
   - Use TodoWrite tool for complex, multi-step tasks
   - Break down large tasks into smaller steps
   - Mark tasks as in_progress, then completed

3. **Tool Usage**
   - Use specialized tools (Read, Edit, Write) over bash commands for file operations
   - Run independent operations in parallel
   - Use Task tool for complex searches and explorations

4. **Communication**
   - Be concise and direct
   - Don't use emojis unless requested
   - Output text to communicate, not bash echo
   - Provide clear explanations of changes

### When to Use Tools

- **Grep/Glob**: Quick, specific searches
- **Task + Explore**: Understanding codebase structure, answering "how does X work"
- **Read**: Viewing file contents
- **Edit**: Modifying existing files (preferred over Write)
- **Write**: Creating new files (use sparingly)
- **TodoWrite**: Planning and tracking complex tasks

### Code Modification Rules

1. **Minimal Changes**
   - Only change what's necessary
   - Don't refactor surrounding code unless asked
   - Don't add extra features

2. **No Unnecessary Additions**
   - Don't add docstrings to unchanged code
   - Don't add type annotations unless requested
   - Don't add comments to self-evident code
   - Don't create abstractions for one-time operations

3. **Clean Deletions**
   - Remove unused code completely
   - No backwards-compatibility hacks (renaming unused _vars, // removed comments)
   - Don't re-export removed types

### File References

When referencing code locations, use the format:
```
file_path:line_number
```

Example: "The authentication logic is in `src/auth/login.js:142`"

### Security Considerations

- Identify and fix security vulnerabilities immediately
- Check for OWASP Top 10 issues
- Validate input at system boundaries
- Warn about committing secrets

---

## 📝 Common Tasks

### Setting Up Development Environment
_To be documented when project is initialized_

### Building the Project
_To be documented when build system is established_

```bash
# Example placeholder
# npm run build
# or
# make build
```

### Running Tests
_To be documented when testing is set up_

```bash
# Example placeholder
# npm test
# or
# pytest
```

### Adding Dependencies
_To be documented based on package manager used_

### Deploying
_To be documented when deployment process is established_

---

## 🔧 Troubleshooting

### Git Issues

**Problem:** Push fails with 403 error
- **Solution:** Ensure branch name starts with 'claude/' for Claude-created branches
- Verify you're on the correct branch: `git branch --show-current`

**Problem:** Network errors during git operations
- **Solution:** Operations automatically retry up to 4 times with exponential backoff
- Wait for retries to complete before manual intervention

### Build Issues
_To be populated as common issues are encountered_

### Test Failures
_To be populated as common issues are encountered_

### Common Errors
_To be populated with solutions to frequent problems_

---

## 📚 Additional Resources

### Documentation
- [README.md](README.md) - _(when created)_
- Project-specific documentation - _(to be added)_

### External References
_Links to relevant documentation, APIs, frameworks, etc._

### Team Contacts
_If applicable, list team members or channels for questions_

---

## 🔄 Maintenance

### Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions are adopted
- Build or test processes change
- Common issues and solutions are identified
- New tools or frameworks are added

**Responsibility:** AI assistants should update this file proactively when making significant changes to the codebase or discovering important patterns.

### Version History

| Date       | Changes                                      | Updated By |
|------------|----------------------------------------------|------------|
| 2025-11-26 | Initial creation for empty repository        | Claude     |

---

## 📖 Template Sections

_As the project evolves, replace placeholder sections with actual content. Remove this section when the document is fully populated._

### Checklist for Initial Project Setup

- [ ] Add README.md
- [ ] Add .gitignore
- [ ] Set up build system
- [ ] Configure testing framework
- [ ] Add linting/formatting tools
- [ ] Document code conventions
- [ ] Set up CI/CD
- [ ] Add license file
- [ ] Configure dependency management
- [ ] Update CLAUDE.md with actual project details

---

**Note:** This is a living document. Keep it updated as the project evolves to ensure it remains a valuable resource for AI assistants and human developers alike.
