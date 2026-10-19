# Duskdelvers roadmap

This roadmap tracks development milestones, not release dates. Duskdelvers 0.2.0 is a playable test build, not a finished content release. See the [current status](Status) and [source roadmap](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/ROADMAP.md).

## 0.1.0-alpha — Foundation

Completed foundation: NeoForge 1.21.1 / Java 21 project, Chaos Caverns dimension data, vanilla cave-biome regions, travel commands, fixed starter outpost and sample vault. The 0.1 outpost remains available through /duskdelvers enter.

## 0.2.0 — Expeditions feature test

Implemented in the current source and built successfully by GitHub Actions:

- Seeded connected expedition layouts of 5–9 rooms with corridors and tier-specific palettes.
- Persistent per-world run IDs and reserved dungeon regions.
- Five difficulty tiers, tiered mob pools, elite encounters and a final guardian.
- Treasure caches, guardian rewards and completion XP.
- Craftable Delver's Compass, server configuration and expedition commands.
- Datapack-driven encounter profiles with optional-mod checks and fallback encounters.

This is a test build. Player game-testing, dedicated-server validation and multiplayer testing remain outstanding. Existing expedition regions persist; automatic cleanup/reset and multiplayer party ownership are not implemented. Guardian entities use scaled vanilla mobs. Native jigsaw world generation and deep compatibility adapters are future work.

## 0.3.x — Caverns and dungeon expansion

- Natural jigsaw structures, additional modular rooms and dungeon features.
- Custom cave biomes and fluid/terrain polish.
- Puzzles, traps and discoveries.
- Unique animated bosses and encounter objectives.

## 0.4.x — Integrations and multiplayer

- Optional reward and combat compatibility (including TNK Unidentified Loot, Apotheosis, Epic Fight and Iron's Spells).
- Additional optional encounter pools for Alex's Caves, Cataclysm, Twilight Forest and Aether.
- Create and Ars Nouveau puzzle variants.
- FTB Teams / Quests and Puffish Skills completion hooks.
- Safe party instances, recyclable regions and automatic reset.

Optional integrations remain separate, tested additions, not required dependencies.

## Validation and release checks

- Test a complete run in-game: layout, encounters, guardian, rewards, compass travel and origin return.
- Validate restart, death, reconnect, dedicated-server and multiplayer behavior.
- Check missing-mod fallback, performance, save cleanup and reset safety.
- Keep each release build and its tested version clearly identified.

See [Getting Started](Getting-Started), [Compatibility](Compatibility) and [Chaos Caverns](Chaos-Caverns).