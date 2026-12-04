# AGENTS.md — Unraid Docker Templates

Community Applications XML template repository for Tom's Unraid server (`ThomasKasparek/unraid-docker-templates`).

## Structure & Conventions
- `templates/` — Unraid container XML template files (e.g., `compiler-explorer.xml`).
- `community.applications/` — Unraid Community Applications metadata.
- **When adding or updating a template**:
  1. Place or edit the XML under `templates/`.
  2. Validate XML syntax before committing (`xmllint --noout templates/*.xml`).
  3. Update `README.md` with the template name, port, and appdata path.

## Git Workflow
- Never push directly to `main`. Always make changes on a branch and open a Pull Request on GitHub for review before merging.

## Security
- Never include real passwords, API tokens, private keys, or internal-only LAN secrets in XML templates or examples; use placeholder values only.
