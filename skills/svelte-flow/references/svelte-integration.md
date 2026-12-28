# Svelte 5 + SvelteKit integration

The part Claude gets wrong. Svelte Flow is a Svelte 5 library; its reactivity model is unlike
React Flow's.

## Contents
- Reactive state: `$state.raw` and immutability
- Updating nodes & edges
- Binding (`bind:nodes` / `bind:edges`) and function bindings
- Hooks take a function and return `.current`
- The provider / context rule
- Binding the viewport
- TypeScript: typing nodes, edges, custom components
- Svelte transitions on nodes & edges
- Server-side rendering (SSR / SSG)

## Reactive state: `$state.raw` and immutability

Declare nodes and edges with [`$state.raw`](https://svelte.dev/docs/svelte/$state#$state.raw), **not**
`$state`:

```svelte
<script lang="ts">
  let nodes = $state.raw([...]);
  let edges = $state.raw([...]);
</script>
```

`$state` makes *every* nested property of *every* node deeply reactive. With many nodes/handles that is a
serious performance problem, so Svelte Flow treats `nodes`/`edges` as **immutable** and uses `$state.raw`.

Consequences:

- Mutating in place does nothing: `nodes[0].position.x = 100` will **not** update the flow.
- To trigger an update you must (a) create a new object for anything you change, **and** (b) reassign the
  array.

```js
// ❌ no update
nodes[0].position.x = 100;

// ✅ reassign with a new node object
nodes = nodes.map((n) =>
  n.id === '1' ? { ...n, position: { ...n.position, x: 100 } } : n
);
```

## Updating nodes & edges

Three correct ways, in order of preference:

1. **`updateNodeData` / `updateNode`** (from `useSvelteFlow`) — least error-prone for single nodes:
   ```js
   const { updateNode, updateNodeData } = useSvelteFlow();
   updateNodeData('1', { text: 'hi' });                       // shallow-merges into data
   updateNode('1', (n) => ({ ...n, position: { x: 0, y: 0 } }));
   ```
   When updating `data`, always pass a **new** data object — Svelte Flow needs a new reference to detect
   the change. `updateNode` replaces `data` whole; `updateNodeData` merges. Both are queued and applied in
   a microtask, so `getNode(id)` on the next line still returns the old node.
2. **`addNodes` / `addEdges`** (from `useSvelteFlow`) — append one element or an array of them.
3. **Reassign the array** with `.map`/`.filter` (shown above). `useNodes().current` and
   `useEdges().current` are read-only.

Svelte Flow adds the edge of a finished connection to `edges` itself. To change that edge first, return the
changed one from [`onbeforeconnect`](edges-connections.md); adding it again in `onconnect` under another `id`
gives two edges.

### Watching or vetoing changes

`onnodeschange` / `onedgeschange` receive a `NodeChangeset` / `EdgeChangeset` before Svelte Flow applies it
(measuring, selecting, dragging, adding, deleting, and the `useSvelteFlow` updates). Remove a change to stop it:

```js
function onnodeschange(changes) {
  for (const change of changes.getByType('remove')) changes.remove(change);   // nodes can't be deleted
}
```

`changes.clear()` drops the whole set; to apply it yourself, run `nodes = changes.applyTo(nodes)` before
clearing. Reassigning `nodes` in your own code does not go through these handlers.

## Binding: `bind:nodes` / `bind:edges`

Svelte Flow writes drag, selection, and connection changes back into your arrays through **two-way
binding**. Use `bind:`, not prop-passing:

```svelte
<SvelteFlow bind:nodes bind:edges />   <!-- ✅ -->
<SvelteFlow {nodes} {edges} />         <!-- ❌ changes are lost -->
```

### State in a separate module → function bindings

`$state.raw` values can't be exported and stay reactive across module boundaries directly. Export
getters/setters and use [function bindings](https://svelte.dev/docs/svelte/bind#Function-bindings):

```ts
// flow.svelte.ts
let nodes = $state.raw([...]);
let edges = $state.raw([...]);
export const getNodes = () => nodes;
export const setNodes = (n) => (nodes = n);
export const getEdges = () => edges;
export const setEdges = (e) => (edges = e);
```

```svelte
<script lang="ts">
  import { getNodes, setNodes, getEdges, setEdges } from './flow.svelte.ts';
</script>
<SvelteFlow bind:nodes={getNodes, setNodes} bind:edges={getEdges, setEdges} />
```

See [`assets/flow.svelte.ts`](../assets/flow.svelte.ts) for a complete store with helpers.

## Hooks take a function and return `.current`

Hooks return a **reactive object with a `.current` property**, not a writable store. This mirrors Svelte's
own `MediaQuery`-style reactive classes.

```svelte
<script lang="ts">
  import { useNodes, useEdges } from '@xyflow/svelte';
  const nodes = useNodes();
  const edges = useEdges();
  $inspect(nodes.current);                      // ✅ read via .current
  $effect(() => console.log(edges.current.length));
</script>

{#each nodes.current as node (node.id)}…{/each}
```

There is **no** `$nodes` auto-subscription and **no** `nodes.subscribe(...)`. `useViewport().current` can be
reassigned.

`useNodesData`, `useEdgesData`, `useNodeConnections`, `useInternalNode` and `useOnSelectionChange` take **a
function that returns their parameters**. The function is tracked, so reactive values inside it stay live and
the hook needs no `$derived` around it:

```js
const connections = useNodeConnections(() => ({ handleType: 'target' }));
const upstream = useNodesData(() => ({ nodeIds: connections.current.map((c) => c.source) }));
```

`useNode(id)` and `useEdge(id)` take a plain id.

## The provider / context rule

Hooks (`useNodes`, `useSvelteFlow`, `useConnection`, `useSvelteFlowStore`, …) read the flow's Svelte context. They
work only in a component that is a **child of `<SvelteFlow>`** or wrapped in **`<SvelteFlowProvider>`**.

Calling a hook in the same component that renders `<SvelteFlow>` throws "Seems like you have not used
SvelteFlowProvider as an ancestor." Fixes:

- Move the hook call into a child component placed inside `<SvelteFlow>…</SvelteFlow>`, **or**
- Wrap the whole thing in `<SvelteFlowProvider>` (in a parent component).

Use `<SvelteFlowProvider>` when you need flow state **outside** `<SvelteFlow>` (e.g. a sidebar), when you
have **multiple flows** on one page (one provider each), or to **persist state across routes** (place the
provider *outside* the router).

```svelte
<SvelteFlowProvider>
  <SvelteFlow bind:nodes bind:edges />
  <Sidebar />            <!-- can call useNodes() because it's inside the provider -->
</SvelteFlowProvider>
```

## Binding the viewport

```svelte
<script lang="ts">
  import type { Viewport } from '@xyflow/svelte';
  let viewport = $state<Viewport>({ x: 0, y: 0, zoom: 1 });
</script>
<SvelteFlow bind:viewport bind:nodes bind:edges />
```

## TypeScript

Import types from `@xyflow/svelte`. Type your arrays and custom-component props.

```svelte
<script lang="ts">
  import { SvelteFlow, type Node, type Edge, type FitViewOptions } from '@xyflow/svelte';
  let nodes = $state.raw<Node[]>([...]);
  let edges = $state.raw<Edge[]>([...]);
  const fitViewOptions: FitViewOptions = { padding: '10%' };   // a bare number is pixels
</script>
```

### Custom node / edge data types

`Node<Data, Type>` and `Edge<Data, Type>` take generics. Define data with `type` (not `interface` — the
data must satisfy `Record<string, unknown>`, which a plain `interface` doesn't):

```ts
// ✅
type NumberNodeData = { value: number };
export type NumberNode = Node<NumberNodeData, 'number'>;
```

In the custom component, pass the type to `NodeProps` / `EdgeProps`:

```svelte
<script lang="ts">
  import { Handle, Position, type NodeProps } from '@xyflow/svelte';
  let { id, data }: NodeProps<NumberNode> = $props();   // data.value is typed
</script>
```

### Union types for the whole flow

Many APIs (the component, hooks, callbacks) accept a `NodeType` / `EdgeType` generic — a **union** of all
your custom types. Include `BuiltInNode` / `BuiltInEdge` if you use any built-in `type`
(`'input'`/`'output'`/`'default'`/`'group'`, `'straight'`/`'step'`/`'smoothstep'`/`'default'`):

```ts
import type { BuiltInNode, BuiltInEdge } from '@xyflow/svelte';
export type AppNode = BuiltInNode | NumberNode | TextNode;
export type AppEdge = BuiltInEdge | CustomEdge;
```

```ts
const { getNodes, updateNodeData } = useSvelteFlow<AppNode, AppEdge>();
```

### Type guards

Narrow a union before reading type-specific data:

```ts
function isNumberNode(n: AppNode): n is NumberNode { return n.type === 'number'; }
const numberNodes = $derived(nodes.filter(isNumberNode));
```

## Svelte transitions on nodes & edges

Nodes and edges are real DOM elements, so Svelte `transition:`/`in:`/`out:` work on them — but you **must
add the `|global` modifier**, because they mount inside Svelte Flow's own structure, not directly in your
component's block:

```svelte
<div transition:fade|global>…</div>
```

## Server-side rendering (SSR / SSG)

Svelte Flow normally measures nodes and handles in the browser. On the server those measurements don't
exist, so you must provide them:

- **Node dimensions:** set `width`/`height` (static) or `initialWidth`/`initialHeight` (replaced after
  hydration) on each node — Svelte Flow can't measure DOM on the server.
- **Handle positions:** set the node's `handles` array explicitly (`type`, `position`, `x`, `y`).
- **Container size + fitView:** pass `width` and `height` to `<SvelteFlow>` so `fitView` has dimensions.

```svelte
<SvelteFlow {nodes} {edges} width={1000} height={500} fitView>
  <Background />
</SvelteFlow>
```

Render to a static HTML string with Svelte's server renderer:

```js
import { render } from 'svelte/server';
import Flow from './Flow.svelte';
const { body } = render(Flow, { props: { nodes, edges, width, height } });
```

The colour mode needs nothing on the server: it is resolved in CSS. For client-side image export instead, see the download-image example (uses `html-to-image`, pinned to `1.11.11`).
