# Upstream relationship

- **Upstream:** https://github.com/chrisdoc/hevy-mcp
- **Synced:** 2026-12-25 with upstream e596f7ff. Fork delta: this file, and the release, deploy-worker and codeql jobs limited to the upstream repository (this fork publishes and deploys nothing; CodeQL default setup covers it).
- **Fork type:** Contribution/maintenance fork

## StartupBros-specific delta

Local-dev/debug base for the live Hevy MCP server wired into will-os.

## Why this file exists

An org-wide audit on 2026-07-24 found that comparing only the *default* branch made
several forks look like zero-delta mirrors when they actually carried unmerged
StartupBros fixes on side branches. Any future fork-pruning pass must enumerate and
author-check **all** branches, not just default-branch ahead/behind.
