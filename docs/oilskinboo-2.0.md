# OilSkinBoo 2.0 compared with 1.2

Baseline is the folder `OilSkinBoo` (`mod.json` author `OilSkinBoo-v1.2`). The 1.2 Glossify folder `OilSkinBoo-Glossify` is included where 2.0 takes over that job. The 1.2 folders in this repo were left as they were. `README.md` still describes 1.2.

2.0 is still a gloss layer on OilSkin 2. It still does not ship a character mesh. OilSkin 2 stays a separate mod. `Matcap_ZZZ.ini` is still untouched.

## What you install

1.2 shipped four folders. You enabled one.

| 1.2 folder | What it did |
| --- | --- |
| `OilSkinBoo` | English panel. Gloss on listed agents. NPCs, Bangboo, enemies, and scene objects stayed matte. |
| `油光布` | The same build with a Chinese panel. |
| `OilSkinBoo-Glossify` | English panel. Body gloss and gloss on other OilSkin draws were one switch. |
| `油光布-全油化版` | The same Glossify build with a Chinese panel. |

2.0 ships two standard folders, and both languages live in each one.

| 2.0 folder | First-load defaults |
| --- | --- |
| `oilskinboo 2.0` | Panel language English. NPC gloss off. |
| `油光布2.0` | Panel language Chinese. NPC gloss off. |

`油光布-全油化版` is still in the repo. It uses the same 2.0 engine and the same panel. Its first-load NPC gloss is on, and its first-load language is Chinese. The header title is 油光布. The old “全油化版” title is gone.

Enable one 2.0 folder. The 1.2 folders and a second 2.0 folder fight over the same namespaces.

## What is the same

- Namespaces are still `GlossifyBase`, `GlossifyFaceEngine`, `GlossifyMemory`, `GlossifySkinToggles`, `GlossifyToggles`, and `zGlossifyLegMask`.
- Face gloss starts on. Body gloss starts off. Face is Ctrl+Alt+F8. Body is Ctrl+Alt+F9. Menu is Ctrl+Alt+F7.
- Style is still Numpad `*`, values 0 through 7. 0 is off. 7 is the wet-drop style.
- Strength is still the same 0.1 ladder inside OilSkin, shown on the panel as 0 through 10. Numpad `+` and Numpad `−` still wrap at the ends.
- OilSkin’s own numpad keys stay off. Every frame sets `$\KatFXMatcap\oilKeysEnabled` to 0. After this folder is removed, set that saved line in `ZZMI\d3dx_user.ini` to 1.
- Save still stores style and strength for the agent on screen. It also stores that agent's face and body. Agents with no preset still share one style, one strength, one face switch, and one body switch. Reset still drops that agent's preset. Reset still does nothing while body oil is off.
- Face sheen is still `FaceOil.hlsl`. The face is still not an OilSkin body pass. `FaceFallback.hlsl` is unchanged.
- A patched face still needs that face’s `f` or `p` flag together with the published face switch. The published switch alone is still not a mod face.
- The height mask is still off. `x123` stays 0.
- The five stock leg index buffers are the same files: Rina, Lighter, Soldier 0, Vivian, Caesar.
- Seth’s sections are still in `GlossifyBase.ini`.
- F10 reloads. Ctrl+Alt+F10 wipes persisted values. F10 does not reread `d3dx_user.ini`.

## Panel

1.2 drew a 500×540 panel in a screen box of 0.2604 by 0.5000. The rows were Face, Body, Style, Strength, the weaker step, Menu, Preset, Save, and Reset. The mouse could close, drag, save, and reset. Face, Body, Style, and Strength were keys.

2.0 draws a 640×680 panel in a screen box of 0.3400 by 0.6400. Two rows were added, Hair and NPC, between Body and Style. Every row is a button, including Style, the stronger step, the weaker step, and Menu. Save, Reset, X, and drag are still there.

The panel cannot be dragged off the screen. The corner stops at x 0.660 and y 0.360.

While the panel is being dragged, the shader draws the card, the header bar, and the border, and it skips the text and the ini scans. The text comes back on release.

