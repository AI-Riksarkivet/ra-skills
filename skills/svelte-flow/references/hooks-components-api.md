# Hooks, components & prop catalog

All hooks must run inside `<SvelteFlow>` / `<SvelteFlowProvider>` and (except `useSvelteFlow`) expose a
reactive `.current`. See [`svelte-integration.md`](svelte-integration.md) for the `.current` rule
and for hook parameters, which are passed as a function.

## Contents
- `useSvelteFlow()` — the imperative API
- Read hooks (`useNodes`, `useEdges`, …)
- Connection / selection / lifecycle hooks
- Built-in components
- `<SvelteFlow>` prop & event catalog

## `useSvelteFlow()`

Returns helper functions (no `.current`):

```ts
const {
  screenToFlowPosition, flowToScreenPosition,
  addNodes, addEdges, updateNode, updateNodeData, updateEdge, updateEdgeData, changeParent, deleteElements,
  getNode, getNodes, getEdge, getEdges, getInternalNode, getNodeConnections,
  fitView, fitBounds, getNodesBounds,
  setViewport, getViewport, setCenter, zoomIn, zoomOut, setZoom, getZoom,
  getIntersectingNodes, isNodeIntersecting,
  toObject,
} = useSvelteFlow();
```

(There is **no** `setNodes`/`setEdges`/`zoomTo` here — those are React Flow names; mutate via `bind:`
arrays or the functions above. To re-measure handles use the separate `useUpdateNodeInternals()`
hook.)

Common uses:

- **Drop coordinates** (drag-and-drop, add-node-on-edge-drop):
  `screenToFlowPosition({ x: event.clientX, y: event.clientY })`.
- **Update data immutably:** `updateNodeData(id, { ...newData })` (pass a new object).
- **Delete:** `deleteElements({ nodes: [{ id }], edges: [{ id }] })`.
- **Reparent:** `changeParent(id, parentId)` moves a node into a sub-flow, or out with `null`, and keeps its
  place on the canvas.
- **Connections:** `getNodeConnections({ nodeId, type, handleId })`; `type` and `handleId` are optional.
- **Framing:** `fitView(options)` / `fitBounds(rect)` / `setCenter(x, y)`. The default padding is `'5%'`; a bare
  number is **pixels**. Each returns a promise: `false` means another viewport change interrupted the animation.
- **Intersections:** `getIntersectingNodes(nodeOrRect)`, `isNodeIntersecting(...)`.

## Read hooks

| Hook | Returns (`.current`) | Notes |
|---|---|---|
| `useNodes()` / `useEdges()` | nodes / edges array | read-only |
| `useNode(id)` / `useEdge(id)` | that node / edge, or `undefined` | read-only; takes a plain id |
| `useViewport()` | `{ x, y, zoom }` | reassignable |
| `useConnection()` | active connection or `null` per field | colorize handles while connecting |
| `useNodeConnections(() => ({ handleType?, handleId?, id? }))` | connections on a node/handle | call inside a custom node, or pass `id`; `handleId` needs `handleType` |
| `useNodesData(() => ({ nodeIds }))` | `{ id, type, data }` of the node(s) | one id gives an object or `null`, an array gives an array |
| `useEdgesData(() => ({ edgeIds }))` | `{ id, type, data }` of the edge(s) | as `useNodesData` |
| `useInternalNode(() => ({ id }))` | internal node (`internals.positionAbsolute`, `internals.handleBounds`) | advanced/custom edges |
| `useNodesInitialized()` | boolean | true once all nodes measured |
| `useViewportInitialized()` | boolean | true once pan and zoom are set up |

`useSvelteFlowStore()` returns the internal store itself, without `.current`: advanced only, prefer the hooks
above.

```svelte
<script lang="ts">
  import { useNodeConnections, useNodesData } from '@xyflow/svelte';
  const connections = useNodeConnections(() => ({ handleType: 'target' }));
  const upstream = useNodesData(() => ({ nodeIds: connections.current.map((c) => c.source) }));
  $effect(() => console.log(upstream.current));
</script>
```

## Connection / selection / lifecycle hooks

- `useOnSelectionChange(() => ({ onChange: ({ nodes, edges }) => { … } }))` — runs on every selection change.
- `useUpdateNodeInternals()` → call `updateNodeInternals(id)` after changing handles
  (see [nodes ref](nodes-handles-subflows.md)).

## Built-in components

Import from `@xyflow/svelte` and place **inside** `<SvelteFlow>`.

