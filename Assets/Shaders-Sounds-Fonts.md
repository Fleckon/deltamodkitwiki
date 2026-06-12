# Shaders, Sounds, Fonts

## Shaders

The shader folder contains five shader resources:

- `shd_dissolve`
- `shd_fade`
- `shd_grayscale`
- `shd_hsl`
- `shd_hue`

Each shader has:

- `.vsh` vertex shader
- `.fsh` fragment shader
- `.yy` GameMaker metadata

## Sound Organization

Sound resources include `.yy` metadata plus audio files. Many resources are named for direct gameplay usage:

- text voices: `snd_text`, `snd_txtsus`, `snd_txtsans`, and related `snd_txt*` resources
- menu and selection: `snd_select`, `snd_menumove`, `snd_cantselect`, `snd_error`
- battle/effects: `snd_damage`, `snd_heal`, `snd_spare`, `snd_spellcast`, `snd_rudebuster_hit`, `snd_rudebuster_swing`
- world/transition: `snd_dooropen`, `snd_doorclose`, `snd_dtrans_*`

## Fonts

The repo has six GameMaker font resources under `fonts/`. The README also requires an external `8bitoperator_jve.ttf` file in `datafiles`.

If text rendering looks wrong, check both the GameMaker font resources and the external font file first.
