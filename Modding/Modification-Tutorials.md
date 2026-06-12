# Modification Tutorials

These tutorials are written for quick local modding. They point at the files that matter most, but you should still open the project in GameMaker afterward so the IDE can validate resources and metadata.

## Before You Edit

1. Open the relevant `.gml` script under `scripts/`.
2. Search for the enum or function named in the tutorial.
3. Copy the style of nearby cases.
4. Keep enum values unique.
5. Test both gameplay and menu display.

GameMaker resources often have both a folder and a `.yy` metadata file. For new sprites, sounds, objects, or rooms, it is usually safer to create the resource in GameMaker rather than hand-writing `.yy` files.

## Change An Existing Item

Use this when you want to rename, rebalance, or rewrite an item.

1. Open `scripts/scr_items_config/scr_items_config.gml`.
2. Find `enum DRItem` and identify the item ID.
3. Search inside `function scr_iteminfo(itemid)` for `case DRItem.YourItemName`.
4. Change fields such as name, description, value, target, usability, or healing/effect behavior.
5. Run the game and inspect the item in the menu and in battle if it is usable there.

Common fields in this script include item names, short menu descriptions, longer descriptions, values, targets, and replaceability/consumability behavior.

## Add A New Item

1. Open `scripts/scr_items_config/scr_items_config.gml`.
2. Add a new member to `enum DRItem`.
3. In `scr_iteminfo(itemid)`, add a new `case DRItem.NewItemName:`.
4. Set the item's display name, description, value, target, and effect behavior by following nearby item cases.
5. If the item needs an icon, use an existing `DRIcon` entry or add a new icon entry if the sprite sheet supports it.
6. Add the item to whatever inventory, shop, reward, or debug path should grant it.

Suggested enum style:

```gml
enum DRItem {
    // existing entries...
    MyModItem = 1000,
}
```

Use a high number for modded content if you want to avoid collisions with chapter content.

## Change A Weapon

1. Open `scripts/scr_weapons_config/scr_weapons_config.gml`.
2. Find `enum DRWeapon`.
3. Search for the weapon case in `function scr_weaponinfo(weaponid, character = -1)`.
4. Edit fields like weapon name, description, attack, defense, magic, value, ability text, icon, and character equip permissions.
5. Test the equipment menu with every character who can equip it.

Weapon equip permissions are character-specific. Existing cases set entries such as `weaponchartemp[DRCharacter.Kris]`, `weaponchartemp[DRCharacter.Susie]`, and so on.

## Add Armor

1. Open `scripts/scr_armors_config/scr_armors_config.gml`.
2. Add a new value to `enum DRArmor`.
3. Add a matching case in the armor info function.
4. Set defense, magic, value, icon, description, and equip permissions.
5. Add the armor to an acquisition path such as a chest, shop, test script, or starting inventory.

After adding armor, verify stat changes in the equipment menu and in battle damage calculations.

## Add Or Edit A Spell

1. Open `scripts/scr_spells_config/scr_spells_config.gml`.
2. Add or edit a value in `enum DRSpell`.
3. Update `function scr_spellinfo(spellid)`.
4. Set spell name, menu name, description, target type, TP cost, usability, and animation.
5. Wire the actual spell behavior through the spell runtime scripts and objects if it needs custom effects.

Useful related files:

- `scripts/scr_spell/scr_spell.gml`
- `objects/obj_spellphase`
- `objects/obj_pacifyspell`
- `objects/obj_rudebuster_anim`
- `objects/obj_spell_snowgrave`

## Add Or Edit A Hero

1. Open `scripts/scr_heroes_config/scr_heroes_config.gml`.
2. Review `enum DRHero` and `enum DRCharacter`.
3. Add or edit character data in the hero config functions.
4. Make sure the character has sprites, equipment compatibility, spell access, battle object behavior, and menu display data.
5. Check related equipment configs so the new character can equip appropriate weapons and armor.

Related objects include `obj_heroparent`, `obj_herokris`, `obj_herosusie`, `obj_heroralsei`, `obj_heronoelle`, and `obj_herostarwalker`.

