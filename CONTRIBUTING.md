<!--
filename: CONTRIBUTING.md
created:  2026-07-23
modified: 2026-07-23 00:00:00 JST
version:  1.0.0 (1)
changes:  Initial creation.
-->
<!--
Copyright 2026 Tommy Heyser
Licensed under the MIT License — see LICENSE for details.
-->

# Contributing to ai-utils

Thanks for your interest in improving these tools! Contributions from anyone
working with AI coding assistants are welcome.

By contributing to this project, you agree that your work will be licensed
under the project's [MIT License](LICENSE).

---

## How to Contribute

### 1. Report Bugs or Suggest Features
If you hit a bug, an edge case a script doesn't handle, or want to suggest a
new tool:
* Open an **Issue** using the GitHub repository tabs.
* Provide a clear description of the problem or proposed change, including
  the shell/OS you're running on if relevant.

### 2. Submit Changes
1. **Fork** this repository to your own GitHub account.
2. **Create a branch** for your changes (e.g., `feature/json-output` or
   `fix/header-detection`).
3. **Commit your changes** with clear, descriptive commit messages.
4. **Push** the branch to your fork.
5. Open a **Pull Request (PR)** against our `main` branch.

---

## Contribution Guidelines

### Style Standards
* **Shell scripts**: should run cleanly under `bash`, use `set -euo pipefail`
  where practical, and avoid non-portable GNU-only flags unless documented.
* **Naming conventions**: use clear, descriptive names for scripts and
  functions — avoid vague abbreviations.
* **Modularity**: keep each tool focused on one job; prefer small,
  composable scripts over one monolithic tool.

### Pull Request Checklist
Before submitting a PR, please ensure:
* [ ] The script runs without errors against the examples/tests included in
      the repo (if any).
* [ ] The README is updated if a new tool or option is introduced.
* [ ] The PR description clearly explains *why* the change is necessary and
      *what* it does.

---

## Code of Conduct
We expect all contributors to maintain a professional, collaborative, and
respectful environment. Please be constructive when reviewing others' code
and ideas.
