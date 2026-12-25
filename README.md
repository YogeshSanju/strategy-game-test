# Bridgewatch

A playable original 2.5D bridge-defense demonstration inspired by Hogs of War.

Run from this repository:

```sh
python3 -m http.server 3000 --bind 0.0.0.0 --directory demo
```

Open the server in a browser. Select each soldier, choose a weapon, and click clear ground on the west bank to deploy. Begin defense. Select Move and click ground, or Aim & fire and click an enemy. Each soldier can move and fire once before End turn. Defeat the attacking squad while keeping enemies away from the bridge flag.

Bunkers reduce incoming damage for nearby soldiers. Cannon blasts can damage allies. Restart returns to deployment.

Only level 1 is implemented. Balance and objective rules are provisional. The feature specification is in `specs/001-strategy-game-stage/spec.md`. Official GitHub Spec Kit scaffolding is in `.specify/` with Codex skills under `.agents/skills/`.
