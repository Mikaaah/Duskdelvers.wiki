# Chaos Caverns

The Chaos Caverns are the current foundation dimension for Duskdelvers, registered as duskdelvers:chaos_caverns. The dimension uses Minecraft's data-driven world-generation definitions and is 128 blocks tall.

## Current environment

- A cave-focused world based on vanilla 1.21.1 noise settings.
- Dripstone, lush, and deep-dark cave regions.
- Stone replaces the source noise setting's default material; water is used for its fluid setting.
- The current biome source uses vanilla cave biomes. Custom Duskdelvers biomes are not implemented.

## Arrival and return

Run /duskdelvers enter to travel to the starter outpost. On first use in a world, the mod creates a fixed outpost, a stone-brick passage, and a sample vault. A completion marker prevents the starter fixture from being regenerated each visit.

The outpost and vault are test content, not the planned procedural dungeon system. Current builds do not include random room layouts, encounter pools, bosses, difficulty tiers, or repeatable instance resets.

Run /duskdelvers exit to return. Duskdelvers stores the player's previous dimension, coordinates, and view direction. If that destination cannot be found, return travel falls back to the Overworld spawn.

## Dimension ID

duskdelvers:chaos_caverns

Keep this registry ID unchanged in saves, datapacks, and future compatibility work.

## Technical notes

The cave density derives from the vanilla Nether cave density settings with the material and fluid changes noted above. No custom Java noise generator or custom biome source is currently implemented. See the [architecture document](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/ARCHITECTURE.md) for implementation details and current limitations.

Related pages: [Commands](Commands), [Getting Started](Getting-Started), and the [Roadmap](Roadmap).