If OilSkin 2 is missing, the header prints `Missing` and the engine folder name from `ZZ-MasterMods.json`. The scan looks for the `KatFXMatcap` entry and prints the ASCII tail of its `Directory`, with a leading `DISABLED_` removed. The line is drawn only when `$\KatFXMatcap\zzzMark` is outside 776.5–777.5. A loaded OilSkin 2 sets that mark to 777, so the line stays hidden. The scan returns immediately when the mark is in range.

## Face

In 1.2, each face waits about 60 frames before the sheen is drawn, so a model that is still loading is not copied. That count only advanced while Face was on. Turning Face off cleared it after two missed presents, so turning Face back on waited about a second again.

In 2.0 the same wait still covers a face that just appeared. Stock face sections call `MarkFace` on that draw while Face is off, so the count keeps moving. Once the face has been on screen for about a second, turning Face on draws the sheen on that frame. The count still resets after the face has been absent for two presents. Do not remove the warmup, and do not hook the face through `CommandListOilSkin`.

Face and body are stored in the agent preset, the same way hair is. Until you save, every unsaved agent shares one face switch and one body switch (`$default_face` starts on, `$default_body` starts off). The first Save copies those into that agent's slot. After that, the Face and Body buttons, and Ctrl+Alt+F8 / F9, change only that agent. Reset drops the preset, so the agent follows the shared switches again. NPC gloss is not stored in the agent preset. The Setting button opens a page with its own Save and Reset.

The first time this version runs, the current face and body switches are copied into the shared defaults and into every slot. Agents you already saved keep that copied value. Later changes can differ per agent.

## Language

1.2 was one language per folder. The Chinese folder was a separate install, and its title included 全油化版.

2.0 keeps both languages in each folder.

- `global persist $lang`. 0 is English. 1 is Chinese.
- The header chip is click only. It shows EN or CN. There is no key for it, and it is not in `hotkeys.json`.
- English uses `GlossifyToggles.hlsl` and `Font.dds`. The title is OilSkinBoo.
- Chinese uses `GlossifyTogglesZh.hlsl` and `FontZh.dds`. The title is 油光布 (glyphs 127, 128, 129).
- The Chinese atlas already had 脸, 身体, 样式, 强度, 菜单, 保存, 重置, 预设, 已保存, 默认, 开, and 关. Glyphs 158 and 159 were added for 头发. The Hair row uses those two. The NPC row is still the letters NPC in both languages.

`oilskinboo 2.0` defaults `$lang` to 0. `油光布2.0` and `油光布-全油化版` default it to 1. A value already stored in `d3dx_user.ini` wins over that default, because both folders use the namespace `GlossifyToggles`.

## Hair

1.2 had no hair switch. Listed hair stayed matte, with five exceptions that oiled the legs inside a shared mesh, and Ellen, whose hair buffer was oiled with the body.

2.0 adds a hair switch. It starts off. Ctrl+Alt+F6 and the Hair button set `hair_toggle`.

Unsaved agents follow `$\GlossifyMemory\default_hair`. The first Save copies that shared value into the agent’s slot, and only when the slot was empty. A later Save leaves that agent’s hair alone. After a preset exists, the Hair button flips only that agent. Reset clears the preset, so the agent follows the shared switch again. Ctrl+Alt+F10 sets `$default_hair` back to 0.

An agent who already had a 1.2 preset keeps that style and strength. The new hair value starts off until Hair is toggled on that agent.

Hair does not wait for body gloss, except Ellen. Her hair buffer `d44a8015` also holds her lower body and has no index split. In 1.2 that whole buffer was oiled whenever body was on. In 2.0 it is oiled only when body and hair are both on. Hair off leaves that whole component matte. Her torso `e30fae03` still follows body.

For a normal hair buffer:

- Hair off on a stock mesh: matte.
- Hair on on a stock mesh: skip the original draw, oil it with `drawindexed = auto`, then draw the leg IB with oil last so the lower body stays glossy.
- Hair off on a replaced mesh: the whole component stays matte.
- Hair on on a replaced mesh: oil is held across that mod’s draws. A section at `match_priority` 9998 then clears the hold and drops `ps-t125` before the next character.

The five shared meshes still use the stock leg index list, and only while that agent’s hair is off and the vertex buffers are still the game buffers (`vb1` and `vb2` read as filter `743222`). A mod buffer has no hash, so the stock list is not drawn into it.

