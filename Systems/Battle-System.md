# Battle System

Battle logic is split across config scripts, runtime scripts, and object controllers.

## Main Scripts

| Script | Role |
| --- | --- |
| `scripts/scr_battle/scr_battle.gml` | Starts a battle with an encounter and enemy slots. |
| `scripts/scr_encounter/scr_encounter.gml` | Encounter setup, phase checks, targeting, bullet setup, and priority helpers. |
| `scripts/scr_turn/scr_turn.gml` | Turn flow, target changes, action selection, damage, bullet spawners, tired state, and defeat handling. |
| `scripts/scr_enemy_config/scr_enemy_config.gml` | Enemy, encounter, and phase definitions. |
| `scripts/scr_attack_config/scr_attack_config.gml` | Bullet pattern definitions. |
| `scripts/scr_spell/scr_spell.gml` | Spell execution support. |
| `scripts/scr_spells_config/scr_spells_config.gml` | Spell metadata. |
| `scripts/scr_damage/scr_damage.gml` | Damage helper logic. |
| `scripts/scr_defend/scr_defend.gml` | Defend behavior. |
| `scripts/scr_tension/scr_tension.gml` | Tension system helpers. |

## Main Objects

Battle object names cluster around these roles:

- Controllers: `obj_battlecontroller`, `obj_battle_cleanup`, `obj_dbulletcontroller`
- Enemies: `obj_baseenemy`, `obj_monsterparent`, `obj_encounterbasic`
- Heroes: `obj_heroparent`, `obj_herokris`, `obj_herosusie`, `obj_heroralsei`, `obj_heronoelle`, `obj_herostarwalker`
- Bullets: `obj_bulletparent`, `obj_bulletgenparent`, `obj_regularbullet`, `obj_collidebullet`, `obj_dbullet_maker`, `obj_dbullet_vert`
- HUD and effects: `obj_tensionbar`, `obj_battleback`, `obj_dmgwriter`, `obj_healwriter`, `obj_spareanim`, `obj_defeatanim`

## Adding A Battle

1. Define or reuse enemies in `scr_enemy_config`.
2. Define the encounter and phases in the same config area.
3. Add bullet pattern data or custom bullet objects if needed.
4. Start the battle through `scr_battle`.
5. Verify turn flow, targeting, spell behavior, victory, mercy, and cleanup.
