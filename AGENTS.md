# AGENTS.md - Templetry engine (public repo)

Pure Go library plus two thin binaries (CLI `templetry`, MCP stdio server `templetry-mcp`) that render projects from templates. Apache-2.0. Stable v1: manifest, directive, answers-file and registry schemas and the CLI surface are public API (compatibility policy in the Templetry/wiki repo).
Written against origin's `main`. If `internal/safepath` or `internal/netguard` is missing, your checkout is old: tell the owner before working.

## Layout
- `manifest`, `source`, `planner`, `ops`, `render`, `verify`, `update`, `answers`, `piece`, `catalog`: library packages
- `cmd/templetry`, `cmd/templetry-mcp`: binaries
- `internal/safepath` (gate for every file write), `internal/netguard` (MCP outbound-network policy), `internal/forgetest`, `internal/fakedocker` (test fakes)
- `install.sh`, `server.json`, `scripts/build-mcpb.sh`, `docs/` (MCP registry notes, README demo)

## Build, lint, test (from CI and README; not run when this file was written)
```sh
test -z "$(gofmt -l .)"
go vet ./...
go build ./...
go test -race ./...    # plain `go test ./...` also works; -race is what CI runs
golangci-lint run      # CI uses golangci-lint v2.15, config in .golangci.yml
```
CI uses Go 1.27 (`go.mod` says 1.26). `update` tests need `git` on PATH. Tests touch neither the network nor Docker; keep it that way (use the fakes).
CI also runs `install.sh` on Ubuntu and macOS against the live release, and CodeQL (`security-extended`).

## Dependencies between repos
- Default registry: `registry.json` on `main` of Templetry/catalog (`catalog.DefaultRegistryURL`).
- Templetry/desktop imports these packages directly (version pinned in its `go.mod`): exported API changes reach it.
- Templetry/pieces CI renders projects with this tool.

## Conventions
- The engine knows no framework: ecosystem knowledge lives in each template's `template.yml`.
- Pure core, effectful edges: same inputs give byte-identical output; `planner` has no filesystem, network or clock.
- Templates, registries and MCP tool arguments are untrusted. Do not weaken `safepath`, `netguard`, the token host list, or let a tool argument change an operator setting (`TEMPLETRY_MCP_*`, `TEMPLETRY_TOKEN*`).
- Code, comments, docs and commit messages in English. LF line endings (`.gitattributes`).
- Behaviour changes need tests; update README when commands, tools or settings change.
- Commits use the owner's configured git identity, with no `Co-Authored-By` or any other trailer. Commit or push only when asked.

## Do not
- Do not create or push tags. A `v*` tag publishes a GitHub release (binaries, MCPB bundles, SHA256SUMS), and `publish-mcp.yml` then publishes to the official MCP registry (`docs/mcp-registry.md` says `MCP_PUBLISH` is on).
- Do not run `gh release`, `mcp-publisher`, or dispatch the Release or Publish MCP workflows.
- Do not hand-edit the placeholder `version`/`fileSha256` values in `server.json` for a release, and never publish it as committed.
- Do not change repository variables, secrets or settings (owner only). Never commit tokens.
- Do not merge pull requests without the owner's approval.
