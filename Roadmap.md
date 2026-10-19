# Development roadmap

This roadmap describes development milestones, not release dates. The declared mod version remains 0.1.0-alpha; no public Duskdelvers release is available. See the [current status](Status) and [source checklist](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/ROADMAP.md).

## Foundation — 0.1.0-alpha

The source includes the NeoForge project, Chaos Caverns dimension data, three vanilla cave-biome regions, server-side travel and status commands, and a one-time arrival outpost with a sample vault. End-to-end in-game validation remains outstanding.

## Expedition implementation — 0.2 development

The current source includes early implementation for persistent expedition IDs and route planning, room construction, five selectable tiers, room-scoped encounters, a final guardian and completion rewards, plus the Delver's Compass and server configuration.

This work is present in source but **not validated or released**. The [GitHub Actions build for the 0.2 implementation commit failed](https://github.com/Mikaaah/Duskdelvers/actions/runs/39238546032). The next gate is to fix the build and validate the complete loop in-game before changing version or release status.

## Validation gates

- Pass a Gradle build on the current source.
- Load on Minecraft 1.21.1 / NeoForge 21.1.x.
- Verify expedition layout, room bounds, allocation and repeatability across restarts.
- Test room activation, encounter caps, guardian completion and reward behavior.
- Test exit and origin restoration, death, reconnect, dedicated server and multiplayer behavior.
- Review performance and save cleanup/reset safety.

## Optional integrations

Optional integrations remain separate and must not become required dependencies. Planned projects include TNK Unidentified Loot, Apotheosis, Epic Fight, Iron's Spells, Alex's Caves, Cataclysm, Twilight Forest, Aether, Create, Ars Nouveau, FTB Teams / Quests and Puffish Skills. A planned integration is not a claim of current support.

## Release checks

Before a release, require a green Gradle build for the exact commit, dedicated-server startup and dimension resolution, verified entry/exit and expedition behavior across restart/death scenarios, checks for missing optional mods, and reproducible dungeon and loot tests without duplication.

See [Getting Started](Getting-Started), [Compatibility](Compatibility), and [Chaos Caverns](Chaos-Caverns).