# Copilot Instructions for AI Coding Agents

## Project Overview
- The repository structure is currently minimal; most code and documentation files are missing or not yet created.
- No existing README, agent instructions, or architecture documentation were found. This means agents should expect to create foundational files and structure as needed.

## Getting Started
- If you are adding new code, follow standard conventions for your language and document any architectural decisions in a new `README.md` at the project root.
- Place configuration, workflow, and automation files in the `.github` directory.
- If you introduce build, test, or dependency management, document the commands and workflow in the `README.md`.

## Patterns & Conventions
- Use clear, descriptive names for files and directories to indicate their purpose (e.g., `src/`, `tests/`, `docs/`).
- If you add external dependencies, prefer package managers and lockfiles (e.g., `requirements.txt`, `package.json`).
- For cross-component communication, document APIs, interfaces, or integration points in the relevant source or documentation files.

## Example Actions
- When creating a new service or module, add a brief description of its role and integration points in the code comments and documentation.
- If you add a workflow (CI/CD, automation), place the config in `.github/workflows/` and describe its triggers and steps in the `README.md`.

## Next Steps
- As the codebase grows, update this file to reflect new conventions, workflows, and architectural decisions.
- Reference key files and directories as they are added to help future agents onboard quickly.

---
**Feedback Requested:**
Please review and suggest improvements or clarify any missing sections. If you add new components, update this file with specific patterns and workflows relevant to those additions.
