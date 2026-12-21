# GitHub Security Template

Generic GitHub repository template with centralized security checks.

## Security

Uses [N0t4b3n123/security-workflows](https://github.com/N0t4b3n123/security-workflows) to run:

- **Semgrep** – Static code analysis (SAST).
- **npm audit** – Dependency vulnerability scanning (SCA).
- **Gitleaks** – Secret detection.

## Usage

1. Click **Use this template**.
2. Create a new repository.
3. Ensure GitHub Actions is enabled.
4. Push to `main`.

Security checks run automatically on pushes and pull requests targeting `main`. Manual execution is also available.

## Architecture

Each repository contains a lightweight workflow that calls the centralized security workflow.

Security checks are maintained in one place and reused across projects.

## Requirements

- Access to the private `security-workflows` repository.
- GitHub Actions enabled.
- Repository authorized to use the central workflow.
- Private repositories only, with the current architecture.

## Maintainer

[N0t4b3n123](https://github.com/N0t4b3n123)
