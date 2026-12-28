# Troubleshooting & v1 → v2 migration

## Contents
- "Edges aren't showing" checklist
- Common warnings & errors (with fixes)
- Canvas + `<canvas>` mouse coordinate fix
- Migrating Svelte Flow 1 → 2

## "Edges aren't showing" checklist

Work top to bottom:

1. **Stylesheet imported?** `import '@xyflow/svelte/style.css';` (or `base.css`). Most common cause.
2. **Custom node has a `<Handle>`?** No handle ⇒ no edge can attach.
3. **Styling lib overriding edges?** Some setups override `.svelte-flow__edges` SVG with
   `overflow: hidden`, hiding edges.
4. **Async/added handles measured?** After async layout or handle changes, call `updateNodeInternals(id)`
   from `useUpdateNodeInternals()`.
5. **Edge has `source` + `target`?** Both required (plus `id`).
6. **Wrapper has a height?** A zero-height parent renders an empty canvas.

The missing stylesheet, the zero-height wrapper, an edge `type` without a key in `edgeTypes` (drawn as
`default`) and an unknown marker type give **no** message.

If edges render but look wrong: don't hide handles with `display:none` (use `opacity:0`/`visibility:hidden`);
give same-side multi-handles unique `id`s; pass `sourceX/Y/targetX/Y` **and** `sourcePosition`/
`targetPosition` into the path util.

## Common warnings & errors

| Message | Cause | Fix |
|---|---|---|
| **Seems like you have not used SvelteFlowProvider as an ancestor** | hook called outside the flow | call it in a child of `<SvelteFlow>`, or wrap in `<SvelteFlowProvider>` ([svelte-integration](svelte-integration.md)) |
| **Use $state.raw for nodes/edges to prevent performance issues** | the array was declared with `$state` | declare it with `$state.raw` |
| **Node type … not found. Using fallback type "default"** | `type` string ≠ a `nodeTypes` key | match keys to `type` exactly (case-sensitive); pass the `nodeTypes` prop |
| **Only child nodes can use a parent extent** | `extent: 'parent'` without `parentId` | add `parentId`, or remove `extent` |
| **Can't create edge. An edge needs a source and a target** | edge missing `source`/`target` | provide both (+ `id`) |
| **Couldn't create edge for source/target handle id** | wrong/missing handle `id`, or internals stale | give handles unique `id`s; call `updateNodeInternals` after changing them |
| **Handle must be used within a Custom Node component** | `<Handle>` used outside a custom node | only render `<Handle>` inside a node component |
| **When using outside of a node, you must provide an id** | `updateNodeInternals()` called without an id outside a custom node | pass the node id |
| **Node/Edge … does not exist, it may have been removed** | accessing an element already deleted (e.g. in a click handler) | guard for existence before use |

## `<canvas>` inside a node: mouse coordinates

Svelte Flow scales nodes with CSS transforms, but the DOM still reports unscaled sizes. If a `<canvas>` in
a custom node gets wrong pointer coords, scale your computed relative position by `1 / zoom`
(`getZoom()` from `useSvelteFlow`).

## Migrating Svelte Flow 1 → 2

| 1.x | 2.x |
|---|---|
| `$derived(useNodesData(ids))`, `useNodeConnections({ … })`, `useInternalNode(id)`, `useOnSelectionChange(fn)` | a function, no `$derived`: `useNodesData(() => ({ nodeIds }))`, `useNodeConnections(() => ({ … }))`, `useInternalNode(() => ({ id }))`, `useOnSelectionChange(() => ({ onChange }))` |
| `useNodes().current = …`, `.set()`, `.update()`; the same on `useEdges()` | read-only: `updateNode` / `updateEdge` / `addNodes` / `addEdges`, or reassign the bound array |
| `useStore()` | `useSvelteFlowStore()` |
| `getHandleConnections({ nodeId, type, id })`, type `HandleConnection` | `getNodeConnections({ nodeId, type, handleId })`, type `NodeConnection` |
| `colorMode="system"`, `colorModeSSR`, `useColorMode()` | nothing: the flow follows the page |
| `colorMode="dark"` | `forceColorMode="dark"` |
| no colour mode set, a light flow | `forceColorMode="light"` to keep it light |
| `style.css` imported with `layer(base)` | the sheet brings `@layer xyflow`; [name the layer order](layout-and-theming.md) |
| `padding: 0.1` in `fitView` (a ratio) | a number is pixels: write `'5%'` (0.1 ≈ 4.5%, 0.5 ≈ 16.7%, 1 ≈ 25%, 2 ≈ 33%) |
| `nodeClickDistance` | gone: a click counts unless a drag moved the node; tune `nodeDragThreshold` |
| `paneClickDistance` | `paneDragThreshold` (default 1) |
| `screenToFlowPosition(connectionState.to)` in `onconnectend` / `onreconnectend` | `connectionState.to` as it is |
| type `Handle` for measured handles | `HandleBounds` |
| `cursor` on `.svelte-flow__pane` | `.svelte-flow__pane::before` |

New in 2: `onnodeschange` / `onedgeschange`, `useNode`, `useEdge`, `useEdgesData` (2.1), `changeParent`,
`addNodes`, `addEdges`, `xy-theme.css`, and children that may stand before their parent in `nodes`.
