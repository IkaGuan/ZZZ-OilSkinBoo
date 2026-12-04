# ZZZ mod architecture

Read this before building, patching, or debugging a Zenless Zone Zero mod. The installed game stack and the Phoenix packages are the source for how a mod loads. Glossify is a layer on top of that, not a second way to replace a mesh.

Public guides (LeoTools ZZMI package, [INI basics](https://litho9.github.io/ini/ini-basics.html), [texture slots](https://litho9.github.io/ini/beyond-texture-slots.html)) describe the same loader. When a guide's slot table disagrees with the installed `Core\ZZMI` files, trust the install. Guides that call `ps-t0` the diffuse map are wrong for this game.

## Where things live

| Piece | Path |
| --- | --- |
| Live mods | `C:\Users\Ika\Desktop\zzz\FlairX Mod Manager\app\XXMI\ZZMI\Mods` |
| Loader | `ZZMI\d3dx.ini` includes `Core\ZZMI\main.ini`, then `include_recursive = Mods` |
| Core | `ZZMI\Core\ZZMI\` — ZZMI 1.5.2 (`$version = 1.52`) |
| Working character mods | `Mods\Phoenix Reffaella\` |
| Oil engine | `Mods\Bangboo Skins\油光皮肤OilSkin\Matcap_ZZZ.ini` |
| Glossify source | this repo, folder `Glossify\` |
| Persisted variables | `ZZMI\d3dx_user.ini` |

FlairX groups mods into character folders (`Phoenix Reffaella`, `Ellen Joe`, …). ZZMI does not care about those folders. It loads every `.ini` under `Mods`, including nested ones. A folder whose name starts with `DISABLED_` is off. Leave it off. Most Phoenix packages are disabled on purpose. Disabled does not mean broken. `PhoenixHalfNudeModRenKamui` is the enabled mesh mod. `DISABLED_Phoenix -yyzj-` is the clean split into body, face, and hair. Use both as structure, not as outfits to copy.

`mod.json` is manager metadata (`author`, `version`, `syncMethod`). It does not decide what loads. `syncMethod: classic` is the usual skin. Glossify uses `syncMethod: namespace` so FlairX can map ini files to namespaces. An ini still loads if it is missing from that list.

`hotkeys.json` is the manager's key page. In-game keys are `[Key…]` sections.

F10 reloads config and shader fixes. Ctrl+Alt+F10 wipes persisted values. A `.bin` beside an `.hlsl` file is a cache the game wrote. It is not source.

PowerShell is the shell on this machine. Python is not on PATH. From a PowerShell function, `return ,$list` keeps a one-item list as a list. A bare `return $list` unwraps it.

## How an ini becomes a draw

```
d3dx.ini
  Core\ZZMI\main.ini          ShaderRegex on every vs_4/vs_5 runs CommandListSkin
  Libraries\SlotFix           named maps → the slot this shader actually uses
  Mods\**\*.ini               character mods, oil, Glossify, UI
```

Each included ini has a namespace. A file that sets `namespace = GlossifyBase` owns that name. A file that does not is namespaced from its path: `Mods\<relative path>\<file.ini>`. Two files can both use `$active` and not clash. Reach another file with `$\Namespace\var`, `CommandList\Namespace\Name`, or `Resource\ZZMI\Diffuse`.

`[Present]` sections run in ini filename order, after the frame's draws. ZZZ can Present more than once in a frame. The second Present sees no new draws. Do not clear a latched flag at the end of Present and expect the next Present in the same frame to still see it.

`global persist` is written to `d3dx_user.ini` when a hotkey or a command list changes it. The file header says so. F10 reloads ini text. It does not reread `d3dx_user.ini`. A hash does not fit. Persist values are floats with a 24-bit mantissa, so an 8-digit hash stored there is corrupted. Compare a hash with `if ib == 9040e2c4` if you must. Do not save it in a persist variable. Do not use an ib/vb equality test in PRE to decide that a mesh was replaced.

On a raw hash, one TextureOverride wins. The highest `match_priority` wins. A section that sets `match_priority` is visited before a section that leaves it unset. Glossify's body sections set `-1`, so they run before a skin that leaves the priority at the default, and they still lose the implicit winner to that skin. `checktextureoverride` is the other path: CommandListSkin uses it, and it runs every matching section. That is why a stock-body hook can bind oil and the skin can still draw its own mesh.

## The frame

`[ShaderRegexEnableTextureOverrides]` on `vs_4_0 vs_4_1 vs_5_0 vs_5_1` runs `CommandListSkin` for every vertex shader.

`CommandListSkin` (`Core\ZZMI\main.ini`) only works while `$costume_mods` is on. With the installed `$is_legacy = 1`:

| `DRAW_TYPE` | What Skin checks |
| --- | --- |
| 1 or 3 | `vb0`, `vb2` |
| 2 or 4 | `vb0`, `vb1`, `vb2`, `ib`, then SlotFix cleanup |

`$check_textures == 2` also checks `ps-t0`. `x140 = 0` resets the engine's texture marker after the checks.

So a position-like pass never sees the texcoord or the index buffer. The blend buffer is on every pass. That is why the blend section is where a mesh mod swaps the position buffer and sets `$active`.

| Buffer | Slot | Stride | File |
| --- | --- | --- | --- |
| Position | `vb0` | 40 | `*Position.buf` |
| Texcoord | `vb1` | 24 | `*Texcoord.buf` |
| Blend | `vb2` | 32 | `*Blend.buf` |
| Index | `ib` | — | `*.ib` |

## Textures

Do not assign `ps-t0`–`ps-t7` for a character map. The same map sits in a different slot for the body shader, the face shader, the night variant, and the censor variant. `ps-t0` is the shadow map. Overriding it breaks the lighting.

A mod fills the named slots and lets SlotFix place them:

```
Resource\ZZMI\Diffuse = ref ResourceBodyDiffuse
Resource\ZZMI\NormalMap = ref ResourceBodyNormal
Resource\ZZMI\LightMap = ref ResourceBodyLight
Resource\ZZMI\MaterialMap = ref ResourceBodyMaterial
run = CommandList\ZZMI\SetTextures
```

`CommandListSetTextures` (`Libraries\SlotFix\Resources\Resources.ini`) runs SlotFix only when `ps-t3` is bound and `DRAW_TYPE` is 2 or 4, then clears the named slots. The names it understands are Diffuse, NormalMap, LightMap, MaterialMap, GlowMap, GlowGradient, and WengineFx. Aliases `ResourceD`, `ResourceN`, `ResourceL`, `ResourceM`, `ResourceG`, `ResourceW` exist for older inis. `CommandListSkinTexture` (ps-t1 through ps-t10) is the older path. New work uses `CommandList\ZZMI\SetTextures`.

ZZMI also ships a flat normal and an empty glow. A lot of normal maps share one hash (`ebac056e` at 2k, `798adba3` at 1k). Replacing that hash by name replaces every normal in the scene. Leave the flat-normal override in core alone.

## A character mod

Phoenix is the complete shape. There are two legal mods.

**Mesh replace.** New position, blend, texcoord, and index buffer. Body and hair do this. `PhoenixHalfNudeModRenKamui\Phoenix.ini` is the short version.

**Texture swap.** Same mesh, new Diffuse (and sometimes the other maps). Faces usually do this. `DISABLED_Phoenix -yyzj-\face\face.ini` matches Phoenix face hash `d58b6350`, swaps `Resource\ZZMI\Diffuse`, and calls SetTextures. It does not ship a new IB.

Split a character across files when the parts are independent. yyzj uses `body\mod.ini`, `face\face.ini`, and `hair_weapon\hair_weapon.ini`. Each file gets its own namespace from its path, so each can have `$active0` and its own keys. Hair (`toufa`) is its own position, blend, texcoord, and IB. A dumped "hair" component often contains bare legs. Those triangles belong to that vertex buffer only.

### Mesh replace, in order

1. **Vertex limit raise**, on the original position hash, when the new mesh has more vertices than the game allocated.

```
[TextureOverridePhoenixBodyVertexLimitRaise]
hash = 4ac4d074
override_vertex_count = 61759
override_byte_stride = 40
```

Hair raises also set `uav_byte_stride = 4`.

2. **Blend section.** This hash is visited on every draw type. Swap `vb2`. On `DRAW_TYPE == 1`, also swap `vb0`, draw the whole new vertex count, and mark the character present.

```
[TextureOverridePhoenixBodyBlend]
hash = 0fc8027f
handling = skip
vb2 = ResourcePhoenixBodyBlend
if DRAW_TYPE == 1
    vb0 = ResourcePhoenixBodyPosition
    draw = 61759, 0
    $active = 1
endif
```

3. **Texcoord section.** `vb1 = ResourcePhoenixBodyTexcoord` on the texcoord hash. No draw.

4. **Index buffer.** One hash for the whole component (`9040e2c4` for this Phoenix body). A section with `handling = skip` and no draw kills the stock draw. Further sections share that hash and pick a stock draw call with `match_first_index`. Each one binds its own IB and its own maps, then draws slices.

```
[TextureOverridePhoenixBodyA]
hash = 9040e2c4
match_first_index = 0
ib = ResourcePhoenixBodyAIB
Resource\ZZMI\Diffuse = ref ResourcePhoenixBodyADiffuse
Resource\ZZMI\NormalMap = ref ResourcePhoenixBodyANormalMap
Resource\ZZMI\LightMap = ref ResourcePhoenixBodyALightMap
Resource\ZZMI\MaterialMap = ref ResourcePhoenixBodyAMaterialMap
run = CommandList\ZZMI\SetTextures
drawindexed = 8484, 0, 0
if $bottom == 0
    drawindexed = 2436, 8484, 0
endif
```

`drawindexed = count, firstIndex, 0`. The count is the number of indices, not triangles. The third value stays 0. `match_first_index` is how several stock draw calls that share one IB stay separate (`0`, then `41253`, then `41955` on this body).

Resources:

```
[ResourcePhoenixBodyPosition]
type = Buffer
stride = 40
filename = PhoenixBodyPosition.buf
```

Textures are `[ResourcePhoenixBodyADiffuse]` with `filename = PhoenixBodyADiffuse.dds`. No `type` line.

### Keys

`$active` is 1 only during that character's draw. `[Present]` does `post $active = 0`, so the next frame starts dark. Keys use `condition = $active == 1` and `type = cycle`, and the cycled variables are `global persist`, so the outfit survives F10.

```
[KeyBottom]
condition = $active == 1
key = no_modifiers 6
type = cycle
$bottom = 0,1,2
```

One key may cycle several flags together. Monsoon's Phoenix toggle does this: one press moves body, stockings, and shoes as a set. A part that should vanish is a `drawindexed` that you skip. Do not toggle by deleting the IB section.

yyzj puts the face cycle on Shift+Up, the body cycles on their own keys, and the hair cycle in `hair_weapon.ini`. Copy that split. Do not put face, body, and hair draws in one section.

## Oil

Oil is [GameBanana 741702](https://gamebanana.com/mods/741702), namespace `KatFXMatcap`. The loaded copy is `Mods\Bangboo Skins\油光皮肤OilSkin2`. `DISABLED_油光皮肤OilSkin` must stay disabled. Two inis with that namespace fight over the same variables and the same `t120` declaration.

Do not edit `Matcap_ZZZ.ini`. `[Rendering] cache_shaders = 1` stays.

The installed keys, which Glossify depends on:

| Key | Variable | Values |
| --- | --- | --- |
| Numpad * | `$oilSkin` | 0 through 7. 0 is off. 7 is the wet-drop style |
| Numpad + | `$oilStrength` | 0.0, 0.2, 0.4, 0.6, 0.8, 1.0 |
| Numpad − | `$oilStrength` | 1.0 down to 0.0 by 0.1 |

Shift+Numpad * is Glossify's patched-body key. Plain Numpad * is the oil style key. If green hunting text is on screen, Numpad 0 dismisses it before Numpad * will change the style.

Glossify's own key sections are what FlairX lists on the mod page. The pencil records a key press and writes the `key =` line. Players never type a key code. The panel reads that line and prints it, so F10 picks up a new bind. A name with no special case is still shown. Do not build the name with a local array in the shader. That compile takes the game down. Glossify sets `$oilKeysEnabled = 0`. OilSkin's numpad keys stay off, and that 0 remains in `ZZMI\d3dx_user.ini` after this folder is removed. Set that line to 1 to bring OilSkin's keys back. Style, stronger, and weaker step from the number on screen. One press moves strength by 0.1. The step is applied after the key, so a second Present in that frame repeats the same step instead of taking another.

`CommandListOilSkin` binds `ps-t125` to the style texture, nulls `ps-t126`, copies `$oilStrength` into `$matcap1_opacity`, and runs `SetParams`. `SetParams` writes `y121 = $oilStrength`. The pixel shader reads IniParams through `t120` and samples `t125`. It does not read `$oilSkin`. Changing `$oilSkin` after `SetParams` does not change the draw that already bound `t125`. Put the old values back before the next mesh calls OilSkin.

`[Present]` runs `CommandListClear`, which nulls `ps-t124` through `ps-t127`. Oil cannot leak into the next frame. A leak is inside one frame. Null `t125` after the draw that should shine, not before it. Do not unbind a pile of unrelated slots in the middle of a mesh. That blacks the next mesh.

The shader regex targets the character pixel shader (`ps_4_0` / `ps_5_0`, four outputs, normal built by `dp3` / `rsq` / `mul`). It writes `o0` only. `o3` is the world-normal G-buffer. Never write `o3`. There are two patterns: `Matcap` for the linear interpolators, `MatcapB` for the `sample` interpolators. The camera basis is `cb0[55]`. The in-scene variant uses `cb0[197]`. The regex also declares `t120` and `t124`–`t127`. A second regex that declares `t120` fails the compile. Delete the extra declaration, not the oil one.

The header inside `Matcap_ZZZ.ini` shows the old hook, `run = OilSkin` then `drawindexed` then `run = Clear`. Glossify does not use the Clear-per-draw form. Present already clears. Glossify restores the knobs and nulls `t125` so the next mesh in the same frame stays on the stock knobs.

## Glossify

Glossify decides which draws receive oil, and it remembers a look. It does not ship a mesh. Stock face and stock body shine listed agent meshes. NPCs and other unlisted color draws shine only while `$npc_gloss` is on. That switch defaults off in `oilskinboo 2.0` and `油光布2.0`, and on in `油光布-全油化版`. `油光布2.0` is the Chinese panel for the standard build. Ctrl+Alt+F5 and the NPC key button flip it. The Setting button beside that label opens the NPC page. Street body and hair share that character shader, so they cannot be oiled apart. The NPC page Face switch runs the face sheen on the face shader for every face that is not a listed agent. The body hook is not used on that shader. The header chip switches the panel between English and Chinese. It is click only. The header reads OilSkinBoo or 油光布. A skin that replaces a listed mesh does not turn NPC gloss off. A skin that only swaps textures is still the listed mesh.

| File | Namespace | Job |
| --- | --- | --- |
| `GlossifyBase.ini` | GlossifyBase | Stock face and stock body, by hash |
| `GlossifyFaceEngine.ini` | GlossifyFaceEngine | Face sheen |
| `GlossifyMemory.ini` | GlossifyMemory | Per-agent saved style and strength. Generated |
| `GlossifyToggles.ini` | GlossifyToggles | On-screen panel |
| `GlossifySkinToggles.ini` | GlossifySkinToggles | Publishes the patched skin's saved look to the panel |
| `zzLegMask.ini` | zGlossifyLegMask | t125 seal and the NPC world pass. The height mask stays off |

### Stock path

Stock body sections use `match_priority = -1` and call `CommandListBaseBody`. Stock face sections use `match_priority = 19500`. `GlossifySkinToggles` publishes `y83 = $face_enabled` every frame, so `y83 == 1` is not a mod face by itself. Draw the patched face only when `y83 == 1` and that face's `f` or `p` flag is set. Every other face draw sets `$pass = 1` and calls `DrawOriginal` when face gloss is on. A marker section at `-9500` plants `filter_index = 743221`.

`$face_enabled` starts at 1 (Ctrl+Alt+F8). `$body_enabled` starts at 0 (Ctrl+Alt+F9). Draws still read those two. `CommandListUseFaceBody` publishes them before the check. An agent with no preset follows `$default_face` and `$default_body`. The first Save copies those shared values into that agent's slot. After that, Face and Body change only that agent. Reset returns the agent to the shared values. The keys and the panel set `face_toggle` and `body_toggle`. They do not cycle `$face_enabled` or `$body_enabled`. NPC gloss stays the one global `$npc_gloss`. Save stores its style and strength apart from the agent preset. Reset returns the NPC style to 2 and the strength to 1.

`CommandListBaseBody` applies the saved look, calls `CommandList\KatFXMatcap\OilSkin`, then `CommandList\GlossifyMemory\RestoreSaved` before the draw returns. `t125` and `y121` stay bound for this draw. The `$` knobs are already back, so the next mesh's OilSkin reads the stock knobs.

### Face sheen

The face is not a body oil pass. `FaceOil.hlsl` samples a copy of the `o3` normal and adds a screen-space sheen. The first ~60 frames of a face warm up. Do not remove the warmup. Stock face sections call `MarkFace` on that draw while face gloss is off, so the count keeps moving. Turning face gloss on uses a count that already finished. The count still resets after the face has been absent for two presents. Do not switch the face to `CommandListOilSkin`. That path froze the machine. `ResourceFaceNormals` needs `max_copies_per_frame = 32` (the Sigrid fix). Do not unbind every render target in the face pass.

`exp` is a separate copy of `油光布2.0`. Load it on its own. `GlossifyNpcDraw.ini` matches a pixel shader that samples `t4`, then reads that texture. A face draw samples an R16 float normal there, 256² with 9 mips or 128² with 8. That draw gets the face sheen when it is unclaimed and not already oiled. A leftover binding is not enough, because the face normal stays in the slot and the next mesh would take the same pass. The check reads the texture size. It does not call `checktextureoverride`. That call also runs ZZMI's flat normal swap and washes the body out. The other 2.0 folders keep the old pixel-shader face check.

### Per-agent memory

`GlossifyMemory.ini` is generated. Do not hand-edit it. The slot id is the face hash, declared as its own variables. Body hashes of that agent call the same slot. Phoenix face `d58b6350` shares a slot with body `9040e2c4`. A body-only mesh with no catalogue face (Pyrois) has its own slot.

The texture override that matched the mesh sets the agent id. `CommandListApplySaved` uses that id. It does not re-check the index buffer. A saved mesh binds its style and strength. An unsaved mesh binds the shared default. `RestoreSaved` then puts the knobs back to the published look, so the next mesh does not inherit the previous agent. The first catalogued mesh of the frame accepts a knob change, Save, or Clear. A key is a change from that published look. Switching agents is not a key, so the new agent does not copy the previous look into the default. A saved agent keeps the next key press continuing from that agent's style. Clear drops that agent's slot and the draw uses the shared default again.

`GlossifyMemory.ini` sorts before `GlossifyToggles.ini`. The panel click is handled in the Toggles Present, after Memory's Present, so the slot is written on the next frame. The click lights the SAVED label immediately. The label on the click frame is not proof the slot was written.

### Patched skins

A skin that replaces the body stays matte until its draws are listed in `GlossifyBase.ini`.

- Body, legs, torso, arms: oil before the `drawindexed`, then clear it.
- Face: only when that hash is a known face. A section named Head is not enough.
- Skip hair, earrings, and blend passes.
- Skip a mod that already calls `KatFXMatcap` itself.
- Set `z83 = 1` and `$\GlossifyFaceEngine\fHASH = 1` for the hooked draw.

`x83` means this draw is a mod body. `y83` means this draw is a mod face. `z83` means this draw came from a patched skin.

`BodyStart` oils when `x83 == 1` or stock body is on. Otherwise it nulls `t125`. `BodyEnd` nulls `t125`. `FaceDraw` runs the face engine only when `y83 == 1`. Stock face sections still match the real face hash, so Base Face alone glosses a patched face that kept the stock face mesh.

The skin's controller runs in the skin's ini, which is later than GlossifyBase. On a patched body it applies that skin's saved style after Glossify's stock pass. That is intentional. A patched look does not follow the stock knobs. SAVE LOOK stores `$oilSkin` and `$oilStrength` into the skin's persist variables. Style 0 is stored as 2.

All four switches off (stock face, stock body, patched body, patched face) leaves a patched skin matte. Closing the Glossify folder also removes gloss from patched skins, because the command lists it injected disappear with the folder.

### Hair and legs

Both `oilskinboo 2.0` and `油光布-全油化版` keep hair matte until the shared hair switch is on. An agent with a saved preset uses the hair stored in that preset. Ellen's hair IB `d44a8015` also holds her lower body and has no stock index split, so hair off leaves that whole component matte. Do not put a height mask back on her. Do not draw a stock index list into a mod vertex buffer.

For Rina, Lighter, Caesar, Soldier 0, and Vivian the stock hair stays matte, and a second draw uses the stock leg IB (`*LegIB.ib`, `match_priority = -1`, `match_first_index = 0`) so the bare legs inside that hair component shine. Hair on draws that leg IB last as well. Those index lists are valid only for the stock vertex buffer. A skin that replaces the hair mesh must not receive them. Drawing them into a mod VB scrambles the UVs, and the garbage triangles cover the face. This section runs before the mod replaces the index buffer, so `ib` is still the game hash. The vertex buffers are already the mod's. `if vb1 == 72537fa3` does not see that. In an `if`, `vb1` is a texture filter: it returns `filter_index` when the bound buffer matches a TextureOverride, and 0 when the buffer has no hash. A mod buffer is created by 3DMigoto and has no hash. Each game texcoord and blend used here has a marker section with `filter_index = 743222`. The stock split runs only when `vb1 == 743222 && vb2 == 743222`. On a mod mesh the stock leg IB is not drawn. Hair off leaves that component matte. Hair on sets `$mod_hold` and `$leg_hold`, binds oil for the mod's own draws, and the matching `TextureOverrideDisarm` at `match_priority = 9998` clears both flags and `ps-t125` before the next character. That disarm section does not set `handling`.

The last draw is the one left on screen. All five draw the matte range first and the oiled leg IB last. Hair on skips the original draw, oils it with `drawindexed = auto`, then draws the leg IB with oil last.

- Rina IB `cdb2cc7d`. Texcoord `0dda44b1`, blend `fef908be`. `06c78cb0` is her position buffer. A check on that hash misses the color pass, the stock split never runs, and the whole hair draw stays oiled. Hair `30177` matte, then legs `10041` with oil.
- Lighter IB `542b8aa9`. Texcoord `22a08e39`, blend `d88fa0aa`. Hair `29421` matte, then legs `18405` with oil.
- Soldier 0 IB `217ec790`. Texcoord `c6b7b3b2`, blend `d13ddfe1`. Hair `33762` matte, then legs `16008` with oil. The small piece at index `33762` is left alone.
- Vivian IB `c4eb6168`. Texcoord `406beb54`, blend `ef4a8bb6`. Hair `36537` matte, then legs `14250` with oil.
- Caesar IB `7a8fa826`. Texcoord `72537fa3`. The color-pass blend is `c2417533`. `6de24342` stays marked too, because older hair mods hook that buffer as `vb2`. Either game buffer in `vb2` satisfies the stock check. Her hair range `31059` also covers the lower body. Draw that range matte first, then `CaesarLegIB` `13173` with oil. Drawing `31059` last makes the hair and the lower body matte.

Sunbringer is three meshes, each with its own save slot. Oil the body index buffer and the face. Dracaene also has a separate leg buffer. Hair follows that agent's hair setting: Dracaene `9303ac84`, Lindverne `d7f5ad00`, Eldreda `e12e13f8`. Horns and Eldreda's coat stay matte: `41a44a7a`, `4b55e749`, `deeb209c`. The oiled hashes are Dracaene body `b7ca8a1d`, legs `8242fef3`, face `89e46f60`; Lindverne body `c0975bbf`, face `7bc7dc59`; Eldreda body `31c1e79c`, face `d64c8a36`. The old Dracaene NPC buffers are not these meshes.

Robin face is `785c2ca5` (head and eyes). Her hair IB `130fe8a9` follows her hair setting. Her body draw is hash `e7d37ae7` with `match_index_count = 62316`. Severian face is `1c78c21e`. Oil body `1a786493` and arms `425e096c`. Hair `dfc9cd38` follows his hair setting. Cape `b12e74cc` stays matte. Kafka face is `225828eb`. Oil body `31197379` and legs `29eeeab6`. Hair `5233d36f` follows her hair setting. Jacket `c46a33b3`, glasses `c0f68d6b`, and eyebrows `d71faa4c` stay matte. Do not use Honkai Star Rail Kafka hashes.

Unsaved agents follow `$\GlossifyMemory\default_hair`, which starts off. Ctrl+Alt+F6 and the Hair button set `hair_toggle`. `CommandListUseHair` flips that shared switch when the agent on screen has no preset, and flips only `$\GlossifyMemory\hair_<face hash>` after a preset exists. Save stores the shared switch into that slot. Reset drops the preset, so the agent follows the shared switch again. Reset does nothing while body oil is off. The value in use is copied into `$hair_gloss` and `$show_hair`. On the five shared meshes the matte range is drawn only when that agent's hair is off. Hair on still ends on the oiled leg IB. A replaced buffer takes the mod path above. Ellen's torso `e30fae03` stays on the body path. Do not copy a modded Ellen index count onto the stock mesh. Both folders claim every listed body, hair, and matte mesh with `$pass = 1` and `post $pass = 0`. `ShaderRegexClearPass` in `GlossifyBase` clears `$pass` on every vertex shader before `ZZMIv1` runs the texture checks, so a listed draw cannot leave the next street draw claimed. The NPC row opens a second page with its own Save and Reset. The world pass oils a color draw when `$pass` is 0 and `$npc_gloss` is on. It uses `$npc_style` and `$npc_strength`. When `$npc_gloss` is off, that same draw drops `ps-t125`, so a map left bound by the previous mesh does not shine on an NPC. The NPC page writes those directly. Save marks that preset. Reset returns style 2 and strength 1. Body gloss is not required. A priority `9998` section clears `$pass` after a mod's own draws. A priority `9999` section puts `$pass` back to 1 unless this draw already split the hair, then posts `$pass = 0` after the draw. An unmarked vertex buffer is not a reason to leave the mesh unclaimed during its own draw. The `9998` section still clears the hold flags before the draw and releases `ps-t125` after it. The five splits set `$pass_draw = 1` so that restore does not run. A mod face clears `$pass` in the command list, because `handling = skip` can drop the section post. Horns, Eldreda's coat, Severian's cape, and Kafka's jacket, glasses, and eyebrows stay matte. `CommandListSealAfterDraw` always drops `ps-t125` and does not set `$pass = 0`. `CommandListSealBeforeDraw` binds oil again only while both hold flags are still set.

Glossy stock hair while that agent's hair is off means the color-pass blend marker is wrong, or a character mod has already replaced `vb2`. `DISABLED_` is off. Do not debug stock Caesar hair while `Caesar - THICC (Hazeker)` is loaded. The header shows `Missing` and the engine folder name, read from `ZZ-MasterMods.json`, only when `$\KatFXMatcap\zzzMark` is not 777. Hair gloss follows `$hair_gloss` on its own index buffer. It does not wait for body gloss. Ellen's shared buffer still requires both, because there is no index split. Burnice's skirt is inside hair IB `f779fb81` (draws at index 0, 60, and 5127). The skirt is not its own buffer, so the hair switch moves both. The Chinese glyphs in that folder name are not in the atlas, so the ASCII part is what the panel can draw.

`zzLegMask.ini` is the t125 seal. Its regex calls `WorldBeforeDraw`, then `SealBeforeDraw`, then posts `SealAfterDraw`. `GlossifyNpcDraw.ini` uses namespace `zzNpcFace`, which sorts after `ZZMIv1`. It sheens a draw that samples `t4` when that texture is the R16 face normal, `$oil_draw` is still 0, `$npc_gloss` is on, and `$npc_face` is on. A listed agent face is `ib == 743221` and is left to its own pass. That face section clears `$pass` in its post, which runs before this pixel post, so `$pass` is already 0 on a listed face. `x123` stays 0. Do not put the height mask back. Shader-regex group order is the full namespaced section name, compared without case. `zGlossifyLegMask` sorts after `KatFXMatcap`, which is why the seal can see the oil sample. `GlossifyBase` sorts before `ZZMIv1`. `zzNpcFace` sorts after it.

## What not to build

- A character map bound with `ps-t3 = ResourceDiffuse` or any other hardcoded slot.
- A second `namespace = KatFXMatcap`, or any edit to `Matcap_ZZZ.ini`.
- Glossify stored inside the oil folder. An oil update deletes that folder.
- A hash saved in `global persist`.
- A stock leg IB drawn with a modded hair VB.
- A face hooked through `CommandListOilSkin`, or a face sheen with the warmup removed.
- A write to `o3`, or an override of `ps-t0`.
- A `Present` that clears `show_saved` or a save request unconditionally. The frame can Present again.
- A new hash table copied into a third ini. Stock hashes live in `GlossifyBase.ini`. The save slots live in `GlossifyMemory.ini`. Edit that file in place.
- UI, camera, and letterbox mods (the `UI` folder, TTLib) treated as character meshes. They are a different system.
- A `ShaderRegex` on the shared censor, main, or outline shaders, or a declaration of `t119`.
- A light-map sample that reads a stride-20 texcoord as a float at byte 8.

## Debugging a character mod

Work from the loaded files. A folder named `DISABLED_` is not loaded. The same author does not mean the same bug. Check this mod's ini before blaming Glossify, OilSkin, or RabbitFX.

1. **Name the draw.** Find the `drawindexed` that is on screen for the current toggles, and the `Resource\ZZMI\...` lines above it. That is the mesh and the maps this symptom can come from. A measurement from a different draw, or a different light map, does not describe this one.
2. **Read the buffer before sampling it.** Divide the file size by the `stride` in the ini. Bytes that do not divide are the wrong stride. On a stride-20 texcoord, bytes 0–3 are the vertex color and the UVs are the half-floats at byte 4 and byte 6. A float at byte 8 is a later channel. Confirm the sampled values sit in 0–1 before trusting them. Position up-axis is whichever component actually runs from feet to head on that mesh. Do not assume Z.
3. **Separate a shared cost from a per-draw cost.** A `ShaderRegex` on the censor, main, or outline pass runs for every character, including frames where this character is absent. So does a new declaration of `t119` (Glossify's face) or a second declaration of `t120` (OilSkin and RabbitFX already declare it). A `CommandList` that runs from one `TextureOverride` costs only that draw.
4. **Call the tool that already does the job.** A lace or glow cutout binds `Resource\RabbitFX\FXMap` and calls `CommandList\RabbitFX\Run` immediately before that `drawindexed`. RabbitFX discards alpha below 1 on the color, outline, and censor shaders, then clears `t61`. Do not edit `RabbitFX.ini`, and do not add a second regex for the same test. Bake a hard cut as alpha 0 and 255. Skip the call on a pass that has no mask UV, such as the battle shadow pass.
5. **Check the assignment keyword.** `ref` binds a resource. `ef` is not a keyword, so that line never binds. `ps-t0` is the shadow map. Character maps go through `Resource\ZZMI\...` and `CommandList\ZZMI\SetTextures`.
6. **Paint only the texels you measured, then check the neighbors.** Keep a copy of the file first. Change the channel the shader uses (light-map red is the sun ramp) and leave the other channels. After a BC7 round trip, compare the painted region and the region you meant to leave alone. Blocks that straddle the edge move. An ini change needs F10. A replaced texture or vertex buffer needs a restart when F10 still shows the old image.

### Confirmed cases

Sigrid's original Eclipsed Lacewing failed step 3. `Sigrid4_Transparency.ini` rewrote the censor, main, and outline shaders with 20, 20, and 13 extra instructions, tested a texture on every pixel while she was off screen, and declared `t119`. The fix is step 4: `FXMap2Cut.dds` (alpha 0 or 255) and `CommandList\RabbitFX\Run` before the two lace draws. The same ini had `ps-t8 = ef` on the battle glow. `ref` makes that line bind.

The first light-map read failed step 2. It used the float at byte 8, so the chest samples were the wrong pixels. With the half-float UV, the BodyB chest and upper lace (`SigridBodyBLightMap`) were red 77 and about 125. Those texels are now 255. Green and blue there were left alone. The BodyB leg lace on that same map is still 77. The BodyA torso (`SigridBodyALightMap`, about 246) and the socks (`SigridBodyALightMap2`, about 249) were already on the lit ramp and were not the file to paint.

On that body buffer, ordinary skin is `128, 128, 0, 0`. `85, 234, 0, 214` shades like the neck. Z runs from about 0.92 to 1.58, so Z is up here. Vertices at Z >= 1.45 stay, and so do vertices that are not the skin piece, including the side color `76, 255, 0, 255`.

Velina Phantom Moonstep is the same author and passes steps 3 and 4. `DISABLED_Velina Phantom Moonstep` has no `ShaderRegex` and no `t119`. It calls `CommandList\RabbitFX\Run` on its own draws. Leave it disabled unless asked.

## When a game update breaks a character

The mesh hashes change. The architecture does not. Hunt the new position, blend, texcoord, and IB hashes, then update the stock tables in `GlossifyBase.ini` and the matching slot in `GlossifyMemory.ini`. A known hash still glosses when a skin wins the implicit draw, because `checktextureoverride` runs every match. A hash that is not listed stays matte.

After any ini change, F10 in game.