## Add A Basic Encounter

1. Open `scripts/scr_enemy_config/scr_enemy_config.gml`.
2. Add an enemy to `enum DREnemy` if needed.
3. Add an encounter to `enum DREncounter`.
4. Define the enemy/encounter behavior in the config cases.
5. Use `scripts/scr_attack_config/scr_attack_config.gml` for bullet pattern IDs.
6. Use `scripts/scr_encounter/scr_encounter.gml` and `scripts/scr_turn/scr_turn.gml` as references for runtime behavior.
7. Trigger the encounter with `scr_battle(...)` from an object, room event, or debug/test path.

Test win, spare, tired, damage, party targeting, and cleanup. Battle bugs often hide at the end of the fight rather than the start.

## Add A Room

The safest way to add a room is through GameMaker.

1. Create the room resource in GameMaker.
2. Put it under the appropriate Custom room folder in the IDE.
3. Add world objects, collision objects, markers, doors, and transition objects.
4. Update `scripts/scr_rooms_config/scr_rooms_config.gml` if the room needs metadata.
5. Update save/room mapping in `scripts/scr_savefile/scr_savefile.gml` if the room needs to save/load by ID.
6. Add transitions or doors using existing `obj_door*` and `obj_dw_transition*` patterns.

Good reference rooms:

- `rooms/room_DARKbase_GMS2`
- `rooms/room_LIGHTbase`
- `rooms/room_dw_test`
- `rooms/room_lw_test`

## Make A Simple Cutscene

1. Create or duplicate a `mod_obj_cutscene_*` object in GameMaker.
2. In the object's create event, initialize local state and call setup helpers such as `scr_depth()` if needed.
3. Use `scr_cutscene_make()` from `scripts/scr_cutscene_commands/scr_cutscene_commands.gml` to create a cutscene master.
4. Queue commands using the same command arrays and style used by existing cutscene objects.
5. Use marker objects for positions instead of hard-coded coordinates when possible.

Useful cutscene command names visible in the command processor include:

- `delaycmd`
- `walk`
- `walkto`
- `walkdirect`

Related helper objects:

- `obj_cutscene_master`
- `obj_cutscene_delaycmd`
- `obj_move_actor`
- `obj_move_to_point`

## Change Text Or Dialogue

1. First check whether the text comes from a config script. Items, weapons, armor, and spells usually do.
2. For dialogue and writers, inspect `scripts/scr_text`, `scripts/texttype`, `scripts/msgset`, and `scripts/scr_nextmsg`.
3. Use `#` where existing strings use it for line breaks.
4. Test the line in-game at the same resolution and textbox style where it appears.

Related objects:

- `obj_writer`
- `obj_writer_stay`
- `obj_dialoguer`
- `obj_face`
- `obj_choicer_neo`
- `obj_choicer_old`

## Change Controller Button Prompts

1. Inspect `scripts/button_sprites/button_sprites.gml`.
2. Check the relevant `sprites/button_*` resources.
3. Update or add sprite resources in GameMaker.
4. Test with the input device style you changed, such as Xbox or PS4 prompts.

## Change A Shader Effect

1. Open the shader folder under `shaders/`.
2. Edit the `.fsh` fragment shader or `.vsh` vertex shader.
3. Keep the `.yy` metadata untouched unless you are changing the resource through GameMaker.
4. Test rooms or objects that use the shader.

Current shaders are `shd_dissolve`, `shd_fade`, `shd_grayscale`, `shd_hsl`, and `shd_hue`.

## Safer Testing Loop

For any mod:

1. Start from a test room or duplicate a simple room.
2. Add one change at a time.
3. Confirm the game starts.
4. Confirm the menu path works.
5. Confirm the gameplay path works.
6. Check save/load if the change affects rooms, inventory, party, flags, or chapters.

If something breaks after a config edit, re-check enum values, missing `break` statements in `switch` cases, and references to sprites/sounds/objects that do not exist.
