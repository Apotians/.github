# Contributing to Apotians Projects

Thank you for your interest in contributing to our projects! We welcome contributions from the community and are grateful for your support.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Workflow](#development-workflow)
- [Style Guidelines](#style-guidelines)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Features](#suggesting-features)
- [Community](#community)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## Getting Started

1. **Fork the repository** you want to contribute to
2. **Clone your fork** locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/REPO-NAME.git
   cd REPO-NAME
   ```
3. **Add the upstream repository**:
   ```bash
   git remote add upstream https://github.com/Apotians/REPO-NAME.git
   ```
4. **Create a branch** for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## How to Contribute

There are many ways to contribute:

- **Fix bugs** - Check the issues labeled `bug` or `good first issue`
- **Add features** - Implement new functionality
- **Improve documentation** - Fix typos, clarify instructions, add examples
- **Write tests** - Increase test coverage
- **Review pull requests** - Help review and test PRs from other contributors
- **Triage issues** - Help organize and label issues

## Development Workflow

1. **Keep your fork up to date**:
   ```bash
   git fetch upstream
   git rebase upstream/main
   ```

2. **Make your changes** in your feature branch

3. **Test your changes** thoroughly:
   - Run existing tests
   - Add new tests for your changes
   - Ensure all tests pass

4. **Commit your changes** with clear, descriptive messages

5. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request** from your fork to the main repository

## Style Guidelines

### Code Style

- Follow the existing code style in the project
- Use meaningful variable and function names
- Write clear, concise comments when necessary
- Keep functions small and focused on a single task
- Ensure your code is properly formatted (check for project-specific linters)

### Documentation

- Update documentation for any changed functionality
- Add docstrings/comments for new functions and classes
- Include examples where appropriate
- Keep README files up to date

### Testing

- Write unit tests for new functionality
- Ensure existing tests still pass
- Aim for high test coverage
- Test edge cases and error conditions

## Commit Messages

Write clear, concise commit messages that explain what changed and why:

**Good examples:**
```
Add user authentication feature

Fix null pointer exception in data parser

Update documentation for API endpoints
```

**Format guidelines:**
- Use the imperative mood ("Add feature" not "Added feature")
- Start with a capital letter
- Keep the first line under 50 characters
- Add a detailed description if needed, separated by a blank line
- Reference issue numbers when applicable (e.g., "Fixes #123")

## Pull Request Process

1. **Ensure your PR**:
   - Has a clear title and description
   - References any related issues
   - Includes tests for new functionality
   - Updates documentation as needed
   - Passes all CI checks

2. **PR Description should include**:
   - What changes were made
   - Why the changes were necessary
   - How to test the changes
   - Screenshots (if applicable)

3. **Review Process**:
   - Maintainers will review your PR
   - Address any feedback or requested changes
   - Once approved, a maintainer will merge your PR

4. **After Merge**:
   - Delete your feature branch
   - Update your fork with the latest changes

## Reporting Bugs

When reporting bugs, please include:

- **Clear title and description**
- **Steps to reproduce** the issue
- **Expected behavior** vs **actual behavior**
- **Environment details** (OS, version, browser, etc.)
- **Screenshots or error messages** if applicable
- **Possible solution** (if you have one)

Use the bug report template when creating issues.

## Suggesting Features

We welcome feature suggestions! When suggesting a feature:

- **Check existing issues** to avoid duplicates
- **Clearly describe the feature** and its benefits
- **Explain use cases** where this would be helpful
- **Consider implementation details** (optional but helpful)
- **Be open to discussion** and alternative approaches

Use the feature request template when creating issues.

## Community

- **Be respectful** and inclusive
- **Provide constructive feedback**
- **Help other contributors**
- **Share knowledge** and learn from others
- **Celebrate contributions** from all skill levels

## Questions?

If you have questions about contributing, feel free to:
- Open an issue with the `question` label
- Check our [Support](SUPPORT.md) resources
- Reach out to the maintainers

Thank you for contributing to Apotians projects!
