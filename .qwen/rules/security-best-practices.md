# Security Best Practices

**Description:** Guidelines to prevent common security vulnerabilities.

**Rules:**
- Validate all user inputs to prevent injection attacks (SQL, XSS, Command Injection).
- Use parameterized queries for database interactions.
- Hash and salt passwords; never store them in plain text.
- Implement proper authentication and authorization mechanisms.
- Use secure communication protocols (HTTPS/TLS).
- Avoid hardcoding sensitive information (e.g., API keys, credentials).
- Regularly update dependencies to patch known vulnerabilities.
- Implement rate limiting and brute-force protection.
