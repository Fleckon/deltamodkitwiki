# Dialogue And Text

Dialogue, menu writing, funny text, and text effects are spread across scripts and writer objects.

## Main Scripts

- `scripts/scr_text`
- `scripts/texttype`
- `scripts/msgset`
- `scripts/scr_nextmsg`
- `scripts/scr_speaker`
- `scripts/scr_funnytext`
- `scripts/draw_text_outline`
- `scripts/scr_charbox`
- `scripts/darkbox`

`scripts/texttype/texttype.gml` is one of the larger text-related scripts. `scripts/scr_cutscene_commands` also participates in dialogue indirectly by sequencing events around text.

## Main Objects

- `obj_writer`
- `obj_writer_stay`
- `obj_menuwriter`
- `obj_dialoguer`
- `obj_face`
- `obj_smallface`
- `obj_funnytext`
- `obj_choicer_old`
- `obj_choicer_neo`

## Practical Notes

- Menu and dialogue strings often use `#` as an in-string line break marker.
- Item, weapon, armor, and spell menu text usually comes from config scripts rather than writer objects directly.
- Speaker and face behavior is likely coordinated through `scr_speaker`, face objects, and dialogue state variables.
