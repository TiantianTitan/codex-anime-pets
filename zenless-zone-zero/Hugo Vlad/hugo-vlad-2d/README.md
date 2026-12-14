# Hugo Vlad · 2D

A Codex Desktop companion based on Hugo Vlad’s indigo tailcoat, golden ponytail and mismatched eyes from Zenless Zone Zero.

- Pet ID: `hugo-vlad`
- Sprite version: `2`
- Transparent atlas: `1536 × 2288`, `192 × 208` per cell
- Nine animation states, sixteen look directions, and a separate neutral pose

## Use on Codex Desktop

Extract `pet.json` and `spritesheet.webp` directly into one folder named `hugo-vlad`:

- macOS / Linux: `~/.codex/pets/hugo-vlad/`
- Windows: `%USERPROFILE%\.codex\pets\hugo-vlad\`
- Custom `CODEX_HOME`: `CODEX_HOME/pets/hugo-vlad/`

There should be no extra folder between `hugo-vlad` and `pet.json`. On the previously tested Desktop `26.1007.21434`, open **Settings → Pets**, choose **Refresh**, select Hugo Vlad, then use `/pet`. Menu labels may vary by version. This package was validated via a temporary Codex Home, not installed or activated in the Desktop client.

Desktop controls which animations and look directions are triggered. Packaged poses and source-table previews do not guarantee a particular playback cadence or interaction in any client version.
