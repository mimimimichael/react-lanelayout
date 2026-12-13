# Spec Delta

## Purpose

Defines how the layout keeps rendering cost independent of the total number of items.

## ADDED Requirements

### Requirement: Render only near the viewport
Only items that intersect the viewport, extended by a configurable overscan distance, SHALL be rendered. Visibility SHALL be determined per lane, using each lane's own position.

#### Scenario: Large list
- **GIVEN** 100,000 items
- **WHEN** the layout is scrolled to the middle
- **THEN** the number of rendered items is bounded by what fits into the viewport plus overscan

#### Scenario: Lanes drifted apart
- **GIVEN** lanes drifting in opposite directions
- **WHEN** a lane's items move out of the viewport
- **THEN** those items are unmounted while items of other lanes at the same main-axis position stay mounted if they are visible

### Requirement: Cost independent of list length
Scrolling and drifting SHALL NOT recompute the layout of all items; per-frame work SHALL depend on the number of visible items, not on the total number of items.

#### Scenario: Scrolling a long list
- **GIVEN** 100,000 items
- **WHEN** the user scrolls continuously
- **THEN** per-frame layout work is the same as with 1,000 items

### Requirement: Focused item stays mounted
An item that contains keyboard focus SHALL stay rendered even when it leaves the viewport.

#### Scenario: Focus scrolls out of view
- **WHEN** the focused item scrolls out of the viewport
- **THEN** it stays in the DOM and keeps focus