| Agent | Index buffer | Hair off, stock mesh |
| --- | --- | --- |
| Rina | `cdb2cc7d` | Draw 30177 matte first, then oil 10041. Color-pass blend is `fef908be`. |
| Lighter | `542b8aa9` | Draw 29421 matte first, then oil 18405. |
| Soldier 0 | `217ec790` | Draw 33762 matte first, then oil 16008. The small piece at 33762 is left alone. |
| Vivian | `c4eb6168` | Draw 36537 matte first, then oil 14250. |
| Caesar | `7a8fa826` | Draw 31059 matte first, then oil `CaesarLegIB` 13173. Her range 31059 also covers the lower body. Color-pass blend is `c2417533`. |

In 1.2 those five splits ran whenever body was on, and a replaced mesh of those five was oiled with the body. In 2.0 the matte range is drawn only when hair is off. Hair on still ends on the oiled leg IB, because that range covers the lower body. Hair on with a mod oils the mod’s own draws and then the 9998 section clears it.

These hair buffers were unlisted in 1.2, so they stayed matte on Standard. They now follow the hair switch:

- Sunbringer: Dracaene `9303ac84`, Lindverne `d7f5ad00`, Eldreda `e12e13f8`.
- Robin `130fe8a9`.
- Burnice `f779fb81`. The skirt is in that same buffer, at index 0, 60, and 5127, so the hair switch moves the skirt with the hair.
- The other 71 `TextureOverrideHair_` sections, one per listed hair buffer.

These stay matte even with hair on. 2.0 claims them so the world pass cannot oil them either:

- Sunbringer horns `41a44a7a` and `4b55e749`. Eldreda’s coat `deeb209c`.
- Severian’s cape `b12e74cc`.
- Kafka’s jacket `c46a33b3`, glasses `c0f68d6b`, and eyebrows `d71faa4c`.
- Also claimed matte: `20d3a340`, `3acf9aea`, `403eace9`, `892858fd`, `8d08b190`, `9258d5f8`, `ae840e72`, `f383537b`.

## NPC gloss, and the oil leak

1.2 Standard had no world pass. `zzLegMask.ini` only posted `SealAfterDraw`. Anything that was not a listed agent draw stayed matte. Turning Body off was the only way to remove non-agent gloss, and that switch existed only in the Glossify folders.

1.2 Glossify ran `WorldBeforeDraw` on every color draw whose `$pass` was 0, and it did that whenever Body was on. Its `SealAfterDraw` set `$pass` back to 0. A later draw of the same character could then be treated as unclaimed and pick up oil. Body off removed agent body gloss and that world gloss together.

2.0 puts the world pass in the standard folder and gives it its own switch.

- `global persist $npc_gloss`. Ctrl+Alt+F5 and the NPC key button flip it. The Setting button beside the NPC label opens the NPC page.
- `oilskinboo 2.0` and `油光布2.0` default it to 0. `油光布-全油化版` defaults it to 1.
- The Setting button opens that page. The left arrow returns. The page has Style, Strength, Save, and Reset.
- Save stores the NPC style and strength. Until you save, street characters follow the shared style, and the row says Default. Reset clears `$npc_saved`.
- Street body and hair use the same character shader, so the NPC switch oils both. The Face row on the NPC page turns on a second pass for the face shader. Listed agent faces keep their own sheen. The first time a street face appears, it waits about a second.
- The world pass still requires `$pass` 0 and the color-pass outputs. Body gloss on an agent is not required. `WorldBeforeDraw` puts the NPC knobs on for that draw and puts the agent knobs back after.
- Body can stay on while NPC gloss is off, and NPC gloss can stay on while Body is off.

Listed meshes claim themselves with `$pass = 1` and `post $pass = 0`. Two later sections keep a mod from sticking that flag:

- Priority 9998 sets `$pass` to 0 after the mod’s own draws.
- Priority 9999 puts `$pass` back only when `vb1` and `vb2` are still the stock buffers and this draw did not already split the hair (`$pass_draw` is 0). Hashes with no stock buffer marker, including the Sunbringer bodies, Robin, Kafka, and the matte pieces above, set `$pass` to 1 outright so the world pass leaves them alone.
- The five stock splits set `$pass_draw` to 1 so that restore does not run on the split draw.

