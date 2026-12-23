# Security review of the pack

**Since 2026-12-23 no file in the pack contains a script.** Open-source Roblox packs often carry backdoors: scripts that
hand control of your game to someone else. The first edition of this pack was scanned and the bad scripts were cleaned,
but a scan can miss things. This edition removes the question: every script is empty.

## What was done
- **6,288 scripts emptied** in 139 files. Each script is still there under its old name, holding one comment, and is
  disabled where its type allows it, so the paths and instance numbers in the library cards still fit.
- **867 code snippets emptied** in text values (Moon Animator stores event code there).
- **26 files left out** because they were only code: two Studio plugins (`BloodifyPlugin.rbxmx`, `14328968969.rbxm`)
  and 24 modules or script systems, such as `PacketPlus.rbxm`, which could update itself. `PACK.md` lists them.
- **Switched off** in every place file: web requests (`HttpEnabled`) and package auto-update.
- Nothing else changed: every instance, attribute and other property is the same, checked by decoding each file before
  and after. All 1,188 library cards cut the same effect out of the old and the new files.

## What the first edition had
All of this is gone:

| File | Finding |
|---|---|
| `November 2023/ANINE FX.rbxl` | A backdoor: a hidden Script `Fix` inside a rig that ran `require(3667797501)` and `require(3664252382)`, remote modules whose owner can change them at any time (cleaned in the first edition) |
| `November 2023/VFX__trash_fireball_1_month_and_1_week_progression.rbxl` | Plugin-virus markers: 3 hidden Scripts (`Fix`, `LoadCharacter`, `Welding`) with `_G.AC = getfenv()` (cleaned in the first edition) |
| `190 OS/Ranked.rbxl` | A Discord webhook token (removed in the first edition). Also admin commands for the members of one Roblox group, a server-location lookup (ip-api.com) and a web-proxy module |
| `November 2023/some back normal combat stuff.rbxl` | An HD Admin loader: `require(3239236979)`, remote code that updates itself |
| `important (cool) rbx (Nov 2023)/Testing_ServerNote_in_desc.rbxl` | A whole game: loads scripts by asset id, has a fixed admin list, teleports players to other places |

Five files saved from live games with an exploit SaveInstance tool were never in the pack (`PACK.md`).

## What is still not in our hands
- **Asset ids.** Textures, meshes, sounds and animations load from Roblox by id. They are not code, but they are other
  people's uploads and can change or disappear.
- **Package links.** A few files keep a link to the package they came from, with auto-update off. If you choose "Get
  latest" on one in Studio, its owner's current version is downloaded, scripts included.
- **The 8 Blender files** hold no scripts, drivers or linked files. Keep Blender's "Auto Run Python Scripts" off anyway.
- No scan can prove that a file is harmless. ClamAV finds nothing in the zip; that only rules out known malware.

## If you used the first edition
- Files from it can hold scripts. Before you publish a place built from them, search it for `require(` with a number,
  `getfenv`, `loadstring`, `InsertService`, webhooks, and scripts in odd places (inside rigs, Terrain, effect parts).
- If you used the original, uncleaned files from elsewhere, also search for scripts named `Fix`, `LoadCharacter` or
  `Welding`, and for `require(3667797501)`.

## Check it yourself
`python3 -I kit/scripts/vfx_catalog.py <pack folder> <out>`, then look at `files.json` (`suspicious` is empty for every
file). `kit/scripts/rbxdump.py <file> --scripts <dir>` writes every script of a file as text.
