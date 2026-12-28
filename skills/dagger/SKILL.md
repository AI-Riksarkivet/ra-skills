---
name: dagger
description: >
  Write Dagger modules and functions in Go — CI/CD pipelines and container
  builds as typed, composable code that runs identically locally and in CI.
  Use when the user mentions dagger (module, Daggerverse, dagger.toml, dagger.json,
  Dagger Cloud) or code uses dag.* types (dag.Container, dag.Directory);
  wants to replace shell scripts or YAML CI configs with Go pipeline code;
  is building or publishing container images in a build-test-push pipeline
  (Docker registry, PyPI); or needs pipeline supply-chain security — Trivy
  vulnerability scans, SBOM generation, provenance attestation, cosign signing.
---

# Dagger — Go SDK

Dagger is a programmable CI/CD engine that runs workflows in containers.
Pipelines are written as Go functions using a type-safe SDK, packaged into
modules, and executed via the Dagger CLI. The same code runs locally
and in any CI system — the only dependency is a container runtime.

## Quick reference

```
dagger module install dagger.io/sdk/go        # add the Go SDK, once per workspace
dagger module init go --name myproject -y     # scaffold a new module
dagger generate -y                            # regenerate bindings after changes
dagger api call <function> [--arg=val]        # call a function from CLI
dagger api functions                          # list available functions
dagger check                                  # run the workspace's checks
dagger -c '<pipeline>'                        # run a Dagger script
dagger module install <module-ref>            # use a module in the workspace
dagger module client add <module-ref> --sdk=go -y   # call it from this module's code
```

These are the names of Dagger 1.0. `dagger call` and `dagger functions` still work as the short forms; `dagger develop`,
`dagger toolchain` and `dagger config` do not exist, and `dagger init` creates a workspace, not a module.

## Core concepts

**Functions** are the building blocks — regular Go methods on a struct that
become API-callable. They accept typed arguments (`*dagger.Directory`,
`*dagger.Container`, `*dagger.Secret`, `string`, etc.) and return typed values.

**Modules** package one or more functions. Created with `dagger module init`,
they live in `.dagger/modules/<name>/` with a `dagger-module.toml` + Go source.

**The workspace** is the repository that uses Dagger. Its `dagger.toml` lists the
installed modules and their settings, and `dagger.lock` pins what they resolve to.

**Chaining** — every function that returns a Dagger type (Container, Directory,
File, Service…) can be piped into the next. This is the main composition model.

**`dagger.io/dagger/core`** holds the core types and their constructors
(`core.NewContainer()`); each module dependency is a generated package of its own.

A module that still has a `dagger.json` runs unchanged. Its code reaches the same
API through the global client `dag` and the generated package `internal/dagger`,
the form the Go examples in `references/` use:

| Module with `dagger.json` | Module from `dagger module init go` |
| --- | --- |
| `dag.Container()`, `dag.CacheVolume("k")` | `core.NewContainer()`, `core.NewCacheVolume("k")` |
| `*dagger.Directory`, `dagger.ContainerWithExecOpts` | `*core.Directory`, `core.ContainerWithExecOpts` |
| `dag.Golang()` (a dependency) | `golang.New()` from `internal/dagger/clients/golang` |

`dagger workspace migrate --no-apply` previews the move from one to the other.

## Go module structure

```
repo/
├── dagger.toml               # workspace: installed modules & settings
├── dagger.lock               # resolved versions
└── .dagger/modules/myproject/
    ├── dagger-module.toml    # module manifest (generated)
    ├── go.mod, go.sum
    ├── main.go               # main struct, constants, shared helpers
    ├── build.go              # build functions
    ├── test.go               # test functions
    ├── publish.go            # publish/release functions
    ├── scan.go               # vulnerability scanning
    ├── checks.go             # linting, formatting, type checking
    ├── serve.go              # service functions
    ├── dagger.gen.go         # generated (do not edit)
    ├── cmd/                  # generated dispatch command
    └── internal/dagger/      # generated entrypoint & dependency clients
```

Commit the generated files: the module does not load without them.

Exported methods on the main struct become Dagger Functions.

Use Go doc comments for descriptions. Key pragmas for arguments:

- `// +optional` — argument not required
- `// +default="value"` — default value
- `// +defaultPath="/"` — default to the workspace root (for `*core.Directory`)

```go
// main.go — struct, constants, shared helpers
package myproject

import "dagger.io/dagger/core"

type Myproject struct{}

const (
    DefaultRegistry  = "docker.io"
    DefaultImageRepo = "myorg/myapp"
)

// base returns a shared dev container (unexported = private helper)
func (m *Myproject) base(src *core.Directory) *core.Container {
    return core.NewContainer().
        From("golang:1.23").
        WithMountedDirectory("/src", src).
        WithWorkdir("/src").
        WithMountedCache("/go/pkg/mod", core.NewCacheVolume("go-mod")).
        WithMountedCache("/root/.cache/go-build", core.NewCacheVolume("go-build"))
}

// Build compiles the Go binary inside a container.
func (m *Myproject) Build(
    // +defaultPath="/"
    // +optional
    src *core.Directory,
    // +optional
    // +default="linux"
    os string,
    // +optional
    // +default="amd64"
    arch string,
) *core.File {
    return m.base(src).
        WithEnvVariable("GOOS", os).
        WithEnvVariable("GOARCH", arch).
        WithEnvVariable("CGO_ENABLED", "0").
        WithExec([]string{"go", "build", "-o", "/out/app", "."}).
        File("/out/app")
}
```

Call it: `dagger api call myproject build --os=linux --arch=arm64`. The module that is the workspace's main
(`main = true` in `dagger.toml`) is called without its name, as the examples in `references/` do.

