# Getting started

Duskdelvers 0.2.0 is a playable test build, not a finished content release. The latest [build](https://github.com/Mikaaah/Duskdelvers/actions/runs/39239787365) and [headless server smoke test](https://github.com/Mikaaah/Duskdelvers/actions/runs/39239457137) passed. The smoke test confirms startup only; full expedition gameplay, client behavior and multiplayer are not confirmed. No CurseForge release is available. Expedition regions persist in world saves, so test only in a new disposable world.

## Requirements

- Minecraft 1.21.1
- NeoForge 21.1.262 or later within the 21.1.x line
- Java 21

## Install a test artifact

1. Open the [GitHub Actions workflow](https://github.com/Mikaaah/Duskdelvers/actions/workflows/build.yml).
2. Select the latest successful run and download its artifact.
3. Extract the artifact and place the mod JAR in the test instance's mods folder.
4. Use a new disposable world. Generated expedition areas persist in the save.

A successful compile or server startup check does not verify gameplay or client behavior.

## Build from source

Use Gradle 9.2.1 with Java 21 and run from the repository root:

    gradle clean build --no-daemon

The compiled JAR is written under build/libs. The repository does not include a Gradle wrapper.

## Start an expedition

1. Install Duskdelvers in a Minecraft 1.21.1 / NeoForge test instance.
2. Craft the Delver's Compass from iron ingots, a vanilla compass and an amethyst shard, or use /give @s duskdelvers:delvers_compass.
3. Outside the Chaos Caverns, sneak-right-click the compass to cycle through tiers I–V.
4. Right-click to start a run. Clear the encounters, defeat the final guardian, then use the compass to return.

## Commands

- /duskdelvers start 1 through /duskdelvers start 5 — create an expedition at the selected tier.
- /duskdelvers enter — visit the older fixed starter outpost.
- /duskdelvers status — show current run and encounter-pool information.
- /duskdelvers exit — return to the saved origin.

Commands require the necessary cheats or operator permission on the world/server.

See [Current Status](Status), [Commands](Commands), [Chaos Caverns](Chaos-Caverns), [Compatibility](Compatibility) and [Roadmap](Roadmap).