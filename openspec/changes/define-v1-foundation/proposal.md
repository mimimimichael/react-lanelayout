# Proposal

## Why

react-lanelayout v0.1.8 (2018) proved the idea of ratio-based lanes but never gained adoption: it crashes on common inputs, re-lays out every item on every scroll event, hijacks the mouse wheel, is untested, React-only and built on dead tooling. The v1 rewrite targets a concrete use case, interactive storefronts and unattended screens where products scroll and drift endlessly, and must be good enough to be a flagship open-source library.

## What Changes

- **BREAKING**: Full rewrite. No API compatibility with v0.x is kept; only the core principle (items with known aspect ratios distributed into lanes) survives.
- Item size is computed up front from an aspect ratio plus an optional fixed extent (e.g. a caption or price block), so layout never needs DOM measurement.
- Lanes run vertically or horizontally; the lane count is responsive to the container size.
- New concept **drift**: autonomous per-lane motion with its own speed and direction (lanes may run against each other), strictly separated from **user scroll**, which always moves all lanes together, 1:1 under the pointer.
- Seamless looping: when looping is enabled and the item source is exhausted, the item sequence repeats without a visible seam, in both directions.
- Virtualization per lane and infinite loading that fires exactly once per reached end.
- Accessibility is a requirement, not an add-on: pausing (WCAG 2.2.2), reduced motion, keyboard focus, feed semantics.
- Layered architecture: a framework-agnostic core and DOM runtime with thin framework bindings. v1 ships a React binding; bindings for other common frameworks MUST be possible without changes to the core.
- Removed: unconditional wheel hijacking (v0 `preventDefault`ed every wheel event), progress-ratio scroll restore, the CRA/Babel 6/Enzyme toolchain and the committed `docs/` build output.

The project is renamed to **laneflow** (see design D7). Vocabulary (item, lane, extent, drift, loop) is a working set and will be fixed in a follow-up decision.

## Capabilities

### New Capabilities
- `item-sizing`: how an item's size is derived from its aspect ratio, optional fixed extent and the lane size, including invalid input.
- `lane-layout`: lane direction, responsive lane count, gaps and the placement of items into lanes.
- `drift`: autonomous per-lane motion, its interaction with user input, and reduced-motion behavior.
- `user-scroll`: shared, native user scrolling across all lanes.
- `looping`: seamless repetition of the item sequence when looping is enabled.
- `virtualization`: rendering only items near the viewport, per lane.
- `infinite-loading`: requesting more items when an end is approached.
- `accessibility`: pause control, keyboard and focus handling, and assistive-technology semantics.
- `framework-bindings`: the layering contract that lets thin bindings for common frameworks exist on top of a framework-agnostic core.

### Modified Capabilities
- None (no existing specs).

## Impact

- Replaces all code in `src/`, the build, the test setup and the demo site.
- New published packages under the name laneflow; the npm scope is still open.
- Zero runtime dependencies is the target.
