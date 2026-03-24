# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal static HTML repository with no build system, dependencies, or services.

- **Serving the app:** Use Python's built-in HTTP server: `python3 -m http.server 8080` from the repo root, then open `http://localhost:8080/test.html` in a browser.
- **No linter, tests, or build step:** The repo has no package manager, no test framework, and no lint configuration. The only file to serve is `test.html`.
- **No dependencies to install:** There is no `package.json`, `requirements.txt`, or any other dependency file. The update script is intentionally a no-op (`echo "No dependencies to install"`).
