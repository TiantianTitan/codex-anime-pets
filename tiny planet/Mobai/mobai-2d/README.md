# Mobai — 2D edition

Mobai from Petit Planet, with shaggy ivory fur, a jade-green jacket and a small
brown cap. Warm hand-drawn linework and softly painted colors follow the supplied
2D illustration. The long forelock intentionally covers both eyes; looking
around is expressed through the nose, muzzle and head. This edition uses the
empty-paw standing outfit.

A transparent lossless WebP v2 atlas with nine animation states, one neutral pose
and sixteen clockwise look directions. Pet ID: `mobai`.

## Install

Extract the ZIP into one pet directory, with `pet.json` and `spritesheet.webp`
directly together:

- Linux / macOS: `~/.codex/pets/mobai/`
- Windows: `%USERPROFILE%\.codex\pets\mobai\`
- Custom location: `$CODEX_HOME/pets/mobai/`

Do not add another wrapping directory. Refresh and select the pet using the pet
controls available in your desktop version. Menu names and commands may change
between versions.

This package targets Codex Desktop. It does not provide mobile pet display,
mobile installation or cross-device syncing.

## Playback

The v2 atlas contains all listed states and directions. Which ones are triggered,
how long they play and when they return to idle depend on the desktop client's
event handling; available poses do not guarantee exposure of every action or
direction. Directional movement uses a gentle alternating march/trot, and the
non-directional `running` state depicts task processing, not foot-running.

The local desktop package was identified as `26.1120.41243`. Its scheduling was
not measured for this release. Review animations use source-table durations,
not measured client playback. Package validation extracts to a temporary isolated
pet directory; it does not install or activate this pet in the user's app.

## Contents

- `pet.json` — identity and v2 sprite declaration
- `spritesheet.webp` — 1536 × 2288 atlas, 192 × 208 cells
- `README.md` — this guide

Unofficial fan-made companion. Mobai, Petit Planet and the original character
design belong to their respective rights holders.
