# Bridgewatch — Project Guidance

## Product and scope

Build an original 2.5D turn-based tactics game inspired by Hogs of War. The player controls three pig soldiers against a computer squad. The planned campaign has five levels; current work covers level 1 only.

Level 1 has pre-battle soldier positioning and weapon assignment, three weapon types (gun, machine gun, cannon), existing bunkers, a river, and a bridge. Bunkers are already on the map; bunker construction is not part of this level.

The current browser demonstration uses a fixed isometric view. The player defends the bridge flag and wins by eliminating all attackers. These objective and balance choices are provisional; keep them identified as assumptions until the user confirms them.

## Sources of truth

Read these before changing the game:

- `.specify/memory/constitution.md` — project principles and governance.
- `specs/001-strategy-game-stage/spec.md` — feature requirements, acceptance scenarios, current balance, and assumptions.
- `README.md` — running and playing the demonstration.

If instructions conflict or a material gameplay choice is unclear, surface the conflict rather than silently changing the intended game. Update the specification before introducing new mechanics. Keep level 2–5 work outside the current scope unless requested.

## Spec Kit workflow

The repository was initialized with official GitHub Spec Kit 1.5.1 for Codex. Shared templates and scripts live in `.specify/`; installed agent skills live in `.agents/skills/speckit-*/SKILL.md`. Read the relevant skill before using its workflow.

Use the sequence: clarify the specification, create an implementation plan, derive tasks, implement, and verify against acceptance scenarios. Keep the existing level 1 specification rather than creating a duplicate feature for routine changes.

The demo was built before a full plan/tasks workflow was completed. Do not claim those artifacts exist or that the complete Spec Kit workflow has passed. This file supplies project context for Claude; it does not install Claude-specific Spec Kit commands or integrations.

## Current implementation

- `demo/index.html` — interface, squad cards, mission brief, canvas, and controls.
- `demo/style.css` — desktop and narrow-screen styling.
- `demo/game.js` — rendering, deployment, movement, weapons, computer turns, and battle outcomes.

The demo uses plain HTML, CSS, and JavaScript with Canvas. It has no application package installation or build step. External web fonts are optional; fallback fonts are configured. Assets and characters are original drawings.

## Run and verify

From the repository root:

```sh
python3 -m http.server 3000 --bind 0.0.0.0 --directory demo
```

Open the running server in a browser. For hosted environments use their configured preview URL.

Basic checks:

```sh
node --check demo/game.js
git diff --check
```

For gameplay changes, verify deployment and weapon assignment, valid and invalid movement, weapon range/damage, bunker protection, cannon splash including friendly fire, computer turns, action reset, victory/defeat, and restarting during pending actions. Check browser errors and narrow-screen usability. `window.demoState()` returns a snapshot for browser checks; it does not mutate the game.

Do not describe checks as passed unless they were actually run. Keep temporary test output and machine-local paths out of committed source.
