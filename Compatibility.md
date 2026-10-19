# Compatibility

The current foundation build has no optional content-mod integrations. Duskdelvers only requires Minecraft and NeoForge. All entries below are planned; none should be assumed to work until implemented and tested against specific mod versions.

| Planned integration | Intended role |
| --- | --- |
| TNK Loot Unidentified | Expedition rewards, discovery, and rarity |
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

- The core dimension should remain playable without any optional provider mod.
- An adapter should disable itself safely when its provider is absent.
- Registry IDs and datapack references should be validated before use.
- Loot and progression rewards should be granted by the server.
- Avoid double drops when integrating with existing loot or boss systems.

These principles describe the plan, not current behavior. See the [implementation plan](https://github.com/Mikaaah/Duskdelvers/blob/main/docs/COMPATIBILITY.md) and [roadmap](Roadmap).