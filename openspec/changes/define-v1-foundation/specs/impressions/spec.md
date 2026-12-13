# Spec Delta

## Purpose

Lets applications measure which items were actually seen, for example for storefront analytics, without building their own visibility tracking.

## ADDED Requirements

### Requirement: Impression events
The flow SHALL report an impression when an item has been visible for at least a configurable minimum time with at least a configurable visible share (defaults: 1 second, 50 percent).

#### Scenario: Product seen long enough
- **GIVEN** defaults of 1 second and 50 percent
- **WHEN** a product is at least half visible for 1.2 seconds
- **THEN** exactly one impression is reported for it

#### Scenario: Product only flashes by
- **WHEN** a product is visible for 0.4 seconds while scrolling fast
- **THEN** no impression is reported

### Requirement: One impression per appearance
An item SHALL produce at most one impression per continuous visible period; it MAY produce another impression after it left the viewport and became visible again. Each report SHALL state the item, whether it was a loop repetition, and the visible duration.

#### Scenario: Item stays visible
- **WHEN** an item stays visible for 10 seconds
- **THEN** one impression is reported, not ten

#### Scenario: Item seen again after looping
- **WHEN** an item becomes visible again through a loop repetition
- **THEN** a new impression is reported and marked as a repetition

### Requirement: Impressions only while the page is visible
No impression SHALL be counted while the document is hidden (background tab, screen off).

#### Scenario: Background tab
- **WHEN** the tab is in the background while a drifting flow runs
- **THEN** no impressions are reported for that time
