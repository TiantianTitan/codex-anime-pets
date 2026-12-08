# Mobai — Cheongsam skin, 2D edition

The same shaggy ivory dog from Petit Planet, dressed in a floral white
cheongsam with a woven straw hat, black sunglasses and a green-rimmed round fan.
The original Mobai companion's warm hand-drawn 2D style and stocky proportions
are preserved. The fan stays in his right paw; the peach flower stays on the
left side of the hem. His eyes remain hidden by the forelock and opaque lenses.

This is a separate skin package. Pet ID: `mobai-cheongsam`. It does not replace
the original `mobai` edition.

## Install

Extract the ZIP into one pet directory, with `pet.json` and `spritesheet.webp`
directly together:

- Linux / macOS: `~/.codex/pets/mobai-cheongsam/`
- Windows: `%USERPROFILE%\.codex\pets\mobai-cheongsam\`
- Custom location: `$CODEX_HOME/pets/mobai-cheongsam/`

Do not add another wrapping directory. Refresh and select the pet using the pet
controls available in your desktop version. Menu names and commands may change
between versions.

This package targets Codex Desktop. It does not provide mobile pet display,
mobile installation or cross-device syncing.

## Playback

The transparent lossless WebP v2 atlas contains nine animation states, one
neutral pose and sixteen clockwise look directions. Directional movement is a
gentle alternating march/trot; the non-directional `running` row represents
active task processing, not foot-running. Looking around uses the nose, muzzle
and head while keeping the sunglasses opaque.

Which poses are triggered, how long they play and when they return to idle
depend on the desktop client. Available artwork does not guarantee that every
action or direction is exposed by a particular version.

The local desktop package was identified as `26.1120.41243`. Its scheduling was
not measured for this release. Review animations use source-table durations,
not measured client playback. Package validation extracts to a temporary
isolated pet directory; it does not install or activate this skin in the app.

## Contents

- `pet.json` — identity and v2 sprite declaration
- `spritesheet.webp` — 1536 × 2288 atlas, 192 × 208 cells
- `README.md` — this guide

Unofficial fan-made companion. Mobai, Petit Planet and the original character
design belong to their respective rights holders.
