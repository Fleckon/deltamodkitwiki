# World And Rooms

World logic covers actors, rooms, doors, transitions, markers, interactables, save points, and Light/Dark World switching.

## Main Scripts

- `scripts/scr_rooms_config`
- `scripts/scr_change_world`
- `scripts/scr_shared_overworld`
- `scripts/scr_interact`
- `scripts/scr_actor_facing`
- `scripts/scr_set_facing_sprites`
- `scripts/scr_marker`
- `scripts/scr_facing_letter_to_number`
- `scripts/scr_save_point_text`
- `scripts/scr_darksize`
- `scripts/scr_screen_border`

## Main Objects

World object groups include:

- Actors and characters: `obj_actor`, `obj_mainchara`, `obj_caterpillarchara`, `obj_darkener`, `obj_npc_room`
- Doors: `obj_doorparent`, `obj_doorA`, `obj_doorB`, `obj_doorC`, `obj_doorD`, `obj_doorE`, `obj_doorF`, `obj_doorW`, `obj_doorX`, `obj_doorAny`
- Transitions: `obj_dw_transition`, `obj_dw_transition_interactable`, `obj_dw_transition_line`, `obj_dw_transition_particle`, `obj_dw_leave`
- Collision and interaction: `obj_interactable`, `obj_interactablesolid`, `obj_solidblock`, `obj_soliddark`, `obj_battlesolid`
- Markers: `obj_marker`, `obj_markerAny`, `obj_markerA`, `obj_markerB`, `obj_markerC`, `obj_markerD`, `obj_markerE`, `obj_markerF`, and custom marker variants.
- Save: `obj_savepoint`, `obj_savemenu`

## Rooms

The room list is small and mod-friendly. See [Room Index](../Reference/Room-Index.md) for all room resources.

Template/base rooms include `room_DARKbase_GMS2`, `room_LIGHTbase`, and initialization/menu/logo rooms. Test rooms include `room_dw_test` and `room_lw_test`.
