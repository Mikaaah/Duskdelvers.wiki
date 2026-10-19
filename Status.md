# Current status

**Project:** Duskdelvers - Expeditions  
**Minecraft:** 1.21.1  
**Loader:** NeoForge 21.1.262+ (21.1.x)  
**Mod version:** 0.2.0  
**Release status:** test build artifacts available from GitHub Actions; no CurseForge release  
**Build status:** current build and headless server smoke test passed  
**Expedition gameplay and multiplayer validation:** not confirmed

## Current build

Version 0.2.0 adds connected, seeded 5–9 room expedition layouts; persistent run IDs and reserved dungeon regions; five difficulty tiers; tiered encounters, elites and a final guardian; treasure caches and XP rewards; the craftable Delver's Compass; datapack-driven encounter profiles; commands and server configuration.

The project README describes 0.2.0 as a playable test build, not a finished content release. The [latest build workflow](https://github.com/Mikaaah/Duskdelvers/actions/runs/39239787365) and [headless server smoke test](https://github.com/Mikaaah/Duskdelvers/actions/runs/39239457137) passed. The smoke test confirms startup only; full expedition gameplay, client behavior and multiplayer have not been verified. Artifacts are available from [GitHub Actions](https://github.com/Mikaaah/Duskdelvers/actions/workflows/build.yml). Generated expedition regions persist after leaving, so test only in a new disposable world.

## Known limitations

- Dungeon rooms are assembled on demand; native jigsaw world generation is not implemented.
- The guardian uses a scaled vanilla creature rather than a custom model and animation.
- Runs are single-player owned; a co-op party ownership system is not implemented.
- Old expedition regions persist; there is no automatic cleanup or reset.
- Datapack encounter pools are not deep integrations with other mods; foreign entities require testing.
- The older 0.1.0 starter outpost remains accessible separately.

## Next validation gates

- Test a complete expedition in-game, including room placement, encounters, guardian, rewards, compass exit and return to origin.
- Validate client behavior, restart, death, reconnect and multiplayer behavior.
- Check encounter profile reloads, missing optional mods, performance, and save cleanup/reset safety.
- Add optional integrations only as separate, tested soft dependencies.

## Links and related projects

- [Towns & Kingdoms 3 modpack — CurseForge](https://www.curseforge.com/minecraft/modpacks/towns-kingdoms-3)
- Planned integration projects: [TNK Unidentified Loot](https://www.curseforge.com/minecraft/mc-mods/unidentified-loot-a-towns-kingdoms-mod) and [Resonant Arcana](https://www.curseforge.com/minecraft/mc-mods/resonant-arcana). Their CurseForge pages are pending approval; neither is a current Duskdelvers integration.
- [Repository](https://github.com/Mikaaah/Duskdelvers) · [Actions](https://github.com/Mikaaah/Duskdelvers/actions) · [Issues](https://github.com/Mikaaah/Duskdelvers/issues)

See [Getting Started](Getting-Started), [Commands](Commands) and the [Roadmap](Roadmap).