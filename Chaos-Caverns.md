# Chaos Caverns

The Chaos Caverns is Duskdelvers' underground exploration dimension, registered as duskdelvers:chaos_caverns. The dimension uses Minecraft's data-driven world-generation definitions and is 128 blocks tall.

## Environment

- Cave-focused noise based on vanilla 1.21.1 settings.
- Dripstone, lush and deep-dark cave regions.
- Stone terrain and water as the fluid setting.
- Vanilla cave biomes; custom Duskdelvers biomes are not implemented.

## Expeditions in 0.2.0

A run reserves a world region and builds a seeded route of 5–9 rooms with connecting corridors and tier-specific decoration. Five difficulty tiers increase the encounter challenge and room count. Encounters draw from datapack-driven pools, can include elite mobs and end with a guardian. Rooms are built on demand, not through natural jigsaw world generation.

Generated regions persist after leaving. There is no automatic reset or cleanup yet. Use a new disposable world for testing.

## Arrival and return

Use the Delver's Compass to start or leave an expedition. The older /duskdelvers enter command still opens the fixed starter outpost, stone-brick passage and sample vault. The /duskdelvers exit command returns to saved origin data when available, falling back to the Overworld spawn if the original destination is unavailable.

## Dimension ID

duskdelvers:chaos_caverns

Keep this registry ID unchanged in saves, datapacks, and future compatibility work.

## Technical notes

The current environment uses Minecraft's data-driven noise settings and vanilla cave biomes. See the [architecture document](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/ARCHITECTURE.md) for implementation details and current limitations.

Related pages: [Commands](Commands), [Getting Started](Getting-Started), [Current Status](Status) and the [Roadmap](Roadmap).