| Component | Purpose | Key props |
|---|---|---|
| `Background` | grid pattern | `variant` (`BackgroundVariant.Lines`/`Dots`/`Cross`), `gap`, `size`, `bgColor` |
| `Controls` | zoom / fit / lock buttons | extend with `ControlButton` (`onclick`, children) |
| `MiniMap` | overview + viewport indicator | `pannable`, `zoomable`, `nodeColor`, `nodeStrokeColor`, `nodeClass`, `nodeStrokeWidth` |
| `Panel` | fixed overlay | `position` (`top-left`…`bottom-right`, `center-left/right`) |
| `ViewportPortal` | render in viewport coords (pans/zooms with nodes) | `target` (`front`/`back`) |

`nodeColor`/`nodeStrokeColor`/`nodeClass` on `MiniMap` accept a `(node) => value` function.

```svelte
<SvelteFlow bind:nodes bind:edges>
  <Background variant={BackgroundVariant.Dots} gap={12} size={1} />
  <Controls />
  <MiniMap pannable zoomable nodeColor={(n) => (n.type === 'input' ? '#6ede87' : '#999')} />
  <Panel position="top-left"><h3>My flow</h3></Panel>
</SvelteFlow>
```

Other importable components used **inside custom nodes/edges**: `Handle`, `BaseEdge`, `EdgeLabel`,
`EdgeReconnectAnchor`, `EdgeToolbar`, `NodeToolbar`, `NodeResizer`, `NodeResizeControl`.

## `<SvelteFlow>` prop & event catalog

Grouped (all optional unless noted). The full props type is exported as `SvelteFlowProps`.

**Required(ish):** `bind:nodes`, `bind:edges`.

**Viewport:** `fitView`, `fitViewOptions`, `viewport` / `initialViewport`, `minZoom`, `maxZoom`,
`snapGrid`, `onlyRenderVisibleElements`, `translateExtent`, `preventScrolling`, `attributionPosition`,
`width`/`height` (SSR).

**Nodes:** `nodeTypes`, `nodeOrigin`, `nodesDraggable`, `nodesConnectable`, `nodesFocusable`,
`nodeDragThreshold`, `nodeExtent`, `elevateNodesOnSelect`.

**Edges:** `edgeTypes`, `edgesFocusable`, `elevateEdgesOnSelect`, `defaultMarkerColor`,
`defaultEdgeOptions`.

**Interaction:** `elementsSelectable`, `selectNodesOnDrag`, `panOnDrag`, `selectionOnDrag`,
`selectionMode` (`Partial`/`Full`), `panOnScroll`, `panOnScrollMode`, `zoomOnScroll`, `zoomOnPinch`,
`zoomOnDoubleClick`, `paneDragThreshold`, `connectionMode`, `autoPanOnConnect`, `autoPanOnNodeDrag`,
`zIndexMode`.

**Connection line:** `connectionLineComponent`, `connectionLineType`, `connectionLineStyle`,
`connectionRadius`, `connectionDragThreshold`.

**Keyboard:** `deleteKey`, `selectionKey`, `multiSelectionKey`, `zoomActivationKey`, `panActivationKey`,
`disableKeyboardA11y`.

**Style / class:** `forceColorMode` (`light`/`dark`; left out, the flow follows the page), `noPanClass`, `noDragClass`,
`noWheelClass`, `proOptions` (`{ hideAttribution: true }`), `style`, `class`.

**Events** (Svelte 5 lowercase handlers):

- General: `oninit`, `onflowerror`, `ondelete`, `onbeforedelete`, `onnodeschange`, `onedgeschange`.
- Nodes: `onnodeclick`, `onnodedragstart`, `onnodedrag`, `onnodedragstop`, `onnodepointerenter`,
  `onnodepointermove`, `onnodepointerleave`, `onnodecontextmenu`.
- Edges: `onedgeclick`, `onedgecontextmenu`, `onedgepointerenter`, `onedgepointerleave`, `onreconnect`,
  `onreconnectstart`, `onreconnectend`, `onbeforereconnect`.
- Connection: `onconnect`, `onconnectstart`, `onconnectend`, `onbeforeconnect`, `isValidConnection`,
  `clickConnect`, `onclickconnectstart`, `onclickconnectend`.
- Pane/viewport: `onpaneclick`, `onpanecontextmenu`, `onmovestart`, `onmove`, `onmoveend`.
- Selection: `onselectionchange`, `onselectionclick`, `onselectioncontextmenu`, `onselectiondragstart`,
  `onselectiondrag`, `onselectiondragstop`, `onselectionstart`, `onselectionend`.

> Event handler names are **lowercase** (`onnodeclick`), unlike React Flow's camelCase (`onNodeClick`).
> Don't carry React naming into Svelte.
