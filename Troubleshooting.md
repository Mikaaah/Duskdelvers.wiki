# Troubleshooting

Duskdelvers is still an early foundation build. Some systems described in the design documents are planned rather than available. Check the [project status](https://github.com/Mikaaah/Duskdelvers) and [roadmap](Roadmap) before reporting a missing feature.

## /duskdelvers is unknown

Confirm that the Duskdelvers JAR is in the instance's mods folder and that Minecraft 1.21.1, NeoForge 21.1.x, and Java 21 are in use. Check the server log for a load error and make sure the same development build is active in the test environment.

## Chaos Caverns is unavailable

The enter command reports that the dimension is unavailable when the server cannot resolve the dimension key. Review the server log for datapack, dimension, or world-generation errors. The registered dimension ID is duskdelvers:chaos_caverns.

## I returned to the wrong place

Duskdelvers saves the player's origin when entering. If the saved dimension is missing or its data is invalid when exiting, the current implementation safely falls back to the Overworld spawn. This build is not intended for production worlds; keep a backup while testing.

## The starter vault does not regenerate

That is expected. The starter outpost is created once per world and uses a completion marker to prevent the initial fixture from regenerating on each visit. It is not a procedural dungeon or repeatable loot instance.

## Where are the bosses, tiers, portals, or mod integrations?

They are not implemented in the foundation build. The dungeon generator, encounter system, difficulty tiers, travel item, portals, multiplayer expeditions, and compatibility adapters are future milestones. See the [Roadmap](Roadmap) and [Compatibility](Compatibility) pages.

## Report a reproducible problem

Search the [issue tracker](https://github.com/Mikaaah/Duskdelvers/issues) first. Include the Minecraft, NeoForge, Java, and Duskdelvers versions, relevant log excerpt, steps to reproduce, and whether the issue happens on a clean test world. Do not include passwords or private server data.

Useful pages: [Getting Started](Getting-Started), [Commands](Commands), and [Chaos Caverns](Chaos-Caverns).