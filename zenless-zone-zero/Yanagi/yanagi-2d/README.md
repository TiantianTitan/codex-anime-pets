# Yanagi — 2D

Pink hair, violet eyes behind black glasses, and her white-and-teal Section 6 uniform in the collection's fine-line anime chibi style.

This Codex Desktop v2 package includes nine animation states, a neutral frame and sixteen look directions. The transparent atlas is 1536 × 2288, with 192 × 208 cells.

## Install

Extract the ZIP contents directly into the pet's directory:

- Linux/macOS: `~/.codex/pets/yanagi/`
- Windows: `%USERPROFILE%\.codex\pets\yanagi\`
- Custom `CODEX_HOME`: `<CODEX_HOME>/pets/yanagi/`

The directory must directly contain `pet.json`, `spritesheet.webp` and this README, without another wrapping folder.

The locally documented Desktop 26.1007.21434 flow is **Settings → Pets → Refresh**, select the pet, then `/pet`. Reconfirm menu labels and commands for your version.

## Runtime notes

The production environment was Codex Desktop 26.1120.41243. Source-table animation timing was used for previews; this client's triggers, repeat limits and transition timing were not measured. The app decides when each state or look direction appears.

Package layout was validated using a temporary `CODEX_HOME`. Production did not install or activate this pet in the user's app.
