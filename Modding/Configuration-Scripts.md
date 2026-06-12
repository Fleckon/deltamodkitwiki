# Configuration Scripts

The README says the modular character, item, spell, and equipment systems live in `Custom > Scripts > Configs` in the GameMaker IDE. On disk, these are regular `scripts/*` folders.

## Core Config Entry Points

| Script | What it configures |
| --- | --- |
| `scripts/scr_items_config/scr_items_config.gml` | `DRIcon`, `DRItem`, `DRKeyItem`, item display names, descriptions, values, target rules, and item effects. |
| `scripts/scr_light_items_config/scr_light_items_config.gml` | Light World items and phone number definitions. |
| `scripts/scr_weapons_config/scr_weapons_config.gml` | `DRWeapon`, weapon stats, equip permissions, menu text, values, and special behavior. |
| `scripts/scr_armors_config/scr_armors_config.gml` | `DRArmor`, armor stats, equip permissions, values, and menu text. |
| `scripts/scr_spells_config/scr_spells_config.gml` | `DRSpell`, spell names, costs, targets, descriptions, and spell metadata. |
| `scripts/scr_heroes_config/scr_heroes_config.gml` | `DRHero`, `DRCharacter`, party member data, hero stats, and character setup. |
| `scripts/scr_enemy_config/scr_enemy_config.gml` | `DREncounter`, `DREnemy`, `DREncounterPhase`, enemy and encounter data. |
| `scripts/scr_attack_config/scr_attack_config.gml` | Bullet pattern enum and attack setup. |
| `scripts/scr_recruits_config/scr_recruits_config.gml` | Recruit-related data. |
| `scripts/scr_rooms_config/scr_rooms_config.gml` | Room metadata and room routing data. |
| `scripts/scr_chapter_config/scr_chapter_config.gml` | Chapter-level settings. |
| `scripts/scr_npc_config/scr_npc_config.gml` | NPC setup. |
| `scripts/scr_debugging_config/scr_debugging_config.gml` | Debug configuration. |

## Common Pattern

Most config scripts combine enums with info functions. For example, item, weapon, armor, and spell configs define an enum first, then use a `switch` inside an info function to fill temporary variables used by menus and gameplay.

When adding content, follow the existing enum naming and numeric spacing. Some enums leave larger gaps for later chapters or modded content.

## Modder Checklist

1. Add a new enum member in the relevant config script.
2. Add a `case` in the matching info function.
3. Set display strings, values, stat changes, equip permissions, or target rules.
4. Add or link the needed sprite, sound, room, or object resources.
5. Test both the menu display path and the gameplay path.
