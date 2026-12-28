# Layouting & theming

## Contents
- Auto-layout: the general pattern
- Dagre (hierarchical, the default choice)
- d3-hierarchy (single-root trees)
- d3-force (force-directed)
- elkjs (most configurable, async)
- Edge routing
- Theming: default vs base styles
- CSS variables
- Class overrides & dark mode
- Tailwind

## Auto-layout: the general pattern

Svelte Flow does **not** lay out nodes for you — positions come from your data or a layout library. The
recipe is always the same:

1. Give the library each node's **dimensions** (Svelte Flow exposes them as `node.measured.width/height`
   once measured; before that use the node's `width`/`height` or sensible defaults).
2. Run the layout to get new `{ x, y }` per node.
3. **Reassign `nodes`** with new objects (immutability — see
   [svelte-integration.md](svelte-integration.md)).

```js
const { nodes: laid, edges: laidEdges } = getLayoutedElements(nodes, edges, 'TB');
nodes = laid;
edges = laidEdges;
```

Pick by need: **dagre** (drop-in trees/DAGs) · **d3-hierarchy** (single-root trees, tree-maps) ·
**d3-force** (organic/iterative) · **elkjs** (full control, async). Install with `bun add` (e.g.
`bun add @dagrejs/dagre`).

## Dagre (recommended default)

Hierarchical directed-graph layout, minimal config. See [`assets/dagre-layout.ts`](../assets/dagre-layout.ts)
for the ready helper. Core idea:

```ts
import dagre from '@dagrejs/dagre';
import { Position, type Node, type Edge } from '@xyflow/svelte';

export function getLayoutedElements(nodes: Node[], edges: Edge[], direction: 'TB' | 'LR' = 'TB') {
  const g = new dagre.graphlib.Graph().setDefaultEdgeLabel(() => ({}));
  g.setGraph({ rankdir: direction });
  const isH = direction === 'LR';
  for (const n of nodes) g.setNode(n.id, { width: n.measured?.width ?? 172, height: n.measured?.height ?? 36 });
  for (const e of edges) g.setEdge(e.source, e.target);
  dagre.layout(g);

  return {
    nodes: nodes.map((n) => {
      const { x, y, width, height } = g.node(n.id);
      return {
        ...n,
        sourcePosition: isH ? Position.Right : Position.Bottom,
        targetPosition: isH ? Position.Left : Position.Top,
        position: { x: x - width / 2, y: y - height / 2 },  // dagre centers; SF uses top-left
      };
    }),
    edges,
  };
}
```

## d3-hierarchy

For graphs that are a **single-root tree**. Note: d3-hierarchy assigns the **same width/height to all
nodes**, so it's a poor fit for many different node sizes. Repo: `d3-hierarchy`.

## d3-force

Physics-based, **iterative** — the simulation runs over multiple ticks, so you update node positions on
each tick (and can re-run on interaction). Use a rectangular collision force (d3-force's built-in
collision assumes circles). For large graphs, gate the simulation on/off rather than running it forever.
Repo: `d3-force`.

## elkjs

Most configurable, but a Java→JS port with a steep API and **asynchronous** layout (returns a promise) —
`await elk.layout(graph)`, then update Svelte state. Keep the
[ELK reference](https://eclipse.dev/elk/reference.html) handy. Repo: `elkjs`.

## Edge routing

The layout libs position nodes; edges fall where they may. For orthogonal/custom edge routing, implement
a [custom edge](edges-connections.md) that builds its own SVG path. There's no built-in router.

## Theming: default vs base styles

```js
import '@xyflow/svelte/style.css';      // the default look (use this normally)
// or
import '@xyflow/svelte/base.css';       // only the structural styles SF needs to function
// or
import '@xyflow/svelte/xy-theme.css';   // the xyflow theme; it includes base.css
```

All three put their rules in `@layer xyflow`, so any unlayered CSS of yours wins over them, a global reset
included.

`base.css` is the **minimum required** for the library to work. If you fully replace `style.css` with your
own theme, you must still import `base.css`.

## CSS variables

Tweak the look without replacing styles by setting `--xy-*` variables under `.svelte-flow`. The sheet defines
each default there as `--xy-…-default`; set the name without `-default`. Give both colours with
`light-dark()`, or the value stays the same in dark mode:

```css
.svelte-flow {
  --xy-node-background-color: light-dark(#fff5f5, #3a1d1d);
  --xy-edge-stroke: light-dark(#b1b1b7, #3e3e3e);
  --xy-handle-background-color: light-dark(#1a192b, #bebebe);
}
```

## Class overrides & dark mode

The flow follows the page: `data-theme="dark"` / `"light"` or the class `dark` / `light` on an ancestor
decides, and without either the system's setting does. `forceColorMode="light"` or `"dark"` overrides both.
All of it works through CSS `color-scheme`, so `light-dark()` is right in every case, where a `.dark` selector
misses the system's setting:

```css
.svelte-flow__node { background: light-dark(white, #777); color: light-dark(#111, white); }
```

The pane's grab cursor sits on `.svelte-flow__pane::before`, so a custom cursor goes there.

Overridable classes include `.svelte-flow__node`, `.svelte-flow__edge`, `.svelte-flow__handle`,
`.svelte-flow__controls`, `.svelte-flow__minimap`. Don't override internal layout classes you find in the
source — some are functional.

Custom nodes/edges are Svelte components, so prefer **scoped `<style>`** in them for isolated styling.

## Tailwind

Name the layer order first, with `xyflow` over Tailwind's reset and under its utilities:

```css
/* app.css */
@layer theme, base, xyflow, components, utilities;
@import 'tailwindcss';
@import '@xyflow/svelte/style.css';
```

Then style nodes/handles with utility classes directly (`class="px-4 py-2 rounded-md bg-background …"`,
`<Handle class="w-16 bg-teal-500 …" />`).
