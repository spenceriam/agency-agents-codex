# AGENTS.md

## Project overview
- This repository is a catalog of 51 role-specific agent definitions for software, product, design, marketing, support, testing, and spatial-computing workflows.
- Agent definitions are Markdown files grouped by directory (for example: `engineering/`, `design/`, `testing/`, `specialized/`).
- This repo is configured for Codex CLI multi-agent usage via `.codex/config.toml`.

## Repository layout
- `engineering/`, `design/`, `marketing/`, `product/`, `project-management/`, `testing/`, `support/`, `spatial-computing/`, `specialized/`: agent definition files.
- `.codex/config.toml`: project-level Codex configuration with `multi_agent = true` and registered agent roles.
- `.codex/agents/*.toml`: per-role Codex instructions that point to the matching agent definition file.
- `README.md`: human-facing project overview and usage.
- `CONTRIBUTING.md`: contribution workflow and agent authoring standards.

## Setup and validation commands
- No build system is required; this is a Markdown-first repository.
- Recommended checks before finishing edits:
  - `Get-ChildItem -Recurse -File -Filter *.md | Where-Object { $_.Name -notin @('README.md','CONTRIBUTING.md','AGENTS.md') -and $_.FullName -notlike '*\\.codex\\*' } | ForEach-Object { $lines = Get-Content $_.FullName -TotalCount 12; $name = ($lines | Where-Object { $_ -match '^name:\\s*(.+)$' } | Select-Object -First 1); if (-not $name) { Write-Output \"MISSING $($_.FullName)\" } elseif ((($name -replace '^name:\\s*','').Trim()) -notmatch '^[a-z0-9-]+$') { Write-Output \"INVALID $($_.FullName)\" } }`

## Agent role conventions
- Every agent definition file must have frontmatter at the top:
  - `name`: canonical role ID used by Codex (kebab-case)
  - `description`: one-line summary
  - `color`: presentation color
- Canonical role IDs must match file names (without `.md`).
- Keep role IDs stable; treat renames as breaking changes.

## Codex multi-agent operating rules
- Use canonical role IDs when spawning sub-agents.
- For orchestration workflows, explicitly run: spawn → wait → summarize → steer (if needed) → close.
- Use `/agent` in Codex CLI to inspect and steer active sub-agent threads.
- Keep each spawned role focused on one concrete objective with evidence-backed output.

## Documentation and contribution rules
- Keep `README.md`, `CONTRIBUTING.md`, and `AGENTS.md` aligned when changing platform guidance.
- If adding or renaming an agent file, update:
  - the file frontmatter `name`
  - `.codex/config.toml` role entry
  - matching `.codex/agents/<role>.toml` file
  - README/roster references if applicable
- Preserve attribution to the original upstream project in `README.md`.

## Safety and quality defaults
- Prefer minimal, surgical edits.
- Do not introduce broken links or references to non-existent local files.
- Do not add broad fallback behavior that hides failures in agent workflows.