`SealAfterDraw` now drops `ps-t125` on every oiled sample. It calls `RestoreSaved` only when `$leg_hold` is 0. It does not set `$pass` to 0. `SealBeforeDraw` binds OilSkin again only when `$leg_hold` and `$mod_hold` are both still 1, which is the path a mod uses when it skips the original draw. Present clears `$leg_hold`, `$mod_hold`, `$pass_draw`, and `$pass`.

A value of `$npc_gloss` already stored in `d3dx_user.ini` wins over the folder default.

## Characters added

Save slots went from 68 to 70. Face hashes went from 73 to 75. The two new slots are Severian and Kafka.

Severian:

- Face `1c78c21e`.
- Body `1a786493`.
- Arms `425e096c`.
- Hair `dfc9cd38`, follows his hair setting.
- Cape `b12e74cc` stays matte.

Kafka, using the Zenless Zone Zero meshes:

- Face `225828eb`.
- Body `31197379`.
- Legs `29eeeab6`.
- Hair `5233d36f`, follows her hair setting.
- Jacket `c46a33b3`, glasses `c0f68d6b`, and eyebrows `d71faa4c` stay matte.

Sunbringer and Robin were already in 1.2 for body and face. Their hair was left unlisted on purpose. 2.0 keeps the body and face paths and adds the hair switch and the matte claims above. Robin’s body draw is still `e7d37ae7` with `match_index_count = 62316`.

`GlossifyBase.ini` grew from 288 texture overrides to 1351, and from about 83 KB to about 253 KB. Most of the new sections are the hair claims, the matte claims, the 9998 pass-off and disarm sections, and the 9999 pass-on sections. The old body and face hashes are still there.

## Keys

These are unchanged, and they are still listed in `hotkeys.json`, so FlairX can rebind them:

| Action | Default |
| --- | --- |
| Menu | Ctrl+Alt+F7 |
| Face | Ctrl+Alt+F8 |
| Body | Ctrl+Alt+F9 |
| Style | Numpad `*` |
| Stronger | Numpad `+` |
| Weaker | Numpad `−` |
| Click | Left mouse button |

Also in `hotkeys.json`, so FlairX can rebind them the same way as Face and Body:

| Action | Default |
| --- | --- |
| Hair | Ctrl+Alt+F6 |
| NPC gloss | Ctrl+Alt+F5 |

The language chip has no key.

## Files

New in each 2.0 folder:

- `GlossifyTogglesZh.hlsl`
- `FontZh.dds`

Changed:

- `GlossifyBase.ini` (82,861 bytes to 252,688)
- `GlossifyMemory.ini` (146,223 to 220,703). New command list `CommandListUseHair`. Each slot gained `hair_<face hash>`.
- `GlossifyToggles.ini` (14,839 to 21,086). New shader `CustomShaderGlossifyTogglesZh`, font `ResourceGlossifyFontZh`, and the engine list `ResourceEngineList`.
- `GlossifyToggles.hlsl` (20,914 to 28,336)
- `GlossifyFaceEngine.ini` (50,480 to 51,780), for the two new faces
- `zzLegMask.ini` (593 to 688). The regex now runs `WorldBeforeDraw`, then `SealBeforeDraw`, then posts `SealAfterDraw`.
- `mod.json` version `2.0`

Unchanged from `OilSkinBoo` 1.2: `GlossifySkinToggles.ini`, `FaceFallback.hlsl`, `GlossifyFaceEngine\FaceOil.hlsl`, `Font.dds`, `Logo.dds`, `hotkeys.json`, and the five `*LegIB.ib` files.

New command lists: `HairKey`, `FaceKey`, `BodyKey`, `HairOil`, `SealBeforeDraw`, `WorldBeforeDraw`, `UseHair`, `UseFaceBody`.

## Moving a save from 1.2

Persisted variables live in `ZZMI\d3dx_user.ini` under the Glossify namespaces. Replacing the folder does not wipe them. F10 reloads the ini text and keeps the saved values.

- Style and strength presets remain.
- Hair for an already saved agent starts off.
- Face and body for an already saved agent start as whatever the global switches were on the first load after this change. After that they are per agent.
- `$lang` and `$npc_gloss`, once written, stay at the saved value the next time a 2.0 folder loads. The folder default applies the first time that variable is created.
- Ctrl+Alt+F10 clears the persisted Glossify values, including `$default_hair`. It sets `$default_face` back to on and `$default_body` back to off.
