# Ice and Fire Starling Preview 8 Port

This repository is the local bootstrap for a Starling Preview 8 port of Ice and Fire. The initial scope is one fire dragon with a placeholder visual, manually spawned and visible in game. The dragon should fly, choose a target, and deal damage on the server.

## Target

- Starling Preview 8
- Reference implementation: Ice and Fire for Minecraft 1.18.2, Forge 2.1.12 (candidate)
- Initial entity: one fire dragon
- Initial scope excludes implementing code

The Minecraft/Forge version is a reference candidate, not a verified compatibility claim. Confirm the exact upstream artifact, source, and license before using or redistributing them. Keep source analysis and evidence separate from any future port implementation.

## Initial acceptance criteria

- A dragon can be spawned manually in a test world.
- Its placeholder visual is visible to the player.
- It can fly.
- It selects a target.
- Damage is applied by the server.

These are goals for a later implementation. This bootstrap contains documentation only and does not claim that any criterion currently works.

## Repository guidance

See [AGENTS.md](AGENTS.md) for project language, scope, provenance, verification, and handoff rules. Record observations with their evidence and limits; do not infer license or redistribution permission from artifact availability.
