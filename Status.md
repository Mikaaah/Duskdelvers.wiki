# Current status

**Project:** Duskdelvers - Expeditions  
**Minecraft:** 1.21.1  
**Loader:** NeoForge 21.1.x  
**Declared mod version:** 0.1.0-alpha  
**Release status:** no public Duskdelvers release  
**Build status:** the latest completed code build passed after a follow-up fix; newer documentation commits are still running in Actions  
**In-game validation:** not confirmed

## Foundation

- Chaos Caverns dimension data and vanilla cave-biome regions.
- Command travel, one-time starter outpost and sample vault.
- Saved return-to-origin data for the foundation travel flow.

## Current source: expedition implementation

The source includes early 0.2 expedition work: persistent run IDs, route planning and room construction; five tiers; room-scoped encounters, a final guardian and completion rewards; the Delver's Compass; server settings; and the /duskdelvers start <1-5> command.

The first build of this implementation failed. A follow-up code fix has a successful [GitHub Actions build](https://github.com/Mikaaah/Duskdelvers/actions/runs/39238975583). Documentation-only commits were pushed afterward and their Actions runs are still in progress. A green compile is not an in-game test: expedition play, world generation, dedicated-server behavior and multiplayer have not been verified. The declared version remains 0.1.0-alpha, and there is no public Duskdelvers release.

## Next validation gates

- Confirm a green build for the latest source commit.
- Test the full expedition loop, room placement, encounter caps, guardian completion and reward behavior in-game.
- Validate origin return, death, reconnect, dedicated server and multiplayer behavior.
- Review performance, save cleanup and reset safety.
- Add optional integrations only as separate, tested soft dependencies.

## Links and related projects

- [Towns & Kingdoms 3 modpack — CurseForge](https://www.curseforge.com/minecraft/modpacks/towns-kingdoms-3)
- Planned integration projects: [TNK Unidentified Loot](https://www.curseforge.com/minecraft/mc-mods/unidentified-loot-a-towns-kingdoms-mod) and [Resonant Arcana](https://www.curseforge.com/minecraft/mc-mods/resonant-arcana). Their CurseForge pages are pending approval; neither is a current Duskdelvers feature.
- [Repository](https://github.com/Mikaaah/Duskdelvers) · [Actions](https://github.com/Mikaaah/Duskdelvers/actions) · [Issues](https://github.com/Mikaaah/Duskdelvers/issues)

See [Getting Started](Getting-Started), [Commands](Commands) and the [Roadmap](Roadmap).