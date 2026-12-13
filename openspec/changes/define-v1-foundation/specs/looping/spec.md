# Spec Delta

## Purpose

Defines seamless looping, which lets a finite item sequence fill an endless screen or storefront.

## ADDED Requirements

### Requirement: Seamless repetition
When looping is enabled and no further items can be loaded, the item sequence SHALL repeat endlessly (1..n, 1..n, ...). Repeated items SHALL be placed with the same placement rule as all other items, so no seam, gap or jump is visible.

#### Scenario: End of a 500-item catalog
- **GIVEN** looping is enabled and the source has no more than 500 items
- **WHEN** the user or drift moves past item 500
- **THEN** item 1 follows in the next shortest lane and the layout continues without a visible seam

### Requirement: Looping in both directions
Looping SHALL work toward the start as well as toward the end, so lanes drifting backward and users scrolling backward never run out of content. With page scrolling, user scrolling SHALL loop forward only.

#### Scenario: Page scrolling limits user loop to forward
- **GIVEN** scroll source `window` and looping enabled
- **WHEN** the user scrolls to the top of the page
- **THEN** the page stops at its top, while lanes drifting backward still loop

#### Scenario: Lane drifting backward
- **GIVEN** looping is enabled and a lane drifts backward
- **WHEN** the lane passes the start of the sequence
- **THEN** the lane continues with items from the end of the sequence

### Requirement: Loading before looping
When both infinite loading and looping are enabled, the sequence SHALL only start repeating after the source reports that no more items are available.

#### Scenario: Source still has pages
- **GIVEN** looping and infinite loading are enabled
- **WHEN** the end of the loaded items is approached and the source still has pages
- **THEN** more items are requested instead of repeating

### Requirement: Unbounded running time
A looping layout SHALL run indefinitely without degrading: positions SHALL stay precise and SHALL NOT exceed browser limits for element size or scroll offset, however long it runs.

#### Scenario: Screen running for a week
- **GIVEN** a looping layout drifting at 60 px/s
- **WHEN** it runs continuously for 7 days
- **THEN** motion stays smooth, positions stay finite and precise, and memory use stays flat

### Requirement: Distinct identity of repeated items
Each repetition of an item SHALL have its own stable identity for rendering, so the same item can appear more than once at the same time.

#### Scenario: Same item visible twice
- **WHEN** item 7 and its repetition are visible at the same time
- **THEN** both are rendered as separate elements without identity conflicts
