<p align="center"><img src="docs/icon.png" width="128" alt="ReRun icon"></p>

# ReRun

Play classic Windows games on a Mac with Apple silicon —
Resident Evil HD Remaster, the original Resident Evil, GTA, GTA2 (also natively,
through reG2), and Aion 1.9.
One button sets everything up, a second one plays.

ReRun downloads a Wine build, the graphics and video components the game needs,
and — for Steam games — the Steam client into a folder it manages, then plays the
game with **Play**: no bottles, wrappers or terminal.

🌐 **Website:** [studiocamera.app/rerun](https://studiocamera.app/rerun/)
📖 **Step-by-step setup guides, from a fresh Mac to the first room:**
[Resident Evil HD Remaster](https://studiocamera.app/guides/resident-evil-hd-remaster-on-mac/) ·
[Resident Evil (1996)](https://studiocamera.app/guides/resident-evil-1996-on-mac/) ·
[GTA](https://studiocamera.app/guides/gta-on-mac/) ·
[GTA2](https://studiocamera.app/guides/gta2-on-mac/) ·
[Aion 1.9](https://studiocamera.app/guides/aion-on-mac/)

## Supported games

| Game | Store | Status | Setup |
|------|-------|--------|-------|
| Resident Evil HD Remaster (`bhd.exe`) | [Steam 304240](https://store.steampowered.com/app/304240/) | ✅ Playable, including movies — Metal graphics option in ReRun 0.1.11+ | [Guide](https://studiocamera.app/guides/resident-evil-hd-remaster-on-mac/) |
| Resident Evil (1996, `Biohazard.exe`) | Japanese PC release (MediaKite) + [Classic REbirth](https://classicrebirth.com/index.php/downloads/resident-evil-classic-rebirth/) | ✅ Playable, SD or HD textures — ReRun 0.1.1+ | [Guide](https://studiocamera.app/guides/resident-evil-1996-on-mac/) |
| GTA (1997, `GTAWIN.EXE`) | The Windows version, with its `GTADATA` folder, or Rockstar Classics' free release (ReRun 0.1.14+) | ✅ Playable, full screen at 800×600 in 32-bit color — ReRun 0.1.5+ | [Guide](https://studiocamera.app/guides/gta-on-mac/) |
| GTA2 (`gta2.exe`) | Version 9.6: Rockstar's 2004 freeware release or a patched retail copy | ✅ Playable — widescreen with the [gta2dx9](https://github.com/gebdag/gta2-rtx-remix) renderer (freeware release) or 4:3, dusk or noon, optional HD textures — ReRun 0.1.4+ | [Guide](https://studiocamera.app/guides/gta2-on-mac/) |
| GTA2 reG2 (native) | The same GTA2 folder: freeware release or a 9.6 retail copy | ✅ Playable natively through [reG2](https://github.com/reG2-project/reG2), without Wine — ReRun 0.1.16+ | [Below](#gta2-reg2) |
| Aion 1.9 (`bin32/aion.bin`) | Your own 1.9 Windows client + private server | ✅ Playable with Metal graphics, on your own server or a friend's — ReRun 0.1.8+ | [Guide](https://studiocamera.app/guides/aion-on-mac/) |

More games are planned — each one gets the same care: its movies, full screen
and frame rate working out of the box.

## Requirements

- A Mac with Apple silicon, running **macOS 15** or later (ReRun 0.1.15+; earlier versions need macOS 26)
- **Rosetta 2** (Wine runs as an x86_64 process)
- Your own copy of the game: HD Remaster on Steam, the Japanese PC release
  of the 1996 game, GTA's Windows version, or GTA2 9.6 (the freeware release
  for widescreen), or an Aion 1.9 client
- About **20 GB** of free space for Wine, Steam and the HD Remaster
  (about 1 GB for Wine alone, for the classic game; GTA and GTA2 share their
  own Wine, about 1 GB more)

Aion **This Mac** also needs [Apple’s container tool](https://github.com/apple/container#initial-install), installed separately, and additional disk space for the client, server images, and persistent database. ReRun downloads the selected Go or Java 21 server images on first Play.

Rosetta is a one-time install if you have never opened an Intel app. Since
0.1.18, Set Up installs it for you after asking for your password; to do it
yourself:

```sh
softwareupdate --install-rosetta --agree-to-license
```

## Install

1. Download the latest `ReRun-<version>-macOS.zip` from
   [Releases](https://github.com/rafabertholdo/rerun/releases/latest).
2. Unzip it and move **ReRun.app** to `/Applications`.

ReRun is signed with a Developer ID and notarized by Apple, so it opens without
a Gatekeeper warning.

## Resident Evil HD Remaster

Pick **HD Remaster** at the top of the window. Illustrated steps:
[the HD Remaster setup guide](https://studiocamera.app/guides/resident-evil-hd-remaster-on-mac/).

1. **Set Up** — downloads Wine, the graphics and video components and Steam
   (about 250 MB) and creates a Windows environment.
2. **Install in Steam** — Steam opens; sign in and install
   Resident Evil HD Remaster. ReRun notices when the download finishes.
3. **Play** — Steam starts with the game.

Turn on **Door skip** to cut the door, stair and lift animations between rooms.
ReRun installs its own port of
[ThirteenAG's door skip plugin](https://github.com/ThirteenAG/RE0.RE1.DoorSkipPlugin)
as `scripts/rerun-doorskip.asi`, loaded by the Ultimate ASI Loader as
`dinput8.dll` from ThirteenAG's release (pinned to its checksum). The 2016
plugin no longer matches the game's June 2026 update, so ReRun 0.1.12+ replaces
it. Turning door skip off removes the plugin again.

Already have the game in **CrossOver, Whisky, Sikarugir, GameToMac or Pixel
Port**? ReRun finds that Steam and offers to copy it, sign-in and downloaded
game included, instead of downloading everything again.

## Resident Evil (1996)

The original PC port, played from a folder you put together. Classic REbirth
only supports the **Japanese release by MediaKite** — not the US or European
ones. Full walkthrough:
[the Resident Evil (1996) setup guide](https://studiocamera.app/guides/resident-evil-1996-on-mac/).

1. **Build the game folder.** Create a folder and copy `Biohazard.exe` and the
   `JPN` folder (inside `horr` on the CD) into it. Without the MediaKite CD, use
   the `Biohazard.exe` from Capcom's
   [1.01 patch](https://classicrebirth.com/index.php/download/biohazard-pc-cd-rom-patch-version-1-01/).
2. **Add Classic REbirth.** Extract the
   [Classic REbirth DLL](https://classicrebirth.com/index.php/download/resident-evil-dll-fix-for-classic-edition/)
   (1.1.3) next to `Biohazard.exe`.
3. **HD textures (optional).** Copy the contents of the
   [Resident Evil HD mod](https://www.moddb.com/mods/resident-evil-hd-mod/downloads/resident-evil-hd-mod)
   into the folder — it's the `hires` folder that matters. Optionally add the
   [high-quality video pack](https://www.moddb.com/downloads/re1-classic-rebirth-high-quality-video-pack).
4. **In ReRun**, pick **Classic (1996)**. Press **Set Up** if you haven't (for the
   classic game it installs Wine only, no Steam), then **Choose Game Folder**.
5. **HD textures** on or off, then **Play**. The first time, Classic REbirth's
   Configuration window opens: set *Resolution* to *Fullscreen* and press OK.
   Untick *Always boot in configure mode* to skip it next time.

```
Biohazard PC/
├── Biohazard.exe
├── ddraw.dll        ← Classic REbirth
├── JPN/
└── hires/           ← HD mod (optional)
```

**What ReRun changes in the folder.** Nothing you put there is modified.

- It writes `Biohazard-rerun.exe` beside the original and plays that copy. The
  game always picks the third Direct3D device, which is the hardware one on
  Windows, but Wine lists only two, so the original stops with *"Failed to
  initialize the DirectX"*. The copy picks Wine's hardware device — one byte.
- With **HD textures** on, it downloads
  [HD Loader](https://github.com/Madxbio97/bio1hd-rework)'s `dsound.dll` (pinned
  to a commit and checksum) into the folder. The HD mod's own `bio1hd.asi`
  writes past its texture buffer and crashes under Wine, so ReRun never loads
  `.asi` mods; HD Loader reads the same `hires` pack.

## GTA

The 1997 original, its Windows version: `GTAWIN.EXE` in a `GTAWIN` folder
beside the game's `GTADATA`, which it reads as `..\GTADATA`. Step by step:
[the GTA setup guide](https://studiocamera.app/guides/gta-on-mac/).

Since 0.1.14 ReRun also plays Rockstar Classics' free release as it installs,
with `WINO\Grand Theft Auto.exe` in place of `GTAWIN\GTAWIN.EXE`. Nothing needs
renaming or patching. You don't need Windows to install it: unpack the
installer with `unshield` (`brew install unshield`) and the game is in
`Program_Executable_Files/`. `Track8.wav` won't extract this way, so that radio
track is missing.

```sh
unzip -q GTAINSTALLER.exe -d extract
unshield x extract/GTAINSTALLER/data1.cab
rm -rf extract
```

1. Put the game folder (the one with `GTAWIN` or `WINO`, and `GTADATA`) anywhere on your Mac.
2. **In ReRun**, pick **GTA**. Press **Set Up** if you haven't (Wine only, no
   Steam), then **Choose Game Folder** and pick the game's folder or its `GTAWIN` or `WINO`.
   GTA and GTA2 have their own Wine (see [GTA2](#gta2)), so after updating from
   0.1.5 or earlier, press Set Up once more.
3. **Play**. The first time, ReRun downloads cnc-ddraw (400 KB). The game fills
   the screen in 4:3; the menus are 640×480, the city 800×600 in 32-bit color.

You don't need the game's `SETTINGS.EXE` or `GTA.REG`.

```
GTA/
├── GTAWIN/
│   ├── GTAWIN.EXE
│   ├── ddraw.dll    ← cnc-ddraw, written by ReRun
│   └── ddraw.ini    ← its settings, written by ReRun
└── GTADATA/
    └── player_a.dat
```

**What ReRun changes.**

- GTA draws in 8-bit and 32-bit DirectDraw. Wine's own DirectDraw runs it, but
  on a Mac nothing reaches the screen, so ReRun puts
  [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) (pinned to its
  checksum) beside `GTAWIN.EXE`, which scales the game to a borderless
  full-screen window through OpenGL.
- The game keeps the mode it plays in inside `GTADATA\player_a.dat`, and the menu
  that changes it can't be reached, so a copy set to 320×200 stays there. ReRun
  sets that one byte to 800×600 at 32 bits, the game's highest mode, which also
  uses its 24-bit textures. Nothing else in the file changes.
- It writes the game's registry settings (English, installed in its folder). The
  keys are written only when missing, so changes made in `SETTINGS.EXE` stay.

## GTA2

Version 9.6, played from its folder. Step by step:
[the GTA2 setup guide](https://studiocamera.app/guides/gta2-on-mac/).

Two builds carry that version: the **2004 freeware release** Rockstar gave away
(installer [archived on the Internet Archive](https://archive.org/details/gta2_rockstar-classics),
1.6 MB `gta2.exe`) and **1999 retail copies** patched to 9.6 (3.5 MB `gta2.exe`).
Both play; only the freeware one works with the widescreen renderer.

> **Correction:** ReRun 0.1.2 and its docs said they played the freeware
> release, but that version was tested with a retail copy. Both share the same
> `dmavideo.dll`, so the freeware release plays too; 0.1.3 was tested with both.

1. Put the GTA2 folder (the one with `gta2.exe` and a `player` folder with the
   save slots) anywhere on your Mac.
2. **Widescreen (optional, freeware release only)** — from the
   [gta2dx9 release](https://github.com/gebdag/gta2-rtx-remix/releases), copy
   `gta2dx9.dll`, `gta2dx9_vid.dll` and the `gta2dx9*.ini` files into the folder.
   **Keep the game's own `d3ddll.dll` and `dmavideo.dll`** — the zip has copies
   under those names, and ReRun needs the originals when Widescreen is off.
3. **In ReRun**, pick **GTA2**. Press **Set Up** if you haven't (Wine 10.0
   only, no Steam; once more after updating from 0.1.5 or earlier), then
   **Choose Game Folder**.
4. **Widescreen** on or off, then **Play**.
   - **On** — ReRun's build of gta2dx9 draws the game at 16:9 at your display's
     resolution, with the intro movie.
   - **Off** (or without gta2dx9) — GTA2's own renderer, 4:3 at 1280×960, no
     intro movies. Wine keeps that mode in the top left corner, so ReRun covers
     the rest of the screen, the menu bar and the Dock in black while the game
     is in front.
5. **Dusk** — on, the levels' dusk lit by street lamps and headlights; off, noon.
   Works with both renderers.
6. **HD textures** (widescreen only) — the city's tiles upscaled 4× with
   [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN). The pack is made on
   your Mac from your own copy of the game the first time you play with it on:
   a few minutes, about 400 MB in a `gta2hd` folder beside the game. ReRun
   downloads the upscaler (about 50 MB) first, if it isn't there yet.

```
GTA2/
├── gta2.exe          ← freeware build for widescreen
├── d3ddll.dll        ← the game's own
├── dmavideo.dll      ← the game's own
├── gta2dx9.dll       ← optional, widescreen
├── gta2dx9_vid.dll   ← optional, widescreen
├── gta2dx9.ini       ← optional, widescreen
├── player/
└── data/
```

**What ReRun changes.** Nothing you put in the folder is modified; ReRun writes
copies beside it and keeps the video settings in the Wine prefix's registry.
Controls, sound and your name stay the game's own.

- GTA2 only runs in 16-bit color and switches to 640×480 for its menus, a mode
  Wine's Mac driver doesn't list, so ReRun plays it in a Wine virtual desktop
  whose own mode list has it.
- GTA2 lays out its HUD for a 4:3 screen as wide as the real one. On a 16:9
  display the mission messages (text and portrait) were drawn below the bottom
  edge — on Windows too. ReRun always gives the game a 4:3 screen size: with
  gta2dx9 that only lays out the HUD, and the world is still drawn at 16:9.
- **Widescreen** plays `gta2dx9-rerun.dll`, ReRun's build of gebdag's
  renderer, copied beside the folder's `gta2dx9.dll` (which stays as it came).
  The original only lights the city through RTX Remix, so it was always
  daylight; ReRun's build lights dusk with Direct3D's own lights, up to eight
  lamps and headlights at a time, and can draw the HD textures pack. Its
  source is [rafabertholdo/gta2-rtx-remix](https://github.com/rafabertholdo/gta2-rtx-remix/tree/rerun),
  branch `rerun`: gta2dx9 v0.8.5 plus ReRun's changes. Since 0.1.15 it ships
  with its own `gta2dx9_vid-rerun.dll`, which finds the renderer under ReRun's
  name, and the menus no longer draw over each other.
- It also writes `gta2-rerun.exe`, a copy of `gta2.exe` with one check
  patched. Losing focus, GTA2 closes its screen and minimizes itself, and Wine
  never restores it, so switching apps froze the game; the copy keeps running
  in the background. gta2dx9 presents into a child of the game's window
  (`own_window=1` in `gta2dx9.ini`), which ReRun's helper sizes to the screen:
  its default always-on-top window stayed above every Mac app.
- **GTA2's own renderer** uses `dmavideo-rerun.dll`, beside the game's
  `dmavideo.dll`: the game takes exclusive full screen before changing the
  display mode, and under Wine every mode switch then drew into a drawable of
  the old size — a black screen. The copy swaps those two calls. ReRun's helper
  restores the window the game minimizes on losing focus, and the game reopens
  its screen when it's active again. The intro movies are off: the Bink player
  faults on them under Wine.
- **No more freezes: GTA runs on Wine 10.0.** GTA2 could stop drawing and
  responding after anything from a minute to two hours, in every mode. The
  cause is in Wine 11's macOS build: every call from Windows code into macOS
  (each OpenGL call among them) switches the thread's GS register with a
  system call, and under Rosetta that call very occasionally comes back as a
  `SIGSYS`. Wine then loses the thread, and it dies: first Direct3D's command
  thread, which left the game waiting forever (0.1.4 turned that thread off),
  then, since 0.1.4, the game's own. Sikarugir's Wine 10.0 doesn't make that
  system call, so from 0.1.6 GTA and GTA2 get their own Wine 10.0 and Wine
  prefix, beside Resident Evil's Wine 11. Widescreen at dusk, which froze
  within 3–7 minutes on Wine 11, has run 30 minutes clean.

**Why no ray tracing.** gta2dx9 was written for RTX Remix, which path traces
through Vulkan ray tracing and NVIDIA's DLSS, NRD and RTXDI. MoltenVK has no
ray-tracing pipelines and none of NVIDIA's libraries run on a Mac, so ReRun uses
the renderer without Remix and lights dusk itself, with Direct3D's lights.

## GTA2 reG2

[reG2](https://github.com/reG2-project/reG2) is GTA2 rebuilt from its
decompiled code into a native Mac app, so this tab needs no Wine (ReRun 0.1.16+).
It plays the original game logic at its original speed, with widescreen at your
display's resolution, smooth frame rates, day and night, twin stick, autosave
and online multiplayer, each one optional in reG2's own **OPTIONS** menu.

1. **In ReRun**, pick **GTA2 reG2** and press **Set Up**: it downloads reG2
   0.9.1 (about 10 MB) from its GitHub release, pinned to its SHA-256.
2. **Choose Game Folder** — the same GTA2 folder as the GTA2 tab (the one with
   `gta2.exe`). The freeware release works.
3. **Play**. The first time, reG2 copies the game's files from that folder
   into ReRun's data folder (`reg2/game`, about 400 MB), then starts in full
   screen.

reG2's settings and saves stay in `reg2/game`, apart from GTA2 under Wine, so
the two tabs keep separate progress. reG2 is a beta made by the reG2 project:
report its bugs [there](https://github.com/reG2-project/reG2/issues), and
ReRun's (Set Up, Play) here.

## Options

- **Graphics** (HD Remaster) — *OpenGL (WineD3D)*, *Vulkan (DXVK)* through MoltenVK
  to Metal, or *Metal (D9MT)* straight to Metal (ReRun 0.1.11+). Metal D9MT
  downloads the same renderer and Wine engine as Aion on first Play, and Steam
  restarts on it. ReRun 0.1.12 fixes a black screen on Metal in 0.1.11. Try another one if the game stutters or draws incorrectly.
- **Full screen** (HD Remaster) — plays borderless at your display's resolution. The game
  always runs at 60 FPS.
- **Settings → Data folder** — where Wine, Steam and the game live
  (default `~/Library/Application Support/ReRun`; GTA and GTA2's Wine is in
  its `gta` folder). Choose it before setting up.
- **Settings → Metal performance HUD** — frame rate and GPU overlay.
- **Settings → Share anonymous usage and error reports** — on by default since
  0.1.16; see [Privacy](#privacy).
- **Door skip** (HD Remaster) — skips the door animations between rooms.
- **HD textures** (classic) — the `hires` pack through HD Loader, or the
  original look.
- **GTA** — no switches: full screen, 4:3, 800×600 in 32-bit color.
- **Widescreen** (GTA2, with gta2dx9 in the folder) — 16:9, or GTA2's own 4:3.
- **Dusk** (GTA2) — the levels' dusk with lamps and headlights, or noon.
- **HD textures** (GTA2 widescreen) — the city's tiles upscaled 4×, made from
  your game's files on first use.
- **⋯ menu** — open Steam or choose the game folder, show logs, or stop the game.

## Aion 1.9

ReRun plays Aion with **Metal D9MT** graphics on a server you run on this Mac or a
friend shares. The hosted AionGO server was shut down, and 0.1.20 removes it from the
list: on earlier versions, pick another **Server**. Bring your own Windows 1.9 client; ReRun does not download the game.
See the [Aion setup guide](https://studiocamera.app/guides/aion-on-mac/).

1. Pick **Aion**, press **Set Up** if needed, and **Choose Game Folder**: select
   the folder containing `bin32/aion.bin` and the game's data.
2. **Server → This Mac** is the default and starts the server here. **Invite** joins a
   friend's shared server, and **Address** connects to a compatible private login
   server; neither needs step 3.
3. For **This Mac**, install
   [Apple's container tool](https://github.com/apple/container#initial-install).
   **Server software → Go** is the default; **Java 21** is a reference option.
   Play downloads the selected versioned images. Login accounts are shared,
   while Go and Java keep separate characters and quest progress.
4. **Graphics → Metal D9MT** is the default and downloads its renderer on
   first Play. **Limit to 60 FPS** defaults on; turn it off for uncapped play.
   **OpenGL** remains available. Saved graphics and server choices are retained.
5. Press **Play** and keep ReRun open. Startup can remain black for about a
   minute before login; allow loading to finish.

### Graphics improvements

The [AionD9MT](https://github.com/rafabertholdo/AionD9MT) renderer provides
smooth camera input, correct texture conversion and a selectable frame cap.
ReRun installs native DirectX shader compiler dependencies in the Metal
prefix to correct fog, waterfalls, water caustics and terrain rendering.
The renderer also fixes the memory-write slowdown that could drop gameplay
to 1 FPS. Its engine, Wine prefix and shader cache stay separate from other games.

### Server features and progress

[AionGo](https://github.com/rafabertholdo/AionGo) implements login, chat,
characters, world entry, combat, skills, inventory, crafting, trading, mail,
broker services, groups, alliances, loot rolls, legions and looking for a group.
All **1,923 source quest IDs** have implementations. Individual quest branches
and full server parity still need validation; see the
[current server progress](https://github.com/rafabertholdo/AionGo/blob/main/go/PORTING.md).
Java 21 remains a reference option with known 1.9 protocol differences.

Local server images and persistent data use Apple's container storage on the
internal disk. Closing ReRun disconnects the connections it maintains.
Launch with ReRun's **Play** if authorization fails.

## Troubleshooting

- **Set Up fails with "Bad CPU type in executable"** — Rosetta isn't
  installed. Update to ReRun 0.1.18 or later, which installs it during Set Up,
  or run the `softwareupdate` command under [Requirements](#requirements).
- **Set Up fails with "The download of Template-1.0.15.tar.xz failed with HTTP 404"** —
  Sikarugir removed that template. Update to ReRun 0.1.16 or later and press
  **Set Up** again.
- **Black screen after the Capcom logo** — the game's movies need GStreamer.
  ReRun installs it; if you pointed ReRun at a data folder from another tool,
  run Set Up again.
- **"This Biohazard.exe isn't a version ReRun knows"** — it isn't the Japanese
  1.01 executable (SHA-256 `25be34d4f4586e9ec84e39412915ae1de38af1fc5924c02824d38e15c8406458`).
  Use the one from Capcom's 1.01 patch.
- **HD is on but the classic game looks original** — the `hires` folder isn't
  next to `Biohazard.exe`. If only some rooms stay low-resolution, those
  textures aren't in the pack for your Classic REbirth build.
- **ReRun keeps asking for access to a removable volume** — your data or game
  folder is on an external drive; allow it in System Settings → Privacy &
  Security → Files & Folders → ReRun.
- **"ReRun can't save files in…"** or **"the volume is read only"** — the game
  folder is on a disc image or another read-only disk. Copy it to your Mac and
  choose the copy. Since 0.1.21, ReRun checks this when you choose the folder.
- **GTA2 in 4:3 goes black when it changes screen mode** — its `dmavideo.dll`
  isn't the 9.6 build ReRun patches, so it runs as it came (0.1.16 refused to
  start it; 0.1.17+ starts it). Turn on Widescreen with gta2dx9, or use the
  GTA2 reG2 tab.
- **"This GTA2 folder has no Dmavideo.dll"**, **"This GTA2 folder isn't
  complete"** or **"reg2 exited with status 1"** — the folder has `gta2.exe` but
  not the whole game. Choose the folder GTA2 is installed in, with
  `gta2.exe`, `dmavideo.dll` and `data`. Since 0.1.19, ReRun checks this when
  you choose the folder and names what's missing.
- **"The gta2dx9 renderer needs the freeware release's gta2.exe"** — the folder
  has a retail `gta2.exe`. Use the freeware release, or turn Widescreen off.
- **GTA says "Please run 'Settings' first"** — its keys are missing. Press Play
  in ReRun again; it writes them before starting.
- **GTA shows a black screen** — cnc-ddraw isn't beside `GTAWIN.EXE`. Start
  the game from ReRun, which puts it back.
- **GTA2 froze** — update to ReRun 0.1.6 or later and press **Set Up** on the
  GTA2 page once: it installs the Wine 10.0 that GTA and GTA2 now run on. If it
  still freezes, leave it frozen and attach *⋯ → Show Logs* to an issue.
- **GTA2 says "Unable to open file: player\plyslot0.dat"** — the folder has no
  `player` folder. Copy it from an installed GTA2.
- **Anything else** — *⋯ → Show Logs* opens the Wine and Steam logs. Please
  attach them to an [issue](https://github.com/rafabertholdo/rerun/issues).

## How it works

| Component | Source |
|-----------|--------|
| Wine 11 (x86_64, wow64, with winegstreamer), for Resident Evil | [Sikarugir engines](https://github.com/Sikarugir-App/Engines) |
| Wine 10.0, for GTA and GTA2 | [Sikarugir engines](https://github.com/Sikarugir-App/Engines) (`WS12WineSikarugir10.0_6`) |
| GStreamer + gst-libav, MoltenVK, DXVK-macOS (d9vk), gnutls | [Sikarugir wrapper template](https://github.com/Sikarugir-App/Wrapper) 1.0.30 (ReRun 0.1.16+; 1.0.15 before) |
| Metal D9MT and Wine 11 adapter (Aion) | [AionD9MT](https://github.com/rafabertholdo/AionD9MT), based on [d9mt](https://github.com/neo773/d9mt) and [DXMT](https://github.com/3Shain/dxmt) |
| Go and Java 21 server images (Aion, optional local hosting) | [AionGo](https://github.com/rafabertholdo/AionGo) |
| Steam client | Valve's `SteamSetup.exe` |
| HD Loader (classic, HD textures) | [bio1hd-rework](https://github.com/Madxbio97/bio1hd-rework) |
| Ultimate ASI Loader (HD Remaster door skip; the plugin is ReRun's port of it) | [RE0.RE1.DoorSkipPlugin](https://github.com/ThirteenAG/RE0.RE1.DoorSkipPlugin) |
| cnc-ddraw 7.1.0.0 (GTA) | [cnc-ddraw](https://github.com/FunkyFr3sh/cnc-ddraw) (MIT) |
| gta2dx9 renderer (GTA2 widescreen): ReRun's build ships in the app, you add the rest | [gta2-rtx-remix](https://github.com/gebdag/gta2-rtx-remix) (MIT) |
| reG2 0.9.1 (GTA2 reG2, native, downloaded by Set Up) | [reG2](https://github.com/reG2-project/reG2) (its port: AGPL-3.0) |
| Real-ESRGAN x4plus, ncnn/Vulkan (GTA2 HD textures, downloaded on first use) | [Real-ESRGAN v0.2.5.0](https://github.com/xinntao/Real-ESRGAN) (BSD-3-Clause) |

Every download is pinned to a SHA-256 checksum and resumes after an interruption.

## Privacy

Since 0.1.16 ReRun sends anonymous usage and error reports through Firebase
Analytics and Crashlytics: which game an action was for (set up, play, open
Steam, share an Aion server), whether it worked, and the error message when it
didn't, with your home folder replaced by `~`, plus crash reports. It sends no
names, folder paths, game files or Steam details. They show which games are
played and which setups break, so problems like a vanished download get fixed
before many people hit them. Turn them off in **Settings → Share anonymous usage
and error reports**.

## Credits

ReRun stands on [Wine](https://www.winehq.org), [Sikarugir](https://github.com/Sikarugir-App),
[DXVK-macOS](https://github.com/Gcenx/DXVK-macOS), [MoltenVK](https://github.com/KhronosGroup/MoltenVK)
and [GStreamer](https://gstreamer.freedesktop.org). The classic game runs on
[Classic REbirth](https://classicrebirth.com) by Gemini, with HD textures from the
Resident Evil HD mod and [HD Loader](https://github.com/Madxbio97/bio1hd-rework).
Door skip is ported from [ThirteenAG](https://github.com/ThirteenAG)'s plugin, with methods found by FluffyQuack. GTA draws
through [FunkyFr3sh](https://github.com/FunkyFr3sh)'s cnc-ddraw. GTA2's
widescreen renderer is [gebdag](https://github.com/gebdag)'s gta2dx9, and its HD
textures are upscaled with [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)
by Xintao Wang et al.

ReRun is not affiliated with Capcom, Rockstar, Valve or NCsoft. Aion is a trademark of NCsoft. Resident Evil is a trademark of
Capcom; GTA and GTA2 are trademarks of Take-Two Interactive; Steam is a trademark of Valve. You need to own the games you play. ReRun doesn't include or download the
games, Classic REbirth or the Resident Evil HD texture pack. It includes its own
build of gta2dx9 (MIT license); GTA2's HD textures are made from your copy of the
game on your Mac, never downloaded.

---

Made by [Rafael Bertholdo](https://studiocamera.app/about/).
