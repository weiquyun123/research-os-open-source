# Packaging Notes

This repository is a public release package assembled from a larger local Claude Code skill workspace.

## Included

- Public `SKILL.md` files for the research skill stack
- `references/` directories for each published skill
- `evals/evals.json` for each published skill
- Public-facing repository documentation
- Sanitized QA summary
- Redacted usage examples

## Excluded on purpose

- Full `*-workspace/` benchmark directories
- Session-specific research outputs
- Temporary run artifacts
- Machine-local absolute paths
- Private logs
- `.DS_Store`

## Why summaries were used instead of full workspaces

Some local QA artifacts contained strings such as local home-directory paths and temporary execution paths. Those files were summarized instead of copied verbatim so the open-source package remains portable and privacy-safe.

## Release shape

This package is a copy for review and upload. It is not a destructive rewrite of the original local skill directories.
