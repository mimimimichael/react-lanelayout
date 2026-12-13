# Spec Delta

## Purpose

Defines the accessibility guarantees of the layout, so it can be used on public websites and not only on unattended screens.

## ADDED Requirements

### Requirement: Pause mechanism for motion
Any drift that lasts longer than five seconds SHALL be pausable by the user (WCAG 2.2.2). A ready-made, optional pause control SHALL be provided, and the pause state SHALL be available to custom controls.

#### Scenario: User pauses drift
- **WHEN** the user activates the pause control
- **THEN** drift stops and stays stopped until the user resumes it, regardless of the idle delay

### Requirement: Keyboard access
Items SHALL be reachable with the keyboard in item order. Moving focus to an item SHALL pause drift and bring the item into view.

#### Scenario: Tabbing through items
- **WHEN** the user presses Tab repeatedly inside the layout
- **THEN** focus moves through items in item order and each focused item is scrolled into view

### Requirement: Reading order
The document order of items SHALL follow item order, not visual lane order.

#### Scenario: Screen reader reading order
- **WHEN** a screen reader reads the layout
- **THEN** items are announced in item order

### Requirement: Feed semantics
The layout SHALL expose feed semantics for infinite content, and SHALL indicate to assistive technology when more items are loading.

#### Scenario: Loading more items
- **WHEN** a request for more items is pending
- **THEN** the layout is marked busy for assistive technology until the items arrive

### Requirement: Repeated items are hidden from assistive technology
Repetitions created by looping SHALL be hidden from assistive technology, so the same item is not announced as new content.

#### Scenario: Looped repetition
- **WHEN** item 1 is shown again after item 500 by looping
- **THEN** the repetition is not exposed to assistive technology

### Requirement: Automated accessibility checks
The demo pages SHALL pass automated accessibility checks with no violations in real browsers.

#### Scenario: Accessibility test run
- **WHEN** the automated checks run against every demo page
- **THEN** they report zero violations
