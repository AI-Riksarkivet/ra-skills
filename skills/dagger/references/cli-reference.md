# CLI Reference

## Contents

- Installation
- CLI commands
- Dagger scripts (`dagger -c`)
- CI integration (GitHub Actions, GitLab)
- Module management
- Debugging & observability

---

## Installation

```bash
# macOS / Linux
curl -fsSL https://dl.dagger.io/dagger/install.sh | sh

# Homebrew
brew install dagger

# Verify
dagger version
```

Requires a container runtime: Docker, Podman, nerdctl, or Apple Container.

## CLI commands

### Module lifecycle

```bash
dagger module install dagger.io/sdk/go     # add the Go SDK, once per workspace
dagger module init go --name myproject -y  # create new module
dagger generate -y                         # regenerate SDK bindings
dagger api functions                       # list available functions
dagger api call <function> [flags]         # call a function
```

### Calling functions

```bash
# Simple call
dagger api call build --src=.

# Chained calls (method on returned type)
dagger api call build --src=. publish --address=ttl.sh/myapp:1h

# Export file to host
dagger api call build --src=. export --path=./output/app

# Export directory
dagger api call build-dir --src=. export --path=./dist/
```

### Passing arguments

```bash
# String / basic types
dagger api call hello --name="world"

# Directories (local or remote)
dagger api call build --src=.
dagger api call build --src=https://github.com/user/repo

# Git refs
dagger api call build --src=https://github.com/user/repo#branch

# Secrets from env vars
dagger api call push --token=env://REGISTRY_TOKEN

# Secrets from files
dagger api call push --token=file://./secret.txt

# Secrets from command output
dagger api call push --token="cmd://vault read -field=token secret/registry"
```

The `<provider>://` scheme is required: the shorthand `env:NAME` is an error.

### Using remote modules directly

Run functions from Daggerverse modules without writing code:

```bash
# Use a Go builder module
dagger -m github.com/kpenfound/dagger-modules/golang@v0.2.1 \
    api call build --source=. publish --address=ttl.sh/myapp:1h

# Use a community linter
dagger -m github.com/example/golangci-lint \
    api call lint --source=.
```

### Module dependencies

```bash
# Call a module from this module's code (run in the module's directory)
dagger module client add github.com/kpenfound/dagger-modules/golang@v0.2.1 --sdk=go -y

# Install a module in the workspace (no-code usage)
dagger module install dagger.io/go

# Move an installed module to another version
dagger module update go --version <version>

# Show the installed modules and the workspace configuration
dagger module list
dagger workspace config
```

## Dagger scripts (`dagger -c`)

`dagger -c '<script>'` runs one pipeline, and `dagger <file>` a file of them. `dagger` with no arguments prints its usage.

```bash
# Create and manipulate containers
dagger -c 'container | from alpine | with-exec uname -a | stdout'
dagger -c 'container | from golang:1.23 | terminal'     # interactive shell

# Work with directories
dagger -c 'directory | with-new-file hello.txt "hi" | entries'

# Context-sensitive help
dagger -c 'container | from alpine | .help'
dagger -c 'container | from alpine | .help with-exec'
```

### Script tips

- Pipe (`|`) chains function calls on returned types
- `terminal` opens an interactive shell inside any container for debugging
- `.help` on any type shows available methods
- Naming: SKILL.md key rule 2 (Go names convert to kebab-case)

## CI integration

### GitHub Actions (with dagger-for-github action)

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run Code Quality Checks
        uses: dagger/dagger-for-github@v8
        with:
          verb: call
          args: checks
          cloud-token: ${{ secrets.DAGGER_CLOUD_TOKEN }}
          version: 'latest'

      - name: Run Tests
        uses: dagger/dagger-for-github@v8
        with:
          verb: call
          args: test
          cloud-token: ${{ secrets.DAGGER_CLOUD_TOKEN }}
          version: 'latest'
```

Pin action SHAs in production for supply-chain security:

```yaml
uses: dagger/dagger-for-github@456fc3af63a2ba6f9789af9c55045b459115541b # v8.3.0
uses: actions/checkout@de0fac2e4500dabe0009e67214ff5f5447ce83dd # v6.0.2
```

Or with plain CLI (no GitHub Action):

```yaml
jobs:
  ci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Install Dagger
        run: curl -fsSL https://dl.dagger.io/dagger/install.sh | sh
      - name: Run pipeline
        run: dagger api call ci --src=. --address=ttl.sh/myapp:${{ github.sha }}
```

For publish workflows with SBOM, provenance, and signing:
→ See [references/security-scanning.md](../references/security-scanning.md)

### GitLab CI

```yaml
.dagger:
  image: docker:latest
  services:
    - docker:dind
  before_script:
    - apk add curl
    - curl -fsSL https://dl.dagger.io/dagger/install.sh | sh

ci:
  extends: .dagger
  script:
    - dagger api call ci --src=. --address=$CI_REGISTRY_IMAGE:$CI_COMMIT_SHA
```

## Debugging & observability

### Interactive debugging

Insert `terminal` at any point in a chain to inspect the container:

```go
// In code — opens a terminal for debugging
func (m *Myproject) Debug(src *dagger.Directory) *dagger.Container {
    return m.base(src).Terminal()
}
```

From a script, or on any command whose exec fails with `-i` (`--shell-on-error`):

```bash
dagger -c 'container | from alpine | with-exec apk add curl | terminal'
```

### Built-in TUI

The CLI shows a live terminal UI during execution with progress, timing,
and cache status for every operation.

### OpenTelemetry traces

Dagger emits OTel spans for every operation. Export to Jaeger, Honeycomb,
or any compatible backend:

```bash
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
dagger api call ci --src=.
```

### Dagger Cloud

Dagger Cloud provides a web UI for visualizing traces, drilling into logs,
and monitoring cache performance across local and CI runs:

```bash
export DAGGER_CLOUD_TOKEN=your-token
dagger api call ci --src=.
```

## Module management

### dagger.toml

The workspace configuration tracks the installed modules, the SDKs and what each SDK generates.
The `dagger module` commands write it:

```toml
[modules.go-sdk]
source = "dagger.io/sdk/go"

[modules.myproject]
source = ".dagger/modules/myproject"

[sdks.go]
module = "go-sdk"

[sdks.go.scopes.".dagger/modules/myproject"]
is-module = true
name = "myproject"
clients = ["github.com/kpenfound/dagger-modules/golang@v0.2.1"]
```

`dagger.lock` beside it pins the resolved versions; `dagger lock update` refreshes them. The module's own manifest,
`dagger-module.toml`, is generated.

A repository with a `dagger.json` runs as it is. `dagger workspace migrate --no-apply` previews the conversion and
`dagger workspace migrate -y` applies it; run `dagger generate -y` after it.

### Go workspace integration

For modules inside a larger Go project, use Go workspaces:

```bash
# At repo root
go work init . ./.dagger/modules/myproject
```

This gives your IDE full type resolution across both your app and Dagger code.
