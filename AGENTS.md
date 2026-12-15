# AGENTS.md — disk-usage-mcp

Quick-ref for IDE agents working in this repo.

- Stack: FastMCP 3.4 + FastAPI + uvicorn; React 19 + Vite 6 + Tailwind v4 + Zustand (web_sota/)
- Ports: backend 11114, frontend 11115 (fleet registry + fleet-start.config.ps1)
- Run: `.\start.ps1` (full stack) or `uv run python -m disk_usage_mcp.server` (stdio)
- Gates: `just certify` (ruff + format check + pytest + tsc)
- Tools live in `src/disk_usage_mcp/tools/`; keep `TOOL_DEFS` in http_app.py, manifest.json, and llms-full.txt in sync when adding tools
- Returns are dialogic: always include `message` alongside `success`
- Mount rule: `mcp.http_app(path="/")` mounted at `/mcp`; extend `combined_lifespan` in server.py, never overwrite `router.lifespan_context` with a single lifespan


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
