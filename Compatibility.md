# Compatibility

Duskdelvers 0.2.0 requires Minecraft 1.21.1 and NeoForge 21.1.x. Optional mods are not required dependencies. The datapack encounter system can reference installed mod entities and supports optional-mod checks, but this is not a deep API integration; foreign mobs need testing in their native environments. Do not assume that an entry below is currently supported.

| Planned integration | Intended role |
| --- | --- |
| TNK Unidentified Loot | Expedition rewards, discovery, and rarity |
| Epic Fight | Carefully validated combat behavior |
| Iron's Spells 'n Spellbooks | Spellcasters and magic encounters |
| Apotheosis | Coordinated affix gear and elite rewards |
| Alex's Caves | Selected cave creatures, blocks, and environments |
| Cataclysm | Designated arena encounters |
| Twilight Forest | Themed dungeon encounters |
| The Aether | Themed sanctuaries and rewards |
| Create | Optional mechanical puzzles |
| Ars Nouveau | Optional magical interactions |
| FTB Teams / Quests | Party objectives and quest completion |
| Puffish Skills | Skill XP after verified expedition completion |

## Compatibility principles

- Keep the core dimension playable without optional provider mods.
- Check provider mods and entity registry IDs before using optional encounter entries.
- Verify behavior and balance against specific mod versions before claiming support.
- Keep rewards server-side and avoid duplicate drops when integrating with loot or boss systems.
- Add deeper adapters only as optional, tested integrations.

These principles describe future integration work, not existing adapters. See the [implementation plan](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/COMPATIBILITY.md), [current status](Status) and [roadmap](Roadmap).