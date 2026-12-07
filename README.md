# GTA VI Native DB

Script native database for **Grand Theft Auto VI**: every native's 64-bit hash, its handler, and the name, parameters and return type where known.

**Updated 28 November 2026.**

## Files

| File          | Contents                                                                 |
|---------------|--------------------------------------------------------------------------|
| `natives.json`| All natives grouped by namespace (same idea as the GTA V native DBs)     |
| `natives.tsv` | The same data as one flat table                                          |
| `natives.h`   | C++ wrappers for the named natives (`PLAYER::GET_PLAYER_PED(...)`)        |
| `names/`      | Game name tables: weapons, loadouts, vehicles, vehicle presets, ped models, clothing, animations (see [Names](#names)) |

`natives.json` layout:

```json
{
  "PLAYER": {
    "0x2DFE46C8D8A0DAA1": {
      "name": "GET_PLAYER_PED",
      "confidence": "confirmed",
      "params": [ { "type": "int", "name": "player", "comment": "(0 or 255 = local)" } ],
      "return_type": "Entity",
      "ps5_handler": "0x6C7C270",
      "build": "PS5 01.002.001"
    }
  }
}
```

## Status

| | Count |
|---|---|
| Natives (hash + handler) | 6,649 |
| Named | 229 |
| Confirmed in game | 20 |

`confidence` is one of:
- `confirmed`: called in game and does what the name says
- `likely`: named from what the handler does; matches the GTA V native of that name
- `guess`: best guess from the handler; check before relying on it
- `unnamed`: hash and handler only; `comment` has the argument slots the handler reads

Unnamed natives use the name `_0x<HASH>` and sit in the `UNKNOWN` namespace.

## Names

Name tables for hashes the game uses, so a hash in a native call can be turned back into a readable name. They come from the **Xbox Series build 1.0.2.1**, which has the same game data as PS5 01.002.001 but keeps the name strings the PS5 files strip out. Every hash is computed from the name, so the tables only hold names that hash back to the right value.

| File | Rows | Columns | Hash |
|------|-----:|---------|------|
| `names/weapons.tsv` | 687 | weapon, joaat, display | joaat32 of the lower-case name |
| `names/loadouts.tsv` | 569 | loadout, joaat, weapons_display, weapon_presets | joaat32 |
| `names/vehicles.tsv` | 329 | model, mm3_lo64, label, display | model: MurmurHash3 x64_128 (seed 0, lower-case), low 64 bits |
| `names/vehicle_presets.tsv` | 404 | joaat, name, display | joaat32 |
| `names/ped_models.tsv` | 610 | mm3_lo64, model, label | MurmurHash3 x64_128 low 64 bits |
| `names/clothing.tsv` | 9,704 | kind, joaat, name | joaat32 (kind = category, piecetype, piece or drawable) |
| `names/anims.tsv` | 157,962 | dict, joaat_dict, clip, joaat_clip | joaat32 of the lower-case dictionary / clip name |

Notes:
- **Two hash types:** models (peds, vehicles) use a 64-bit hash: MurmurHash3 x64_128, seed 0, of the lower-case name, low 64 bits. Most other names (weapons, loadouts, presets, clothing, animation dictionaries and clips) use the usual 32-bit joaat of the lower-case name.
- **Ped models:** 610 of the game's 2,714 ped models are named so far. They include the story characters, the two players, animals and some ambient peds. The rest have no name string in the game files.
- **Clothing:** only the six category names that could be checked are listed. Guessed category names are left out.
- **Animations:** `TASK_PLAY_ANIM` and the anim-dictionary natives take the joaat of the dictionary and clip names.

## Notes

- **Hashes:** each native handler writes its own 64-bit hash when called with a negative argument count, so the hash list comes straight from the handlers. The hashes match other platforms of the game.
- **Handlers:** `ps5_handler` is the handler's static address (image base 0) in the PS5 build **PPSA38500 01.002.001**. Other builds and platforms have different addresses but the same hashes.
- **Calling convention:** a handler takes one context pointer: `{ u64* args; void* result; int32 argCount; }`. Arguments are 8-byte slots. Entity references and `Vector3` are 16 bytes and take two slots.
- Some natives need a running script context (the current script thread) and do nothing without one.

## Contributing

Found what an unnamed native does, or confirmed a `likely` / `guess`? Open an issue or pull request with the hash, the name, the parameters and how you tested it.

## Credits

- Native research: **XeMo**
- Discord: https://discord.gg/J7uw733jUc
- Ko-fi: https://ko-fi.com/xemonet

If you use this data, credit XeMo and link this repository.

## Legal

Unofficial fan research. Not affiliated with, endorsed, sponsored or approved by Rockstar Games, Take-Two Interactive or Sony Interactive Entertainment. Grand Theft Auto and GTA are trademarks of their respective owners. This repository contains no game code or game files, only hashes, addresses and names. For use with a copy of the game you own, offline story mode only.
