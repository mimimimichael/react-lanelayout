# Spec Delta

## Purpose

Defines how lanes are formed from the container size and how items are distributed into them.

## ADDED Requirements

### Requirement: Lane direction
Lanes SHALL run either vertically (columns, main axis is vertical) or horizontally (rows, main axis is horizontal). Switching direction at runtime SHALL re-lay out all items without remounting the component.

#### Scenario: Switch from vertical to horizontal
- **WHEN** the direction changes from vertical to horizontal
- **THEN** items are re-laid out in horizontal lanes and the first visible item before the switch stays visible

### Requirement: Responsive lane count
The number of lanes SHALL be derived from the container's cross-axis size (width for vertical lanes, height for horizontal lanes) and SHALL update when the container is resized.

#### Scenario: Container grows past a breakpoint
- **GIVEN** a configuration of 2 lanes from 480px and 3 lanes from 720px
- **WHEN** the container grows from 600px to 800px
- **THEN** the layout switches from 2 to 3 lanes

#### Scenario: No breakpoint matches
- **GIVEN** a configuration whose smallest breakpoint is 480px
- **WHEN** the container is 300px wide
- **THEN** the layout uses 1 lane and does not crash

### Requirement: Gaps
A gap SHALL separate neighboring lanes and neighboring items within a lane. An outer gap around the content SHALL be configurable independently.

#### Scenario: Gap between items
- **GIVEN** a gap of 16px
- **WHEN** two items are placed in the same lane
- **THEN** exactly 16px separate them

### Requirement: Shortest-lane placement
Each next item SHALL be placed into the lane whose end is closest to the start, ties broken by the lowest lane index. Lane ends SHALL be compared at a reference lane size that depends only on the lane count, so placement is deterministic for a given lane count and independent of the exact container size.

#### Scenario: Even distribution
- **GIVEN** 3 lanes and items of equal size
- **WHEN** 6 items are placed
- **THEN** each lane holds 2 items in the order lane 0, 1, 2, 0, 1, 2

#### Scenario: Determinism
- **WHEN** the same items are laid out twice with the same lane count
- **THEN** every item lands in the same lane both times

### Requirement: Stable lanes while resizing
Resizing the container without changing the lane count SHALL NOT move any item to another lane; items SHALL only scale.

#### Scenario: Resize within a breakpoint
- **GIVEN** 3 lanes from 720px to 959px
- **WHEN** the container is resized from 730px to 950px
- **THEN** every item stays in its lane and only sizes and positions scale

#### Scenario: Resize across a breakpoint
- **WHEN** the container is resized from 3 to 4 lanes
- **THEN** items are redistributed using the 4-lane placement

### Requirement: Fewer items than lanes
The layout SHALL handle any number of items from zero upward, including fewer items than lanes.

#### Scenario: Two items, five lanes
- **WHEN** 2 items are laid out in 5 lanes
- **THEN** lanes 0 and 1 hold one item each, lanes 2 to 4 stay empty, and nothing crashes

#### Scenario: Empty item list
- **WHEN** the item list is empty
- **THEN** the container renders with no items and no errors

### Requirement: Stable layout when items are appended
Appending items to the end of the sequence SHALL NOT move items that were already placed.

#### Scenario: Next page loaded
- **WHEN** 50 items are appended to 100 placed items
- **THEN** the positions of the first 100 items are unchanged
