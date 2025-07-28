# /lint

**描述:** 对指定代码应用 linting 和格式化规则。

**用法:** `/lint <文件路径>` 或 `/lint <目录路径>`

**示例:**
- `/lint src/backend/python/`
- `/lint src/backend/golang/api.go`

**注意事项:**
- 使用项目定义的 linter（例如，Python 的 `flake8`、`black`；Go 的 `go fmt`、`golint`）。
- 确保代码符合既定的风格指南。
- 尽可能自动修复格式问题。
- 报告任何剩余的 linting 警告或错误。

{{input}}

请根据上述指令对代码执行 linting 和格式化，并报告结果。