# Setup

DELTAModKit is a GameMaker Studio 2 project. Open `DELTAModKit.yyp` in GameMaker after preparing the required data files.

## Required GameMaker Version

The upstream README says this project targets GameMaker Beta `Beta v2024.1400.0.838` and may not work in non-beta versions.

## Required External Files

The repo intentionally does not include every runtime asset. Before opening or running the project:

1. Create `datafiles` in the project root if it does not exist.
2. Put `8bitoperator_jve.ttf` at `datafiles/8bitoperator_jve.ttf`.
3. Copy the `mus` folder from a local DELTARUNE Steam install into `datafiles/mus`.
4. Open `DELTAModKit.yyp` in GameMaker.

This repo currently has `datafiles/TILES_tiledata.csv`, but not the font or `mus` folder described above.

## Project Files

- `DELTAModKit.yyp` is the GameMaker project file.
- `DELTAModKit.resource_order` stores editor folder order hints.
- `README.md` has upstream usage and attribution notes.
- `.gitattributes` and `.gitignore` contain repository rules.

## Attribution And Scope

The README states that this is a modding base and does not permit piracy of DELTARUNE Chapters 3 and 4. It also attributes most sprites and code in the repository to Toby Fox and Royal Sciences LLC.
