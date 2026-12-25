# Feature Specification: 2.5D Bridge Defense — Level 1

**Feature Branch**: `spec/strategy-game-stage`
**Status**: Playable demonstration; rules below are provisional for review
**Input**: Hogs of War–inspired 2.5D, player versus computer, three controllable soldiers, gun / machine gun / cannon, existing bunkers, a river and bridge, level 1 first of five planned levels.

## User Scenarios & Testing

### User Story 1 — Deploy a squad (Priority: P1)

The player positions three pig soldiers on their bank and assigns one of three weapon types to each.

**Why this priority**: Deployment establishes the player's defensive strategy.
**Independent Test**: Before combat, change a soldier's weapon and position, then begin defense.

**Acceptance Scenarios**:
1. Given deployment, when a soldier is selected and clear ground on the west bank is clicked, then the soldier moves there.
2. Given deployment, when a weapon is chosen, then the soldier carries that weapon into battle.
3. Given deployment, when water, an occupied position, a bunker footprint, or the east bank is clicked, then placement is rejected.

### User Story 2 — Fight an attacking squad (Priority: P1)

The player moves and fires with their soldiers, then ends the turn so the computer can advance and attack.

**Why this priority**: This is the central combat loop.
**Independent Test**: Start from the default deployment, fire the cannon at an enemy, end the turn, and verify computer actions and return of control.

**Acceptance Scenarios**:
1. Given a living soldier, when a reachable destination is chosen in Move mode, then they move once that turn.
2. Given Aim & fire mode, when an enemy in range is clicked, then the shot resolves and health decreases.
3. Given a soldier who fired, when another shot is attempted that turn, then it is rejected.
4. Given End turn, when computer actions finish, then the next round starts and surviving soldiers regain actions.

### User Story 3 — Resolve the defense (Priority: P1)

The player sees victory or defeat and can replay deployment.

**Why this priority**: A complete battle requires a clear outcome.
**Independent Test**: Resolve all enemies or let an attacker reach the flag, then restart.

**Acceptance Scenarios**:
1. Given no surviving enemies, then display victory.
2. Given no surviving player soldiers or an enemy reaching the bridge flag zone, then display defeat.
3. Given restart, then restore initial positions, health, weapons, and deployment; pending computer actions must not affect the new game.

### Edge Cases

- Dead soldiers cannot act and no longer block movement.
- Movement cannot pass through water outside the bridge, other soldiers, or bunker footprints.
- Out-of-range fire and repeated movement/fire are rejected with feedback.
- Cannon blasts may damage nearby allies, including the shooter.
- Defeat takes precedence if both squads are eliminated by the same blast.

## Requirements

### Functional Requirements

- **FR-001**: Show a fixed angled 2.5D battlefield with a river, crossing, two existing bunkers, and distinguishable squads.
- **FR-002**: Provide exactly three player soldiers and three computer soldiers for the demo.
- **FR-003**: Allow pre-battle placement on the west bank and one chosen weapon per soldier; duplicates are allowed for this demo.
- **FR-004**: Offer exactly gun, machine gun, and cannon: respective damage 24/32/44 and ground ranges 7/5/13. Cannon blasts affect soldiers within 1.3 ground units of the target. Other weapons affect their selected target only.
- **FR-005**: Start each soldier at 100 health. Soldiers within 1.5 ground units of a bunker receive half damage, rounded to the nearest whole number. Bunkers are fixed cover and cannot be entered or destroyed in this demonstration.
- **FR-006**: Each living player soldier can move up to 3.2 ground units once and fire once per player turn, in either order. Positions are continuous rather than grid restricted.
- **FR-007**: Computer soldiers advance toward the crossing and attack living soldiers in range. Their movement allowance is 2.2 ground units per turn for the demo.
- **FR-008**: Show health, selected soldier, available actions, active side, round, invalid-action feedback, and battle outcome.
- **FR-009**: Resolve bridge capture when an enemy reaches the west-bank flag zone. Eliminate all attackers to win; losing the squad or flag loses the level.
- **FR-010**: Provide restart from any phase and block player battlefield actions during computer turns and shot resolution.

### Key Entities

- **Soldier**: Squad, name, position, health, assigned weapon, movement/fire availability.
- **Weapon**: Range, damage, single-target or blast effect.
- **Battlefield**: Ground, river, bridge, bunker locations, deployment area, flag zone.
- **Battle**: Deployment, player/computer turn, round, outcome.

## Success Criteria

### Measurable Outcomes

- **SC-001**: All three soldiers can be deployed and equipped before battle.
- **SC-002**: Each of the three weapons produces the documented damage and range behavior.
- **SC-003**: A full player/computer round completes and returns control without errors.
- **SC-004**: Restart restores the initial state during combat and after either outcome.
- **SC-005**: The demonstration is playable in a desktop browser and fits a narrow browser viewport without horizontal overflow.

## Assumptions

- This is an original battlefield inspired by Hogs of War, using original drawn characters and scenery.
- Five levels are the intended longer-term scope; this demonstration implements level 1 only.
- Provisional choices for review: defend the bridge, eliminate attackers to win, flexible weapon assignment, three enemies, browser delivery, numerical balance values above.
- A fixed isometric camera is the provisional interpretation of 2.5D.
- Mouse/touch selects positions and targets; advanced manual aiming, destructible terrain, bunker construction, ammunition limits, saving, multiplayer, audio, and levels 2–5 are outside this demonstration.
