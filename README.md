# The epic dungeon

The biggest Remixed Pixel Dungeon mod: a full-length campaign (depth 1-40+)
across custom regions — dworf town/library/sewers, spider & ice castles,
goo kingdom, nightmare lands, City of Tears, greed vault — with 400+ mob
kinds, 20+ custom level generators ("Ginerators"), boss scripts, scripted
rooms, and a level-object driven town. Author: Orange (active through
2025-10). Mirrored and maintained here by NYRDS.

- **Distributed version:** v48 (zip `The_epic_dungeon_v48.zip`); this repo is
  the zip **plus** local engine-compat fixes (ahead of the zip — see fix
  history; the zip also still carries the removed multiplayer experiment
  scripts, deleted here on purpose)
- **Layout:** flattened — repo root IS the mod content root
- **Engine requirement:** recent master (kind-string entities, ItemFactory);
  compat gates live in the scripts

## Live-testing

```bash
bash ../../mod_compat_sweep.sh
TARGETS=the_epic_dungeon bash /path/to/remixed-dungeon/tools/mod_levels_test.sh
```

Boot gate: 403 kinds construct, 0 ctor fails. Bot battery sweeps its floors.

## Directory structure

| Path | Role |
|---|---|
| `version.json` | mod manifest |
| `levelsDesc/Dungeon.json` | level registry: 189 entries (regular floors, region hubs, boss arenas `KindLevel/`, `BossLevel/`), per-level `kind` (incl. custom generator kinds), `music`, `script` (actor), `noBuild`/`nMobs` flags |
| `levelsDesc/KindLevel/*.json`, `BossLevel/*.json` | generator-fed floor params + boss arenas. `KindLevel/BlueWombLevel.json` has `"map":[]` **by design** — `noBuild:true` + the `scripts/actors/Levels/BlueWombLevel.lua` generator builds the floor at runtime (the linter's 0-cells warning is informational) |
| `levelsGinerators/` | level registry chapters for generator floors |
| `mobsDesc/*.json` + `mobsDesc/<region>/` | 35+ mob desc chapters (dworf, spider, ice, goo, blue-womb, nightmare…), most with `scriptFile` |
| `spritesDesc/` | 269 sprite descs |
| `scripts/lib/` | mod core: `epicClasses.lua` (RPD facade), `MobAi.lua` (mob base), `Rooms.lua` (413 room painters), `Objects.lua` (level objects), `Ginerator.lua` + `Gineratorr.lua` (floor generators), `room.lua`, `dopClasses.lua`, `helmet.lua`, `wand.lua`, vendored `ltn12.lua`/`copy.lua`, `Server.lua`/`Process.lua`/`GineratorDebag.lua` (leftover debug/multiplayer libs — partially orphaned) |
| `scripts/actors/` | per-level actor scripts: `Levels/` (level behavior), `Ginerators/` (generator drivers), `town/`, `Spawner.lua`, effects |
| `scripts/ai/`, `bosses/`, `miniBosses/`, `mobs/`, `npc/` | per-mob AI + boss fight scripts |
| `scripts/items/`, `spells/`, `buffs/`, `effects/`, `traps/`, `objects/`, `rooms/`, `userServices/`, `startup/` | the rest (~893 lua files total) |
| `levelObjects/` | 326 custom level-object descs + tiles (`RatTile*`, `BanditTile*`, `IceTile*`, `Table*`, `Anvil`, banners…) |
| `sound/` | 48 audio files; the registry's `Lava/BanditLevel/CrabLevel/MehanicLevel/DworfSewerLevel.ogg` rows were removed 2026-12-20 (those files ship nowhere — dead refs) |
| `backgrounds/`, `tiles_*.png`, `water_*.png` | region tilesets (`tiles_dworf_*`, `tiles_spider_castle*`, `tiles_goo*`, `tiles_blue_womb`, `tiles_city_of_tears`…) |
| mob pngs at root | ~250 bare-name sheets referenced by `mobsDesc`/`spritesDesc` |
| `strings_en.json`, `strings_ru.json` | EN/RU strings, `[key, value]` per line |

## Engine integration notes

- `scripts/User` (required by the removed `scripts/lib/Debag.lua`) ships
  nowhere; Debag itself was never required by live code and was deleted
  2026-12-20. `Server.lua`/`Process.lua`/`GineratorDebag.lua` stay — still
  required by live scripts.
- Battle music `ost_boss_1_fight.ogg` resolves only with the HiFiDLC audio
  mod installed (deliberate DLC split).
- `epic dungeon/levelsDesc/Dungeon.json` in the zip is strict-JSON-invalid
  (trailing commas) but engine-accepted; this repo's copy is strict.

## Fix history (local maintenance line)

- 2026-09-10: repaired author lua breakage (lib/Objects `addObject`,
  lib/Rooms 111-line stray paste, lib/Gineratorr missing `end`, Gun
  scripts stray `"`), force-synced remote `main` = `master` = zip v48.
- 2026-12-12: hunger-constants compat (`BuffFactory.HUNGER_*`), batch-19
  buff compat (`RPD.Buffs` kind strings), removed leftover multiplayer
  experiment scripts.
- 2026-12-20 QA round: deleted orphaned `scripts/lib/Debag.lua` (broken
  `require "scripts/User"`), stripped 18 dead `music` refs from the level
  registry. Boot gate PASS (403 kinds, 0 ctor fails).
