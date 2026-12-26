#     DeadLockLowRAMvRAM

<img width="368" height="472" alt="rrrr" src="https://github.com/user-attachments/assets/9def43a9-0ef9-4a85-b235-eb93b6ac3d6e" />

Essentially a guide to further aggressive optimization of RAM and VRAM consumption
A set for running **Deadlock** on computers with very small amounts of RAM and
video memory. The reference point is systems around **8 GB RAM + 1–2 GB VRAM**
(integrated graphics or low vram potato card); 
below this threshold there is nowhere left to shrink the
configuration.

**Read this in other languages:** 
· [**English**](README.md)
· [**Українська**](README_ukrainian.md)
· [**Русский**](README_russian.md) 

- **Tested on:** 
  Ryzen 5 3500U, Vega 8, 8 GB RAM, NVMe SSD, 612p–720p.
  Ryzen 5 5600H, GTX 1650, 16 GB RAM, NVMe SSD, 1440p.

- **Files that were modified:** [OptimizationLock Maxfps Ver.2.1](https://github.com/Sqooky/Sqooky-configs-or-Optimizationlock)
  by Sqooky. All of my changes can be found by searching for `remi` directly in
  the files; the original structure is preserved.
- **Files compressed even further than mine:** [VTexDown(clamp64)](https://gamebanana.com/mods/763586) by laund.

- **Do not use memory cleaners and other "super fps booster apps"** like Mem Reduct. They don't clean
  memory, but throw data the game needs out of fast RAM into the page file —
  hence stutters and drops(recommended for all PC setups).

## Contents

- [Repository contents](#repository-contents)
- [Launch options](#launch-options)
- [Required mods](#required-mods)
- [Windows preparation](#windows-preparation)
- [Manual installation](#manual-installation)
- [Installing mods via Deadlock Mod Manager](#installing-mods-via-deadlock-mod-manager)
- [In-game settings](#in-game-settings)
- [Additional links](#additional-links)
- [Credits](#credits)

## Repository contents

| File | Where to put it | Why |
|---|---|---|
| [`autoexec.cfg`](autoexec.cfg) | `game\citadel\cfg\autoexec.cfg` | 94 cvars in 9 sections: memory, textures, lighting, particles, UI, sound. |
| [`gameinfo.gi`](gameinfo.gi) | `game\citadel\gameinfo.gi` | Sqooky Maxfps config with my edits; already includes the path to `addons`. |
| [`My texture mod`](https://github.com/misipisa/DeadLockLowRAMvRAM/releases/tag/mod_1.0) | VPK в `game\citadel\addons\` | Compressed UI and textures: less disk space and faster menu loading. More information can be found in the release notes. |

## Launch options

> [!WARNING]
> **Never add `-preload`.** On 8 GB RAM it eats up the remaining memory
> and only kills performance; it can only be useful with a large
> amount of RAM/VRAM (it may remove some stutters).

Paste the whole line into **Steam → Deadlock → Properties → General → Launch
Options**:

```text
-dx11 -nojoy -high +exec autoexec.cfg -particles 1 -softparticlesdefaultoff -particle_disable_diffuse
```

| Option | What it does |
|---|---|
| `-dx11` | Launches the game on DX11. Vulkan in Deadlock eats more RAM/VRAM and after 40+ minutes shows a strange memory overuse. |
| `-nojoy` | Disables gamepad and joystick support. |
| `-high` | Gives the game process high priority in Windows. |
| `+exec autoexec.cfg` | Executes `autoexec.cfg` at game startup. |
| `-particles 1` | Reduces particle detail and count. |
| `-softparticlesdefaultoff` | Disables soft particles by default. |
| `-particle_disable_diffuse` | Disables diffuse particle lighting. |

## Required mods

The links are current at the time of writing. All mods are installed into
`game\citadel\addons\` — manually or via Deadlock Mod Manager.

### Base mods
	//I provide download links right away; via DeadLockModManager copy the names, at the very bottom you can find links to the authors' pages.

1. **[My texture mod](https://github.com/misipisa/DeadLockLowRAMvRAM/releases/tag/mod_1.0)**
   — repacks the game's textures; most impact only from repacking UI files. 
> [!WARNING]
> **In release you can find 2 files remiscale_dir.7z and remiscale512_dir.7z,
> you can try them out to see which one you prefer in performance,
> remiscale_dir.7z wins like a ~200MB ram and little bit vram,
> but i add remiscale512_dir.7z if the low-quality textures are just too awful.**
   ```text
    First and foremost, it is heavily inspired by a modification by sqooky;
    at the same time, it was developed alongside a mod by laund,
    which went much further in terms of texture compression;
    after discussions with him, I modified my mod.
   ```
   
2. **[Clutter Be Gone](https://gamebanana.com/mods/722853)** — removes unnecessary particles.
   I recommend three submods with the least impact on gameplay and that don't kill the clarity of the game:
   - [screenspace_city_73612.zip](https://gamebanana.com/dl/1926623)
   - [walker_a09d8.zip](https://gamebanana.com/dl/1926630)
   - [clean_door_a0c41.zip](https://gamebanana.com/dl/1926629)
3. **[No Snow/No Snow Particles](https://gamebanana.com/dl/1928967)**
   — delete snow from the current event(very huge fps buff)
4. **[Ultra Competitive Clean Map](https://gamebanana.com/dl/1856987)**
   — cleans the map.
5. **[Audio fix](https://github.com/misipisa/DeadLockLowRAMvRAM/raw/refs/heads/main/pak52_dir.vpk)** 
   — It changes the underlying calculation for the game's audio refresh rate, resulting in a very good FPS boost.
6. **[Highfps Souls Outline](https://gamebanana.com/dl/1919075)** — lightened
   souls outlines. Starts helping only once you've already squeezed out 60+ FPS; below
   60 frames the mod is useless.
7. **[Borderless Fullscreen Mod](https://gamebanana.com/dl/1848431)** — a borderless
   window; useful when you set a resolution below the monitor's native resolution.
8. **[Low LOD FPS Patrons pack](https://gamebanana.com/dl/1929671)** — reduces
   the LOD detail of ammo models (ama hidden king ye ye).

   
### My files
- **[`autoexec.cfg`](autoexec.cfg)** — all parameters and their differences from the common
  configs are described in the comments inside.
- **[`gameinfo.gi`](gameinfo.gi)** — Sqooky Maxfps base, all changes
  are listed above and in the comments inside.

## Windows preparation

- **Page file:** manually set **25–30 GB** on an SSD (or leave
  the system one with at least 24 GB of headroom). With 8 GB RAM it must not be disabled.
- **Clean Windows:** there are enough ready-made builds and guides online. An
  interesting tool is
  [ChrisTitusTech/winutil](https://github.com/ChrisTitusTech/winutil).
- **Defender (highly recommended):** add the Deadlock folder and
  `%LOCALAPPDATA%\Deadlock` to exclusions — there will be fewer micro-stutters when
  loading textures, or remove/disable it completely via the program above, it it may free up about 300-1500 MB ram.
- **[NoSteamWebHelper](https://github.com/Aegisir/NoSteamWebHelper):** Depending on the situation, it may free up about another 300 MB ram.

## Manual installation

The path `C:\Program Files (x86)\Steam\steamapps\common\Deadlock` is given as an
example. If your Steam library is on another drive, replace it with yours; below
it is shortened to `…\Deadlock`.

1. **Close Deadlock and Deadlock Mod Manager.** In Steam open
   **Deadlock → Manage → Browse local files** — you'll land in
   `…\Deadlock\game\citadel`.
2. **Make backups (optional)** next to the originals:
   - `gameinfo.gi` → `gameinfo.gi.bak`;
   - `cfg\autoexec.cfg` → `autoexec.cfg.bak` (if the file already exists);
3. **Set the launch options** from the
   [Launch options](#launch-options) section in Deadlock's properties in Steam.
4. **Install `autoexec.cfg`:** copy the file from the repository into
   `…\Deadlock\game\citadel\cfg\autoexec.cfg`, replacing the existing one. If the `cfg` folder doesn't exist,
   create it;
5. **Install `gameinfo.gi`:** copy the file from the repository into
   `…\Deadlock\game\citadel\gameinfo.gi`, replacing the existing one. It already contains the line
   `Game "citadel/addons"` in `SearchPaths`, so the `addons` folder is read
   immediately.
6. **Add mods manually** (if you don't use DMM):
   - unpack the mod archive (`.zip` / `.7z` / `.rar`) and find the `*.vpk` file inside
     (usually `pakNN_dir.vpk` or `*_dir.vpk`; `remicustom_dir.7z`
     contains `remicustom_dir.vpk`);
   - copy the VPK into `…\Deadlock\game\citadel\addons\` (create the folder if
     it doesn't exist) — only into the root, no subfolders;
   - rename the file to `pakNN_dir.vpk`, where `NN` is a free number from `01`
     to `99`, for example `pak01_dir.vpk`, `pak02_dir.vpk`. The game loads only
     names of this form; when two mods conflict, the lower number wins.

## Installing mods via Deadlock Mod Manager

[Deadlock Mod Manager](https://deadlockmods.app/download)
([GitHub](https://github.com/deadlock-mod-manager/deadlock-mod-manager)) lays out VPKs into `addons` on its own, keeps track of `pakNN` numbers, and enables/disables mods.
On Windows it can be installed with the command `winget install --id=Stormix.DeadlockModManager`.

1. Launch DMM and let it find the Deadlock folder (it usually detects it itself;
   the path can be corrected in **Settings → Game**).
2. Before replacing `autoexec.cfg` and `gameinfo.gi` from this repository, close
   both the game and DMM. After DMM's first launch, check that your files are in
   place: the manager can rewrite `gameinfo.gi` and autoexec by itself.
3. Open **Mods Library → Add Local Mod** (or the add-mods page).
   or/and Drag the downloaded mod file to DMM into the upload area: `.vpk`,
   or directly `.7z`, for example `low_uiraw_dir.7z` or archives from GameBanana.
4. Enter a name (the rest is optional), add the mod to the library and
   enable its file in the mod list.
> [!WARNING]
> **5. DON'T FORGET TO ENABLE THE MODIFICATIONS in the manager!!!**

> [!WARNING]
> **6. HIGH RECOMMENDATION START DEADLOCK FROM STEAM OR DESKTOP ICON AFTER INSTALLATION AND CLOSE DMM ALWAYS**

## In-game settings
	//For some settings that I checked, I will indicate the fps loss in % relative to what I measured
	
   - **In game:** 
1. Screen resolution - if you have the same setup like a ryzen 3500u, set a 1280×720 window and,
   using the mod, choose exclusive in a borderless window,
   render scale 85–100%; I still recommend 100% — if your native resolution is 1080p,
   there will be a 1.5x reduction in pixels, which looks much sharper.
   check or google the integer-based scaling options for your monitor—or similar settings,
   such as scaling factors of 1.2, 1.333, 1.5, or 1.7.
3. Turn anti-aliasing off right away, both fsr (15 - 20%) and fxaa (10 - 15%); the game doesn't have the best implementation of both anti-aliasing types,
   VERY DEBATABLE, I DON'T RECOMMEND IT!!! ACHTUNG!!!
   if it still hurts the eye and you have a weak nvidia graphics card or an amd integrated GPU,
   I recommend unlocking their native solutions via the nvidia control panel or adrenalin,
   you can ask an AI (nvidia fxaa (3 - 5%), morphological AA amd (2 - 15%)), (if you don't have adrenalin,
   since I know it isn't installed because of the abundance of bugs, then there are no options on amd; intel integrated graphics are outside my knowledge).
4. All settings should already be cranked down to 0 because of `gameinfo.gi`,
   but if not, manually set all settings to minimum and copy the config into the game again.

## Additional links

My Discord is `remisya` — if you want to correct me or add something, maybe you've found a solution to something better than I did; I'd be glad to hear how to further optimize this junk.

## Credits

- **[Sqooky](https://github.com/Sqooky/Sqooky-configs-or-Optimizationlock)** —
  for OptimizationLock Maxfps, the configs and the texture downscaler,
  which became the basis of `gameinfo.gi`.
- **[laund](https://gamebanana.com/members/5929122)** — the authors of this mods:
  [Clutter Be Gone](https://gamebanana.com/mods/722853),
  [Highfps Souls Outline](https://gamebanana.com/mods/750917),
  [VTexDown(clamp64)](https://gamebanana.com/mods/763586)
- To the authors of the GameBanana mods:
  [No Snow/No Snow Particles](https://gamebanana.com/mods/754408),
  [Ultra Competitive Clean Map](https://gamebanana.com/mods/730134),
  [Borderless Fullscreen](https://gamebanana.com/mods/727733),
  [Low LOD FPS Patrons pack](https://gamebanana.com/mods/754647).
