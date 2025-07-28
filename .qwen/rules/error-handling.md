# Error Handling

**Description:** Best practices for handling errors and exceptions.

**Rules:**
- **Python:**
  - Use `try-except` blocks for anticipated errors.
  - Avoid bare `except` clauses; catch specific exceptions.
  - Log errors with sufficient context.
  - Raise custom exceptions for application-specific errors.
- **Golang:**
  - Return errors as the last return value.
  - Check errors immediately after function calls.
  - Propagate errors up the call stack until they can be handled meaningfully.
  - Use `fmt.Errorf` to add context to errors.
- Do not suppress errors silently.
- Provide clear and informative error messages to the user or logs.
