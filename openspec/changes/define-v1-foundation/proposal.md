# Proposal

## Why

react-lanelayout v0.1.8 (2018) proved the idea of ratio-based lanes but never gained adoption: it crashes on common inputs, re-lays out every item on every scroll event, hijacks the mouse wheel, is untested, React-only and built on dead tooling. The v1 rewrite targets a concrete use case, interactive storefronts and unattended screens where products scroll and drift endlessly, and must be good enough to be a flagship open-source library.

## What Changes

- **BREAKING**: Full rewrite. No API compatibility with v0.x is kept; only the core principle (items with known aspect ratios distributed into lanes) survives.
- Item size is computed up front from an aspect ratio plus an optional `extra` size in pixels (e.g. a caption or price block), so layout never needs DOM measurement.
- Lanes run vertically or horizontally; the lane count is responsive to the container size.
- New concept **drift**: autonomous per-lane motion with its own speed and direction (lanes may run against each other), strictly separated from **user scroll**, which always moves all lanes together, 1:1 under the pointer.
- Seamless looping: when looping is enabled and the item source is exhausted, the item sequence repeats without a visible seam, in both directions.
- Server rendering with an exact CSS-only layout for the first items (SEO and instant first paint), and no layout shift on hydration.
- Virtualization per lane and infinite loading that fires exactly once per reached end.
- Scrolling inside the flow's own element or with the page (vertical only).
- Impression events, scroll-to-item and a debug overlay.
- Accessibility is a requirement, not an add-on: pausing (WCAG 2.2.2), reduced motion, keyboard focus, feed semantics.
- Layered architecture: a framework-agnostic core and DOM runtime with thin framework bindings. v1 ships a React binding; bindings for other common frameworks MUST be possible without changes to the core.
- Removed: unconditional wheel hijacking (v0 `preventDefault`ed every wheel event), progress-ratio scroll restore, the CRA/Babel 6/Enzyme toolchain and the committed `docs/` build output.

The project is renamed to **laneflow** (see design D7). The mental model and vocabulary are fixed in design D8.

## Capabilities

### New Capabilities
- `item-sizing`: how an item's size is derived from its aspect ratio, optional extra size and the lane size, including invalid input.
- `lane-layout`: lane direction, responsive lane count, gaps and the placement of items into lanes.
- `drift`: autonomous per-lane motion, its interaction with user input, and reduced-motion behavior.
- `user-scroll`: shared, native user scrolling across all lanes, inside the flow's own element or with the page.
- `looping`: seamless repetition of the item sequence when looping is enabled.
- `virtualization`: rendering only items near the viewport, per lane.
- `infinite-loading`: requesting more items when an end is approached.
- `accessibility`: pause control, keyboard and focus handling, and assistive-technology semantics.
- `server-rendering`: first items in server HTML with an exact, CSS-only layout and shift-free hydration.
- `performance`: measurable budgets for motion, layout, bundle size and memory, with reference conditions.
- `impressions`: reporting which items were actually seen, for storefront analytics.
- `programmatic-scroll`: moving the flow to an item by key or index.
- `debug-overlay`: a visual overlay of lanes, viewport and overscan for development and support.
- `framework-bindings`: the layering contract that lets thin bindings for common frameworks exist on top of a framework-agnostic core.

### Modified Capabilities
- None (no existing specs).

## Impact

- Replaces all code in `src/`, the build, the test setup and the demo site.
- New published packages under the name laneflow; the npm scope is still open.
- Zero runtime dependencies is the target.
