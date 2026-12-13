# Spec Delta

## Purpose

Lets applications move the flow to a specific item, for deep links, keyboard support and "back to product" navigation.

## ADDED Requirements

### Requirement: Scroll to an item
The flow SHALL provide an operation that brings an item, identified by key or index, into view, with a choice of alignment (start, center, end, nearest) and of instant or smooth motion.

#### Scenario: Scroll to a loaded item
- **WHEN** the application scrolls to the item with key "sku-123", aligned to start
- **THEN** that item is at the start of the viewport after the motion ends

#### Scenario: Smooth motion with reduced motion preference
- **GIVEN** the user's system requests reduced motion
- **WHEN** a smooth scroll to an item is requested
- **THEN** the flow jumps instantly instead

### Requirement: Unknown or unloaded items
Scrolling to a key or index that is not loaded SHALL NOT throw; it SHALL report that the target was not found and leave the position unchanged.

#### Scenario: Index beyond loaded items
- **WHEN** the application scrolls to index 5,000 while 1,000 items are loaded
- **THEN** the position is unchanged and the operation reports not found

### Requirement: Scroll-to pauses drift
A programmatic scroll SHALL pause drift like user input does, with the same idle resume.

#### Scenario: Scroll to item while drifting
- **WHEN** the application scrolls to an item during drift
- **THEN** drift pauses, the item is shown, and drift resumes after the idle delay
