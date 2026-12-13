# Design

## Context

The v0.1.8 audit (crashes with fewer items than lanes, layout and DOM mutation inside `render()`, O(n) relayout per scroll event, duplicate `onEnd` calls, unconditional wheel hijacking, no tests) is the starting point. This change records the product decisions made so far together with the maintainer; implementation-level choices (tooling, build, test stack, API names) are decided in later changes.

## Goals / Non-Goals

**Goals:**
- A layout model that is fully computable from data known up front.
- Endless, smooth motion for storefronts and unattended screens, without giving up native user scrolling.
- Accessibility good enough for public websites.
- An architecture that lets the project reach non-React stacks (shop themes, signage players, other frameworks).

**Non-Goals:**
- Small catalogs (fewer items than fit on screen) are not an optimization target. They MUST work without errors, but visible duplicates in loop mode are accepted.
- Items whose size is only known after rendering (DOM measurement) are not supported by default.
- Items spanning several lanes and animated reordering are out of scope for v1.0.

## Decisions

### D1: Size = aspect ratio + extra
Every item size is computed from its aspect ratio plus an optional `extra` size in pixels along the main axis. Ratio alone (v0 behavior) scales captions and price blocks with the lane size, which looks wrong on wide screens. Measuring the DOM was rejected: it makes virtualization expensive, causes layout shift, and makes scroll positions unstable.

### D2: Drift and user scroll are separate concepts
The position of lane *i* is `drift(i, t) + scroll`. Drift is autonomous and per lane (speed and direction, including opposite directions and parallax-like factors). User scroll is shared by all lanes and stays native. User input pauses drift; drift eases back in after an idle delay.

Alternatives considered:
- Disable user interaction while lanes run in opposite directions: rejected, users expect to be able to intervene.
- Map one user gesture to per-lane factors (dragging moves opposite lanes the other way): rejected, it breaks direct manipulation and feels unfamiliar.

### D3: Seamless looping over an infinite item sequence
Looping treats the items as an infinite sequence (1..n repeated) and keeps applying the normal placement rule, so no seam is visible. Infinite loading takes precedence; looping starts when the source is exhausted. Lanes drifting backward need content before the start, so looping works in both directions.

Alternatives considered: jump or fade back to the start, or stop at the end. Both look broken on an unattended screen.

### D4: Incremental, windowed layout engine
Because a looping screen may run for days, the engine cannot lay out "from item 0" on every change, and absolute coordinates cannot grow without bound (browsers cap element size and scroll offset). The engine computes layout incrementally around the viewport and periodically rebases its coordinate space invisibly (only while no user gesture is in progress). Per-frame cost depends on visible items, not on total items.

### D5: Three layers
1. **Core**: pure layout math, no DOM, no framework.
2. **DOM runtime**: scrolling, drift animation, resize, virtualization, focus and accessibility, framework-free.
3. **Bindings**: thin adapters on the public runtime API. v1 ships React; a Web Component is the intended first follow-up because it reaches non-framework environments such as shop themes.

Alternative considered: React-only, as in v0. Faster to ship but excludes most storefront and signage stacks, and the engine has no inherent dependency on React.

### D6: Accessibility is part of the contract
Drift is pausable (WCAG 2.2.2), off under reduced motion by default, paused by hover, focus and touch. DOM order follows item order; feed semantics with a busy state cover infinite loading; loop repetitions are hidden from assistive technology. A focused item is never virtualized away.

### D7: Name is laneflow
The project is renamed from react-lanelayout to **laneflow**. "Lanes" matches the term the CSS Working Group chose for native masonry (`display: grid-lanes`), and "flow" expresses endless motion, which is the project's differentiator now that static masonry is becoming a browser feature. The `react-` prefix is dropped because the project is no longer React-only (D5). The Web Component tag is `<lane-flow>`.

Alternatives considered: `michaels-masonry` (crowded term on npm, personal name reads as a hobby project), `driftlanes` and `driftgrid` (suggest constant motion, awkward with a `drift` option), `lanelayout` (continuity, but reads as a static layout).

The npm scope (personal scope vs a project scope) is not decided yet.

### D8: Mental model and vocabulary
Mental model: *a flow is an endless stream of items sorted into lanes. Lanes move on their own through drift, and together through scroll when a person interacts. Only what is in the viewport is rendered.*

