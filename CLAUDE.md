# CLAUDE.md — TKO

Read `AGENTS.md` first — it is the primary instruction file for this repo. This file only adds Claude Code notes specific to TKO.

## What this repo is

TKO — "Transforming Knowledge Ontology: The Model Context Protocol" — is a manuscript-plus-code repo: `manuscript.md` and `README.md` develop the MCP / post-quantum-cryptography / medical-education argument, while several language stacks coexist around it. It is not a single-language project, so identify which stack a file belongs to before touching it.

## The stacks, as evidenced at the root

- Go: `go.mod` (module `github.com/qompassai/tko`, Go 1.24.1, `mcp-go`), with `cmd/` and `tko/`.
- Deno / TypeScript: `main.ts`, `main_test.ts`, `deno.json` / `deno.jsonc`, `deno.lock`, `tsconfig.jsonc` — tests run through the Deno entry point, not a Node runner.
- Python: `pyproject.toml` (project `mcp-tools`, Python >= 3.13, `mcp[cli]`; black and ruff both pinned to line-length 88 / py313) and `server.py`.
- Site / docs: `astro.config.mjs`, `postcss.config.mjs`, `.prettierrc`, `package.jsonc`, `public/`, `docs/`, `figures/`, `refs/`, and a `CNAME`.
- Nix: `flake.nix` (an MCP server for NixOS / Home Manager resources) with `treefmt.nix` for formatting — use treefmt rather than hand-formatting mixed-language files.

## Working in Claude Code

- Keep manuscript claims and code in sync: if a change alters what the code actually does (protocol flow, PQC algorithms, MCP integration), check `manuscript.md` and the README's Background/Methods/Results outline for statements that depended on the old behaviour.
- Format per stack: Go with gofmt, Python with the pinned black/ruff settings, TypeScript/Deno with the repo's Deno config — do not apply one stack's formatter to another's files.
- `.ai/memory/current.md` still carries the generic mirror note, but the tree itself (manuscript, site, three runtimes) is original work — do not treat TKO as a passive upstream mirror when scoping changes; ask the Owner when in doubt, and do not push without explicit direction.
- Licence: Apache-2.0; citation files (`CITATION.cff`, `citation.bib`, `.zenodo.json`) belong to the manuscript's published record.
