# Room Index

The project currently has 12 room resources.

## Startup, Menu, And System

- `ROOM_INITIALIZE`
- `PLACE_LOGO`
- `PLACE_MENU`
- `PLACE_FAILURE`
- `room_intro`
- `room_gameover`

## Base And Template Rooms

- `room_DARKbase_GMS2`
- `room_LIGHTbase`

## Dark World Rooms

- `room_dw_castle_area_1`
- `room_dw_test`

## Light World Rooms

- `room_lw_test`

## Story/Presentation

- `room_legend`

## Practical Notes

Room routing and room ID mapping are likely controlled by `scripts/scr_rooms_config` and `scripts/scr_savefile`. If a new room needs to participate in saving, loading, doors, or chapter flow, update those scripts as well as the room resource itself.