Vocabulary, taken from CSS wherever a term exists so the library feels familiar to anyone who knows `grid-lanes`:

| Term | Meaning | Origin |
| --- | --- | --- |
| `lanes` | lane count or lane breakpoints | CSS grid-lanes |
| `gap` | spacing between lanes and items | CSS `gap` |
| `direction: 'vertical' \| 'horizontal'` | lane direction | own term; clearer than CSS block/inline |
| `aspectRatio` | width divided by height of an item | CSS `aspect-ratio` |
| `extra` | fixed pixels added along the lane that do not scale (caption, price) | own term |
| `drift` | autonomous per-lane motion | own term |
| `loop` | seamless repetition | own term |
| `onEndReached` / `exhausted` | request more items / source is empty | established (React Native, TanStack) |

`extra` was chosen over `extent` (jargon), `fixedSize` (suggests the whole item is fixed) and `fixedLength` (reads as one axis, while lanes run both ways). Exact API signatures are decided with the API shape.

### D9: Wheel redirection only where it cannot trap the user
A plain mouse wheel produces vertical deltas only, so a horizontal flow is not scrollable with it natively. v0 cancelled every wheel event, which broke trackpads, zoom and page scrolling. v1 offers `wheel: 'auto' | 'native' | 'horizontal'`, default `auto`: redirect only pure vertical deltas without a zoom modifier, and only when no ancestor can scroll vertically. This covers fullscreen screens and kiosks while an embedded horizontal row in a scrolling shop page never traps the page scroll, which matters doubly with looping because the row has no end.

Alternatives considered: always redirect (v0, traps users), off by default with opt-in (fullscreen horizontal flows unusable with a mouse out of the box).

### D10: Own element by default, page scrolling for vertical flows
The flow scrolls inside its own element by default (`scroller: 'self'`). Drift, looping in both directions, coordinate rebasing and scroll anchoring are simplest on an element the library owns.

Benchmark: Pinterest's open-source Masonry (gestalt) attaches to the window in most cases, but it measures items in the DOM and supports neither horizontal lanes, drift nor looping. Pinterest is the bar for quality, not for this architecture.

Page scrolling (`scroller: 'window'`) is also part of v1, after the maintainer challenged the first decision to defer it: the page is just another scrollable element, and the scroll source is an internal interface anyway. Rebasing and anchoring work on the page when the browser's own anchoring is disabled for the flow (`overflow-anchor: none`). Two limits remain and are documented: `window` supports vertical lanes only, and user-scroll looping runs forward only because the page header sits above the flow. Drift loops in both directions in both modes. Benefit: native mobile behavior (collapsing address bar, status-bar tap to top) for storefront pages.

Cost: every scroll-related scenario is tested in both modes.

### D11: Exact server rendering through per-lane-count placement
Storefronts need products in the HTML and an instant first screen. The server does not know the container size, but it knows the breakpoints. Because sizes are aspect ratio plus `extra`, every position within a lane is `laneSize * a + b` for constants `a`, `b`. The server renders the first N items once per lane count and positions them with container queries and `calc()`, so the browser picks the right layout without JavaScript and the runtime hydrates without a shift.

This requires lane assignment to depend only on the lane count: lane ends are compared at a reference lane size per lane count (e.g. the lane size at the lower bound of its breakpoint range) instead of the actual size. Consequence, accepted: within a breakpoint, items scale but never hop lanes on resize (calmer resizing), at the cost of slightly less balanced lane ends than re-placing at every width.

Alternatives considered: no SSR (blank first paint, poor SEO, v0 behavior); guessing the size from a hint (visible jump when wrong).

### D12: Items via accessor functions
Items are passed as the application's own objects; laneflow reads what it needs through accessors (`getKey`, `getAspectRatio`, `getExtra`). This avoids mapping every list (and every loaded page) into wrapper objects, keeps the application's type flowing into the render callback, and matches current practice (TanStack Virtual, react-virtuoso). Accessors are called at most once per item and cached by key, so a stable item costs nothing on later frames.

Alternative considered: v0-style wrapper objects (`{ key, ratio, itemProps }`): more explicit, but an O(n) mapping step on every change and a worse type story.

Draft shape (names follow D8; final signatures are fixed during implementation):

