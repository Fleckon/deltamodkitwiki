# Save And Chapter Flow

Save and chapter handling is centered in `scripts/scr_savefile/scr_savefile.gml`, one of the largest scripts in the project.

## Main Save Functions

`scr_savefile.gml` defines helpers for:

- completed chapter checks
- secret boss result checks
- chapter skip flags
- INI read/write helpers
- save and load processes
- temporary save/load
- room ID mapping

Notable functions include `scr_save`, `scr_saveprocess`, `scr_load`, `scr_tempsave`, `scr_tempload`, `scr_get_room_by_id`, and `scr_get_id_by_room_index`.

## Related Scripts

- `scripts/scr_chapter_config`
- `scripts/scr_gamestart`
- `scripts/scr_load_previous_chapter`
- `scripts/scr_rooms_config`
- `scripts/scr_gameover`

## Related Objects

- `obj_initializer2`
- `obj_savepoint`
- `obj_savemenu`
- `obj_gameover_init`
- `obj_gameoverbg`
- `obj_darkcontroller`
- `obj_overworldc`

## Modding Warning

Save logic tends to be high risk because it touches global state, room routing, chapter progression, and persistent files. When changing it, test new saves, old saves, temporary saves, room transitions, and chapter boundary behavior.
