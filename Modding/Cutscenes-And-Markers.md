# Cutscenes And Markers

The repo includes example custom cutscene objects and marker objects for positioning actors.

## Example Mod Objects

The custom/mod-facing objects are prefixed with `mod_obj_`.

- `mod_obj_battletest`
- `mod_obj_cutscene_fountain`
- `mod_obj_cutscene_starwalker_get`
- `mod_obj_die`
- `mod_obj_marker_a` through `mod_obj_marker_z`

`mod_obj_cutscene_fountain` has `Create_0.gml` and `Step_0.gml` event code. Its create event initializes depth, a state counter, and a `go_to_dark_world` flag.

## Cutscene Command Script

The main command processor is `scripts/scr_cutscene_commands/scr_cutscene_commands.gml`.

Important functions:

- `scr_cutscene_make()` creates `obj_cutscene_master`, attaches the calling object as `master_object`, and returns the cutscene master instance.
- `scr_cutscene_commands()` interprets queued command names such as `delaycmd`, `walk`, `walkto`, and `walkdirect`.

The command processor uses arrays such as `command_actor`, `command_arg1`, `command_arg2`, and so on. Commands can run instantly or create helper objects like `obj_move_actor`, `obj_move_to_point`, and `obj_cutscene_delaycmd`.

## Marker Objects

Markers appear in two groups:

- `mod_obj_marker_*` for custom marker examples.
- `obj_marker*` and `obj_markerAny` for engine/world marker behavior.

Markers are useful for cutscene placement because commands can walk to or align around existing instances instead of hard-coding every coordinate.

## Related Scripts And Objects

- `scripts/scr_marker`
- `scripts/scr_move_to_point_over_time`
- `scripts/scr_facing_letter_to_number`
- `scripts/scr_actor_facing`
- `scripts/scr_set_facing_sprites`
- `objects/obj_cutscene_master`
- `objects/obj_cutscene_maker`
- `objects/obj_cutscene_delaycmd`
- `objects/obj_move_actor`
- `objects/obj_move_to_point`
- `objects/obj_actor`
