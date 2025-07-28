# Logging Standards

**Description:** Guidelines for effective logging within the application.

**Rules:**
- Use a consistent logging framework (e.g., Python's `logging` module, Go's `log` package or a structured logger).
- Log at appropriate levels (DEBUG, INFO, WARNING, ERROR, CRITICAL).
- Include sufficient context in log messages (e.g., user ID, request ID, function name).
- Avoid logging sensitive information (passwords, PII).
- Ensure logs are readable and parsable.
- Centralize log collection for easier analysis.
- Rotate log files to manage disk space.
