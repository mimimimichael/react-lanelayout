# Spec Delta

## Purpose

Defines how the layout asks the host application for more items as the user or drift approaches the end of the loaded items.

## ADDED Requirements

### Requirement: Request more items near the end
When the viewport comes within a configurable threshold of the end of the loaded items, the layout SHALL request more items from the host application.

#### Scenario: Approaching the end
- **GIVEN** a threshold of one viewport
- **WHEN** the end of the loaded items is less than one viewport away
- **THEN** a request for more items is made

### Requirement: Exactly one request per end
A request SHALL be made at most once per reached end; no further request SHALL be made until new items arrive or the host signals that loading failed.

#### Scenario: Scrolling back and forth near the end
- **WHEN** the user scrolls back and forth around the threshold while a request is pending
- **THEN** only one request is made

#### Scenario: Leaving the end
- **WHEN** the end leaves the viewport after a request
- **THEN** no additional request is made

### Requirement: Exhausted source
The host application SHALL be able to signal that no more items exist; after that no further requests SHALL be made, and looping takes over if enabled.

#### Scenario: Last page loaded
- **WHEN** the host signals that the source is exhausted
- **THEN** no more requests are made
