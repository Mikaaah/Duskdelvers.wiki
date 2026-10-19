# Getting started

Duskdelvers is an unreleased development project. The declared version is `0.1.0-alpha`; no public Duskdelvers CurseForge release is available. Any build from GitHub is an experimental development build, not a supported release. Use a disposable test world and keep backups.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- Gradle 9.2.1 or a compatible installed Gradle when building from source

## Build from source

Clone the repository and run from its root:

    gradle build --no-daemon

The compiled JAR is written under `build/libs`. The repository currently does not include a Gradle wrapper.

## Development artifacts

If the [Actions page](https://github.com/Mikaaah/Duskdelvers/actions) shows a successful run for the exact commit you want to test, you can download its artifact and install the mod JAR into a separate Minecraft 1.21.1 / NeoForge 21.1.x test instance. Do not use a source JAR as a mod. No successful build or in-game validation is implied by this guide; confirm the run result yourself before installing anything.

The command interface has `/duskdelvers status`, `/duskdelvers enter` and `/duskdelvers exit`. The repository also contains early compass and expedition-planning code that is not yet documented as playable functionality.

## Current scope

The documented foundation is the Chaos Caverns dimension, three vanilla cave-biome regions, command-based travel and a one-time starter outpost with sample vault. Early source additions include a Delver's Compass, five-tier selection, persistent expedition IDs, route-layout planning and server settings. These additions have not been verified as a complete in-game expedition flow. Room construction, encounters, progression and rewards need implementation and testing.

See [Current Status](Status), [Commands](Commands), [Chaos Caverns](Chaos-Caverns), [Compatibility](Compatibility) and [Roadmap](Roadmap).