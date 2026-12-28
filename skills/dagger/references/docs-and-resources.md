# Docs & Resources

Use these resources when the skill's patterns don't cover a specific
method, option struct, or advanced feature. Listed in priority order.
Fastest discovery is `.help` in a Dagger script — see SKILL.md
§ Finding answers beyond this skill.

---

## Go SDK reference (pkg.go.dev)

Canonical source of truth for method signatures and option structs:
→ https://pkg.go.dev/dagger.io/dagger/core

Search for types: `Container`, `Directory`, `File`, `Secret`, `Service`,
`CacheVolume`, `GitRepository`, `LLM`, `CurrentModule`.

## Official documentation (docs.dagger.io)

**Core types** (each type has its own sub-page, e.g. `/reference/api/container`):
→ https://docs.dagger.io/reference/api

**Writing modules & functions** (arguments & pragmas, return types, dependencies, checks, testing, CI):
→ https://docs.dagger.io/reference/sdks/go

**Using modules**:

- Calling and chaining functions: https://docs.dagger.io/using/calling-functions
- Checks: https://docs.dagger.io/using/checking
- Generators: https://docs.dagger.io/using/generating
- Services: https://docs.dagger.io/using/services
- Official modules: https://docs.dagger.io/reference/modules

**Configuration**:

- `dagger.toml`, `dagger-module.toml`, `dagger.lock`: https://docs.dagger.io/reference/config-files
- Secret providers: https://docs.dagger.io/config/secrets
- From 0.x to 1.0: https://docs.dagger.io/migrate-to-v1

**CLI reference**: https://docs.dagger.io/reference/cli

## Daggerverse (community modules)

Before writing something from scratch, check if a module already exists:
→ https://daggerverse.dev/

Search for common tasks: golang, python, node, docker-compose, trivy,
helm, golangci-lint, argocd, terraform, and many more.

### Notable modules

**docker-compose** — native Dagger reimplementation of Docker Compose.
API: `dag.DockerCompose().Project(source).Service("name").Up()` — install
command and full usage in go-patterns.md § Docker Compose integration.

### Using modules ad-hoc (without installing)

`dagger -m <module-ref> api call ...` — see cli-reference.md § Using remote
modules directly.

### Installing as a dependency

`dagger module client add` plus the generated package: see SKILL.md § Module dependencies.

Modules on Daggerverse have documentation pages showing available
functions, arguments, and usage examples. Always pin to a version tag.

### Listing installed dependencies

```bash
dagger module client list --sdk=go  # the module's dependencies
dagger module list                  # the workspace's modules
dagger api functions                # their functions
```

## When to search the web

Check the SDK version in `go.mod` (e.g. `dagger.io/dagger v1.0.0`)
and search accordingly — some methods are added or changed between versions.
