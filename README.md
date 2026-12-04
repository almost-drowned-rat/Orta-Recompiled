<p align="center">
  <img src="assets/icon_256.png" alt="Orta Recompiled" width="160">
</p>

<h1 align="center">Orta Recompiled</h1>

<p align="center">
  <b>Panzer Dragoon Orta (Xbox, PAL) as a native game for Windows and Linux - rebuilt from its own code on your PC.</b>
</p>

<p align="center">
  <a href="https://github.com/almost-drowned-rat/Orta-Recompiled/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/almost-drowned-rat/Orta-Recompiled?label=release"></a>
  <a href="https://github.com/almost-drowned-rat/Orta-Recompiled-Android/releases/latest"><img alt="Android" src="https://img.shields.io/github/v/release/almost-drowned-rat/Orta-Recompiled-Android?label=android"></a>
  <img alt="Windows | Linux" src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-informational">
  <img alt="Vulkan 1.3" src="https://img.shields.io/badge/renderer-Vulkan%201.3-red">
  <a href="LICENSE"><img alt="GPL-3.0-or-later" src="https://img.shields.io/badge/licence-GPL--3.0--or--later-green"></a>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#play-in-three-steps">Play in three steps</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#getting-started">Download</a> ·
  <a href="#features-in-detail">Features</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#building-from-source">Building</a> ·
  <a href="https://github.com/almost-drowned-rat/Orta-Recompiled-Android">Android</a>
</p>

A static recompilation of *Panzer Dragoon Orta* (Xbox, Europe / PAL) into native PC code, with a Vulkan renderer and a
set of modern extras: higher resolutions, the game's own widescreen mode, antialiasing, button remapping and a full
settings menu inside the game.

> This project contains **no game data, no game code and no keys**. You need your own copy of the game (PAL disc).

> **AI disclosure:**  AI assistance yes (Claude Code by Anthropic).

