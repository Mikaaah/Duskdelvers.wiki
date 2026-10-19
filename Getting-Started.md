# Getting started

Duskdelvers is in early development. There is no public CurseForge release yet. Treat GitHub Actions artifacts as development builds and use a disposable test world.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.x
- Java 21
- A Java 21 development environment and Gradle 9.2.1 if building from source

## Use a development build

1. Open the repository's [Actions builds](https://github.com/Mikaaah/Duskdelvers/actions/workflows/build.yml).
2. Choose a successful build from the main branch and download its artifact.
3. Put the mod JAR in the Minecraft instance's mods folder.
4. Start a new test world and confirm the mod loads before exploring.
5. In game, run /duskdelvers status, then /duskdelvers enter.

Do not use the sources JAR as an installable mod. Back up any world before testing development builds.

## Build from source

Clone the repository, use Java 21 and run:

    gradle build --no-daemon

The compiled JAR is written under build/libs. The repository currently uses Gradle installed by the GitHub Actions workflow and does not include a Gradle wrapper.

## Current scope

The foundation build includes a cave dimension, three vanilla cave-biome regions, command travel, and a one-time starter outpost with a sample vault. The dungeon generator, bosses, tiers, portals, multiplayer parties and optional mod integrations are still planned.

See [Commands](Commands), [Chaos Caverns](Chaos-Caverns), and the [Roadmap](Roadmap).