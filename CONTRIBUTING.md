# Contributing to arXiv Research Bot

First off, thank you for considering contributing to arXiv Research Bot! It's people like you that make this project better for everyone.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
  - [Reporting Bugs](#reporting-bugs)
  - [Suggesting Enhancements](#suggesting-enhancements)
  - [Pull Requests](#pull-requests)
- [Development Setup](#development-setup)
- [Style Guidelines](#style-guidelines)
- [Commit Messages](#commit-messages)

## Code of Conduct

This project and everyone participating in it is governed by our commitment to providing a welcoming and inclusive environment. By participating, you are expected to uphold this standard. Please report unacceptable behavior to the project maintainers.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

**Use the bug report template** which includes:

- A clear and descriptive title
- Steps to reproduce the behavior
- Expected behavior
- Actual behavior
- n8n version
- Screenshots if applicable
- Any additional context

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion:

- Use a clear and descriptive title
- Provide a detailed description of the proposed functionality
- Explain why this enhancement would be useful
- List any alternative solutions you've considered

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following our style guidelines
3. **Test your changes** thoroughly
4. **Update documentation** if needed
5. **Submit a pull request** using our template

## Development Setup

### Prerequisites

- [n8n](https://docs.n8n.io/hosting/) (v1.0.0 or higher)
- A Telegram Bot Token
- OpenAI API Key
- Qdrant instance (cloud or self-hosted)

### Local Development

1. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/arxiv-research-bot.git
   cd arxiv-research-bot
   ```

2. Import the workflow into your n8n instance

3. Configure test credentials

4. Make your changes and test thoroughly

### Testing Changes

- Test all command flows (`/research`, `/ask`, `/list`, `/clear`, `/help`)
- Verify error handling works correctly
- Check edge cases (empty results, invalid input, etc.)
- Ensure no credentials are hardcoded

## Style Guidelines

### Workflow Design

- **Node naming**: Use clear, descriptive names (e.g., "Parse arXiv Response" not "Code1")
- **Comments**: Add sticky notes for complex logic
- **Error handling**: Always handle potential failures gracefully
- **Modularity**: Keep logic in separate, focused nodes

### Code in Code Nodes

```javascript
// Good: Clear variable names and comments
const chatId = $input.first().json.message.chat.id;
const userQuery = message.text.replace(/^\/ask\s+/i, '').trim();

// Bad: Unclear abbreviations
const cid = $input.first().json.message.chat.id;
const q = msg.text.replace(/^\/ask\s+/i, '').trim();
```

### Documentation

- Update README.md if adding new features
- Add inline comments for complex logic
- Include examples for new commands

## Commit Messages

We follow conventional commits for clear history:

```
type(scope): description

[optional body]

[optional footer]
```

### Types

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

### Examples

```
feat(commands): add /summarize command for paper summaries

fix(search): handle empty arXiv results gracefully

docs(readme): add troubleshooting section
```

## Questions?

Feel free to open an issue with the "question" label if you need help or clarification.

---

Thank you for contributing!
