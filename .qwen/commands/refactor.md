# /refactor

**描述:** 重构现有代码以改进其结构、可读性或可维护性，而不改变其外部行为。

**用法:** `/refactor <文件路径>` 或 `/refactor <函数名称>`

**示例:**
- `/refactor src/backend/python/auth.py`
- `/refactor user_service.get_user_by_id`

**注意事项:**
- 应用常见的重构技术（例如，提取方法、重命名变量、引入参数对象）。
- 确保测试覆盖重构后的代码以防止回归。
- 保持外部行为和 API 契约。
- 记录重构的原因和所做的更改。

{{input}}

请根据上述指令重构代码，并提供重构方案和结果。