> **v1.2.1:** your disc image is never deleted any more, also when you put it into `game/` (#6).
>
> **v1.2.0:** far fewer shader stutters the first time an effect appears - the release ships a list of the game's
> shader keys and builds them at the start, and what the list misses is built in the background. The first start
> is about a third faster and needs less than half the memory. Since v1.1.2 **MENU BUTTONS** in CONTROLS keeps
> A = confirm / B = cancel in menus; since v1.1.1 MSAA on the whole 3D scene and an optional **bloom** in
> **POST PROCESSING**; since v1.1.0 also on **Linux** (AppImage or `.tar.gz`). Playable from the first episode to the
> end credits - I played it through myself. If you still find a bug, please report it as an issue, I will try to fix each one as fast as I can.
> **Android:** an app of its own, with its own version numbers - [Orta Recompiled for Android](https://github.com/almost-drowned-rat/Orta-Recompiled-Android)
> ([download](https://github.com/almost-drowned-rat/Orta-Recompiled-Android/releases/latest)).

## Highlights

| | | |
|---|---|---|
| ⚙️ | **Native port** | - the original Xbox code translated to C ahead of time<br>- compiled for your PC, no CPU emulation at run time<br>- Vulkan 1.3 renderer, SDL3 for window, input and audio<br>- the game's own sound engine on an emulated audio chip<br>- built on your PC from your own disc |
| 🖥️ | **Resolution and widescreen** | - render resolution from the original 480 lines up to 5x (1080p, 1440p, 4K)<br>- 4:3, 16:9, 16:10 and 21:9 - never stretched<br>- 16:9 is the game's own widescreen mode<br>- 21:9 at your monitor's exact ratio<br>- no black bars in gameplay at any aspect ratio<br>- field of view: original or wider by +5 up to +30 |
| ✨ | **Post processing** | - antialiasing: FXAA, SMAA, MSAA 2x or 4x<br>- MSAA smooths the whole 3D scene<br>- anisotropic filter up to 16x<br>- optional bloom with a strength from 1 to 10<br>- upscaling with AMD FSR 1.0 (preset and sharpness)<br>- the game's own brightness and contrast |
| ⚡ | **Smooth play** | - far fewer shader stutters: a shipped list of the game's shaders, built at the start<br>- SHADER COMPILE HYBRID: a stand-in shader draws until the real one is built<br>- on-screen FPS, frame time and game speed<br>- V-Sync<br>- frame pacing picked for your display by itself<br>- the game runs at its original 60 fps |
| 🔊 | **Sound** | - the game's own sound engine and effects mix<br>- SPEAKERS: stereo or 5.1 (the game's own surround mix)<br>- 5.1 applies after a restart and needs a 5.1 output device<br>- the game's own volumes |
| 🎮 | **Controls** | - gamepads out of the box via SDL3, with the game's own vibration<br>- keyboard and every gamepad (Xbox, PlayStation, Switch, generic) remappable per device<br>- identical pads share one mapping<br>- a bad mapping can never lock you out of the menus<br>- MENU BUTTONS: A confirms / B cancels in menus whatever the mapping says |
| 📋 | **Settings in the game** | - everything in the game's own OPTIONS menu, no external tool<br>- RECOMP OPTIONS in pages: POST PROCESSING, DISPLAY, PERFORMANCE, RENDERING<br>- Y puts the selected line back to its default<br>- EXIT GAME in the main and the pause menu<br>- every change kept, also after a restart |
| 🌍 | **Languages** | - English, German, French, Spanish, Italian<br>- Japanese (the European disc carries the complete Japanese text)<br>- SYSTEM follows the Windows language<br>- the game's own lines keep their language, new lines are in English |
| 📦 | **Installer built in** | - one setup window: your disc image and the install folder, then **Go**<br>- the image is checked, extracted and verified<br>- a wrong game or an unsupported version is refused with a clear message<br>- your disc image is never changed or deleted<br>- the compiler ships with the release, no internet needed |
| 📁 | **Everything in one folder** | - movable, even to a USB stick<br>- nothing written outside it<br>- no registry, no AppData, no shortcuts, no temp files left behind<br>- on Linux nothing in `~/.config` or `~/.local/share` |
| 🎬 | **Extras** | - playable from the first episode to the end credits<br>- your own boot animation before the game (`media/boot.mpg`)<br>- F12 screenshots<br>- every setting can be forced for one run with `ORTA_<SETTING>`<br>- `--repair` builds everything again, saves untouched |
| 📱 | **Android** | - an app of its own, with its own version numbers<br>- touch controls with touch aiming<br>- gamepads and a handheld's own controls<br>- [Orta Recompiled for Android](https://github.com/almost-drowned-rat/Orta-Recompiled-Android) |

## Play in three steps

1. **Download** the build for your system from [Releases](https://github.com/almost-drowned-rat/Orta-Recompiled/releases/latest) (or the [Android app](https://github.com/almost-drowned-rat/Orta-Recompiled-Android/releases/latest)).
2. **Start it and pick your disc image** - your own *Panzer Dragoon Orta* (Europe / PAL) - and the folder to install into.
3. **Wait a few minutes once** while your game is built - then play. Every later start goes straight in.

## How it works

```mermaid
flowchart LR
    A["Your disc image<br/>(Europe / PAL)"] --> B["Check, extract<br/>and verify"]
    B --> C["Translate<br/>Xbox code to C"]
    C --> D["Compile<br/>for your PC"]
    D --> E["Native Orta<br/>Vulkan + SDL3"]
```

The original Xbox code is translated to C ahead of time and compiled on your PC at the first start - a few minutes,
only once; the translator and the compiler ship inside the release, nothing is downloaded. Around the game's own code
everything is new: the Vulkan renderer, SDL3 for window, input and audio, and the settings menu. Because the game is
built on your machine from your own disc, neither the game's code nor its data are shipped here.

---

## A benchmark for option-c

This port is first and foremost a **benchmark for option-c**, a branch of my fork of the xboxrecomp toolkit
([xboxrecomp-option-c](https://github.com/almost-drowned-rat/xboxrecomp-option-c)).

**What option-c is:** a change of the toolkit's code model at the root. The lifter (which translates the Xbox code to
C) used to keep the guest CPU's registers in globals and access the game's state through blanket `volatile` - correct,
but the compiler could keep almost nothing in host registers. option-c gives every guest thread its own register set,
passed to each translated function as a `__restrict` context, without blanket `volatile` (after the model of
[XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp), MIT). The result is C code the compiler can really
optimise. It was only merged after a gate of conformance tests against real x86, a behaviour comparison on a real game
and micro-benchmarks ([docs/option_c.md](https://github.com/almost-drowned-rat/xboxrecomp-option-c/blob/main/docs/option_c.md)).
My earlier port, THPS 2X Recompiled, still runs on the older code model; Panzer Dragoon Orta is the first complete
game on option-c.

**Comparison** with two independently developed recompilations of the same game: SeveerJ's
[Orta_PC_Recomp](https://github.com/SeveerJ/Orta_PC_Recomp) v0.8 (Experimental) and wootbeer's
[ortarecomp](https://github.com/wootbeer/ortarecomp) v0.1.12 (beta), each the latest release. I measured all three on
2026-11-17 in one session on the same machine (laptop with an RTX 3050 Ti), each at 16:9, 480 lines, antialiasing
off, anisotropic filtering off, windowed, 60 fps (frame interpolation off); nothing else running. CPU in cores busy,
RAM = working set (private memory in brackets). Menus, movie and attract demo without input, 300 s each; gameplay =
episode 1 from a new game, played by hand in all three (the same 140 s window):

| | Orta Recompiled v1.2.0 | Orta_PC_Recomp v0.8 | ortarecomp v0.1.12 |
|---|---|---|---|
| CPU, menus | 0.25 | 0.31 | 1.33 |
| CPU, movies | 0.24 | 0.39 | 0.66 |
| CPU, attract demo (real-time 3D) | 0.45 | 0.96 | 0.57 |
| CPU, gameplay (played) | 0.38 | 1.02 | 0.59 |
| GPU, attract demo | 8 % at 1.5 GHz, 15.3 W | 41 % at 1.9 GHz, 26.6 W | 13 % at 1.5 GHz, 16.1 W |
| GPU, gameplay (played) | 8 % at 1.5 GHz, 15.4 W | 41 % at 1.9 GHz, 26.4 W | 13 % at 1.5 GHz, 16.0 W |
| RAM, menus | 368 MB (421) | 282 MB (348) | 303 MB (621) |
| RAM, attract demo | 380 MB (417) | 387 MB (451) | 354 MB (696) |
| RAM, gameplay (played) | 412 MB (420) | 435 MB (456) | 385 MB (790) |

In menus and movies all three use the GPU only a little (3-8 %, the same ~15 W). At such low loads the reported
GPU load jumps between runs of the same program, so I give no ranking there. About 65-75 MB of this port's RAM are
the shaders it builds at the start from its shipped list (v1.2.0), so that effects do not stutter the first time
they appear.

**Only a benchmark, not a competition.** I measure against these projects because they are the best way to see
what option-c brings - not to rank anyone's work. Each of them has its own strengths, and these are numbers from one
machine and one scene set; all three projects are young and will change. They also serve different players:
Orta_PC_Recomp runs on DirectX 11, so it also supports older hardware; ortarecomp brings its own extras (frame
interpolation, Lossless Scaling frame generation). Both target the USA version; this port is the PAL version and needs a GPU with Vulkan 1.3.

---

## Getting started

Download the latest release from [Releases](https://github.com/almost-drowned-rat/Orta-Recompiled/releases).

### Requirements
- Windows 10/11, 64-bit, **or** Linux x86-64 with glibc 2.35 or newer (e.g. Ubuntu 22.04+, Fedora 36+, Arch /
  CachyOS), X11 or Wayland
- A GPU whose driver offers **Vulkan 1.3** with the extension `VK_KHR_push_descriptor` (NVIDIA GTX 900 and newer,
  AMD RX 400 and newer, Intel HD 500 / UHD 600 and newer, Intel Arc). If something is missing, the game says so at
  the start and names your GPU, its Vulkan version and what it lacks.
- Your own copy of *Panzer Dragoon Orta* (Europe / PAL)
- About **7 GB** of free disk space for the first start (the image and its extracted files); about **4 GB** once
  you delete the image yourself (the port never deletes it). **No internet needed:** the compiler ships inside the release zip / AppImage / `.tar.gz`.

| | Windows | Linux | Android |
|---|---|---|---|
| System | Windows 10 / 11, 64-bit | x86-64, glibc 2.35+ (e.g. Ubuntu 22.04+, Fedora 36+, Arch / CachyOS) | Android 10+, arm64 |
| Graphics | Vulkan 1.3 + `VK_KHR_push_descriptor` | Vulkan 1.3 + `VK_KHR_push_descriptor` | Adreno GPU with a Turnip driver, or Vulkan 1.3 |
| Game | your *Panzer Dragoon Orta* (Europe / PAL) disc image | same | same |
| Disk space | about 7 GB at the first start, about 4 GB without the image | same | about 7 GB at the first start, about 3.5 GB after it |
| First start | a few minutes, once | a few minutes, once | about 7-10 minutes, once |


### Supported version

| Version | Title ID | `default.xbe` SHA-1 |
|---|---|---|
| Europe (PAL) | 4947002B | `57213FF35A19807DEF664F9018CC2923815DFA1F` |

Other versions (USA, Japan) are refused with: *"This Panzer Dragoon Orta version is not supported. Supported
version(s): Europe. Please provide a supported version."*

### First start (Windows)
1. Download `Orta-Recompiled-v<version>-win64.zip` (about 95 MB, the compiler included) from the release page and
   unpack it (keep the `tools\` folder next to the exe).
2. Start `orta_launcher.exe`. The setup window asks for your disc image (`.iso`, XISO or full redump
   image) and the folder to install into (**Install to:**, the launcher's own folder by default). Press **Go**.
3. For another folder the launcher copies itself there (with the compiler zip and a short `media\README.txt`) and
   continues there; it then sets everything up, the progress in the window:
   - the image is checked, extracted and verified,
   - the compiler ([llvm-mingw](https://github.com/mstorsjo/llvm-mingw), a fixed release, pruned to what the game
     needs, in the zip's `tools\`) is used from there - nothing is downloaded,
   - the game's code is translated and compiled on your PC (a few minutes, only once - about 4 on a 6-core
     laptop).
4. Then the game starts. Later, start `orta_launcher.exe` in the install folder - it goes straight into the game
   (the game itself is `data\orta.exe`).
5. Optional: add a boot video (see next section).

Already have an extracted disc? Put the files (or one image) into `game\` next to the exe and start it there - it
installs in place, as before.

### First start (Linux)
1. Download `Panzer_Dragoon_Orta_Recomp-<version>-x86_64.AppImage` from the release page and put it into a folder
   of its own (everything the port writes goes into that folder, beside the AppImage).
2. Make it executable (`chmod +x Panzer_Dragoon_Orta_Recomp-*.AppImage`, or in your file manager's properties).
3. Start the AppImage. The setup window asks for your disc image and the folder to install into (the AppImage's
   own folder by default; another folder gets a copy of the AppImage). Press **Go**. (Or put the disc image /
   the extracted disc into `game/` beside the AppImage, or start it with `--image /path/to/your.iso`.)
4. The window checks and extracts the image and builds the game (a few minutes, only once; clang, Python and
   everything else needed ship inside the AppImage, nothing is downloaded); then the game starts. Every later
   start goes straight into the game. The image is never deleted; once the game is installed you can delete an
   image in `game/` yourself to free about 3 GB (keep a copy of it somewhere).
5. If it does not start because FUSE is missing, run it with `--appimage-extract-and-run` as the first argument.

The folders beside the AppImage are the same as on Windows (`game/`, `media/`, `saves/`, `data/`); nothing is
written to `~/.config` or `~/.local/share`.

### First start (Linux, without AppImage)
The same program also comes as `Panzer_Dragoon_Orta_Recomp-<version>-x86_64.tar.gz` - the AppImage's contents,
unpacked, for systems without FUSE or if you prefer plain folders.
1. Unpack it anywhere (`tar -xzf Panzer_Dragoon_Orta_Recomp-*.tar.gz`); it makes one folder
   `Panzer_Dragoon_Orta_Recomp-<version>-x86_64/`.
2. Start `./orta_launcher` in that folder (terminal or double-click); with `--image /path/to/your.iso`
   or with your disc image in `game/` inside that folder. The first start builds the game as above.

Everything the port writes (`game/`, `media/`, `saves/`, `data/`) goes into that folder, next to the start script;
`app/` holds the program itself and is never written to. The licences are in
`app/usr/share/panzer-dragoon-orta-recomp/tools/licenses/`.

### Updating from an earlier version
Unpack the new zip over the old folder and start `orta_launcher.exe`. The game is built once more at the next
start (a few minutes); your `saves\` and `media\` stay. **From v1.2.x to v1.3.0:** the start file is now
`orta_launcher.exe` and the game lives in `data\` - the old `Panzer Dragoon Orta Recomp.exe` is removed by the new
launcher. **Linux:** replace the AppImage in its folder (the old `ORTA` beside it is removed at the first start) -
or unpack the new `.tar.gz` and move your `game/`, `media/` and `saves/` into the new folder; they stay as they are.

> **Windows warning:** the exe is not signed. **SmartScreen** shows "Windows protected your PC" – click
> **More info → Run anyway**. **Smart App Control** (Windows 11) blocks unsigned apps completely; the port can only
> run with Smart App Control turned off.

---

## Features in detail

Click a topic to open it.

<details>
<summary><b>Native port and rearranged menus</b></summary>

**Native port, no emulator**

- The original Xbox code is translated to C ahead of time and compiled for the PC – no CPU emulation at run time.
- **Vulkan 1.3** renderer, **SDL3** for window, input and audio, plain **C** code.
- The game's own sound engine runs on an emulated audio chip, with the game's own effects mix.

**Rearranged menus**

- **Main menu:** CONTINUE, NEW GAME, PANDORA'S BOX, OPTIONS, **EXIT GAME** (asks before it quits). The practice
  missions moved into OPTIONS.
- **Pause menu:** CONTINUE, RETRY, **EXIT GAME** (asks with the game's own dialog), SAVE & QUIT, QUIT GAME - aiming
  and vibration are set in OPTIONS only.
- New lines are in English in every language; the game's own lines keep their language.

</details>

<details>
<summary><b>Options menu and RECOMP OPTIONS</b></summary>

**Rearranged options menu**

Everything is set inside the game's own **OPTIONS** menu – no external tool, no overlay. **Y puts the selected line
back to its default** - only that line. Every change is kept when you leave the menu, also after a restart.

| Entry | What it does |
|---|---|
| **PRACTICE** | The game's practice missions (flying, aiming, dragon forms). |
| **SOUND** | The game's own volumes, and **SPEAKERS**: stereo or 5.1 (the game's own surround mix; applies after a restart, needs a 5.1 output device). |
| **CONTROLS** | AIMING (normal / inverted), VIBRATION, **BUTTON MAPPING** (keyboard or controller, then remap its buttons) and **MENU BUTTONS** (FIXED: A confirms / B cancels in menus whatever the mapping says - the default; AS MAPPED: menus follow the mapping). |
| **RECOMP OPTIONS** | All port settings (see below). |

**RECOMP OPTIONS**

Changes are saved immediately. Settings that need a restart are marked, and leaving the menu asks **RESTART NEEDED**.

| Page | Settings |
|---|---|
| **Post processing** | The picture settings, all applied at once: **brightness and contrast** (the game's own, now visible on the PC screen), **antialiasing** (off, FXAA (default), SMAA, MSAA 2x, MSAA 4x - MSAA smooths the whole 3D scene), **anisotropic filter** (off up to 16x), **bloom** (off by default; a glow around bright light, not on the console) with a **bloom strength** from 1 to 10, and **upscaling**: bilinear (default) or **AMD FSR 1.0** - with FSR two more lines appear, the **preset** (quality, balanced, performance: the internal resolution) and the **sharpness** (low to max) |
| **Display** | **Display mode** (borderless (default), fullscreen (exclusive), windowed – window size and position are remembered), **render resolution** (from the original 480 lines up to 5x, e.g. 1080p, 1440p, 4K – independent of the window size; set by the FSR preset while FSR is on), **aspect ratio** (4:3, 16:9, 16:10 or 21:9 – 16:9 is the game's own widescreen mode; 16:10 and 21:9 widen the view further, the HUD moves to the screen edges; never stretched) and **field of view** (original, or wider by +5 up to +30) |
| **Performance** | **V-Sync**, and three on-screen counters, each on or off: **FPS**, **frame time** (the longest frame of the last half second) and **game speed** (100 % = as fast as the console; it drops when the game stalls). The game runs at its original 60 fps |
| **Rendering** | **Shader compile**: HYBRID (default - a quick stand-in shader draws until the real one is built, so nothing is left out and nothing waits), WAIT, SKIP or OFF; **shader notice** (a small "building shaders" note in the corner, on by default) |
| **Language** | System (follows Windows), English, German, French, Spanish, Italian, Japanese (the European disc carries the complete Japanese text) |
| **Boot animation** | Plays your own intro video before the game, for example the original Xbox boot animation ;) |

**F12** saves a screenshot into `screenshots\`. Frame pacing is no menu line any more: the port picks the best mode
for your display by itself; `frame_pacing=` in `saves\settings.ini` can still force one (`display+paced`,
`timer+paced`, ...).

</details>

<details>
<summary><b>Widescreen (16:9, 16:10, 21:9)</b></summary>

- Panzer Dragoon Orta has its own 16:9 mode; ASPECT RATIO 16:9 switches the game to it - menus included.
- 16:10 and 21:9 build on it: more of the world at the sides, the HUD (health, gauges, radar) at the screen edges,
  text lines kept whole. 21:9 takes your monitor's exact ratio (e.g. 3440x1440 or 2560x1080).
- **No black bars in gameplay, at every aspect ratio:** the console version leaves 16 lines black at the top and
  the bottom (hidden by the overscan of a CRT TV). Here the 3D fills the whole height instead - you see a bit more
  of the world above and below, nothing is stretched (#8). Menus and movies keep their own layout.
- The mouse cursor hides itself over the game window after 2 seconds without movement.
- The game arranges some screens differently at 4:3 and 16:9 (e.g. the options background: a dense cloud layer at
  4:3, a large relief with thin clouds at 16:9) - both are the game's own layouts.

</details>

<details>
<summary><b>Button remapping</b></summary>

- Keyboard and every gamepad (Xbox, PlayStation, Switch, generic) can be remapped per device; identical pads share
  one mapping.
- The menus always stay usable with the default layout, so a bad mapping can never lock you out.

</details>

<details>
<summary><b>Everything in one folder and the built-in installer</b></summary>

**Everything in one folder**

- The port runs from one folder that can be moved or copied anywhere – even to a USB stick.
- **Nothing is written outside it:** no registry, no AppData, no shortcuts, no temp files left behind.

**Installer built in**

- A small setup window (Windows 95's look on Windows, Windows 2000's on Linux) asks for two things: your disc image
  and the folder to install into. **Go** builds the game there, the progress in the same window, and then starts it.
  Quitting during the installation asks first and stops cleanly. Your disc image is only read - it is never changed
  or deleted, wherever it lies (since v1.2.1 also when you put it into `game\`).
- The image is checked, extracted and verified; a wrong game or an unsupported version is refused with a clear
  message.
- No GPU with Vulkan 1.3? The setup and the game say so at once, with an apology, instead of crashing.

</details>

---

## Where your files go

```
Panzer Dragoon Orta Recomp/
├── orta_launcher.exe                start this (sets everything up on the first start, then starts the game)
├── game/                            YOUR GAME: put the disc image or extracted files here
├── media/                           YOUR MEDIA (read only – the port never changes it)
│   └── boot.mpg                     optional boot animation
├── saves/                           your saves and settings – never deleted
│   ├── UDATA/4947002B/              the game's saves
│   └── settings.ini                 all port settings
├── data/                            the game, caches and logs
│   ├── orta.exe                     the port – built on your PC on the first start
│   └── xbox_apu.dll                 the audio emulation (LGPL, replaceable - see Licence)
├── screenshots/                     F12 screenshots
└── tools/                           translator, compiler and licences (used on the first start and for a repair)
```

### Game → `game\`
- One disc image (`.iso`) or the extracted disc folder. `default.xbe` must sit directly in `game\`.
- The image is extracted, every file is verified, and the image stays where it is - the port never deletes it.
  Once the game runs you can delete an image in `game\` yourself to free about 3 GB. (Up to v1.2.0 an image in
  `game\` was deleted after a verified install.)

### Boot animation → `media\boot.mpg`
- Your own intro video, played before the game starts. It cannot be skipped – keep it short. It can be switched
  off in RECOMP OPTIONS (the change applies at the next start).
- Format: MPEG-1 video with MP2 audio. Convert any video once with the free [ffmpeg](https://ffmpeg.org), keeping it
  at full quality (1080p, 60 fps):
  ```
  ffmpeg -i boot.mp4 -c:v mpeg1video -q:v 1 -qmin 1 -bf 2 -g 30 -pix_fmt yuv420p -c:a mp2 -b:a 256k boot.mpg
  ```
- A `boot.mp4` or `boot.mkv` alone is not played; BOOT ANIMATION then says "CONVERT BOOT VIDEO TO BOOT.MPG  SEE
  README". The port never converts or changes your files.
- Never shipped with the port – you supply your own video.

---

## Controls

Gamepads work out of the box via SDL3, with the game's own vibration (OPTIONS → CONTROLS → VIBRATION). Keyboard
default (physical key positions):

| Key | Xbox pad |
|---|---|
| W A S D | left stick |
| Arrow keys | D-pad |
| Enter / Backspace | Start / Back |
| I / J / K / L | Y / X / A / B |
| U / O | Black / White |
| Z / P | left / right trigger |

Remap in **OPTIONS → CONTROLS → BUTTON MAPPING**.
**Emergency exit:** if a mapping leaves you stuck, start once with the environment variable `ORTA_BIND_RESET=1`, or
delete the `bind.` lines from `saves\settings.ini`.

---

## Advanced

- **Settings file:** `saves\settings.ini` (plain `key=value`), shared by the menus.
- **Overrides:** every setting can be forced for one run with an environment variable `ORTA_<SETTING>` (e.g.
  `ORTA_ASPECT_RATIO=16:9`); an override is not written to the file.
- **Logs:** `data\orta.log` (the previous run is kept as `orta.previous.log`); the first-start setup logs to
  `data\launcher.log`. Please attach `data\orta.log` to a bug report.
- **Frame rate or stutter reports:** start with the environment variable `RECOMP_FRAME_TIME=1` and attach
  `data\frametime.csv` too.
- **Repair:** `orta_launcher.exe --repair` unpacks, translates and compiles everything again;
  `saves\` and `media\` are never touched.

---

## Known issues

- Loading a level can show one longer frame (about 0.2 s) - the loading itself, not a shader.
- The Sega Saturn *Panzer Dragoon* in Pandora's Box is not part of this port (selecting it shows a message).
- The game has no custom soundtracks.
- The exe is not signed (see *Windows warning* above).

---

## Roadmap

- **v0.6.0-beta:** open beta - playable from the start (tested through the first episodes), the reworked options
  menu.
- **v0.6.1-beta:** setup window, rearranged main and pause menus with EXIT GAME, vibration, options kept on leaving.
- **v0.9.0:** 16:10 / 21:9, field of view, frame pacing, 5.1 sound; water and Pandora's Box background fixed; the
  freeze at the end of episode 3 fixed; less memory.
- **v1.0.0:** playable to the end credits - fixes for episodes 3, 6 and 7, the red special effect and the Saturn
  entry; Japanese; 21:9 at the monitor's exact ratio.
- **v1.1.0:** Linux (AppImage); a smaller Windows zip without any download; the options help texts complete again;
  every controller drives the game. Android in its own repository.
- **v1.1.1:** POST PROCESSING in RECOMP OPTIONS; MSAA on the whole 3D scene; bloom with an adjustable strength; Linux also as
  `.tar.gz`.
- **v1.1.2:** menu text at 16:10 / 21:9 back in place; MENU BUTTONS in CONTROLS (A / B fixed in menus).
- **v1.2.0:** far fewer shader stutters in the first session (a shipped pipeline list, shaders built in the
  background); the first start about a third faster with less than half the memory.
- **v1.2.1:** your disc image is never deleted, also when it lies in `game/` (#6).
- **v1.2.2:** no black bars in gameplay - the 3D fills the whole screen height at every aspect ratio (#8).
- **v1.3.0:** the options reorganised into pages (POST PROCESSING, DISPLAY, PERFORMANCE, RENDERING); upscaling
  with AMD FSR 1.0; a game-speed counter; shaders drawn with a stand-in while they build (HYBRID); frame pacing
  chosen automatically; F12 screenshots; only `orta_launcher.exe` on top, the game in `data\`.
- **After v1.3.0:** maintenance - fixes from your reports.

### Non-goals
- Online play (the game has none).
- The Sega Saturn bonus game.

---

## Building from source

The release exe is built from this repository and the toolkit
[xboxrecomp-option-c](https://github.com/almost-drowned-rat/xboxrecomp-option-c); Windows 10/11 x64.
Folder layout (`tools\paths.ps1`; every path **without spaces**, the compiler and Ninja use them directly):

```
<root>\projects\orta\<this repo>      generated files go to <root>\projects\orta\private\
<root>\tools\xboxrecomp_orta          the toolkit; its dependencies go to <root>\tools\private\
<root>\roms\xbox\                     your disc image (optional, lift.ps1 -Iso takes any path)
```

1. `powershell -ExecutionPolicy Bypass -File tools\setup.ps1` – installs Python 3.12, CMake, Ninja, LLVM-MinGW (UCRT)
   and the Vulkan SDK with winget, and `capstone` for Python.
2. `tools\deps.ps1` – builds glslang and SDL3 from source with the same compiler.
3. `tools\lift.ps1 -Iso "<path to your PAL .iso>"` – extracts the disc into the install folder and generates the C
   code (into a `private\` folder next to the repo, never into it).
4. `tools\build.ps1` – builds into the portable install folder `Panzer Dragoon Orta Recomp\`.
5. Optional: `tools\release.ps1 -Version <name>` – the single release exe (the launcher with its payload).

---

## Legal

This repository and its releases contain no game data, no XBE, no generated game code and no keys. You need your
own legally obtained copy of the PAL disc.

This project is not affiliated with or endorsed by SEGA or Smilebit. *Panzer Dragoon* and all related names and
trademarks belong to their respective owners.

---

## Credits & third-party code

| Project | Used for | Licence |
|---|---|---|
| [sp00nznet/xboxrecomp](https://github.com/sp00nznet/xboxrecomp) | toolkit base: XBE lifter, kernel/runtime, game template | MIT |
| [TGP482/XboxXBE-Recomp](https://github.com/TGP482/XboxXBE-Recomp) | the code model of option-c (per-thread register context) | MIT |
| [antoxa2584x/burnout3-sw](https://github.com/antoxa2584x/burnout3-sw) | Vulkan NV2A renderer, back-end interface, pushbuffer executor | MIT |
| [xemu-project/xemu](https://github.com/xemu-project/xemu) | MCPX APU core, ADPCM decoder, NV2A definitions, fixed-function vertex shader | LGPL-2.1-or-later (these files) |
| [comoria08/defjam_recomp](https://github.com/comoria08/defjam_recomp) | lift pipeline and seeds workflow | MIT |
| takedawn-xboxrecomp | XDVDFS disc reader | MIT |
| [iryoku/smaa](https://github.com/iryoku/smaa) | SMAA antialiasing | MIT |
| [AMD FidelityFX FSR 1.0](https://github.com/GPUOpen-Effects/FidelityFX-FSR) | FSR upscaling | MIT |
| [miniz](https://github.com/richgel999/miniz) | unpacking the compiler | MIT |
| [phoboslab/pl_mpeg](https://github.com/phoboslab/pl_mpeg) | boot animation (MPEG-1 video, MP2 audio) | MIT |
| [SDL3](https://github.com/libsdl-org/SDL), [glslang](https://github.com/KhronosGroup/glslang) | window, input, audio; shader compiler | zlib; BSD/MIT |
| [Python](https://www.python.org) 3.12 (embeddable), [capstone](https://github.com/capstone-engine/capstone) | the translator on the first start (shipped in `tools\`) | PSF; BSD |
| [mstorsjo/llvm-mingw](https://github.com/mstorsjo/llvm-mingw) | the compiler (shipped in the release zip) and its runtime | Apache-2.0 with LLVM exception; MinGW-w64 runtime licences |

Reference (read, no code or data taken): [SeveerJ/Orta_PC_Recomp](https://github.com/SeveerJ/Orta_PC_Recomp) - the
other Orta recompilation, a great help while tracking down rendering and timing issues. Details: `docs/sources.md`.

Full licence texts and attributions: the toolkit's `NOTICE` and `LICENSES/`, and in the release `tools\licenses\`.

## Licence

GPL-3.0-or-later – see [LICENSE](LICENSE). Third-party code keeps its own licence.

The game's sound runs on the emulated audio chip (xemu's MCPX APU core, LGPL-2.1-or-later). From v1.3.0 it is a
separate, replaceable library beside the game (`data\xbox_apu.dll`, Linux `data/libxbox_apu.so`); its complete
source with my changes and how to rebuild it come with every release (the `LGPL-source-and-notices` zip on the
release page, and `tools\licenses\source\` after the setup).
