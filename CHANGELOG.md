# Changelog

## 0.1.2 (2026-12-17)

- Security: instruction-file path matching uses plain string checks. The previous patterns could take quadratic time on a crafted path made of repeated directory names (CodeQL `js/polynomial-redos`). Matching results are unchanged.
- Add a Dependabot configuration so the pinned GitHub Actions receive update PRs.
- On a Node.js older than 24.8.0 the CLI now stops with a short message naming the required and the running version and how to update, instead of a syntax or import error. The entry file `bin/repo-preflight.mjs` is a small guard that loads `bin/repo-preflight-cli.mjs` after the check.

## 0.1.1 (2026-11-10)

- First release published from GitHub Actions with npm trusted publishing (OIDC), so the package carries a provenance attestation linking it to its commit and workflow run. No code changes.
- `repository.url` uses the `git+https://` form npm expects.
- A test keeps `package.json` and the exported `VERSION` in step.

## 0.1.0 (2026-11-10)

- First version. Answers "what in this checkout can run code, change agent behaviour, or point files outside the repo?" without executing anything from it.
- Git: repo-local config read as text (program-running keys such as `core.fsmonitor`, `core.hooksPath`, `core.sshCommand`, `core.pager`, `diff.external`, `filter.*`; includes followed only inside the repo), executable hooks, `.git` files and symlinks.
- Symlinks: working-tree links that resolve outside the repo (through chains), dangling links at names tools write to, and links recorded only in the Git index.
- Agent config: Claude Code settings (hooks, allowlists, bypass mode, MCP auto-approval, env), MCP server files for Claude, Cursor, VS Code and Gemini, Codex `config.toml`, VS Code `folderOpen` tasks, devcontainer lifecycle commands.
- Packages: install-time lifecycle scripts outside `node_modules`, implicit `node-gyp`, Yarn `yarnPath`, npm `script-shell` / `node-options`.
- Instruction files: heuristic checks for hidden Unicode (bidi, tag characters with decoding, zero-width), HTML comments and injection-style lines.
- Human text output, `--json` for agents with invisible characters escaped, exit codes 0/1/2, `--fail-on`, walk and read limits.
