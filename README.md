# ra-skills

Agent Skills shared by the code repositories of **Riksarkivet** (the Swedish National Archives).

`ra-skills` is the single source of truth for the Claude Code / agent skills shared across
Riksarkivet's repos (`sjobod`, `ra-hcp`, `lance-audio`, …). It exists to stop skills from
**drifting** — before this repo, each project vendored its own copy of `writing-python`,
`dagger`, `fastapi`, … under `.claude/skills/`, and the copies silently diverged. Now every
repo consumes the skills from here, so there is one canonical version of each.

The repository follows the standardized [Agent Skills](https://agentskills.io/home) format and
is modeled on [`huggingface/skills`](https://github.com/huggingface/skills): each skill is a
self-contained folder with a `SKILL.md` (YAML frontmatter + guidance) and is published as its
own granular plugin.

## How skills work

A skill is a folder under `skills/<name>/` containing a `SKILL.md` with `name` + `description`
frontmatter and progressive-disclosure references under `references/`. Claude Code (in the
terminal, VS Code, or Zed) loads the `SKILL.md` when the description matches your intent.

> [!TIP]
> VS Code and Zed's native agents read the `AGENTS.md` standard — use the generated
> [`agents/AGENTS.md`](agents/AGENTS.md) bundle there.

## Installation

> You **consume** ra-skills as a **marketplace** — you never `git clone` or copy this repo into your
> project. Per-developer setup is below; for **committed, team-wide** config and **how to get the
> latest**, see [Updating & staying current](#updating--staying-current).

### Claude Code

```text
/plugin marketplace add AI-Riksarkivet/ra-skills
/plugin install <skill-name>@ra-skills
```

For example:

```text
/plugin install writing-python@ra-skills
/plugin install fastapi@ra-skills
```

### VS Code

The Claude Code VS Code extension reads the **same** marketplace — the
`/plugin marketplace add` + `/plugin install` commands above apply unchanged. For VS Code's
native agents (which read the `AGENTS.md` standard), drop the generated
[`agents/AGENTS.md`](agents/AGENTS.md) bundle into your project root.

### Zed

Run Claude Code in Zed via its external-agent (ACP) support — same marketplace commands as
above. For Zed's native agent, point it at the generated
[`agents/AGENTS.md`](agents/AGENTS.md) bundle.

> Scope: ra-skills targets the **Claude ecosystem** (Claude Code in the terminal, VS Code, and
> Zed) plus the `AGENTS.md` standard those editors consume. It deliberately ships **no** Gemini,
> Codex, or Cursor manifests.

## Updating & staying current

You pull skills **from the marketplace** — there is **no clone, no copy** into `.claude/skills/`.
Two ways to wire ra-skills into a consuming repo:

### Per-developer (quick)

```text
/plugin marketplace add AI-Riksarkivet/ra-skills      # one time
/plugin install gsap@ra-skills                         # install the skills you want
```

**Install several / all at once:** there is **no single "install everything" command** — `install`
takes one plugin. Repeat it, or loop from your shell (CLI form). Usually you want a *subset*, not all
16 (the team-wide config below is the cleaner way to pin an agreed set):

```bash
for p in writing-python writing-typescript fastapi testing-python python-infrastructure otel \
         dagger dockerfile turborepo shadcn-svelte micro-frontends playwright-cli \
         architecture-diagram gsap zensical-setup zensical-authoring; do
  claude plugin install "$p@ra-skills"
done
```

Get the latest — **only when you want new/updated skills, _not_ every session:**

```text
/plugin marketplace update ra-skills                   # refresh the catalog (discovers NEW skills)
/plugin update gsap@ra-skills                           # update one INSTALLED skill to latest
/plugin list                                            # see what's installed + context cost
```

> **You do not run this every session.** Installed skills are cached and load automatically in every
> new session — installing is a **one-time** action. `/plugin marketplace update` only *picks up
> skills added or changed since you last refreshed*, and **refreshing the catalog ≠ updating installed
> skills**: it makes new skills installable, but already-installed ones don't auto-update by default
> for third-party marketplaces. Bump one with `/plugin update <name>@ra-skills` (re-running `install`
> also works), or set `"autoUpdate": true` (below) and you never run any of this by hand.

### Team-wide (committed — recommended)

Commit this to the **consuming** repo's `.claude/settings.json`. On a fresh checkout, once the
teammate trusts the folder, the marketplace auto-registers and the listed skills install
automatically — still no clone:

```json
{
  "extraKnownMarketplaces": {
    "ra-skills": {
      "source": { "source": "github", "repo": "AI-Riksarkivet/ra-skills" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "writing-python@ra-skills": true,
    "writing-typescript@ra-skills": true,
    "gsap@ra-skills": true
  }
}
```

`"autoUpdate": true` keeps installed skills current automatically (it's **off** by default for
third-party marketplaces, so set it explicitly). Pin to an exact release instead by adding
`"ref": "v1.2.3"` (a tag/branch/sha) under `source`.

### Getting *everything* (the full RA surface)

ra-skills is only **scope 1**. A fully-equipped checkout also needs the referenced marketplaces
(§2), the MCP servers (§3), and the vendor-CLI skills like Gradio (§4) — see
[What we use](#what-we-use--the-full-ra-claude-surface). That complete set is what
`make claude-bootstrap` wires up in each consuming repo (add new entries there as we adopt them, e.g.
the Gradio installer).

## Skills

ra-skills holds **only shared, reusable skills** (language + toolchain): `writing-python`,
`writing-typescript`, `fastapi`, `testing-python`, `python-infrastructure`, `otel`, `dagger`,
`dockerfile`, `cineca-hpc`, `turborepo`, `shadcn-svelte`, `micro-frontends`, `playwright-cli`, `architecture-diagram`, `gsap`, `svelte-flow`, `zensical-setup`, `zensical-authoring`.

**Project-specific skills live with their project, not here** — e.g. Sjöbod's `sjobod-*`
skills (its architecture, catalog, chart and console) are vendored in that repo's `.claude/skills/`, and
ra-hcp's `hcp-*` skills in ra-hcp. They evolve alongside that repo's code, so they don't belong in
the shared marketplace.

<!-- This table is auto-generated by scripts/generate_agents.py. Do not edit manually. -->
<!-- BEGIN_SKILLS_TABLE -->
| Name | Description | Documentation |
|------|-------------|---------------|
| `architecture-diagram` | Architecture diagrams for Riksarkivet's platforms as a single self-contained HTML file — interactive click-through flows (animated steps, mode toggles, side panel, drag) OR static export-ready topology snapshots with cloud/cluster/security-group/zone boundaries; both with built-in PNG/PDF/clipboard export. Biased to the RA stack: Ray, Argo Workflows, GitOps, Kubernetes, NATS JetStream, Dapr, Redis, FastAPI, SvelteKit, turborepo, micro-frontends, HF Hub, OpenTelemetry, the HTR pipeline. | [SKILL.md](skills/architecture-diagram/SKILL.md) |
| `cineca-hpc` | CINECA HPC clusters (Leonardo, Marconi, Galileo100, Pitagora) — 2FA login with Smallstep SSH certificates, Slurm jobs on the Leonardo Booster GPUs, modules and containers, filesystems, budget. Use when the user mentions CINECA or Leonardo, step ssh login, sbatch/srun/squeue on these clusters, saldo, or an HPC login/2FA problem. | [SKILL.md](skills/cineca-hpc/SKILL.md) |
| `dagger` | Write Dagger modules and functions in Go — CI/CD pipelines and container builds as typed, composable code that runs identically locally and in CI. Use when the user mentions dagger (module, shell, Daggerverse, dagger.json, Dagger Cloud) or code uses dag.* types (dag.Container, dag.Directory); wants to replace shell scripts or YAML CI configs with Go pipeline code; is building or publishing container images in a build-test-push pipeline (Docker registry, PyPI); or needs pipeline supply-chain security — Trivy vulnerability scans, SBOM generation, provenance attestation, cosign signing. | [SKILL.md](skills/dagger/SKILL.md) |
| `dockerfile` | Production dockerfiles — multi-stage discipline, BuildKit cache mounts, hadolint, the .docker build-context contract. | [SKILL.md](skills/dockerfile/SKILL.md) |
| `fastapi` | FastAPI best practices, conventions, and production project templates. Use when writing, reviewing, refactoring or testing FastAPI or Pydantic API code, when scaffolding a new FastAPI project, or when building any new Python HTTP/REST service (FastAPI is the house standard). | [SKILL.md](skills/fastapi/SKILL.md) |
| `gsap` | GSAP (GreenSock) animation for the SvelteKit frontend — biased to SvelteKit 2 + Svelte 5 (runes): tweens, timelines, ScrollTrigger (scroll reveals, parallax, pinning, scrub), and the now-free plugins (SplitText, Flip, Draggable, MorphSVG, ScrollSmoother). Svelte-first integration via the {@attach} pattern, gsap.context()/matchMedia() cleanup, SSR-safe setup, and Lenis smooth scroll, with copy-paste templates ($lib/gsap.ts, attachment factories, a golden-path component, a root +layout.svelte) and per-topic references. Original work; credits the official GreenSock gsap-skills (MIT). | [SKILL.md](skills/gsap/SKILL.md) |
| `micro-frontends` | Composing one UI from independently deployed frontends owned by separate teams: build-time / zones / server-side / client-side-runtime composition, Module Federation, single-spa, web components, cross-app communication, and when-to-use tradeoffs. | [SKILL.md](skills/micro-frontends/SKILL.md) |
| `otel` | OpenTelemetry for Python services — SDK setup, spans/metrics/logs, semantic conventions, the Collector pipeline. | [SKILL.md](skills/otel/SKILL.md) |
| `playwright-cli` | Drive a browser + author Playwright tests from the terminal via playwright-cli (Playwright MCP): navigate/click/fill/snapshot/eval, test generation, request mocking, tracing, storage-state, video. Official skill from @playwright/cli (Apache-2.0, Microsoft). | [SKILL.md](skills/playwright-cli/SKILL.md) |
| `python-infrastructure` | Python system-reliability patterns for this project's services. Use when queueing tasks or building async workers (NATS JetStream / nats-py), designing durable multi-step workflows that must survive crashes (Dapr Workflow / dapr-ext-workflow), handling transient failures with retries/backoff (tenacity) or circuit breakers, caching with Redis, or instrumenting services with OpenTelemetry traces/metrics/logs (OTLP). NOT FOR language idioms or type hygiene (use `writing-python`), HTTP routing (use `fastapi`), or deep OTel reference (use `otel`). | [SKILL.md](skills/python-infrastructure/SKILL.md) |
| `shadcn-svelte` | shadcn-svelte components + CLI: add/update/fix components, composition, forms, icons, styling, components.json (official skill from huntabyte/shadcn-svelte). | [SKILL.md](skills/shadcn-svelte/SKILL.md) |
| `svelte-flow` | Svelte Flow (@xyflow/svelte) node-based UI / flow-graph / diagram editors for the SvelteKit frontend — biased to SvelteKit 2 + Svelte 5 (runes): the <SvelteFlow /> component, custom nodes & edges, handles, Background/Controls/MiniMap/Panel, hooks (useSvelteFlow, useNodes/useEdges, useNodeConnections, useUpdateNodeInternals, …), edge-path utils (getBezierPath/getSmoothStepPath/getStraightPath), graph utils (addEdge, getIncomers/getOutgoers, getConnectedEdges), connection validation, reconnectable edges, sub-flows, theming, SSR, TypeScript generics, and external layouting (dagre/d3/elkjs). Encodes the Svelte 5 reality Claude gets wrong — nodes/edges are $state.raw and immutable, bind:nodes/edges, hooks return .current inside the flow context, import the stylesheet — with copy-paste SvelteKit templates and a reference per topic. API verified against @xyflow/svelte 1.6. | [SKILL.md](skills/svelte-flow/SKILL.md) |
| `testing-python` | pytest at the suite level — markers and strict markers, xdist, --durations and hang limits, the red check that proves a test can fail, and pruning redundant tests with per-test coverage. | [SKILL.md](skills/testing-python/SKILL.md) |
| `turborepo` | Turborepo monorepo build system — turbo.json task pipelines, caching/remote cache, --filter/--affected, CI optimization, boundaries. | [SKILL.md](skills/turborepo/SKILL.md) |
| `writing-prose` | How project prose reads: design docs, ADRs, READMEs, issue bodies, closing comments, commit messages and agent reports. Four rules, a design-doc standard, and a fresh-context prose review brief. NOT for code comments or agent-facing documents. | [SKILL.md](skills/writing-prose/SKILL.md) |
| `writing-python` | Idiomatic Python 3.13–3.15, Pydantic-first (not dataclasses), uv/ruff/ty toolchain, with each newer feature gated on the project's requires-python. Use when writing, reviewing or testing Python code, moving a project to a newer Python, or establishing a project's Python conventions. NOT for background jobs, retries, or observability (use `python-infrastructure`). | [SKILL.md](skills/writing-python/SKILL.md) |
| `writing-typescript` | Idiomatic TypeScript for the SvelteKit frontend + component lib — strict typing, Result types, Bun/Vite/Vitest. | [SKILL.md](skills/writing-typescript/SKILL.md) |
| `zensical-authoring` | Zensical Markdown — which constructs are switched on, what each one needs, and the mistakes the build does not report. Use when writing or editing a page of a Zensical site (a repo with a `zensical.toml`), when Markdown that looks right on GitHub comes out wrong on the site, or when a page needs boxes, tabs, annotated code, a file shown from the repo, diagrams, formulas, cards or a glossary. NOT for navigation, settings, look or publishing (use `zensical-setup`), nor for how the text reads (use `writing-prose`). | [SKILL.md](skills/zensical-authoring/SKILL.md) |
| `zensical-setup` | Zensical sites — `zensical.toml`, navigation, plugins, look and publishing. Use when starting a docs site, adding, moving or renaming its pages, changing its look or templates, adding API docs, tags, a blog, versions or an `llms.txt`, publishing to GitHub or GitLab Pages, checking docs in CI, or taking a site over from MkDocs. NOT for what stands on a page (use `zensical-authoring`). | [SKILL.md](skills/zensical-setup/SKILL.md) |
<!-- END_SKILLS_TABLE -->

## What we use — the full RA Claude surface

> The canonical inventory of everything a Riksarkivet developer's Claude Code is expected to
> use. Three scopes; this section is the single place that documents them so a fresh checkout is
> reproducible. Per-repo `.claude/README.md` files point here rather than duplicating it.

### 1. RA-owned skills — **vendored here** (this repo)

The 18 skills above. Repos consume them as a marketplace (`/plugin install <name>@ra-skills`),
**not** by copying into `.claude/skills/` — that copy-vendoring is exactly what caused the drift
this repo fixes.

### 2. Third-party marketplaces — **referenced** (declared in each repo's committed `.claude/settings.json` → `extraKnownMarketplaces`)

| Marketplace | Source repo | Plugins we enable | Notes |
|---|---|---|---|
| `claude-code-toolkit` | `spences10/claude-code-toolkit` | `toolkit-skills`, `mcp-essentials`, `analytics` | skill activation hook, MCP setup, usage analytics |
| `astral-sh` | `astral-sh/claude-code-plugins` | `astral` | `ruff` / `ty` / `uv` skills — matches our Python toolchain |
| `svelte-skills-kit` | `spences10/svelte-skills-kit` | `svelte-skills` | runes, SvelteKit data flow, components, deployment |
| `huggingface-skills` | `huggingface/skills` | `hf-cli`, `huggingface-trackio` | for a repo that pushes models or datasets to the HF Hub |
| `claude-plugins-official` | `anthropics/claude-plugins-official` | `redis-development` | Redis skill (the `redis-development` plugin lives here, **not** a separate `redis` marketplace) |
| `diagrid-labs` | `diagrid-labs/dapr-skills` | `dapr-skills` | Dapr Workflow skills — prereq checks, workflow scaffolding (Go/Python/.NET/Aspire, from BPMN/diagram), and review passes (determinism, activity idempotency, management API); for a repo that runs Dapr workflows |

### 3. MCP servers — **registered separately** (not plugins)

| MCP | Package / URL | How it's registered | Scope |
|---|---|---|---|
| `svelte` (Svelte 5 MCP) | `bunx -y @sveltejs/mcp` | `make claude-bootstrap` → `claude mcp add -s local svelte` | local (per-developer, project) |
| `ra-mcp` (Riksarkivet MCP) | claude.ai-hosted | added per-developer if used | user (optional) |

### 4. Vendor-CLI skills — **self-installing** (run once per machine; self-updating)

Some tools ship their own official agent skill via a CLI installer. We **reference** these (run the
installer) rather than copy-vendoring them — they self-update, so a vendored copy would immediately
drift (the same reason §1 vendors only RA-owned skills). Run them at bootstrap (add to
`make claude-bootstrap`).

| Skill | Source | Install (per-developer, user scope) | Notes |
|---|---|---|---|
| `gradio` | `gradio-app/gradio` (official) | `uvx --with "huggingface_hub>=1.4.0" gradio skills add --claude --global` | Gradio core API + examples for ML demos / HF Spaces. Lands in `~/.agents/skills/gradio/`, symlinked into `~/.claude/skills/gradio/`; re-run with `--force` to update. Gradio is a **Python** CLI → run via **uv/uvx**, not bunx. |
| `pytorch` (set) | `meta-pytorch/skills` (official) | `bunx skills add meta-pytorch/skills` | PyTorch-dev skills — debugging `torch.compile` (graph breaks, guard/recompile failures), authoring operators, profiling, and issue triage. Installs the **whole `meta-pytorch/skills` set** via the agentskills `skills` CLI; re-run to refresh. JS/npm CLI → run via **bunx**, **not `npx`** (Bun-only toolchain — contrast Gradio above, which is Python/uvx). BSD-3-Clause. Relevant only for repos doing PyTorch / model-training work; add the install line to those repos' `make claude-bootstrap`. |
| `mattpocock/skills` (pick per skill) | [`mattpocock/skills`](https://github.com/mattpocock/skills) (MIT) | `bunx skills@latest add mattpocock/skills` (per-skill picker) | Matt Pocock's process/workflow skill suite. **Not a marketplace** (single plugin, no `marketplace.json`), so there is no by-reference install — the agentskills `skills` CLI **copies** the picked skills into user scope; re-run to refresh. Recommended picks (2026-07 audit): [`writing-great-skills`](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-great-skills) — **our skill-authoring standard**, see [Contributing](#contributing) — plus per-developer trials of the standalone skills `diagnosing-bugs`, `tdd`, `grilling`, `prototype`, `handoff`, `codebase-design`, `resolving-merge-conflicts`. **Skip the interlocking glue** (`ask-matt`, `implement`, `to-issues`/`to-prd`, `grill-with-docs`, `setup-matt-pocock-skills`, `triage`) — each pulls his whole ecosystem plus repo conventions (`CONTEXT.md`, `docs/adr/`, issue-tracker labels) we don't run. |

### 5. Optional behavior overlays — **evaluated, not RA-owned**

General-purpose *behavior* skills (they change how the agent writes/talks, not RA domain
knowledge). **Not vendored or owned here** — they live in their own maintained marketplaces; this
table just records the team's evaluation so the decision isn't re-litigated.

| Skill | Source (MIT) | Verdict |
|---|---|---|
| **ponytail** | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) | **Optional — trial it per-developer.** A YAGNI / "don't over-build" overlay with a credible *agentic* benchmark (−54% LOC, −20% cost, 100% safe on a real FastAPI+React repo). Watch for friction with our deliberately explicit `writing-python` / observability conventions. Try: `/plugin marketplace add DietrichGebert/ponytail` → `/plugin install ponytail@ponytail`. Do **not** make it a default. |
| **caveman** | [`juliusbrussee/caveman`](https://github.com/juliusbrussee/caveman) | **Evaluated, not adopted.** Compresses *output prose* only; ponytail's agentic benchmark shows caveman *raised* tokens/cost/time (+7% / +3% / +2%) in real agent loops, and terse "caveman" replies hurt review/handoff clarity. Personal user-scope novelty at most. |

### Dropped during unification (do **not** re-add)

`deno-skills@denoland-skills` (our repos are Bun-only), the `svelte@svelte` plugin
(`sveltejs/ai-tools` — superseded by the Svelte MCP + `svelte-skills`), and
`svelte-flow@linehaulai-claude-marketplace` (aspirational, never installed). These were dangling
`enabledPlugins` entries whose marketplaces were never installed.

## Contributing

Hand-edit **only** `SKILL.md` files, `references/`, and `.claude-plugin/{marketplace.json,plugin.json}`.
Everything else is generated.

### Authoring standard: `writing-great-skills`

Skills here are written and audited against Matt Pocock's
[`writing-great-skills`](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-great-skills/SKILL.md)
(MIT) and its [`GLOSSARY.md`](https://github.com/mattpocock/skills/blob/main/skills/productivity/writing-great-skills/GLOSSARY.md) —
read both before adding or reworking a skill (install locally via the `mattpocock/skills` row in
[§4](#4-vendor-cli-skills--self-installing-run-once-per-machine-self-updating)). The rules that bite most in this marketplace:

- **The `description` is permanent context load** — it sits in the agent's window *every turn* of
  every consuming session. Front-load the skill's trigger word, one trigger per genuinely distinct
  branch, no synonym padding, and never restate identity that already lives in the body.
- **Single source of truth** — each rule/gotcha/code sample gets exactly one home; every other
  site is a one-line pointer. Duplicated copies drift into contradictions (the 2026-07 audit found
  several that had).
- **Progressive disclosure** — SKILL.md keeps only every-path material; branch-only reference goes
  behind *condition-bearing* pointers ("Debugging a slow build → `references/caching.md`"), not
  bare links. Step-less flat-reference skills are fine; an 800-line SKILL.md is not.
- **Prune** no-ops (lines the model already does by default), sediment (stale notes), and
  "Summary"/"When to use" blocks that restate the description or a reference.

```bash
./scripts/publish.sh          # regenerate agents/AGENTS.md + the README skills table
./scripts/publish.sh --check  # CI drift-check (also run by .github/workflows/validate-artifacts.yml)
```

The generators are PEP-723 single-file `uv run` scripts (zero dependencies). Validation enforces
that every skill's frontmatter `name` equals its directory basename **and** its `marketplace.json`
entry — keep the three in lockstep.

### Adding a new skill

1. `mkdir skills/<name>` — the frontmatter `name` **must** equal the folder name (CI enforces it).
2. Write `SKILL.md` from the skeleton below. Keep it ≤ ~100 lines: only every-path material inline.
3. Push branch-specific detail into `references/<topic>.md` (one file per branch), copy-paste
   code into `assets/` or `templates/`.
4. Add the plugin entry to `.claude-plugin/marketplace.json`:

   ```json
   { "name": "<name>", "source": "./skills/<name>", "skills": "./", "description": "<same as frontmatter>" }
   ```

5. `./scripts/publish.sh` — regenerates `agents/AGENTS.md` + the README table and validates the
   name lockstep. Commit; consumers pick it up via `/plugin marketplace update ra-skills` →
   `/plugin install <name>@ra-skills` (or automatically with `autoUpdate: true`).

**`SKILL.md` skeleton** (the shape of our best-audited skills — `writing-python`,
`python-infrastructure`):

```markdown
---
name: <folder-name>
description: >
  <Leading word first — what this is, one clause.> Use when <trigger branch 1>,
  <trigger branch 2>, <branch 3 — one trigger per genuinely distinct branch, no
  synonym padding>. NOT for <adjacent topic> (use `<other-skill>`).
---

# <Skill title>

One-line identity. Do not restate the description or add a "When to use" section —
the description already did the trigger work.

## Scope routing

| If you need to… | Read |
|---|---|
| <branch-1 task, worded with the tokens an agent would actually think with> | `references/<topic-1>.md` |
| <branch-2 task> | `references/<topic-2>.md` |

## House rules — non-negotiable

- **<Rule as a compact leading phrase.>** One line each; only rules every branch needs.

## Top gotchas

- **<gotcha>** — one line; the detail lives in exactly one reference, pointed at here.

## Cross-skill boundaries

- **`<other-skill>`** — owns <topic>; this skill defers <X> there (and that skill's
  boundary section should agree).
```

Review your draft against the [authoring standard](#authoring-standard-writing-great-skills)
before opening the PR — especially: no rule stated in two places, no reference file unreachable
from the routing table, and no `Summary`/`Contents` sections inside references.

## License

[Apache-2.0](LICENSE).
