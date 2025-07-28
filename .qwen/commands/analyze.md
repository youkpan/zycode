# /analyze

**描述:** 对代码库执行静态或动态分析，以识别潜在问题、复杂性或依赖关系。

**用法:** `/analyze <文件路径>` 或 `/analyze <项目路径>`

**示例:**
- `/analyze src/backend/python/`
- `/analyze src/backend/golang/auth_service.go`

**注意事项:**
- 使用适当的分析工具（例如，`pylint`、`go vet`、`gosec`）。
- 识别死代码、未使用的变量或复杂函数。
- 绘制依赖关系和调用图。
- 提供代码质量和潜在改进领域的见解。

{{input}}

请根据上述指令执行分析，并提供详细的分析报告和建议。