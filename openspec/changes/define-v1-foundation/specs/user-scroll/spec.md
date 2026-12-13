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
