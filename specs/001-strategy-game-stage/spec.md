# Feature Specification: Strategy Game Stage

**Status**: Draft  
**Feature**: A single playable stage of a turn-based strategy game

## Overview

A player commands a small squad on a grid map, captures an objective, and defends it against an opposing squad. The stage introduces the basic loop of moving, attacking, and ending a turn.

## User Scenarios & Testing

### 1. Understand the battlefield (Priority: P1)

A player opens the stage and sees the map, their units, enemy units, terrain, the objective, and whose turn it is.

**Acceptance scenarios**

1. **Given** the stage has loaded, **when** the player views the battlefield, **then** friendly units, enemy units, impassable terrain, and the objective are visually distinguishable.
2. **Given** the stage has loaded, **when** the player reads the objective, **then** they can see how to win and lose.

### 2. Command a unit (Priority: P1)

During their turn, the player selects a friendly unit, moves it to an available tile, and can attack an enemy within range.

**Acceptance scenarios**

1. **Given** a friendly unit is selected, **when** it has movement remaining, **then** reachable unoccupied tiles are highlighted.
2. **Given** a reachable tile is selected, **when** the unit moves, **then** it appears on that tile and cannot move again that turn.
3. **Given** an enemy is in attack range, **when** the player selects it as a target, **then** its health decreases and the attacking unit cannot attack again that turn.
4. **Given** a unit has no health remaining, **when** damage is resolved, **then** it is removed from the map.

### 3. Finish a turn and resolve the stage (Priority: P1)

The player ends their turn, the enemy takes its turn, and play continues until a victory or defeat condition is met.

**Acceptance scenarios**

1. **Given** it is the player's turn, **when** they choose End Turn, **then** the enemy takes its actions and control returns to the player if the stage has not ended.
2. **Given** a friendly unit occupies the objective at the end of an enemy turn, **when** the stage checks its outcome, **then** the player wins.
3. **Given** all friendly units have been defeated, **when** the stage checks its outcome, **then** the player loses.
4. **Given** the stage has ended, **when** the result is displayed, **then** the player can restart the stage.

## Functional Requirements

- **FR-001**: The stage must display an 8 × 8 grid with a clearly marked objective tile and impassable terrain.
- **FR-002**: The player and enemy must each start with three units on opposite sides of the map.
- **FR-003**: Each unit must have visible health and may move once and attack once per turn, in either order.
- **FR-004**: Units may move up to three orthogonal tiles through unoccupied, passable tiles. Units may not share a tile.
- **FR-005**: Units may attack an enemy on an orthogonally adjacent tile. Each unit starts with 3 health; each attack deals 1 damage.
- **FR-006**: The enemy must take a turn after the player ends theirs. Enemy units should move toward the objective or a friendly unit and attack when able.
- **FR-007**: The interface must show available actions, the active turn, the objective, and the outcome when the stage ends.
- **FR-008**: Restarting must restore the initial map, unit positions, health, and player turn.
- **FR-009**: If victory and defeat conditions are both met during the same outcome check, defeat takes precedence.

## Success Criteria

- A new player can identify the objective and whose turn it is without external instructions.
- A player can complete a full stage using only the displayed controls and feedback.
- Every move, attack, turn transition, win, loss, and restart follows the acceptance scenarios above.

## Assumptions and Scope

- This is a single-player, local, turn-based stage with a simple computer-controlled opponent.
- The map layout is fixed; a friendly unit starts within three turns of the objective on an unobstructed route.
- The objective tile is passable and can be occupied by either side; only friendly occupation at the specified check wins.
- Campaign progression, multiplayer, unit classes, saving, and procedural maps are outside this feature.
