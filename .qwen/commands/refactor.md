# /refactor

**Description:** Refactor a section of code to improve its structure, readability, or maintainability without changing its external behavior.

**Usage:** `/refactor <file_path>` or `/refactor <function_name>`

**Examples:**
- `/refactor src/backend/python/models.py`
- `/refactor database_manager.get_user_by_id`

**Considerations:**
- Identify code smells (e.g., long functions, duplicate code, complex conditionals).
- Suggest design patterns or architectural improvements.
- Ensure existing tests pass after refactoring.
- Provide a clear rationale for the proposed changes.
