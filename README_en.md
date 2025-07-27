# ZY Code

![ZY Code Screenshot](./docs/assets/zycode-screenshot.png)

ZY Code is a command-line AI automation tool optimized for the Qwen3-Coder model, providing enhanced parser and tool support. It also offers a powerful advanced software development assistant workflow.

This project is enhanced and improved by [Shenzhen Zhanying Technology](http://zyinfo.pro).

This version features significant improvements in **personalization, security**, and **project-specific AI behavior**.

---

### Core Features

- **Code Comprehension and Editing**: Query and edit large codebases beyond traditional context window limits.
- **Workflow Automation**: Automate operational tasks like PR management and complex rebases.
- **Enhanced Parser**: A parser specifically tailored for the Qwen-Coder model.
- **Project Analysis**: Automatically analyze and document project structure with the `/init` command.
- **Enhanced Workflow**: Initialize workflows with the `/task` command, define requirements, and automatically generate plans and handle tasks.
- **Custom Rules and Commands**: Define AI behavior and shortcuts in the `.qwen/` directory at the project root.
- **Intelligent Context**: The auto-generated `ZYCODE.md` file provides rich context for all AI interactions.
- **Enhanced Security and Privacy**: Secure credential storage, file isolation, and completely disabled telemetry.

> If you are in mainland China, ModelScope offers 2000 free API calls.

## Key Features

- **Code Comprehension and Editing** - Query and edit large codebases beyond traditional context window limits.
- **Workflow Automation** - Automate operational tasks like handling pull requests and complex rebases.
- **Enhanced Parser** - An adaptive parser optimized for the Qwen-Coder model.

## Usage Examples

### Exploring a Codebase

```sh
cd your-project/
zycode
> /init
> Describe the main parts of this system's architecture.
```

Automatically analyzes the project and generates `ZYCODE.md`, including:

- Programming languages and frameworks
- Project structure and key directories
- Dependencies and build system
- Testing strategy
- Git information
- API endpoints
- Configuration files and documentation, etc.

---

### Code Development

```sh
> Refactor this function to improve readability and performance.
```

## Quick Start

### Prerequisites

Ensure you have [Node.js 20](https://nodejs.org/en/download) or higher installed.

Or download the [one-click installation bat file](./install_zycode.bat), right-click, and run as administrator.

It is also recommended to install [Python](https://www.python.org/downloads/), [Git](https://git-scm.com/), and [Cygwin64](https://www.cygwin.com/install.html) for a better experience.

### Manual Installation on Windows (after installing npm):
```bash
npm install -g @zytech/zycode
zycode --version
```

Or: `npm install --force -g @zytech/zycode`

### Manual Installation on Linux:
```bash
curl -qL https://www.npmjs.com/install.sh | sh
npm install -g @zytech/zycode
```

Then run from anywhere (it's recommended to go to your project directory, then Shift + right-click and select the command line):

```bash
zycode
```

### API Configuration

Set your Qwen API key (in a ZY Code project, you can also set your API key in the `.env` file). The `.env` file should be placed in the root directory of your current project.

> ⚠️ **Note:** <br>
> **If you are in mainland China, please visit https://bailian.console.aliyun.com/ or https://modelscope.cn/docs/model-service/API-Inference/intro to apply for your API key.** <br>
> **If you are not in mainland China, please visit https://modelstudio.console.alibabacloud.com/ to apply for your API key.**

If you are in mainland China, ModelScope provides 2000 free model inference API calls daily (edit `run_zycode.bat`):

```bash
export OPENAI_API_KEY="your_api_key"
export OPENAI_BASE_URL="https://api-inference.modelscope.cn/v1"
export OPENAI_MODEL="Qwen/Qwen3-Coder-480B-A35B-Instruct"
```

Alternatively, you can use Qwen3-Coder through the Alibaba Cloud Bailian platform.

```bash
export OPENAI_API_KEY="your_api_key"
export OPENAI_BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
```

If you are not in mainland China, you can use Qwen3-Coder through the Alibaba Cloud modelstuido platform.

```bash
export OPENAI_API_KEY="your_api_key"
export OPENAI_BASE_URL="https://dashscope-intl.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
```

## Usage Examples

### Custom Commands and Rules

Create `.qwen/rules` and `.qwen/commands` directories in the project root to define AI behavior and shortcut commands.

#### Example: Custom Rule (`.qwen/rules/code-style.md`)

```markdown
# Code Style Guide

This project follows a strict code style guide to ensure maintainability and consistency.

## General Principles
1. Use consistent indentation (2 spaces for JS/TS, 4 spaces for Python).
2. Use camelCase for variables and functions.
3. Use PascalCase for classes and components.
4. Always use `const` or `let`, avoid `var`.
5. Use descriptive variable names that express intent.
6. Keep functions short and with a single responsibility.
7. Add JSDoc comments for all exported functions and classes.
```

#### Example: Custom Command (`.qwen/commands/review.md`)

```markdown
# Code Review
Perform a comprehensive review of the specified code, focusing on best practices, potential errors, and optimization suggestions.

## Usage
/review [file path or pattern]

## Template
Please conduct a comprehensive review of the following code, focusing on:

1. **Code Quality**: Readability, maintainability, best practices.
2. **Potential Errors**: Logic errors, edge cases, runtime issues.
3. **Performance Issues**: Inefficient algorithms, memory leaks, optimization opportunities.
4. **Security**: Potential vulnerabilities, security best practices.
5. **Testability**: Feasibility of testing and coverage considerations.

{{input}}

Please provide specific, actionable feedback with code examples.
```

---
### Workflow Automation Examples

- Analyze Git commits from the last 7 days, grouped by feature and developer.
- Convert all images in a directory to PNG format.

---

### Common Tasks

| Task Type | Example Command |
|---|---|
| Understanding a New Codebase | `/init`, `Describe the main business logic modules`, `How does the data flow work?` |
| Refactoring and Optimization | `/optimize src/utils/helpers.js`, `Optimize this module`, `Refactor this class to follow a design pattern` |
| Documentation and Testing | `/document getUserProfile`, `/review src/components/`, `Add JSDoc for this function` |
| Project-Specific Workflows | `/debug "TypeError: Cannot read property 'map' of undefined"`, `/analyze src/` |
| AI Auto-Commit | `/auto-commit` (full flow), `--dry-run` (preview only) |

---

### AI Auto-Commit (`/auto-commit`)

- **Full Flow** (with `package.json`):
  1. AI analyzes staged changes.
  2. Automatically increments the semantic version number.
  3. Updates `CHANGELOG.md`.
  4. AI generates a commit message and commits.

- **Simplified Flow** (without `package.json`):
  1. AI analyzes changes.
  2. Generates a smart commit message.
  3. Automatically commits.

---

### Security and Privacy

ZY Code has multiple built-in security mechanisms:

- **Secure Credential Storage**: API keys are stored in memory, not as environment variables.
- **File Isolation**: Only accesses the project directory, preventing leakage of sensitive system files.
- **Zero Telemetry**: All data collection and telemetry features are disabled by default.
- **Environment Sanitization**: Clears sensitive variables in an isolated environment to prevent leakage.

---


### Exploring a Codebase

```sh
cd your-project/
zycode
> Describe the main parts of this system's architecture.
```

### Code Development

```sh
> Refactor this function to improve readability and performance.
```

### Automated Workflows

```sh
> Analyze git commits from the last 7 days, grouped by feature and team member.
```

```sh
> Convert all images in this directory to PNG format.
```

## Popular Tasks

### Understanding a New Codebase

```text
> What are the core business logic components?
> What security mechanisms are in place?
> How does the data flow work?
```

### Code Refactoring and Optimization

```text
> What parts of this module can be optimized?
> Help me refactor this class to follow a better design pattern.
> Add appropriate error handling and logging.
```

### Documentation and Testing

```text
> Generate comprehensive JSDoc comments for this function.
> Write unit tests for this component.
> Create API documentation.
```

## Troubleshooting

If you encounter problems, please see the [Troubleshooting Guide](docs/troubleshooting.md).

## License

[LICENSE](./LICENSE)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=youkpan/zycode&type=Date)](https://www.star-history.com/#youkpan/zycode&Date)