## Common patterns

For detailed Go patterns covering container builds, multi-stage images,
CI/CD pipelines, caching, secrets, and services:
→ See [references/go-patterns.md](references/go-patterns.md)

For vulnerability scanning (Trivy), SBOM generation, provenance extraction,
OpenTelemetry/telemetry verification (Jaeger), and supply-chain security
patterns:
→ See [references/security-scanning.md](references/security-scanning.md)

For CLI commands, Dagger scripts, and CI integration:
→ See [references/cli-reference.md](references/cli-reference.md)

For Go SDK docs, official documentation links, and Daggerverse:
→ See [references/docs-and-resources.md](references/docs-and-resources.md)

Authoring the Dockerfile itself — conventions, digest-pinned base images,
non-root user, OCI labels — is the `dockerfile` skill; this skill builds and
publishes those images (default path `.docker/<name>.dockerfile`).

## Key rules

1. **Functions are sandboxed** — no implicit host access. Pass directories,
   files, env vars, and secrets explicitly as arguments. A container's commands
   can call the Dagger engine unless `DisableDaggerInDagger` is set on the exec.
2. **Names convert to kebab-case** — `BuildAndPublish` in Go becomes
   `build-and-publish` on the CLI. `ScanCi` → `scan-ci`.
3. **`context.Context`** is needed as the first param for any function that
   materializes a value (returns `string`, `error`, etc.). Functions returning
   lazy types (`*core.Container`, `*core.Directory`) don't need it.
4. **`+defaultPath="/"`** on `*core.Directory` params makes source default
   to the workspace root. Combine with `// +optional` so callers can override.
5. **Run `dagger generate -y`** after changing a function's signature or the SDK
   version, and commit the result; `dagger check --generated=true` fails on
   stale files. When moving to a newer Dagger, scan the
   release notes between the old and new versions
   (https://github.com/dagger/dagger/releases) for API changes to methods
   you use.
6. **Cache mounts** — use `core.NewCacheVolume("key")` with `WithMountedCache`
   for package manager caches (pip, go mod, npm). Persists across runs.
7. **Secrets** — never hardcode. Accept `*core.Secret` as function argument
   and use `WithSecretVariable` or `WithMountedSecret` on containers.
8. **Split by concern** — put build, test, publish, scan, serve in separate
   .go files. They share one package and can call each other's methods.
9. **Unexported helpers** — lowercase methods (e.g. `base()`, `buildWithUv()`)
   are private helpers, not exposed as Dagger Functions. Use for shared logic.
10. **Service binding gotcha** — don't set env vars containing service
    hostnames (e.g. `OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4318`).
    Dagger rewrites hostnames in env vars to tunnel addresses. Pass endpoints
    directly in code instead.

## Module dependencies

Add a community module from Daggerverse (https://daggerverse.dev/) as a client, from
the module's own directory:

```bash
dagger module client add github.com/kpenfound/dagger-modules/golang@v0.2.1 --sdk=go -y
```

Import the generated package and call its `New`:

```go
import "dagger/myproject/internal/dagger/clients/golang"

func (m *Myproject) Test(ctx context.Context, src *core.Directory) (string, error) {
    return golang.New().WithProject(src).Test(ctx)
}
```

For ad-hoc usage without installing (`dagger -m <ref> api call …`):
→ See [references/cli-reference.md](references/cli-reference.md)

For Daggerverse search tips:
→ See [references/docs-and-resources.md](references/docs-and-resources.md)

## Installed modules (no code)

Add pre-built functionality without writing module code:

```bash
dagger init                             # create dagger.toml
dagger module recommend                 # modules that match the repository
dagger module install dagger.io/go
dagger check -l                         # list the checks they bring
dagger check                            # run them
```

## Core types quick reference

| Type          | Go type                 | Description                                                 |
| ------------- | ----------------------- | ----------------------------------------------------------- |
| Container     | `*core.Container`       | OCI container — build, exec, publish, mount, export         |
| Directory     | `*core.Directory`       | Filesystem dir — local path, git ref, or in-container       |
| File          | `*core.File`            | Single file — contents, export, mount                       |
| Secret        | `*core.Secret`          | Credential — never in logs/cache                            |
| Service       | `*core.Service`         | Long-running process — TCP connectivity, bind to containers |
| CacheVolume   | `*core.CacheVolume`     | Persistent dir across runs — for pip/npm/go caches          |
| GitRepository | `*core.GitRepository`   | Git repo — branch, tag, commit, tree                        |
| LLM           | `*core.LLM`             | Large language model — native AI agent support              |
| CurrentModule | `*core.CurrentModule`   | Module introspection — source dir, workdir                  |
| Socket        | `*core.Socket`          | Unix or TCP/IP socket — mount into containers               |
| Terminal      | `*core.Terminal`        | Interactive terminal session                                |
| Port          | `*core.Port`            | Port exposed by a container                                 |
| Platform      | `core.Platform`         | Target platform string — e.g. `"linux/amd64"`               |

Every type has chainable methods.
Option structs follow the pattern `<Type><Method>Opts`:
`core.DirectoryDockerBuildOpts`, `core.ContainerWithExecOpts`,
`core.ContainerWithDirectoryOpts`, `core.ContainerAsServiceOpts`, etc.

## Finding answers beyond this skill

Fastest method discovery: use `.help` in a Dagger script:

```bash
dagger -c 'container | .help'                          # all Container methods
dagger -c 'container | from alpine | .help with-exec'  # specific method signature
```

For Go SDK docs (pkg.go.dev), official documentation (docs.dagger.io),
Daggerverse module search, and web search guidance:
→ See [references/docs-and-resources.md](references/docs-and-resources.md)
