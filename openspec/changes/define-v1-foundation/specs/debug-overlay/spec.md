# Spec Delta

## Purpose

Provides a visual overlay that explains what the flow is doing, for development, documentation and support.

## ADDED Requirements

### Requirement: Debug overlay
When debugging is enabled, the flow SHALL show an overlay with lane boundaries, gaps, the viewport, the overscan area, and per-item index, lane and loop repetition.

#### Scenario: Debug enabled
- **WHEN** debugging is enabled
- **THEN** lane boundaries, viewport and overscan area are visible and each rendered item shows its index and lane

### Requirement: Debug overlay does not affect layout
Enabling the overlay SHALL NOT change any item position or size and SHALL NOT be exposed to assistive technology.

#### Scenario: Toggle debug
- **WHEN** debugging is toggled on and off
- **THEN** all item positions and sizes stay identical

### Requirement: Debug overlay excluded from production cost
Code for the overlay SHALL NOT count against the bundle size budgets when it is not imported.

#### Scenario: Production bundle without debug
- **WHEN** an application does not import the overlay
- **THEN** the overlay code is not part of its bundle
