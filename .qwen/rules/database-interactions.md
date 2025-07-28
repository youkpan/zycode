# Database Interactions

**Description:** Best practices for interacting with databases.

**Rules:**
- Use Object-Relational Mappers (ORMs) or database drivers appropriately.
- Sanitize and validate all inputs before database operations.
- Use transactions for atomic operations.
- Implement proper indexing for frequently queried columns.
- Avoid raw SQL queries unless absolutely necessary; if used, ensure proper escaping/parameterization.
- Handle database connection pooling effectively.
- Implement retry mechanisms for transient database errors.
- Log slow queries for performance tuning.