```tsx
<LaneFlow
  items={products}
  getKey={(p) => p.id}
  getAspectRatio={(p) => p.image.width / p.image.height}
  getExtra={() => 72}
  lanes={{ 0: 1, 480: 2, 720: 3, 1200: 5 }}
  gap={16}
  direction="vertical"
  drift={{ speed: 30, lanes: [1, -1, 1] }}
  loop
  onEndReached={loadMore}
  exhausted={!hasMore}
>
  {(product, { width, height }) => <ProductTile product={product} />}
</LaneFlow>
```

The vanilla runtime takes the same options plus a `render` function (`createLaneFlow(element, options)`); the core exposes the pure layout computation.

### D13: Performance budgets are enforced in CI
Performance is the top quality goal, so budgets are part of the spec (see `performance`) and enforced by the build instead of being aspirations. There is no specific target device; the reference is Chromium with 4x CPU throttling (approximating a budget Android phone and a Raspberry Pi 5 class signage player), plus a manual check on a physical Raspberry Pi 5 before each release.

### D14: Tooling, tests and docs
- **Repository**: pnpm workspace monorepo with `packages/core` (core + DOM runtime) and `packages/react`, later further bindings; `docs/` and `examples/` alongside.
- **Language and build**: TypeScript (strict), built with tsdown, ESM only. Biome for lint and format. Changesets for versioning and changelogs; releases from GitHub Actions with npm provenance. publint and arethetypeswrong guard package correctness.
- **Tests**: every spec scenario maps to at least one test.
  - Core: Vitest plus property-based tests with fast-check (thousands of generated item lists, ratios and breakpoints checked against invariants such as no overlap, exact gaps and determinism).
  - Runtime and bindings: Vitest browser mode in real Chromium, Firefox and WebKit; no jsdom.
  - End to end and accessibility: Playwright against the docs examples, with axe and keyboard tests.
  - Performance: Playwright with CPU throttling, and size-limit (see D13).
- **Docs**: Astro Starlight (framework-neutral, fits several bindings) with live examples, deployed to GitHub Pages. Examples are real use cases: storefront category page, fullscreen signage with opposite lanes, photo stream, infinite loading against a real API, SSR demo.
- **React**: 18 and 19 are supported; many storefronts still run React 18 and supporting it costs little.

Alternatives considered: dual ESM/CJS output (unnecessary for current runtimes and bundlers), jsdom-based tests (cannot verify layout, scrolling or motion), a React-specific docs framework (conflicts with D5).

### D15: Browser support is Baseline widely available
laneflow supports features that are Baseline "widely available" (stable in Chrome, Edge, Firefox and Safari for at least 30 months), which roughly means Safari/iOS 16.4 and later and includes container queries needed for server rendering (D11). Chromium-based TV and signage browsers are covered unless very old.

### D16: Additional v1 features and roadmap
v1 additionally ships impression events (storefront analytics), scroll-to-item and a debug overlay (see their specs). All three are low effort and either differentiate laneflow for commerce or are needed anyway (scroll-to for accessibility).

Evaluated and deferred, architecture kept open for them:
- v1.x: predictive image preloading in drift direction (drift is deterministic); synchronized multi-screen video walls (drift as a pure function of a shared clock; v1 keeps drift time-based and injectable); mouse drag to scroll for kiosks; enter and relayout animations.
- v2: items spanning several lanes (conflicts with exact CSS-only SSR, D11); groups and section headers.

## Risks / Trade-offs

- [Seamless looping plus coordinate rebasing is the hardest part of the engine] → Built and tested in the core first with property-based tests; long-running soak test in a real browser.
- [Rebasing the scroll position can interrupt native momentum on some platforms] → Rebase only while drift is running or no gesture is active; keep a large enough buffer that user sessions never hit it.
- [Per-lane offsets make "shortest lane" placement less meaningful when lanes drift apart] → Accepted; placement stays deterministic and stable, which matters more than visual balance while lanes move.
- [CPU throttling in CI is noisy] → Budgets are checked on medians over repeated runs; ratios (1,000 vs 100,000 items) are preferred over absolute timings where possible.
- [Three layers cost more design effort up front] → Bindings stay thin by contract; the React binding is the first proof.

## Pending Decisions

These are still under discussion with the maintainer and will be recorded as their own decisions:
- npm scope and package layout.
- Further feature wishes from the maintainer, each evaluated for complexity.
