# Repository Layout

The root folders are standard GameMaker resource folders plus a small `datafiles` area.

| Path | Purpose |
| --- | --- |
| `scripts/` | GML functions, enums, system logic, configs, and compatibility helpers. |
| `objects/` | GameMaker objects with event GML files and `.yy` metadata. |
| `rooms/` | Room resources and room metadata. |
| `sprites/` | Sprite metadata, frame images, and per-layer images. |
| `sounds/` | Sound metadata plus `.wav` or `.ogg` audio files. |
| `shaders/` | GLSL shader resources with `.vsh`, `.fsh`, and `.yy` files. |
| `fonts/` | GameMaker font resources. |
| `tilesets/` | Tileset metadata and tileset images. |
| `options/` | GameMaker platform and build options. |
| `datafiles/` | Runtime files copied alongside the game, including external assets. |
| `Wiki/` | This local Markdown wiki. |

## Size Snapshot

| Area | Top-level resources | Files |
| --- | ---: | ---: |
| `scripts` | 104 | 208 |
| `objects` | 186 | 599 |
| `rooms` | 12 | 12 |
| `sprites` | 474 | 3890 |
| `sounds` | 69 | 138 |
| `shaders` | 5 | 15 |
| `fonts` | 6 | 15 |
| `tilesets` | 2 | 4 |
| `datafiles` | 0 | 1 |
| `options` | 10 | 43 |

## Naming Patterns

- `scr_*_config` scripts are the main modular data definitions.
- `mod_obj_*` objects are custom example or mod-facing objects.
- `obj_*` objects are engine, world, battle, menu, effect, or compatibility objects.
- `spr_*`, `snd_*`, `shd_*`, and `bg_*` prefixes identify sprites, sounds, shaders, and backgrounds.
