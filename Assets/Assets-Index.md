# Assets Index

The project contains a large asset library, mostly sprites and sounds.

## Asset Counts

| Area | Top-level resources | Files |
| --- | ---: | ---: |
| `sprites` | 474 | 3890 |
| `sounds` | 69 | 138 |
| `fonts` | 6 | 15 |
| `tilesets` | 2 | 4 |
| `shaders` | 5 | 15 |

## Sprites

Sprites use one directory per resource. Each sprite directory usually contains:

- one `.yy` metadata file
- one or more frame `.png` files
- a `layers/` subfolder containing layer images by UUID

Common prefixes:

- `spr_` for characters, effects, UI, bullets, and gameplay sprites
- `bg_` for background imagery
- `button_` for controller button prompts

## Sounds

Sounds use one directory per resource. Each sound directory usually contains:

- one `.yy` metadata file
- one `.wav` or `.ogg` audio file

Common examples include menu sounds, battle sounds, text blips, spell effects, and transition audio.

## Tilesets

Current tilesets:

- `tilesets/bg_tiles_castle_tileset`
- `tilesets/bg_dw_rounded_edges_tileset`

Each has a `.yy` resource file and an `output_tileset.png`.

## Datafiles

Current datafile:

- `datafiles/TILES_tiledata.csv`

Expected external datafiles from setup:

- `datafiles/8bitoperator_jve.ttf`
- `datafiles/mus/`
