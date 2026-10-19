# Troubleshooting

Duskdelvers 0.2.0 is a playable test build, not a finished release. Check [Current Status](Status) and [Actions](https://github.com/Mikaaah/Duskdelvers/actions) before testing. Use a new disposable world; expedition regions persist after leaving.

## The mod does not load

Confirm that the Duskdelvers JAR is in the instance's mods folder and that Minecraft 1.21.1, NeoForge 21.1.262+ within 21.1.x, and Java 21 are in use. Check the server log for a mod-loading error and make sure the installed artifact came from a successful Actions run.

## Chaos Caverns is unavailable

If the dimension cannot be resolved, review the server log for datapack, dimension or world-generation errors. The registered dimension ID is duskdelvers:chaos_caverns.

## The compass does not start or leave a run

Cycle the tier by sneak-right-clicking outside the caverns, then right-click to start. Within a run, right-click returns to the saved origin. Check that the world has cheats/operator permissions if using a command instead. In-game validation is still outstanding; reproduce the issue in a disposable world and include the Duskdelvers version and log excerpt when reporting it.

## I returned to the wrong place

Duskdelvers saves the player's origin before travel. If the saved dimension is unavailable on return, the implementation falls back to the Overworld spawn. Use a test world while validating travel behavior.

## The starter vault does not regenerate

That is expected. The older starter outpost is created once per world with a completion marker. Use an expedition started with the compass or /duskdelvers start <1-5> for the 0.2.0 dungeon flow.

## Expedition areas remain after leaving

Current builds do not automatically clean up or reset reserved dungeon regions. This is a known limitation; use a fresh disposable test world.

## Where are the mod integrations?

Datapack encounter profiles can define mob pools and check optional mods, but this is not a deep API integration. Other integration work remains planned. See [Compatibility](Compatibility) and the [Roadmap](Roadmap).

## Report a reproducible problem

Search the [issue tracker](https://github.com/Mikaaah/Duskdelvers/issues) first. Include the Minecraft, NeoForge, Java and Duskdelvers versions, relevant log excerpt, steps to reproduce, and whether the issue occurs in a clean test world. Do not include passwords or private server data.

Useful pages: [Getting Started](Getting-Started), [Commands](Commands), [Chaos Caverns](Chaos-Caverns) and [Current Status](Status).