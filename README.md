# semrel-mcp

[![Latest Release](https://img.shields.io/github/v/release/SemRels/semrel-mcp?label=version&color=blue)](https://github.com/SemRels/semrel-mcp/releases/latest)
[![CI](https://github.com/SemRels/semrel-mcp/actions/workflows/ci.yml/badge.svg)](https://github.com/SemRels/semrel-mcp/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/SemRels/semrel-mcp)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/SemRels/semrel-mcp/badge)](https://scorecard.dev/viewer/?uri=github.com/SemRels/semrel-mcp)
[![REUSE status](https://api.reuse.software/badge/github.com/SemRels/semrel-mcp)](https://api.reuse.software/info/github.com/SemRels/semrel-mcp)
[![Website](https://img.shields.io/badge/docs-www.semrel.io-6366f1)](https://www.semrel.io)

[**Documentation (www.semrel.io)**](https://www.semrel.io) · [**Quick Start**](https://www.semrel.io/getting-started/quick-start/) · [**Plugin Registry**](https://registry.semrel.io) · [**semrel**](https://github.com/SemRels/semrel)

[Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that makes
[semrel](https://github.com/SemRels/semrel) AI-friendly. Assistants such as GitHub Copilot,
Claude and Cursor can use it to:

- search the [semrel plugin registry](https://registry.semrel.io) and resolve the correct `@semrel/<name>` references,
- run the semrel CLI safely (dry-run releases, commit linting, doctor, changelog, config validation, plugin install),
- author a valid `.semrel.yaml` for a project, based on its detected ecosystems,
- generate ready-to-commit CI pipelines for GitHub Actions, GitLab CI, Gitea Actions, Bitbucket Pipelines, CircleCI or any generic runner.

It is built on the official Go SDK
[`github.com/modelcontextprotocol/go-sdk`](https://github.com/modelcontextprotocol/go-sdk). It speaks
stdio by default and can optionally serve streamable HTTP.

Part of the *AI-native semrel* initiative (ADR-042).

## Installation

### Binary

```bash
go install github.com/SemRels/semrel-mcp/cmd/semrel-mcp@latest
```

Pre-built binaries for linux, darwin and windows (amd64, arm64) and a `checksums.txt` are attached to every
[GitHub release](https://github.com/SemRels/semrel-mcp/releases/latest).

### Docker

Pre-built, multi-platform images (linux/amd64, linux/arm64) are published to the GitHub Container Registry on every release.
The image includes `semrel` and `git` and runs as nonroot:

```bash
docker pull ghcr.io/semrels/semrel-mcp:latest
```

Images are signed with [cosign](https://github.com/sigstore/cosign) and include a full SBOM attestation. Verify the signature:

```bash
cosign verify ghcr.io/semrels/semrel-mcp:latest \
  --certificate-identity-regexp 'https://github.com/SemRels/semrel-mcp/.github/workflows/container.yml.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

### MCP registry

The server is described for the [MCP registry](https://github.com/modelcontextprotocol/registry) as
`io.github.SemRels/semrel-mcp` in [`server.json`](server.json).

### semrel

The CLI tools need the [`semrel`](https://github.com/SemRels/semrel) binary. By default it is looked up as `semrel` on `PATH`.
Set `SEMREL_BIN` to point somewhere else. The container image already sets `SEMREL_BIN=/semrel`.
The registry, config-authoring and pipeline tools work without semrel.

## Client configuration

### VS Code / GitHub Copilot (`.vscode/mcp.json`)

```json
{
  "servers": {
    "semrel": {
      "type": "stdio",
      "command": "semrel-mcp"
    }
  }
}
```

With Docker, mount the workspace at the same path so that `dir` arguments resolve inside the container:

```json
{
  "servers": {
    "semrel": {
      "type": "stdio",
      "command": "docker",
      "args": ["run", "-i", "--rm", "-v", "${workspaceFolder}:${workspaceFolder}", "ghcr.io/semrels/semrel-mcp:latest"]
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

```json
{
  "mcpServers": {
    "semrel": {
      "command": "semrel-mcp",
      "env": { "SEMREL_BIN": "/usr/local/bin/semrel" }
    }
  }
}
```

### Claude Code

```sh
claude mcp add semrel -- semrel-mcp
```

### Cursor (`.cursor/mcp.json` or `~/.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "semrel": {
      "command": "semrel-mcp"
    }
  }
}
```

### Streamable HTTP

```sh
SEMREL_MCP_HTTP_TOKEN=change-me semrel-mcp --http 127.0.0.1:8080
```

The MCP endpoint is served at `/mcp` (and at `/`), and a liveness probe at `/healthz`. When `SEMREL_MCP_HTTP_TOKEN` is set,
clients must send `Authorization: Bearer <token>`. The server logs a warning if it binds to a non-loopback
address without a token. The CLI tools operate on the server's filesystem, so only expose it to trusted clients.

## Configuration

Every flag overrides its environment variable.

| Environment variable | Flag | Default | Description |
| --- | --- | --- | --- |
| `SEMREL_REGISTRY_URL` | `--registry-url` | `https://registry.semrel.io` | Plugin registry base URL |
| `SEMREL_BIN` | `--semrel-bin` | `semrel` | semrel executable used by the CLI tools |
| `SEMREL_MCP_ALLOW_RELEASE` | `--allow-release` | `false` | Register the destructive `semrel_release` tool |
| `SEMREL_MCP_TIMEOUT` | `--timeout` | `2m` | Default timeout per semrel invocation (tools may request up to 15m) |
| `SEMREL_MCP_REGISTRY_TTL` | – | `5m` | Cache lifetime of the registry catalog |
| `SEMREL_MCP_HTTP_ADDR` | `--http` | *(empty = stdio)* | Serve streamable HTTP on this address |
| `SEMREL_MCP_HTTP_TOKEN` | – | *(empty)* | Bearer token required in HTTP mode |
| – | `--log-level` | `info` | `debug`, `info`, `warn`, `error` (logs go to stderr) |
| – | `--version` | – | Print version and exit |

## Tools

| Tool | Description |
| --- | --- |
| `registry_search_plugins` | Search the plugin registry by free text, category and tags |
| `registry_get_plugin` | Plugin details by name, alias or reference: versions, per-platform sha256 checksums, semrel compatibility, install command and config snippet |
| `registry_list_categories` | Plugin categories with descriptions, typical phase and plugin counts |
| `semrel_release_dry_run` | Preview the next release (`semrel release --dry-run`): version, bump, commits, changelog |
| `semrel_release` | **Only with `SEMREL_MCP_ALLOW_RELEASE=true`.** Perform a real release; requires `confirm=true` |
| `semrel_lint` | Validate all commits since the last release against Conventional Commits |
| `semrel_commitlint` | Lint a single message or a commit range |
| `semrel_doctor` | Pre-flight checks of configuration and environment |
| `semrel_changelog` | Render the changelog for unreleased commits (optionally write `CHANGELOG.md`) |
| `semrel_config_validate` | Validate a config (file in `dir` or inline content) against the core schema and `semrel config validate` |
| `semrel_config_show` | Show the effective configuration with defaults applied |
| `semrel_plugin_list` | Plugins configured in `.semrel.yaml`, pinned in `.semrel.lock` and installed locally |
| `semrel_plugin_install` | Install a plugin from the registry and pin it in `.semrel.lock` |
| `detect_environment` | Detect CI platforms, git forge, default branch, ecosystems and an existing semrel config |
| `semrel_config_generate` | Draft a `.semrel.yaml`: condition plugin, changelog, updaters/publishers for detected ecosystems, provider; `release_pr: true` adds a `release_pr:` block |
| `generate_ci_pipeline` | Generate pipeline files for `github-actions`, `gitlab-ci`, `gitea-actions`, `bitbucket-pipelines`, `circleci` or `generic` in `release` or `release-pr` mode |

The CLI tools take a `dir` argument, which must be an existing directory. Each call uses
`--output json` where semrel supports it and returns stdout, stderr and the exit code as structured output.
semrel is always started directly (never through a shell), and every call is subject to a timeout.

Generated pipelines follow semrel best practices:

- fetch the full git history,
- grant least-privilege permissions,
- pin actions and images,
- set the right token variables and the matching `@semrel/condition-*` plugin,
- serialize releases with concurrency control,
- run a dry run on pull requests and the real release on the default branch.

`release-pr` mode needs a future semrel release that ships the `semrel release-pr` command
([SemRels/semrel#415](https://github.com/SemRels/semrel/pull/415) is not merged yet); the generated
pipelines do not work with released semrel versions until then. The mode runs `semrel release` and then
`semrel release-pr` on every push to the default branch. `semrel release` only releases when the
merged release PR/MR lands and otherwise exits 0; `semrel release-pr` keeps the rolling release PR/MR
up to date. Downstream jobs gate on the `released` output.

Release-PR mode works only on GitHub and GitLab, because only `@semrel/provider-github` and
`@semrel/provider-gitlab` implement release PRs/MRs. Gitea and Bitbucket return an error. CircleCI and
`generic` need `forge` set to `github` or `gitlab`, or detected from `dir`. Release-PR mode cannot be
combined with `workspace:` (monorepo), because semrel rejects that combination.

## Resources

| URI | Description |
| --- | --- |
| `semrel://schema/config` | JSON schema for `.semrel.yaml`. Fetched from `https://registry.semrel.io/schemas/core/v1.json`, with an embedded fallback |
| `semrel://registry/plugins` | Compact plugin catalog (reference, category, latest version, description) |
| `semrel://docs/ci/{platform}` | CI guide plus generated example pipelines for each platform |

## Prompts

| Prompt | Description |
| --- | --- |
| `setup-semrel` | Guided setup: detect environment, write `.semrel.yaml` and a pipeline, verify with a dry run |
| `migrate-from-semantic-release` | Migrate from semantic-release (`.releaserc`, `release.config.js`, `package.json#release`) |
| `add-ci-pipeline` | Generate and explain a pipeline for a platform and mode |

## Local development

```sh
mise install         # toolchain (go, task, golangci-lint, semrel)
task test            # unit, golden and in-memory MCP tests
task e2e             # build the binary and drive it over stdio and HTTP
task lint
task golden          # regenerate pipeline golden files after template changes
```

The pipeline templates are in `internal/pipeline/templates` and the CI guides in `internal/assets/docs/ci`. Both are embedded into the binary.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All contributions require:

- DCO sign-off (`git commit -s`)
- Conventional Commits
- REUSE/SPDX compliance

## Security

Please report vulnerabilities via [GitHub Security Advisories](https://github.com/SemRels/semrel-mcp/security/advisories/new).
See [SECURITY.md](SECURITY.md) for the full policy.

## License

Apache 2.0 — see [LICENSE](LICENSE).

<!-- This code has been fully generated by an AI. -->
