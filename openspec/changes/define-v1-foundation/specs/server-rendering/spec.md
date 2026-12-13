# Spec Delta

## Purpose

Defines how a flow renders on the server so that the first screen of items is in the HTML, correctly laid out before any JavaScript runs.

## ADDED Requirements

### Requirement: First items in server HTML
When rendered on the server, the flow SHALL include the first items (a configurable count) in the HTML, in item order, with their full content.

#### Scenario: Crawler without JavaScript
- **WHEN** a client without JavaScript requests a page containing a flow
- **THEN** the HTML contains the first items with their content and links

### Requirement: Exact layout without JavaScript
Server-rendered items SHALL be positioned for every configured lane count using CSS alone, so the browser shows the correct layout for the actual container size before scripts run.

#### Scenario: Unknown container size on the server
- **GIVEN** breakpoints for 2, 3 and 4 lanes
- **WHEN** the server HTML is shown in a container that fits 3 lanes, with JavaScript disabled
- **THEN** items appear in the 3-lane layout at the same positions the client runtime would compute

### Requirement: Hydration without layout shift
When the client runtime takes over server-rendered items, no item SHALL change position or size.

#### Scenario: Hydration
- **WHEN** the runtime hydrates a server-rendered flow
- **THEN** every server-rendered item keeps its position and size within one device pixel

### Requirement: Server rendering without motion
Server-rendered output SHALL be static; drift, looping and loading SHALL start only once the client runtime is active.

#### Scenario: Drift configured
- **GIVEN** a flow with drift enabled
- **WHEN** the page is shown before scripts run
- **THEN** no lane moves
