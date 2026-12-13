# Spec Delta

## Purpose

Defines drift: autonomous motion of lanes that runs without user input, typically on unattended screens and storefronts.

## ADDED Requirements

### Requirement: Per-lane drift
When drift is enabled, each lane SHALL move along its main axis at its own configurable speed and direction. A lane MAY drift against the direction of other lanes or not drift at all.

#### Scenario: Opposite lanes
- **GIVEN** 3 vertical lanes with drift speeds +30, -30 and +30 px/s
- **WHEN** one second passes without user input
- **THEN** lanes 0 and 2 have moved 30px forward and lane 1 has moved 30px backward

### Requirement: User input pauses drift
Any user interaction with the layout (pointer down, touch, wheel, keyboard scrolling, hover where hover exists, focus inside the layout) SHALL pause drift immediately.

#### Scenario: Touch during drift
- **WHEN** the user touches a drifting lane
- **THEN** all lanes stop drifting within one frame and the content stays where it was

### Requirement: Drift resumes after idle
After user interaction ends, drift SHALL resume once a configurable idle delay has passed, easing from rest to its speed instead of jumping.

#### Scenario: Resume after idle delay
- **GIVEN** an idle delay of 5 seconds
- **WHEN** the user stops interacting and 5 seconds pass with no further input
- **THEN** drift accelerates smoothly back to its configured speeds

### Requirement: Programmatic pause
Drift SHALL be pausable and resumable through the public API, independently of user interaction.

#### Scenario: Paused by the host app
- **WHEN** the host application pauses drift
- **THEN** drift stays paused even after the idle delay passes, until the application resumes it

### Requirement: Reduced motion
When the user's system requests reduced motion, drift SHALL be off by default; the host application MAY opt back in explicitly.

#### Scenario: Reduced motion preference
- **GIVEN** the operating system's reduced-motion setting is on
- **WHEN** a layout with drift enabled mounts
- **THEN** no lane drifts unless the application explicitly overrides the preference
