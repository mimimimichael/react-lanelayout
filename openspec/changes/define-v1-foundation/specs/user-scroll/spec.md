# Spec Delta

## Purpose

Defines how users scroll the layout: one shared scroll position for all lanes, with native platform behavior.

## ADDED Requirements

### Requirement: Shared scroll
User scrolling SHALL move all lanes together by the same amount along the main axis, regardless of their drift directions. The final position of each lane SHALL be its drift offset plus the shared scroll offset.

#### Scenario: Scroll while lanes have drifted apart
- **GIVEN** lanes that have drifted to different offsets
- **WHEN** the user scrolls 200px forward
- **THEN** every lane moves exactly 200px forward relative to where it was

### Requirement: Native scrolling behavior
User scrolling SHALL keep the platform's native behavior: momentum, touch, keyboard scrolling, scroll chaining and browser zoom SHALL NOT be broken. Wheel events SHALL NOT be blocked unconditionally.

#### Scenario: Trackpad sideways swipe in vertical mode
- **WHEN** the user swipes sideways on a trackpad over a vertical layout
- **THEN** the event is not cancelled and the page or a parent scroller may handle it

### Requirement: Scroll anchoring on relayout
When the layout changes (resize, lane count change, direction change), the item that was at the start of the viewport SHALL remain at the start of the viewport.

#### Scenario: Resize changes lane count
- **GIVEN** item #240 is the first visible item
- **WHEN** the container is resized and the lane count changes from 4 to 3
- **THEN** item #240 is still at the start of the viewport

### Requirement: Wheel handling in horizontal lanes
Wheel handling SHALL be configurable as `auto` (default), `native` or `horizontal`. In `auto` mode with horizontal lanes, a wheel event SHALL be redirected to horizontal scrolling only if it has a purely vertical delta, no zoom modifier (Ctrl/Cmd) is pressed, and no ancestor can scroll vertically. `native` SHALL never redirect; `horizontal` SHALL always redirect pure vertical deltas.

#### Scenario: Fullscreen horizontal flow with a mouse wheel
- **GIVEN** a horizontal flow filling a page that cannot scroll vertically, wheel mode `auto`
- **WHEN** the user turns a mouse wheel
- **THEN** the flow scrolls horizontally

#### Scenario: Horizontal flow embedded in a scrolling page
- **GIVEN** a horizontal flow inside a page that scrolls vertically, wheel mode `auto`
- **WHEN** the user turns a mouse wheel over the flow
- **THEN** the event is not redirected and the page scrolls vertically

#### Scenario: Trackpad sideways swipe
- **GIVEN** a horizontal flow, wheel mode `auto`
- **WHEN** the user swipes sideways on a trackpad
- **THEN** the event keeps its native behavior

#### Scenario: Zoom gesture
- **WHEN** the user turns the wheel while holding Ctrl or Cmd, in any wheel mode
- **THEN** the event is not redirected and browser zoom works

#### Scenario: Native mode
- **GIVEN** wheel mode `native`
- **WHEN** the user turns a mouse wheel over a horizontal flow
- **THEN** the event is never redirected

### Requirement: Scroll source
The flow SHALL scroll either inside its own element, which fills its nearest positioned ancestor (`self`, default), or with the page (`window`). With `window`, the flow SHALL be part of the page flow and grow with its content, and only vertical lanes SHALL be supported.

#### Scenario: Own element
- **GIVEN** scroll source `self` on a scrollable page
- **WHEN** the user scrolls inside the flow
- **THEN** only the flow's own element scrolls and the page scroll position is unchanged

#### Scenario: Page scrolling
- **GIVEN** scroll source `window` with a header above the flow
- **WHEN** the user scrolls the page
- **THEN** the header scrolls away and the flow's items scroll with the page

#### Scenario: Horizontal lanes with window scrolling
- **WHEN** scroll source `window` is combined with horizontal lanes
- **THEN** a development warning is emitted and the flow falls back to `self`

### Requirement: Page scroll anchoring
With scroll source `window`, relayouts of the flow SHALL keep the first visible item in place without fighting the browser's own scroll anchoring, and content changes above the flow SHALL NOT break virtualization.

#### Scenario: Banner above the flow grows
- **GIVEN** scroll source `window`
- **WHEN** a banner above the flow grows by 120px
- **THEN** the rendered items still match the viewport and no item jumps twice
