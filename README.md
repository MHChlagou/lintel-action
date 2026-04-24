# Lintel Action

GitHub Action for [lintel](https://github.com/MHChlagou/lintel), a shift-left
security orchestrator that runs as a Git hook locally and in CI.

This action installs lintel and its scanner binaries, runs the security gate
against your repo, and emits [SARIF 2.1.0](https://sarifweb.azurewebsites.net/)
that GitHub Advanced Security ingests into the **Security → Code scanning**
tab with inline PR annotations.

## Quick start

```yaml
name: security
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write   # required for upload-sarif

jobs:
  lintel:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0   # pre-push hook mode scans history (gitleaks detect)

      - uses: MHChlagou/lintel-action@v1
        with:
          version: v0.2.2

      - uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: lintel.sarif
```

Findings then appear in the PR's **Files changed** tab as inline annotations
and in the repo's **Security → Code scanning** dashboard.

## Inputs

| Input               | Default                 | Description                                                                                           |
| ------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------- |
| `version`           | `latest`                | Lintel release tag (e.g. `v0.2.2`) or `latest`. Pin a version for reproducible CI.                   |
| `hook`              | `pre-push`              | Hook context to simulate: `pre-commit` \| `pre-push` \| `commit-msg`. `pre-push` scans the full tree. |
| `output`            | `sarif`                 | Output format: `pretty` \| `json` \| `sarif`. `sarif` integrates with GHAS; `json` is machine-first.  |
| `output-file`       | `lintel.sarif`          | Where to write the report when format is `json` or `sarif`.                                           |
| `config`            | *(CLI default)*         | Path to `lintel.yaml`. Leave blank to use `.lintel/lintel.yaml`.                                      |
| `working-directory` | `${{ github.workspace }}` | Directory to invoke lintel in.                                                                      |
| `install-scanners`  | `true`                  | Run `lintel install --all` to fetch scanner binaries declared in `lintel.yaml`.                       |
| `cache-scanners`    | `true`                  | Cache `~/.lintel/bin` between runs, keyed on lintel version + `lintel.yaml` hash.                     |
| `fail-on-findings`  | `true`                  | Exit the step non-zero when lintel reports blocking findings. Set `false` to make the step always green. |

## Outputs

| Output         | Description                                                                      |
| -------------- | -------------------------------------------------------------------------------- |
| `report-path`  | Absolute path to the generated report file. Empty when `output=pretty`.          |
| `exit-code`    | Exit code from `lintel run`. `0`=clean, `1`=blocking findings, others per spec.  |

## Requirements

- **`fetch-depth: 0`** on `actions/checkout` when using `hook: pre-push`. Gitleaks
  `detect` mode needs full history; the default shallow clone misses commits.
- **`permissions: security-events: write`** at job or workflow level when
  uploading SARIF to GHAS.
- **`.lintel/lintel.yaml`** in the repo (created by `lintel init` locally).
  Without it, scanner installation has nothing to resolve.
- **Runner OS**: Linux and macOS are supported by the install script; Windows
  runners need the `.ps1` variant and are not yet wired through this action.

## Common patterns

### PR-only, non-blocking

Let the action annotate PRs but never fail the build. Useful while you triage
the baseline.

```yaml
- uses: MHChlagou/lintel-action@v1
  with:
    fail-on-findings: false
- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with: { sarif_file: lintel.sarif }
```

### JSON output for custom pipelines

```yaml
- id: lintel
  uses: MHChlagou/lintel-action@v1
  with:
    output: json
    output-file: lintel.json
- run: jq '.summary' "${{ steps.lintel.outputs.report-path }}"
```

### Custom config path

```yaml
- uses: MHChlagou/lintel-action@v1
  with:
    config: config/lintel.yaml
```

### Skip scanner install (you manage scanners yourself)

```yaml
- uses: MHChlagou/lintel-action@v1
  with:
    install-scanners: false
```

## How it works

1. Downloads the lintel binary via [`scripts/install.sh`](https://github.com/MHChlagou/lintel/blob/main/scripts/install.sh),
   which verifies the SHA256 against the release sidecar and (when `cosign` is
   on `PATH`) verifies the Sigstore bundle.
2. Runs `lintel install --all` to fetch scanner binaries (gitleaks, opengrep,
   osv-scanner, biome, ruff, golangci-lint, shellcheck) from the embedded pin
   database, each with its own SHA256 verification. Cached between runs.
3. Invokes `lintel run --hook <hook> --output <format>` against the working
   directory and writes the output to `<output-file>`.
4. Propagates lintel's exit code unless `fail-on-findings=false` and the exit
   was due to blocking findings (not a scanner crash or config error).

## Versioning

This action follows semantic versioning. Pin to a major tag for auto-updates:

```yaml
- uses: MHChlagou/lintel-action@v1       # latest v1.x.y, recommended
- uses: MHChlagou/lintel-action@v1.0.3   # fully pinned
```

## License

MIT. See [LICENSE](LICENSE).
