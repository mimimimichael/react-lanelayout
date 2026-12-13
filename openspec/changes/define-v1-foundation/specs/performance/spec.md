# Spec Delta

## Purpose

Defines measurable performance budgets for laneflow and the reference conditions under which they are verified, so performance is a tested contract rather than a goal.

## ADDED Requirements

### Requirement: Reference conditions
All performance budgets SHALL be verified in Chromium with 4x CPU throttling, which approximates a budget Android phone and a Raspberry Pi 5 class signage player. Before each release the drift and scroll budgets SHALL additionally be checked once on a physical Raspberry Pi 5.

#### Scenario: Automated measurement
- **WHEN** the performance suite runs in continuous integration
- **THEN** it runs in Chromium with 4x CPU throttling and fails the build if any budget is exceeded

### Requirement: Smooth motion
Drift and user scrolling SHALL render at the display's refresh rate without long tasks (tasks over 50ms) on the main thread.

#### Scenario: Five drifting lanes
- **GIVEN** 5 lanes drifting with 10,000 loaded items under reference conditions
- **WHEN** drift runs for 30 seconds
- **THEN** no frame is dropped and no long task is recorded

### Requirement: Per-frame cost independent of item count
The main-thread work per frame during drift and scroll SHALL NOT grow with the total number of items.

#### Scenario: 1,000 versus 100,000 items
- **WHEN** the same drift scenario runs with 1,000 and with 100,000 items
- **THEN** the median per-frame scripting time differs by less than 10%

### Requirement: Initial layout time
Computing and rendering the first screen SHALL take less than 4ms of layout work under reference conditions, independent of the total number of items.

#### Scenario: First screen of a 100,000 item flow
- **WHEN** a flow with 100,000 items mounts
- **THEN** the layout work for the first screen is under 4ms

### Requirement: Appending items
Appending 1,000 items SHALL take less than 8ms of layout work and SHALL NOT drop a frame during drift or scroll.

#### Scenario: Next page arrives while drifting
- **GIVEN** a drifting flow
- **WHEN** 1,000 items are appended
- **THEN** layout work is under 8ms and no frame is dropped

### Requirement: Bundle size
The framework-agnostic core and runtime together SHALL be at most 6 kB minified and gzipped; each framework binding SHALL be at most 1.5 kB. Packages SHALL have no runtime dependencies.

#### Scenario: Size check
- **WHEN** the packages are built in continuous integration
- **THEN** the build fails if a size budget is exceeded or a runtime dependency is declared

### Requirement: Flat memory over time
A looping, drifting flow SHALL NOT grow its memory use over time.

#### Scenario: Soak test
- **GIVEN** a looping flow drifting at 60 px/s
- **WHEN** it runs for an accelerated equivalent of 7 days
- **THEN** heap size after garbage collection does not grow beyond normal fluctuation
