# Getting started

Duskdelvers is an unreleased development project. The declared version is 0.1.0-alpha; there is no public Duskdelvers CurseForge release. The 0.2 expedition code is present in source, but the build for its implementation commit failed and it has not been validated in-game. Use a disposable test world and keep backups.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- Gradle 9.2.1 or a compatible installed Gradle when building from source

## Build from source

Clone the repository and run from its root:

    gradle build --no-daemon

The compiled JAR is written under build/libs. The repository does not include a Gradle wrapper.

## Development artifacts

Check the [Actions page](https://github.com/Mikaaah/Duskdelvers/actions) for a successful run on the exact commit before downloading its artifact. The 0.2 implementation commit's [build failed](https://github.com/Mikaaah/Duskdelvers/actions/runs/39238546032). Do not install that build; source code and GitHub artifacts are not releases. No in-game validation is implied by a green compile.

If a future successful artifact is available, use a separate Minecraft 1.21.1 / NeoForge 21.1.x test instance. Do not use a source JAR as a mod.

## Current source scope

The foundation includes the Chaos Caverns dimension, three vanilla cave-biome regions, command travel and a one-time starter outpost with sample vault. The newer source adds run IDs, route planning and room construction, tiers 1-5, room encounters, a final guardian, rewards, a Delver's Compass, server configuration and /duskdelvers start <1-5>. These systems are implemented in source but not validated as a playable loop.

See [Current Status](Status), [Commands](Commands), [Chaos Caverns](Chaos-Caverns), [Compatibility](Compatibility) and [Roadmap](Roadmap).