# ZY Code

![ZY Code Screenshot](./docs/assets/zycode-screenshot.png)

ZY Code is a command-line AI automation tool optimized for the Qwen3-Coder model, providing enhanced parser and tool support. It offers a powerful advanced software development assistant workflow.

This project is functionally enhanced and improved by [Shenzhen Zhanying Technology](http://zyinfo.pro).

This version includes significant improvements in **personalization, security**, and **project-specific AI behavior**.

---

### Core Features

- **Code Understanding and Editing**: Query and edit large codebases beyond traditional context window limits
- **Workflow Automation**: Automate operational tasks such as PR management and complex rebase operations
- **Enhanced Parser**: A parser specifically tailored for the Qwen-Coder model
- **Project Analysis**: Automatically analyze and record project structure via the `/init` command
- **Enhanced Workflow**: Initialize workflows via the `/task` command, define requirements through new demands, and automatically generate plans and handle tasks
- **Custom Rules and Commands**: Define AI behavior and shortcuts in `.qwen/` in the project root directory
- **Smart Context**: Automatically generated `ZYCODE.md` file provides rich context for all AI interactions
- **Enhanced Security and Privacy**: Secure credential storage, file isolation, complete telemetry shutdown

> If you are in mainland China, ModelScope offers 2000 free API calls per day.

## Main Features

- **Code Understanding and Editing** - Go beyond traditional context window limits to query and edit large codebases
- **Workflow Automation** - Automate operational tasks, such as handling pull requests and complex rebases
- **Enhanced Parser** - An adaptive parser optimized for the Qwen-Coder model

## Usage Examples

### Exploring the Codebase

```sh
cd your_project/
zycode
> /init
> Describe the main parts of the system architecture
```

Automatically analyzes the project and generates `ZYCODE.md`, including:

- Programming languages and frameworks
- Project structure and key directories
- Dependencies and build systems
- Testing strategy
- Git information
- API endpoints
- Configuration files and documentation, etc.

---

### Code Development

```sh
> Refactor this function to improve readability and performance
```

## Quick Start

### Prerequisites

Ensure you have [Node.js 20](https://nodejs.org/en/download) or higher installed.

Or download the [one-click installation .bat file](./install_zycode.bat), right-click, and install as administrator.

It is recommended to install [python](https://www.python.org/downloads/), [git](https://git-scm.com/), [cygwin64](https://www.cygwin.com/install.html) for a better experience.

### For Windows, after installing npm, manually install this tool:

```bash
npm install -g @zytech/zycode
zycode --version
```

Or: `npm install --force -g @zytech/zycode`

Manual installation for Linux:

```bash
curl -qL https://www.npmjs.com/install.sh | sh
npm install -g @zytech/zycode
```

Then run from anywhere (API KEY needs to be configured, it is recommended to enter your project directory, then Shift + right-click, select command line):

```bash
zycode
```

### API Configuration

Set your Qwen API key (in the ZY Code project, you can also set your API key in the `.env` file). The `.env` file should be placed in the root directory of your current project.

.env example:

```
OPENAI_API_KEY="YOUR_API_KEY"
OPENAI_BASE_URL="https://api-inference.modelscope.cn/v1"
OPENAI_MODEL="Qwen/Qwen3-Coder-480B-A35B-Instruct"
ZYCODE_AUTH_KEY="demo"
```

> ⚠️ **Note:** <br>
> **If you are in mainland China, please visit https://bailian.console.aliyun.com/ or https://modelscope.cn/docs/model-service/API-Inference/intro to apply for your API key** <br>
> **If you are not in mainland China, please visit https://modelstudio.console.alibabacloud.com/ to apply for your API key**

### Qwen API Configuration Example

If you are in mainland China, ModelScope provides 2000 free model inference API calls per day (edit run zycode.bat):

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
export OPENAI_BASE_URL="https://api-inference.modelscope.cn/v1"
export OPENAI_MODEL="Qwen/Qwen3-Coder-480B-A35B-Instruct"
export ZYCODE_AUTH_KEY="demo"
```

Or you can use Qwen3-Coder through Alibaba Cloud Bailian Platform.

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
export OPENAI_BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
export ZYCODE_AUTH_KEY="demo"
```

If you are not in mainland China, you can use Qwen3-Coder through the Alibaba Cloud modelstudio platform.

```bash
export OPENAI_API_KEY="YOUR_API_KEY"
export OPENAI_BASE_URL="https://dashscope-intl.aliyuncs.com/compatible-mode/v1"
export OPENAI_MODEL="qwen3-coder-plus"
export ZYCODE_AUTH_KEY="demo"
```

### ZYCODE Authentication Key Description

Set the `ZYCODE_AUTH_KEY` environment variable. This key is used to access the ZYCODE authentication service, which can automatically configure some interface information.

By default, the value of `ZYCODE_AUTH_KEY` is `demo`. If you need large-scale local deployment, please contact us.

Each time it starts, it will authenticate once. If the authentication fails, the system will prompt you to contact us to obtain a valid authentication key, and it will automatically exit after 20 minutes. The demo is valid for 2 years.


## Usage Examples

### Custom Commands and Rules

Create `.qwen/rules` and `.qwen/commands` directories in the project root to define AI behavior and shortcut commands.

#### Example: Custom Rule (`.qwen/rules/code-style.md`)

```markdown
# Code Style Guide

This project adheres to strict code style guidelines to ensure maintainability and consistency.

## General Principles

1. Use consistent indentation (2 spaces for JS/TS, 4 spaces for Python)
2. Use camelCase for variables and functions
3. Use PascalCase for classes and components
4. Always use const or let, avoid var
5. Use descriptive variable names that convey intent
6. Keep functions short and single-responsibility
7. Add JSDoc comments for all exported functions and classes
```

#### Example: Custom Command (`.qwen/commands/review.md`)

```markdown
# Code Review

Perform a comprehensive review of the specified code, focusing on best practices, potential errors, and optimization suggestions.

## Usage

/review [file path or matching pattern]

## Template

Please conduct a comprehensive review of the following code, focusing on:

1. **Code Quality**: Readability, maintainability, best practices
2. **Potential Errors**: Logical errors, edge cases, runtime issues
3. **Performance Issues**: Inefficient algorithms, memory leaks, optimization opportunities
4. **Security**: Potential vulnerabilities, security best practices
5. **Testability**: Test feasibility and coverage considerations

{{input}}

Please provide specific, actionable feedback with example code.
```

---

### Workflow Automation Example

- Analyze Git commits from the last 7 days, grouped by feature and developer
- Convert all images in the directory to PNG format

---

### Common Tasks

| Task Type     | Example Command                                                                       |
| ------------ | ------------------------------------------------------------------------------ |
| Understand new codebase | `/init`、`Describe the main module of the business logic`、`How data flow works`                                |
| Refactoring and Optimization   | `/optimize src/utils/helpers.js`、`Optimize this module`、`Refactor this class to follow design patterns`       |
| Documentation and Testing   | `/document getUserProfile`、`/review src/components/`、`Add JSDoc for this function`    |
| Project-specific processes | `/debug "TypeError: Cannot read property 'map' of undefined"`、`/analyze src/` |
| AI Auto-commit  | `/auto-commit` (full process)、`--dry-run` (preview only)                              |

---

### AI Auto-commit (`/auto-commit`)

- **Full process** (with `package.json`):
  1. AI analyzes staged changes
  2. Automatically increments semantic version number
  3. Updates `CHANGELOG.md`
  4. AI generates commit message and commits

- **Simplified process** (without `package.json`):
  1. AI analyzes changes
  2. Generates smart commit message
  3. Automatically commits

---

### Security and Privacy

ZY Code has multiple built-in security mechanisms:

- **Secure Credential Storage**: API keys are stored in memory, not environment variables
- **File Isolation**: Only access project directory, prevent leakage of sensitive system files
- **Zero Telemetry**: All data collection and telemetry functions are disabled by default
- **Environment Purification**: Clear sensitive variables in isolated environment to prevent leakage

---

### Explore the Codebase

```sh
cd your_project/
zycode
> Describe the main parts of the system architecture
```

### Code Development

```sh
> Refactor this function to improve readability and performance
```

### Automated Workflow

```sh
> Analyze git commits from the last 7 days, grouped by feature and team member
```

```sh
> Convert all images in this directory to PNG format
```

## Popular Tasks

### Understand New Codebase

```text
> What are the core business logic components?
> What security mechanisms are there?
> How does the data flow work?
```

### Code Refactoring and Optimization

```text
> Which parts of this module can be optimized?
> Help me refactor this class to follow better design patterns
> Add appropriate error handling and logging
```

### Documentation and Testing

```text
> Generate comprehensive JSDoc comments for this function
> Write unit tests for this component
> Create API documentation
```

## Troubleshooting

If you encounter issues, please refer to the [Troubleshooting Guide](docs/troubleshooting.md).

## License

[LICENSE](./LICENSE)

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=youkpan/zycode&type=Date)](https://www.star-history.com/#youkpan/zycode&Date)