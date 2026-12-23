# The pack: what is in it

Download: the release archive **Roblox VFX open-source pack** ([release `pack-v1`](https://github.com/Frxctured/roblox-vfxmith/releases/tag/pack-v1), 455 MB unpacked). Agents and scripts get it with `python3 kit/scripts/get_pack.py` (downloads, checks the SHA-256 and unpacks; `--link <folder>` uses a copy you already have). Folder layout is the original collection's (by the month the files were shared). Full per-file list: `pack_manifest.csv` (path, size, status, number of effects found, VFX Forge use, notes).

| | Files |
|---|---|
| Included as shared | 402 |
| Included, scripts emptied or otherwise cleaned (`SECURITY.md`) | 148 |
| Left out: byte-identical duplicates | 16 |
| Left out: not open source | 6 |
| Left out: only code (plugins, modules) | 26 |

By type: .rbxm 335, .rbxl 119, .png 85, .blend 8, .obj 3.

**No file in the pack contains a script.** All 6,288 scripts were emptied; the effects, their attributes and their paths are unchanged. Effects that were driven by their own scripts keep their emitters, beams and meshes but no longer play by themselves.

The Roblox files hold about 1,900 distinct effects (emitter/beam/trail groups); `catalog/effects.csv` lists them with tags and layer counts, and `gallery/effects/` shows 75 of them frame by frame; `library/cards/` describes about 1,200 layer by layer (`kit/scripts/rbxcut.py --id <card id> --studio` cuts any of them, scripts removed, into Studio to watch).

## How to use the files safely
- Open a `.rbxm` by dragging it into Studio (or Model > Import), a `.rbxl` with File > Open. The scripts are empty, so nothing from the pack runs when you press Play; `SECURITY.md` says what is left.
- Most effects are driven by attributes on the emitters (`EmitCount`, `EmitDelay`, `EmitDuration`): call `emitter:Emit(emitter:GetAttribute("EmitCount"))` after `EmitDelay`. The full conventions (also VFX Forge's) are in `knowledge/os-conventions.md`.
- Texture ids in the effects are other people's uploads: see `THIRD_PARTY.md`.

## Cleaned

| File | What changed |
|---|---|
| 190 OS (Oct 2024-Mar 2026)/Astral Sword.rbxl | 120 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Black White.rbxl | 26 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/Both 3D crack Methods.rbxl | 4 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/CREATIONAURA.rbxm | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/Chara Giveaway.rbxm | 10 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/ChildEmporerVFX.rbxm | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Cinnamon.rbxl | 75 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Domain-OpenSource.rbxl | 12 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/EVENT PLACE.rbxl | 36 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Emote System.rbxm | 3 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/ExplosionVFX.rbxm | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/Fireboom.rbxl | 56 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Knockoff sols rng aura.rbxl | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/Meteorite of Astel.rbxl | 3 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Mildly wet projectiles.rbxl | 119 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Missile Sequence.rbxm | 13 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/NukeKaboom.rbxl | 9 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/OS with cool stuff in it.rbxl | 48 scripts emptied, 7 code snippets in text values emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Place1.rbxl | 7 scripts emptied, 10 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/Purple arcane showcase.rbxm | 13 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Ranked.rbxl | 840 scripts emptied, web requests or package auto-update switched off; Discord webhook token removed |
| 190 OS (Oct 2024-Mar 2026)/Samurai.rbxl | 121 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/Sancho Set.rbxl | 10 scripts emptied, 35 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/Sandevistan_AFTERIMAGES.rbxl | 46 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/SkyboxAnimatorV3.rbxm | 6 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Star or Constellation Trail Effect.rbxm | 3 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Stylized Fireball Explosion.rbxl | 3 scripts emptied, 2 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/TesseractAnimator(Beam_Variant).rbxm | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/TesseractAnimator.rbxm | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/Unfinished.rbxm | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/VFX_MASTERSTUDY.rbxl | 1 script emptied, 10 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/Vergil.rbxm | 9 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/World Shatterer (1).rbxm | 7 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/abyss dragon.rbxl | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/bloody orbs.rbxl | 130 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/christmaswowwowow.rbxl | 1 script emptied, 10 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/dragonorbzz.rbxl | 138 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/hole.rbxl | 3 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/idk what this is.rbxl | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/king goku is the best cutscene.rbxm | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/kuruhohitsugi os.rbxl | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/lightningburst.rbxl | 23 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/lightningos.rbxl | 6 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/lilac burst.rbxl | 11 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/monarch (1).rbxm | 6 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/negative highlights.rbxl | 11 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/oragnecubething.rbxm | 3 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/pizza sword.rbxm | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/raiden.rbxm | 1 script emptied |
| 190 OS (Oct 2024-Mar 2026)/reversalredOS.rbxl | 1 script emptied, 7 code snippets in text values emptied |
| 190 OS (Oct 2024-Mar 2026)/skunera OS.rbxl | 7 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/suppp.rbxm | 2 scripts emptied |
| 190 OS (Oct 2024-Mar 2026)/takebeams.rbxl | 1 script emptied, 8 code snippets in text values emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/test.rbxl | 26 scripts emptied, web requests or package auto-update switched off |
| 190 OS (Oct 2024-Mar 2026)/zzzanimpractice.rbxl | 4 scripts emptied |
| 2026 OS Jan-April (part 2)/BeamTrails V2.rbxm | 2 scripts emptied |
| 2026 OS Jan-April (part 2)/BloodPools-Update2.rbxm | 4 scripts emptied |
| 2026 OS Jan-April (part 2)/FrostOs.rbxm | 4 scripts emptied |
| 2026 OS Jan-April (part 2)/JJS Domain Warn Module Giveaway.rbxm | 7 scripts emptied |
| 2026 OS Jan-April (part 2)/MintBlood.rbxm | 5 scripts emptied |
| 2026 OS Jan-April (part 2)/MoltenSlashes.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/Neon twig wing things by dull'.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/SakuraFabukiTree.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/SlammerHammerOS.rbxm | 24 scripts emptied |
| 2026 OS Jan-April (part 2)/ToolboxMeshes.rbxm | 2 scripts emptied; junk removed: 2 copies of the old Roblox chat script hidden inside GravityBallShockwave meshes |
| 2026 OS Jan-April (part 2)/WrathPumpHalloween.rbxm | 11 scripts emptied |
| 2026 OS Jan-April (part 2)/afdas.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/angel aura.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/animated textures.rbxm | 11 scripts emptied |
| 2026 OS Jan-April (part 2)/charavfxhere.rbxm | 1 script emptied |
| 2026 OS Jan-April (part 2)/glassComboOS.rbxm | 2 scripts emptied |
| 2026 OS Jan-April (part 2)/my first build.rbxm | 21 scripts emptied |
| 2026 OS Jan-April (part 2)/purple.rbxm | 3 scripts emptied |
| 2026 OS Mar-April/ArtemisArrowRainOS (2).rbxl | 150 scripts emptied, 8 code snippets in text values emptied |
| 2026 OS Mar-April/CidIAmAtomic.rbxl | 57 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Collab (1).rbxl | 10 scripts emptied, 18 code snippets in text values emptied |
| 2026 OS Mar-April/DoomSlayer.rbxl | 11 scripts emptied, 12 code snippets in text values emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Elysium Baseplate.rbxl | 109 scripts emptied |
| 2026 OS Mar-April/Factory.rbxl | 20 scripts emptied |
| 2026 OS Mar-April/Ocean-Simulation.rbxl | 17 scripts emptied |
| 2026 OS Mar-April/Plasma.rbxl | 25 scripts emptied, 5 code snippets in text values emptied |
| 2026 OS Mar-April/Purple.rbxl | 4 code snippets in text values emptied |
| 2026 OS Mar-April/Rich-Subtitles.rbxl | 6 scripts emptied |
| 2026 OS Mar-April/SINISTER showcase map.rbxl | 8 scripts emptied |
| 2026 OS Mar-April/SacredSwords.rbxl | 6 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Sev's ZV submission OS.rbxl | 10 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Voidflare.rbxl | 151 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Voidstrike.rbxl | 151 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/Wukong.rbxl | 28 scripts emptied, 7 code snippets in text values emptied |
| 2026 OS Mar-April/WukongSpinRushVFXos.rbxl | 9 code snippets in text values emptied |
| 2026 OS Mar-April/another temple BG map.rbxl | 1 script emptied |
| 2026 OS Mar-April/aquatic.rbxl | 2 scripts emptied |
| 2026 OS Mar-April/claw combo (6).rbxl | 2 scripts emptied, 635 code snippets in text values emptied |
| 2026 OS Mar-April/domainnnnn.rbxl | 3 scripts emptied |
| 2026 OS Mar-April/excalibur morgan stuff.rbxl | 1 script emptied |
| 2026 OS Mar-April/hellish room.rbxl | 1 script emptied |
| 2026 OS Mar-April/kickbarrage.rbxl | 65 scripts emptied |
| 2026 OS Mar-April/menumovement.rbxl | 186 scripts emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/neverstreSS.rbxl | 1 script emptied, web requests or package auto-update switched off |
| 2026 OS Mar-April/polething.rbxl | 6 code snippets in text values emptied |
| 2026 OS Mar-April/tatsumakirip.rbxl | 11 scripts emptied, 1 code snippet in text values emptied |
| 2026 OS Mar-April/temple thning.rbxl | 34 scripts emptied |
| 2026 OS Mar-April/wallcomboos (1).rbxl | 12 code snippets in text values emptied |
| 2026 OS Mar-April/zeninmassacre.rbxl | 5 scripts emptied, 13 code snippets in text values emptied |
| Older OS (2025 and older)/November 2023/ANINE FX.rbxl | 17 scripts emptied; backdoor neutralised: hidden Script "Fix" (Workspace/Model/R15/LowerTorso/RightHipRigAttachment/OriginalPosition) that required two remote modules |
| Older OS (2025 and older)/November 2023/Cursor Follow.rbxl | 5 scripts emptied |
| Older OS (2025 and older)/November 2023/OS-Dragon-Test.rbxl | 1 script emptied |
| Older OS (2025 and older)/November 2023/OpenSourceCombat-goated.rbxl | 41 scripts emptied, web requests or package auto-update switched off |
| Older OS (2025 and older)/November 2023/Replica_Clone_FlashStep.rbxm | 2 scripts emptied |
| Older OS (2025 and older)/November 2023/StarProjectile.rbxm | 8 scripts emptied |
| Older OS (2025 and older)/November 2023/VFX__trash_fireball_1_month_and_1_week_progression.rbxl | 17 scripts emptied, web requests or package auto-update switched off; plugin-virus markers neutralised: 3 hidden Scripts (Fix, LoadCharacter, Welding) running _G.AC = getfenv() |
| Older OS (2025 and older)/November 2023/amine vfx 2.rbxl | 30 scripts emptied |
| Older OS (2025 and older)/November 2023/mesh slash.rbxl | 2 scripts emptied |
| Older OS (2025 and older)/November 2023/oldstuff doesnt work well.rbxl | 178 scripts emptied |
| Older OS (2025 and older)/November 2023/some back normal combat stuff.rbxl | 86 scripts emptied; HD Admin loader removed |
| Older OS (2025 and older)/November 2023/timestop slashes.rbxl | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/BE FEX XAPISJNDIN!!!.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/Chromatic_s Spinners.rbxm | 2 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/Config Showcase Aura.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/FireBall OpenSource.rbxm | 13 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/Hollow_Purple.rbxl | web requests or package auto-update switched off |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/MysticSlashOs.rbxl | 11 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/RedThingyMan.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/RhoAiasVFX.rbxm | 4 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/ShurikenThingy.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/Star.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/VFX.rbxl | 2 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/bc flat speed.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/color slash.rbxl | 2 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/nebulaundone aura.rbxm | 2 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/soul punisher + blue transformation (1).rbxl | 48 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/star impact.rbxl | 2 scripts emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/tengen_thing.rbxm | 1 script emptied |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/yinandchang.rbxl | 131 scripts emptied, web requests or package auto-update switched off |
| Older OS (2025 and older)/Other VFX (Aug 2023)/Particle_Pack.rbxm | 4 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/CloningHighlight.rbxl | 4 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/Goro_-_Thunder_Wrath_Skill.rbxl | 78 scripts emptied, web requests or package auto-update switched off |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/Lightning Spear and stuff.rbxl | 113 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/NEW_SKILL_Mochi_-_Update_4_-_Arklight_Studio.rbxl | 64 scripts emptied, web requests or package auto-update switched off |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/Paw_Shot_-_Arklight_Studio_-_Version_1.1.rbxl | 101 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/Pyronado.rbxl | 20 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/SolidOrange_DemoFile.rbxl | 32 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/Testing_ServerNote_in_desc.rbxl | 2060 scripts emptied, web requests or package auto-update switched off |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/WindBreathing.rbxl | 14 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/bezier fire arrows.rbxl | 11 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/glass shockwaves.rbxl | 2 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/lightningstrike b.rbxl | 18 scripts emptied |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/nanami_slash.rbxl | 39 scripts emptied, web requests or package auto-update switched off |

## Left out

| File | Why |
|---|---|
| 190 OS (Oct 2024-Mar 2026)/BOX BOX BOX.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/BlackHoleRocks-OpenSource.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/DiamondUI.luau | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/Jingliu.rbxl | ripped from a live game with an exploit SaveInstance tool + decompiler (not open source) |
| 190 OS (Oct 2024-Mar 2026)/MeshAnimator.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/QTEModule.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/Rock Module Plus Updated.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/Tap.rbxm | ripped from a live game with an exploit SaveInstance tool + decompiler (not open source) |
| 190 OS (Oct 2024-Mar 2026)/TestEg.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/capeass.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 190 OS (Oct 2024-Mar 2026)/iso_textures.rbxl | ripped from a live game with an exploit SaveInstance tool + decompiler (not open source) |
| 190 OS (Oct 2024-Mar 2026)/movement system.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/14328968969.rbxm | a Studio plugin: only code, left out of the script-free edition |
| 2026 OS Jan-April (part 2)/Azl Dialog.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/BloodifyPlugin.rbxmx | a Studio plugin: only code, left out of the script-free edition |
| 2026 OS Jan-April (part 2)/ByCriForBakasVxDs.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/CamShakeModule.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/HyperText v2.0.6.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/Input-Icons-5.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/PacketPlus.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/Ro-Volumetrics.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/SwiftCast.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/Topbar.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/[OS] Octree module.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Jan-April (part 2)/chrono.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| 2026 OS Mar-April/STARCORE MAIN.rbxl | ripped from a live game with an exploit SaveInstance tool + decompiler (not open source) |
| Older OS (2025 and older)/November 2023/CraterEffects-Kyrushui.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| Older OS (2025 and older)/November 2023/WindController.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| Older OS (2025 and older)/November 2023/constellation no work.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |
| Older OS (2025 and older)/November 2023/gojoDomainExpansion.mp3 | audio clip that looks taken from a commercial anime (copyrighted) |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/asfile.rbxm | ripped from a live game with an exploit SaveInstance tool + decompiler (not open source) |
| Older OS (2025 and older)/Other VFX (Aug 2023)/BubbleModule.rbxm | only code (a module or script system, no effect in it): left out of the script-free edition |

## Shipped the VFX Forge runtime before (removed with the other scripts)

| File |
|---|
| 2026 OS Jan-April (part 2)/SlammerHammerOS.rbxm |
| 2026 OS Mar-April/ArtemisArrowRainOS (2).rbxl |
| 2026 OS Mar-April/Plasma.rbxl |
| 2026 OS Mar-April/Wukong.rbxl |
| 2026 OS Mar-April/kickbarrage.rbxl |
| 2026 OS Mar-April/menumovement.rbxl |

## Authored with VFX Forge attributes (need the Forge emit module or a compatible player to animate)

| File | Instances |
|---|---|
| 190 OS (Oct 2024-Mar 2026)/Chara Giveaway.rbxm | 530 |
| 190 OS (Oct 2024-Mar 2026)/ChildEmporerVFX.rbxm | 115 |
| 190 OS (Oct 2024-Mar 2026)/Day1OS.rbxm | 3 |
| 190 OS (Oct 2024-Mar 2026)/Sancho Set.rbxl | 32 |
| 190 OS (Oct 2024-Mar 2026)/Stylized Fireball Explosion.rbxl | 163 |
| 190 OS (Oct 2024-Mar 2026)/SunOS.rbxm | 9 |
| 190 OS (Oct 2024-Mar 2026)/Vergil.rbxm | 643 |
| 190 OS (Oct 2024-Mar 2026)/blood slash.rbxm | 26 |
| 190 OS (Oct 2024-Mar 2026)/christmaswowwowow.rbxl | 227 |
| 190 OS (Oct 2024-Mar 2026)/os (1).rbxm | 78 |
| 190 OS (Oct 2024-Mar 2026)/takebeams.rbxl | 110 |
| 2026 OS Jan-April (part 2)/Charge Up.rbxm | 30 |
| 2026 OS Jan-April (part 2)/Don't need it.rbxm | 134 |
| 2026 OS Jan-April (part 2)/Fire explosion.rbxm | 70 |
| 2026 OS Jan-April (part 2)/IceExplosion.rbxm | 12 |
| 2026 OS Jan-April (part 2)/Projectile Move.rbxm | 30 |
| 2026 OS Jan-April (part 2)/Sukuna Aura.rbxm | 51 |
| 2026 OS Jan-April (part 2)/VFXchara.rbxm | 73 |
| 2026 OS Jan-April (part 2)/WukongVFXOpenSource.rbxm | 350 |
| 2026 OS Jan-April (part 2)/YujiThings.rbxm | 103 |
| 2026 OS Jan-April (part 2)/ZoltraakSpellVFX.rbxm | 66 |
| 2026 OS Jan-April (part 2)/ahhellnahbhhh.rbxm | 76 |
| 2026 OS Jan-April (part 2)/charavfxhere.rbxm | 112 |
| 2026 OS Jan-April (part 2)/coolosgoldblue.rbxm | 6 |
| 2026 OS Jan-April (part 2)/flame2.rbxm | 6 |
| 2026 OS Jan-April (part 2)/flameos.rbxm | 1 |
| 2026 OS Jan-April (part 2)/gender divergent fist!!.rbxm | 23 |
| 2026 OS Jan-April (part 2)/hakariOSby mmy.rbxm | 26 |
| 2026 OS Jan-April (part 2)/jane juliet lets larp.rbxm | 192 |
| 2026 OS Jan-April (part 2)/kick barrage.rbxm | 82 |
| 2026 OS Jan-April (part 2)/purple.rbxm | 7 |
| 2026 OS Jan-April (part 2)/smite.rbxm | 1 |
| 2026 OS Mar-April/Collab (1).rbxl | 85 |
| 2026 OS Mar-April/Light sacred jewel.rbxl | 514 |
| 2026 OS Mar-April/Purple.rbxl | 140 |
| 2026 OS Mar-April/SacredSwords.rbxl | 46 |
| 2026 OS Mar-April/WukongSpinRushVFXos.rbxl | 179 |
| 2026 OS Mar-April/polething.rbxl | 45 |
| 2026 OS Mar-April/zeninmassacre.rbxl | 80 |

## Kept, with a note

| File | Note |
|---|---|
| 2026 OS Jan-April (part 2)/GreatswordAnimPack(CREATION).rbxm | renamed for Windows (original name: GreatswordAnimPack(CREATION?).rbxm) |

## Duplicates left out

| File | Same as |
|---|---|
| 190 OS (Oct 2024-Mar 2026)/Azl Dialog (1).rbxm | 2026 OS Jan-April (part 2)/Azl Dialog.rbxm |
| 190 OS (Oct 2024-Mar 2026)/Forest of Seasons by Sinister unfinished (1).rbxl | 2026 OS Mar-April/Forest of Seasons by Sinister unfinished.rbxl |
| 190 OS (Oct 2024-Mar 2026)/MapBy7amm (1) (1).rbxl | 2026 OS Mar-April/MapBy7amm (1).rbxl |
| 190 OS (Oct 2024-Mar 2026)/Mountains lol (1).rbxl | 2026 OS Mar-April/Mountains lol.rbxl |
| 190 OS (Oct 2024-Mar 2026)/RedSpear (1).rbxm | 190 OS (Oct 2024-Mar 2026)/RedSpear.rbxm |
| 190 OS (Oct 2024-Mar 2026)/Sukuna Aura (1).rbxm | 2026 OS Jan-April (part 2)/Sukuna Aura.rbxm |
| 190 OS (Oct 2024-Mar 2026)/ice hot (1).rbxm | 2026 OS Jan-April (part 2)/ice hot.rbxm |
| 190 OS (Oct 2024-Mar 2026)/jjk thing rework (1).rbxm | 2026 OS Jan-April (part 2)/jjk thing rework.rbxm |
| 190 OS (Oct 2024-Mar 2026)/reversalredOS (1).rbxl | 190 OS (Oct 2024-Mar 2026)/reversalredOS.rbxl |
| 2026 OS Jan-April (part 2)/BloodPools-Update2 (1).rbxm | 2026 OS Jan-April (part 2)/BloodPools-Update2.rbxm |
| 2026 OS Jan-April (part 2)/HyperText v2.0.6 (1).rbxm | 2026 OS Jan-April (part 2)/HyperText v2.0.6.rbxm |
| Older OS (2025 and older)/November 2023/Domain-OpenSource.rbxl | 190 OS (Oct 2024-Mar 2026)/Domain-OpenSource.rbxl |
| Older OS (2025 and older)/November 2023/Holographic_Spawn.rbxm | 190 OS (Oct 2024-Mar 2026)/Holographic_Spawn.rbxm |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/Star or Constellation Trail Effect.rbxm | 190 OS (Oct 2024-Mar 2026)/Star or Constellation Trail Effect.rbxm |
| Older OS (2025 and older)/Oct 2024 - Jan 2025/ice hot.rbxm | 2026 OS Jan-April (part 2)/ice hot.rbxm |
| Older OS (2025 and older)/important (cool) rbx (Nov 2023)/COOL AF DRAGON.rbxl | Older OS (2025 and older)/November 2023/OS-Dragon-Test.rbxl |
