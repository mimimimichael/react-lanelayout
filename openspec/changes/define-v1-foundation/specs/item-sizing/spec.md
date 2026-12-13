# Spec Delta

## Purpose

Defines how the size of every item is derived from data known up front, so the layout can be computed without measuring the DOM.

## ADDED Requirements

### Requirement: Ratio-based item size
Each item SHALL declare an aspect ratio (width divided by height). In vertical lanes the item's width SHALL equal the lane width and its height SHALL be derived from the ratio; in horizontal lanes the item's height SHALL equal the lane height and its width SHALL be derived from the ratio.

#### Scenario: Vertical lane, ratio only
- **GIVEN** vertical lanes that are 300px wide
- **WHEN** an item with aspect ratio 3/2 is laid out
- **THEN** the item is 300px wide and 200px tall

#### Scenario: Horizontal lane, ratio only
- **GIVEN** horizontal lanes that are 200px tall
- **WHEN** an item with aspect ratio 3/2 is laid out
- **THEN** the item is 200px tall and 300px wide

### Requirement: Fixed extent
An item MAY declare a fixed extent in pixels that is added along the lane's main axis after the ratio-derived part. The fixed extent SHALL NOT scale with the lane size. It covers non-scaling content such as a caption, price or button.

#### Scenario: Vertical product tile with caption
- **GIVEN** vertical lanes that are 300px wide
- **WHEN** an item with aspect ratio 1 and fixed extent 72 is laid out
- **THEN** the item is 300px wide and 372px tall

#### Scenario: Lane width changes
- **GIVEN** the same item in lanes that grow from 300px to 400px wide
- **WHEN** the layout is recomputed
- **THEN** the item is 472px tall and the fixed part is still 72px

#### Scenario: Horizontal lane with fixed extent
- **GIVEN** horizontal lanes that are 200px tall
- **WHEN** an item with aspect ratio 1 and fixed extent 40 is laid out
- **THEN** the item is 200px tall and 240px wide

### Requirement: Invalid sizing input
An aspect ratio that is not a finite number greater than zero, or a fixed extent that is not a finite number of zero or more, SHALL NOT crash the layout or produce NaN or infinite positions. In development builds a warning naming the offending item SHALL be emitted.

#### Scenario: Zero, negative or non-numeric ratio
- **WHEN** an item has aspect ratio 0, -1, NaN or Infinity
- **THEN** the layout completes, all positions are finite, and a development warning identifies the item

#### Scenario: Negative fixed extent
- **WHEN** an item has fixed extent -10
- **THEN** the layout completes with finite positions and a development warning identifies the item

### Requirement: Pixel-stable sizes
Item sizes and positions SHALL be computed so that rounding errors do not accumulate along a lane; gaps between neighboring items in a lane SHALL equal the configured gap within one device pixel.

#### Scenario: Long lane
- **WHEN** 10,000 items with fractional sizes are placed in one lane
- **THEN** every gap between neighbors equals the configured gap within one device pixel
