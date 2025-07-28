# /lint

**Description:** Apply linting and formatting rules to specified code.

**Usage:** `/lint <file_path>` or `/lint <directory_path>`

**Examples:**
- `/lint src/backend/python/`
- `/lint src/backend/golang/api.go`

**Considerations:**
- Use project-defined linters (e.g., `flake8`, `black` for Python; `go fmt`, `golint` for Go).
- Ensure code adheres to established style guides.
- Fix formatting issues automatically where possible.
- Report any remaining linting warnings or errors.
