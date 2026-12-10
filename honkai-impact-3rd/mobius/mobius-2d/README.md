# Mobius · 2D

Mobius from Honkai Impact 3rd, with pale green curls, mint eyes and her black-and-gold crown. This edition wears her original white-and-black outfit.

Pet ID: `mobius` · Codex Desktop v2 · 9 animation states · 16 look directions

## Install

Extract the ZIP directly into your pet directory:

- Linux/macOS: `~/.codex/pets/mobius/`
- Windows: `%USERPROFILE%\.codex\pets\mobius\`
- Custom `CODEX_HOME`: `<CODEX_HOME>/pets/mobius/`

The result should be:

```text
pets/mobius/
  pet.json
  spritesheet.webp
  README.md
```

Do not leave an extra wrapping folder above `pet.json`.

The documented flow for Desktop 26.1007.21434 was **Settings → Pets → Refresh**, select the character, then `/pet`. Menus and commands may differ in newer versions. The local build was validated against the v2 package contract; it was not installed or activated during production.

## Animation notes

The transparent 1536 × 2288 atlas uses 192 × 208 cells. It contains idle, right and left running, greeting, jumping, failure, waiting, task work and review, plus 16 clockwise look directions and a neutral cell.

Task work is a planted concentration gesture, not locomotion. Idle uses comfortably open eyes. The greeting raises an empty hand beside her cheek; no extra tools or props appear.

Source-table animation previews were checked for this build. Actual scheduling, transition timing and repeat behavior in Desktop 26.1120.41243 were not measured; a repeating preview does not promise that every app state repeats continuously. When and whether a look direction is triggered is controlled by the app.

Custom pet packages currently support the Codex desktop app. The Codex mobile app cannot display these pets; mobile installation and cross-device pet syncing are not supported.

This is a fan-made character pet. The character and original design belong to their respective owners.
