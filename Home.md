# ASE — Atari System Emulator · User Manual

**ASE** is a cross-platform emulator of the **Atari ST** family of home computers — the ST F/FM, the Mega ST and the STE — for Windows, macOS and Linux.

- Official repository 👉 <https://github.com/thebitculture/ase>
- The Bit Culture on YouTube 👉 <https://youtube.com/@thebitculture>

> ASE is provided for educational purposes, without any warranty, under the GNU General Public License v3. It makes no claim of accuracy — although a lot of love has gone into getting the tricky bits right.

---

## Contents

- [ASE — Atari System Emulator · User Manual](#ase--atari-system-emulator--user-manual)
  - [Contents](#contents)
  - [1. What is emulated](#1-what-is-emulated)
  - [2. Requirements and installation](#2-requirements-and-installation)
    - [TOS ROM image](#tos-rom-image)
    - [Installing on Windows](#installing-on-windows)
    - [Installing on Linux](#installing-on-linux)
    - [Installing on macOS](#installing-on-macos)
  - [3. Quick start](#3-quick-start)
  - [4. The main window](#4-the-main-window)
    - [Full screen](#full-screen)
  - [5. Floppy disks](#5-floppy-disks)
    - [Drive B](#drive-b)
  - [6. Hard disks](#6-hard-disks)
    - [ACSI hard disk image](#acsi-hard-disk-image)
    - [GEMDOS drive: a folder of your PC](#gemdos-drive-a-folder-of-your-pc)
    - [Using both at once](#using-both-at-once)
  - [7. The game library](#7-the-game-library)
    - [Setting it up](#setting-it-up)
    - [Scraping (downloading metadata \& artwork)](#scraping-downloading-metadata--artwork)
    - [Recognised menu-disk names](#recognised-menu-disk-names)
    - [Browsing and launching](#browsing-and-launching)
    - [Hard-disk games (PPutnik)](#hard-disk-games-pputnik)
  - [8. Keyboard, mouse and joysticks](#8-keyboard-mouse-and-joysticks)
    - [Input capture](#input-capture)
    - [Keyboard](#keyboard)
    - [Joystick ports](#joystick-ports)
    - [Mouse](#mouse)
    - [Joystick on the numeric keypad](#joystick-on-the-numeric-keypad)
    - [Gamepads](#gamepads)
  - [9. Configuration](#9-configuration)
    - [Setup](#setup)
    - [Hard disk](#hard-disk)
    - [Display](#display)
      - [Monochrome monitor](#monochrome-monitor)
    - [Picture](#picture)
    - [Input](#input)
    - [Directories](#directories)
    - [MIDI](#midi)
    - [MIDI and the Roland MT-32](#midi-and-the-roland-mt-32)
    - [The MT-32 toolbox](#the-mt-32-toolbox)
      - [Replacing YM2149 voices with MT-32 instruments](#replacing-ym2149-voices-with-mt-32-instruments)
      - [Saving a mapping as a game profile](#saving-a-mapping-as-a-game-profile)
  - [10. Snapshots (save states)](#10-snapshots-save-states)
  - [11. Screenshots](#11-screenshots)
  - [12. The debugger](#12-the-debugger)
    - [CPU tab](#cpu-tab)
    - [Breakpoints](#breakpoints)
    - [Memory tab](#memory-tab)
    - [Bitmap explorer](#bitmap-explorer)
  - [13. Command-line options](#13-command-line-options)
    - [13.1 Measuring performance (`--profile`)](#131-measuring-performance---profile)
  - [14. The configuration file](#14-the-configuration-file)
    - [Window positions and sizes](#window-positions-and-sizes)
  - [15. Troubleshooting](#15-troubleshooting)

---

## 1. What is emulated

| Area | Details |
|------|---------|
| **CPU** | Motorola 68000 (Moira core), with optional cycle-exact bus timing (memory wait states, E-clock synchronized ACIA access) |
| **Models** | Atari STF/FM, Atari STF/FM + Blitter (Mega ST), Atari STE |
| **Memory** | 512 KB, 1 MB, 2 MB or 4 MB, with real MMU bank behaviour (TOS cold-boot memory detection works unpatched) |
| **Video** | Low and medium resolution on a colour monitor, ST 512-colour / STE 4096-colour palettes, full overscan border emulation (top/bottom/left/right border removal tricks), mid-line palette effects (Spectrum 512 pictures, raster splits), STE line width register; monochrome high resolution (640×400) on an SM124-type monitor |
| **Sound** | YM2149 PSG (3 channels + noise + envelope), STE DMA sound with Microwire/LMC1992 volume and mixing |
| **Blitter** | Full BLiTTER emulation on Mega ST and STE |
| **Floppy** | WD1772 controller, drive A, `.ST`, `.MSA` and `.STX` (Pasti) images, also inside `.ZIP` archives. STX images run with real disk timing: copy-protection schemes that measure sector timing, fuzzy sectors or CRC errors work |
| **Hard disk** | ACSI bus and DMA, with a raw disk image as unit 0 — bootable, and the driver lives on the image as on real hardware. Plus a GEMDOS drive that mounts a folder of your PC (see [Hard disks](#6-hard-disks)) |
| **Input** | IKBD keyboard/mouse/joystick protocol, host gamepad support |
| **MIDI** | The ST's MIDI interface at its real 31250-baud pacing, bridged to your computer's MIDI ports or played through a built-in Roland MT-32 (see below) |
| **Other** | MFP 68901 timers and interrupts, ACIA, machine snapshots (save states), built-in debugger with memory editor |
| **STE** | Most of the Atari STE hardware is implemented, such as stereo DMA sound, hardware horizontal and vertical scrolling, 4096 colors, etc. |

A small portion of the copy-protection tricks used by certain games are still not emulated, but with each new version, I’m improving compatibility.

## 2. Requirements and installation

### TOS ROM image

The ST's operating system, **TOS**, lives in a ROM chip, and the emulator needs an image of that ROM to start.

**Out of the box, ASE runs EmuTOS.** ASE comes with [EmuTOS](https://emutos.sourceforge.io), the free and open-source replacement for TOS (the file `emutos.rom`, next to the executable). The first time ASE starts — when there is no [configuration file](#14-the-configuration-file) yet — it sets the machine up as an **Atari STE with 2 MB of RAM** running EmuTOS, so you can drop a disk on the window and play without hunting for a ROM first. If you already had ASE configured, your settings are kept: these defaults only fill in a configuration that does not exist yet.

**For the best compatibility, use an original TOS.** EmuTOS is a reimplementation written from scratch, not Atari's code. It runs most well-behaved software, but many games and demos of the time call the ROM directly, use undocumented TOS routines and variables, or count on the exact memory layout of a real TOS, and those can misbehave or crash under EmuTOS. If something does not work, try it with an original TOS before anything else. The original TOS is copyrighted by Atari and is **not included**: dump the ROM of your own ST and select it in **Emulation ▸ Configuration ▸ [Setup](#setup)**, together with the model that matches it.

| Model selected | Compatible TOS | ROM size |
|----------------|---------------|----------|
| Atari STF/FM, STF/FM + Blitter | TOS **1.00 – 1.04** | 192 KB |
| Atari STE | TOS **1.06 – 2.06** | 256 KB |

The EmuTOS that comes with ASE is a 256 KB image, so, like any 256 KB ROM, it is accepted only with the **Atari STE** model. EmuTOS is also published as 192 KB images, which is the size the STF/FM and Mega ST models take.

The bundled image is EmuTOS 1.4 in English. EmuTOS is free software under the GNU GPL: `emutos.txt`, next to it, says where to get its source code, and `emutos-license.txt` holds the licence. To run it in another language, download the 256 KB EmuTOS images from its website and select the one you want as the **TOS image** in [Setup](#setup).

A few things ASE does with TOS depend on the version: [hard-disk games](#hard-disk-games-pputnik) start on their own only with an original TOS 1.04 or later, since EmuTOS has no way of being told to launch a program from the desktop.

### Installing on Windows

Unzip the release package anywhere and run `ASE.exe`. Nothing else is needed.

### Installing on Linux

1. Unzip the release package anywhere.

2. **Install SDL2 from your distribution.** ASE does *not* bundle it, because a copy built against the wrong system libraries would break audio or the gamepads. The **runtime** package is enough — you do not need the `-dev`/`-devel` one:

   | Distribution | Command |
   |---|---|
   | Debian, Ubuntu, Raspberry Pi OS, Mint | `sudo apt install libsdl2-2.0-0` |
   | Fedora, RHEL | `sudo dnf install SDL2` |
   | Arch, Manjaro | `sudo pacman -S sdl2-compat` |
   | openSUSE | `sudo zypper install libSDL2-2_0-0` |

   ASE looks for `libSDL2.so`, `libSDL2-2.0.so.0` and `libSDL2-2.0.so`, in that order, so the plain runtime package (which only installs the versioned `libSDL2-2.0.so.0`) works. A copy of the library placed next to the executable wins over the system one, should you ever need to pin a specific version.

   On Arch and derivatives the `sdl2` package no longer exists: `sdl2-compat` provides the same library by reimplementing SDL2 on top of SDL3. ASE runs on it, but if you hit an input or startup problem that a genuine SDL2 does not have, you can install `sdl2` from the AUR, or simply copy a real `libSDL2-2.0.so.0` next to the `ASE` executable and rename it `libSDL2.so` — that copy takes precedence.

3. **Install the X11 session libraries** if they are not already there. The user interface opens a session-management connection to the X server before it shows any window, so without `libICE.so.6` and `libSM.so.6` it cannot start at all — ASE checks for them at startup and tells you what to install instead of crashing:

   | Distribution | Command |
   |---|---|
   | Debian, Ubuntu, Raspberry Pi OS, Mint | `sudo apt install libice6 libsm6` |
   | Fedora, RHEL | `sudo dnf install libICE libSM` |
   | Arch, Manjaro | `sudo pacman -S libice libsm` |
   | openSUSE | `sudo zypper install libICE6 libSM6` |

   Most desktop systems already carry them, dragged in by other X11 applications; a minimal or trimmed-down install may not.

4. Run it:

   ```bash
   ./ASE
   ```

**If ASE exits at startup complaining about `moira.so`,** the file itself is normally present: the message means one of *its* dependencies could not be loaded. ASE prints the system's own explanation, which names the missing piece.

**Graphics session** — the window is X11-based. Inside a Wayland session it runs through **XWayland**, which is installed by default on the usual desktops and needs no action from you. ASE selects the X11 video driver itself, and it does so even when `SDL_VIDEODRIVER` is set to something else in your environment — that value is ignored on purpose (a line on the console says so), because on any other driver SDL cannot read the keyboard, the mouse or the gamepad from an X11 window. What ASE cannot work around is XWayland being absent: install your distribution's `xorg-xwayland` package if the console reports that `DISPLAY` is not set.

**Video previews in the library** are optional and use the system's **libVLC** (`sudo apt install vlc`, or your distribution's equivalent). Without it everything else still works and the screenshot is shown in place of the video.

### Installing on macOS

ASE ships as a `.dmg` disk image. It requires **macOS 11 Big Sur or later**.

The app is distributed **without an Apple developer signature and without notarization**. Because of that, macOS blocks it the first time you open it and warns that it cannot verify whether it contains malicious software. This does *not* mean the app is damaged — you simply have to authorize it manually, once.

**1. Install**

- Drag `ASE.app` into your **Applications** folder.
- Eject the disk image and open `ASE.app` **from Applications**.

**2. Authorize the app the first time**

The steps depend on your macOS version.

*macOS 15 Sequoia or later*

- Double-click `ASE.app`. A security warning appears: click **Done** or **OK**.
- Open **System Settings ▸ Privacy & Security**.
- Scroll down to the **Security** section. You will see a message saying that “ASE” was blocked because it is not from an identified developer.
- Click **Open Anyway** and authenticate with Touch ID or your administrator password.
- Confirm by clicking **Open** in the final dialog.

*macOS 14 Sonoma or earlier*

- Right-click (or Control-click) `ASE.app` in your Applications folder.
- Choose **Open** from the contextual menu.
- Click **Open** again in the dialog that appears.

From then on you can launch ASE with a normal double-click. You only need to do this once — or again after installing a new version.

**3. Alternative: Terminal**

If you prefer to remove the quarantine attribute directly, open **Terminal** (Applications ▸ Utilities ▸ Terminal) and run:

```bash
xattr -dr com.apple.quarantine /Applications/ASE.app
```

After running the command, `ASE.app` opens with a double-click and no further warnings.

**4. Command-line executable**

The emulator binary is named `ASE` and lives inside the app bundle at:

```
/Applications/ASE.app/Contents/MacOS/ASE
```

You can launch it from Terminal to see the console output or to pass [command-line options](#13-command-line-options). If you copy the `ASE` binary somewhere else and macOS reports that it lacks execute permission, grant it with:

```bash
chmod +x ASE
```

**5. Frequently asked questions**

- *“The application is damaged and can’t be opened”* — this is what macOS reports when the file still carries the quarantine attribute after being downloaded from the internet. Apply the `xattr` command from point 3.
- *Is it safe?* — an Apple developer signature requires a paid yearly subscription. Its absence says nothing about what the app contains, only that Apple has not verified its origin. Download ASE only from its official site and, if you wish, verify the checksum published alongside the file.
- *Do I have to repeat this for every update?* — yes. Each newly downloaded version is flagged again as having come from the internet.

**Video previews in the library** use the copy of **VLC** installed in *Applications*; ASE finds `VLC.app` on its own. Without it the screenshot is shown in place of the video.

## 3. Quick start

1. Start ASE. The first time, it comes up as an **Atari STE with 2 MB** running the bundled **EmuTOS** — nothing to configure.
2. **Recommended:** if you have a dump of the TOS ROM of your own Atari ST, open **Emulation ▸ Configuration**, pick the **Atari model** it belongs to, the **memory** size and your **TOS image** file, then close the dialog. An original TOS runs far more games and demos than EmuTOS (see [TOS ROM image](#tos-rom-image)).
3. Load a disk image the same way you would insert a disk into your ST, with **File ▸ Open disk image** (or just **drag & drop** an `.st`, `.msa`, `.stx` or `.zip` file onto the window).
4. Click inside the emulator screen and press **F12** (or click the **middle mouse button**) to capture the keyboard and mouse. Press it again to release them and get the menu back.

That's it! you are on an Atari ST.

## 4. The main window

```
┌───────────────────────────────────────────────┐
│ File   Emulation   Help                       │  ← menu (disabled while input is captured)
│                                               │
│                emulated screen                │
│                                               │
├───────────────────────────────────────────────┤
│ status msgs  [led] A: T12 S05  [led] B: Empty  [led] HDD│  ← status bar + drive activity
└───────────────────────────────────────────────┘
```

- **File** — open/change/eject disk images, connect [drive B:](#drive-b), save/restore snapshots, open the [game library](#7-the-game-library) and configure it, quit.
- **Emulation** — configuration dialog, the [MT-32 toolbox](#the-mt-32-toolbox), debugger, machine reset.
- **Help** — the about box: the version you are running, links to the project's GitHub and YouTube pages, the **Check for updates** switch, and a notice when a newer release is waiting (click it to open its download page).
- Each floppy drive has its own **drive LED** (amber) on the right of the status bar, lit while that drive is being accessed. Next to it, the **drive indicator** shows the track and sector being read (`A: T12 S05`). Since floppy loading is silent, this is how you tell a long loader from a crashed one: if the numbers keep changing, it is still loading. A couple of seconds after the drive falls idle the LED goes out and the indicator goes back to naming **what is in the drive** — the image's file name (`A: Fire and Ice.st`), or `A: Empty` with no disk in it — so you can see at a glance which disk each drive is holding without opening a menu. For a disk inside a ZIP it names the entry rather than the archive, and swapping a disk updates the label straight away. A name too long for the strip **scrolls** slowly from side to side after three seconds of quiet, so you can read it in full, and always comes back to rest showing the drive letter. **Drive B's light and label only appear while [the drive is connected](#drive-b)**.
- The **HDD LED** (green) does the same for the [hard disk](#6-hard-disks), and covers both kinds: commands sent to an ACSI image and file calls served from a GEMDOS folder. It flickers with each access and goes out about a fifth of a second after the last one, so it reads like the light on a real drive.

### Full screen

**Alt+Enter** — or **Emulation ▸ Toggle full screen** — makes ASE take over the whole screen: no title bar, no window frame, no taskbar. It is still the very same window, so the menu, the status bar and every dialog behave exactly as they do in a window: you can open the [library](#7-the-game-library), change a disk or edit the configuration without leaving full screen.

- The **status bar stays**, with its drive lights and messages.
- The **menu bar folds away while input is captured** (**F12** or the **middle mouse button**) and comes back the moment you release it — the same key that gives you the mouse cursor back.
- The picture **keeps its aspect ratio**: on a screen wider than the Atari's, black bars fill the sides instead of the image being stretched.
- ASE also **keeps the screen saver away** while full screen, and asks the system for a slightly higher priority. On Linux and macOS raising the priority needs privileges the emulator does not have, so it is skipped there with a note on the console — launch ASE with `nice -n -5` if you want it.

Full screen is remembered between sessions, and `--fullscreen` starts there directly.

## 5. Floppy disks

**Supported image formats**

| Format | Notes |
|--------|-------|
| `.ST`  | Raw sector image. Geometry is deduced from the file size |
| `.MSA` | Magic Shadow Archiver image (RLE compressed) |
| `.STX` | Pasti image. Preserves copy protection: sector timing, fuzzy bits, CRC errors, raw tracks |
| `.ZIP` | Archive containing any of the above. If the archive holds several images, ASE asks which one to insert; use **File ▸ Change disk from ZIP** to swap between them later (handy for multi-disk games) |

**Inserting disks** — three ways:

- **File ▸ Open disk image**
- **Drag & drop** an image file onto the emulator window
- `--floppy=<path>` on the command line (the path is also the one stored in the configuration file, so it is kept if you save the settings during the session)

After inserting, ASE offers to **reboot**: answer *Yes* if you want to boot from the disk, *No* to keep the current session (e.g. swapping to disk 2 mid-game).

**⚠️ Writes are not persistent.** Anything the emulated machine writes to a floppy (game saves, files saved from GEM) only modifies the **in-memory copy** of the disk; the image file on your PC is never touched. If you need to keep the state of a session, use a [snapshot](#10-snapshots-save-states).

### Drive B

A real ST takes a second floppy drive as an **external box on the end of a cable**, and ASE models it the same way: **File ▸ Connect drive B:** plugs it in, and the same entry unplugs it again. It is off by default.

- Once connected, the drive gets its own **Open disk image / Change disk from ZIP / Eject** entries in the File menu, and its own amber light and disk-name label in the status bar. With the drive unplugged, none of them are shown.
- **Unlike drive A, inserting a disk in B never offers to reboot.** That is deliberate: the game is in A:, and B: is the data disk it asks for. It does not touch the [MT-32 profile](#saving-a-mapping-as-a-game-profile) either.
- **Unplugging the drive ejects whatever was in it.**
- Programs that ask the hardware how many drives are fitted get an honest answer. With B: unplugged nothing answers the select line — exactly as on real hardware with no cable — so TOS counts one drive, and a game that probes the bus for itself finds one drive too. That matters: some multi-disk games (Barbarian II among them) ask for the next disk in **B:** if they think it is there, and then read from a drive that cannot answer.
- **If a game asks you to "insert disk B into drive A:"**, that is TOS, not ASE, and it means the machine has *one* drive: TOS is telling you to swap disks in drive A. Connect drive B if you would rather have both disks in at once.
- `--drive-b` connects it at startup and `--floppy-b=<path>` also puts a disk in it. The setting and the image are remembered in the [configuration file](#14-the-configuration-file) and travel in [snapshots](#10-snapshots-save-states).

## 6. Hard disks

ASE can give the emulated machine a hard disk in two different ways, on the **Hard disk** tab of the Configuration window. They are independent — you may enable either, or both — and, since disks are attached when the machine powers on, changing anything here reboots the ST.

| | ACSI image | GEMDOS drive |
|---|---|---|
| What it is | A file that contains a whole disk, sector by sector | A folder of your PC |
| How it works | The ACSI bus and its DMA are emulated; the ST talks to a real controller | GEMDOS file calls are served by ASE from the host folder |
| Needs a driver | **Yes**, and it lives inside the image | No |
| Bootable | **Yes** | No |
| Writes | Saved into the image file | Saved into the folder, as ordinary files |
| Best for | Games and programs installed on a hard disk, anything that needs a real driver | Moving files between your PC and the ST |

### ACSI hard disk image

This is a full emulation of the Atari's hard disk interface: the disk is a **raw image** (a plain dump of its sectors, so the file size is always a multiple of 512 bytes), attached to the ACSI bus as unit 0, and the ST reaches it through the same DMA chip the floppy drive uses.

Because the hardware is what is being emulated, the **hard disk driver has to be on the image**, exactly as on a real machine — AHDI, ICD, HDDRIVER, or whatever the image was prepared with. That is precisely what makes this mode the one to use for hard-disk adaptations of games (the ones by **PPutnik**, for example) which expect a complete driver to be present before they will start — and for PPutnik's, the [game library](#hard-disk-games-pputnik) does the whole job for you.

Tick **Enable ACSI image**, point it at the file, press *OK* and let ASE reboot. During boot TOS reads the image's boot sector, the driver installs itself and the partitions appear as drives on the GEM desktop.

**Boot from the hard disk** (the checkbox below) decides whether the machine is allowed to start from the image. Leave it on for normal use. Switching it **off** makes TOS ignore the image's boot sector, so the machine boots from the floppy drive as if the disk had no driver installed — the disk itself is untouched and stays perfectly readable once a driver is loaded from a floppy. It is the switch to reach for when a game only runs from disk A but you still want your hard disk available.

**⚠️ Writes reach the file.** Unlike floppies, everything the ST writes to the ACSI image is written to the image file on your PC. That is the point (games save their progress there), but it also means a program can wreck the image — keep a copy of anything you care about. If ASE cannot open the file for writing it says so on the console and the disk is mounted read-only.

### GEMDOS drive: a folder of your PC

Here there is no disk at all: ASE intercepts the ST's file-system calls and serves them straight from a folder of your computer. The folder shows up as another drive on the GEM desktop, and files you drop into it from your PC are there immediately — no image to build, no driver to install.

Tick **Enable GEMDOS drive**, choose the folder, press *OK* and reboot. Anything the ST writes lands in the folder as an ordinary file you can open on your PC.

A few things follow from how it works:

- **It is not bootable.** The drive only exists once TOS is up, so the machine always boots from the floppy (or from the ACSI image).
- **TOS file names.** The ST can only see 8+3 uppercase names; longer host names are clipped when they reach it, so a file called `my long document.txt` is best renamed before you expect the ST to open it.
- **It costs a little speed.** Serving the calls means the CPU core has to be watched instruction by instruction while the drive is enabled. It is not noticeable on a desktop PC, but on a modest machine (a Raspberry Pi, say) leave it off when you are not using it — the ACSI image has no such cost.

### Using both at once

Enabling both is the usual arrangement: the ACSI image holds the system and the games, and the GEMDOS folder is the door to your PC. The GEMDOS drive takes **the first drive letter after the image's partitions**, so with a two-partition image (C: and D:) the folder appears as **E:**.

Both can also be set from the [command line](#13-command-line-options): `--acsi=<path>`, `--gemdos-dir=<path>` and `--boot-hd[=true|false]`.

## 7. The game library

The **game library** turns a folder full of disk images into a browsable, cover-art catalogue. Instead of hunting for files with *Open disk image*, you open the library, pick a game and boot it. Box art, a screenshot, a short description and even a gameplay video are fetched automatically from **[ScreenScraper.fr](https://www.screenscraper.fr)**.

Open the browser with **File ▸ Library…**; set everything up with **File ▸ Configure Library…**.

### Setting it up

**File ▸ Configure Library…** opens the library settings:

- **Library folder** — the folder that holds your disk images (`.st`, `.msa`, `.stx`, `.zip`) and [PPutnik's hard-disk games](#hard-disk-games-pputnik), zipped or as folders. ASE also stores the catalogue (`Library.json`) and the downloaded artwork (a `Media` sub-folder) here. Can also be set with `--library-dir`.
- **ScreenScraper user / password** — your own free account at [screenscraper.fr](https://www.screenscraper.fr). Scraping needs one: the site meters how much each account may download per day. The password is stored *obfuscated* in the configuration file rather than in plain text, this is light protection, not real security, so don't reuse a sensitive password.
- **Download media** — when on, the scraper also downloads box art, a title screen, a screenshot and a preview video for each game. Turn it off to fetch just the text metadata.
- **VLC path** *(Windows only)* — the preview videos play through **VLC**. ASE does **not** bundle VLC (it is large); it reuses the copy already installed on your PC. Leave this empty to auto-detect a standard `C:\Program Files\VideoLAN\VLC` install, or point it at a custom location. Without VLC everything else still works — the screenshot is shown in place of the video. On macOS, ASE looks for `VLC.app` in *Applications* automatically; on Linux it uses the system's libVLC, so installing your distribution's `vlc` package is enough. That is why this field only appears on Windows.

### Scraping (downloading metadata & artwork)

In the library configuration window click **Download Metadata & Artwork**. ASE scans every disk image in the library folder and, for each one, looks it up on ScreenScraper and saves the result. A progress window shows the current file; you can **Cancel** at any time.

Worth knowing:

- **It is incremental.** Games already in the catalogue are skipped, so you can drop in a few new disks and re-scan without starting over. If ScreenScraper's daily quota runs out (or you cancel), whatever was downloaded so far is kept — just run it again later.
- **Hard-disk games are recognised** by their name and looked up by their title — see [Hard-disk games](#hard-disk-games-pputnik).
- **Menu / compilation disks are expanded.** Disks from cracking groups (Automation, D-Bug, Pompey Pirates…) that bundle many games behind a menu are recognised by their name (e.g. `AU061`) and split into their individual titles in the catalogue, each with its own artwork.
- Progress and any problems are written to a `Scraper YYYYMMDD.log` file in the library folder.

### Recognised menu-disk names

For a menu / compilation disk to be **expanded into its individual games**, ASE has to know which cracking group it came from and which menu number it is — and it works that out purely from the **file name**. The name (extension aside) must consist of a **group identifier followed by the menu number**, and nothing else. For example, Pompey Pirates menu 61 is recognised as `PP061.st`, `POMPEY061.st`, `Pompey Pirates 061.st` or `Pompey Pirates Menu 061.st`.

Every group can be written in three ways: its **two-letter code**, its **full name** (optionally followed by the word `Menu`), and one or more **alternative abbreviations**. In the table, `xxx` is the menu number.

| Cracking group | Two-letter code | Full name | Other abbreviations |
|---|---|---|---|
| Automation | `AUxxx` | `Automation xxx`, `Automation Menu xxx` | `AUTOxxx` |
| Cynix | `CYxxx` | `Cynix xxx`, `Cynix Menu xxx` | — |
| D-Bug | `DBxxx` | `D-Bug xxx`, `D-Bug Menu xxx` | `DBUGxxx` |
| Electric Mouse | `EMxxx` | `Electric Mouse xxx`, `Electric Mouse Menu xxx` | `EMOUSExxx` |
| Flame of Finland | `FFxxx` | `Flame of Finland xxx`, `Flame of Finland Menu xxx` | `FOFxxx` |
| Fuzion | `FZxxx` | `Fuzion xxx`, `Fuzion Menu xxx` | — |
| Medway Boys | `MBxxx` | `Medway Boys xxx`, `Medway Boys Menu xxx` | `TMBxxx`, `MEDWAYxxx` |
| Pompey Pirates | `PPxxx` | `Pompey Pirates xxx`, `Pompey Pirates Menu xxx` | `POMPEYxxx` |
| Pompey Pirates (Krappy Compacts) | `PKxxx` | — (see note below) | `PPKxxx`, `PPKCxxx`, `KCxxx`, `KRAPPYxxx` |
| Sewer Doc Disk | `SDxxx` | `Sewer Doc Disk xxx`, `Sewer Doc Disk Menu xxx` | `SEWERDOCxxx`, `SDDxxx` |
| Spaced Out | `SOxxx` | `Spaced Out xxx`, `Spaced Out Menu xxx` | `SPACEDxxx`, `PSOUxxx` |
| SuperGAU | `GGxxx` | `SuperGAU xxx`, `SuperGAU Menu xxx` | `SGxxx`, `SGAUxxx` |
| Superior | `SUxxx` | `Superior xxx`, `Superior Menu xxx` | — |
| T. E. R. Doc Disk | `TExxx` | `T. E. R. Doc Disk xxx`, `T. E. R. Doc Disk Menu xxx` | `TERDOCxxx`, `TERDDxxx` |
| Vectronix | `VExxx` | `Vectronix xxx`, `Vectronix Menu xxx` | `VECTxxx` |

A few things worth knowing:

- **Case, spaces and separators don't matter.** Upper/lower case, spaces, hyphens, dots and underscores are all ignored — so `au061.st`, `AU 061.st`, `AU-061.st` and `A.U. 061.st` are all the same name.
- **Anything in parentheses is ignored**, which is where release info belongs: `AU061 (v2).st`, `Automation Menu 061 (1990) (cracked).st` and `PP061 (Disk 1).st` all match. Note that only `(round brackets)` are stripped — a `[cr]` or `{1990}` comment stays in the name and stops the match.
- **The word `Disk` is ignored anywhere in the name**, so `Automation Menu Disk 499.st` works as well as `Automation Menu 499.st`.
- **Everything else in the name must be part of the identifier.** The match is on the whole name, not just its beginning: `AU061 Rev A.st` is *not* recognised, while `AU061 (Rev A).st` is.
- **`xxx` is the menu number exactly as it is catalogued** — keep any leading zeros (e.g. `061`, not `61`).
- **Multi-disk menus** carry a trailing letter (`A`, `B`, `C`…): `AU100A`, `AU100B`. You can also spell the disk out as `(Part A)` / `(Part B)`, or as `(Disk 1 of 2)` / `(Disk 2 of 2)` — disk 1 → `A`, disk 2 → `B`, and so on. So `AU100A.st`, `Automation 100 (Part A).st` and `Automation Menu 100 (Disk 1 of 2).st` all mean the same disk.
- **The word `Menu` only follows the full group name**, never an abbreviation: `Automation Menu 061` is recognised, `AU Menu 061` is not (use `AU061`).
- **For the Krappy Compacts use `PK` or one of its abbreviations.** They were released by Pompey Pirates, so writing the group out in full (`Pompey Pirates 061`) is ambiguous and can pull in the games of the ordinary Pompey Pirates menu with the same number.
- This naming **only matters for menu / compilation disks**. An ordinary single-game image is scraped by its plain title and needs no special name.

### Browsing and launching

**File ▸ Library…** opens the browser: a grid of covers (a 💾 icon stands in for games with no cover art).

- **Search** — type in the box at the top to filter by title.
- **Move around** — hover with the mouse, or use the arrow keys to highlight a game.
- **Details** — hover a game and click *Details…* (or press **Space**) for a card with the description, a screenshot and a looping gameplay video.
- **Play** — **click** a game (or press **Enter** on the highlighted one, or use *Play* in the details card / right-click ▸ *Play*). The library closes, the disk is inserted and ASE offers to **reboot** — exactly as if you had used *Open disk image*. A [hard-disk game](#hard-disk-games-pputnik) reboots straight away instead.
- **Its MT-32 instruments come with it.** If you have saved a [game profile](#saving-a-mapping-as-a-game-profile) for the title, the YM2149 voices are re-mapped to the module the moment it is inserted, before the reboot — so a game you have already tuned always sounds the way you left it.

### Hard-disk games (PPutnik)

**PPutnik** adapted hundreds of floppy games to run from a hard disk: they load faster, never ask for another disk, and leave the copy protection behind. He publishes his work on his site, [atari.8bitchip.info](http://atari.8bitchip.info). ASE recognises these adaptations in the library and boots each one on a hard disk of its own, with nothing to prepare: no image to create, no driver to install, no hard disk settings to touch.

**Adding them, step by step**

1. **Set up the library** if you have not yet: a library folder and your ScreenScraper account, in **File ▸ Configure Library…** (see [Setting it up](#setting-it-up)).
2. **Copy each adaptation into the library folder.** An adaptation is a set of files started by a launcher program, `START.TOS` or `RUNME.TOS`. It can go in as a **`.zip`** — there is no need to unpack it — or as an **unpacked folder**. Put it **directly in the library folder**, next to your disk images: the scan does not look inside sub-folders, so a `Hard disk games` folder of its own would hide all of them.
3. **Keep PPutnik's short name** for each zip or folder: `sundog.zip`, `barb2psy.zip`, or a folder called `sundog`. That name is how ASE knows the game. The list of every adaptation ships with ASE, in the file `PPAdaptedGames.json` next to the executable, and a zip or folder counts as a hard-disk game when **its name is in that list** (upper or lower case alike, without the `.zip`) **and it holds `START.TOS` or `RUNME.TOS`**. The launcher may sit inside a sub-folder of the zip; the folder that holds it becomes the root of the game's drive C:.
4. **Scan.** In **File ▸ Configure Library…** click **Download Metadata & Artwork**, exactly as for floppies. The scan is incremental, so later on adding more games is just copying them in and scanning again.
5. **Play.** Open **File ▸ Library…** and click the game.

**If you renamed a zip or a folder**, give it its short name back. Open `PPAdaptedGames.json` with any text editor, search for the game's title and use the `Path` written next to it. For example, `{ "Path": "barb2psy", "Name": "Barbarian II Psyg." }` means the zip must be called `barb2psy.zip`, or the folder `barb2psy`. The file is plain text and you may add a line of your own for an adaptation that is missing from it — keep a copy, since a new version of ASE replaces the file.

**How they are scraped**

- The scraper looks each one up on ScreenScraper by the **title** the list gives it (`Name`), not by its short name, which ScreenScraper does not know.
- In the library their cover carries a **red hard-disk badge** in its top-right corner, which is how you tell one from the floppy version of the same game. Both can be in the library at once.
- A game ScreenScraper does not know still goes into the library, under the list's title and without artwork; you can play it all the same, and the next scan asks for it again. The scraper's log (`Scraper YYYYMMDD.log`, in the library folder) records it as *Added as '…', without metadata*.
- A few adaptations hold two games; each gets its own entry in the library, both starting from the same zip.
- A zip that an older version of ASE catalogued as a floppy is turned into a hard-disk game by the next scan.

**Playing**

- **What happens when you click Play.** ASE builds a **temporary hard disk** for the game — a 4 MB image (bigger only if the game needs it) with the ASE hard disk driver and the game's files at the root of drive C:, marked as the drive to boot from — and reboots the ST from it at once. With a TOS that supports it, the desktop starts the game by itself.
- **The game boots from its own disk.** While it runs, its disk takes the place of your ACSI image and drive A: is emptied, since a floppy there would boot first; the [GEMDOS drive](#gemdos-drive-a-folder-of-your-pc), if you use one, stays where it is, on the next letter. Your *Hard disk* settings are not touched: *Reset* restarts the game, and putting a disk in drive A: or changing the *Hard disk* tab ends it, so the next reboot is your usual machine again.
- **The automatic start needs an original TOS 1.04 or later.** That is where both the hard disk driver and the desktop's automatic start begin; an older TOS is refused with a message saying so. **With EmuTOS — the TOS ASE uses out of the box — the game is installed and the machine boots from it, but the desktop cannot be told to start it**: ASE tells you so when you press *Play*, and you start it yourself by opening drive C: and double-clicking `START.TOS` (or `RUNME.TOS`). Select an original TOS in the [configuration](#setup) to have every game start on its own.
- **Memory.** Some adaptations want more memory than a 520 ST has. The default 2 MB is enough; if you have lowered it and a game does not start, give the machine 1 MB or more.
- **Keep your progress with [snapshots](#10-snapshots-save-states)**, not with the game's own save. Many adaptations offer one (PPutnik's *Save gamestate*, on the keypad's `/`), but it writes to the temporary disk, which is thrown away when the game's session ends or ASE closes. An ASE snapshot (**F11**) carries the game's disk inside it as it was at that instant: restore it any day later and the game is back where you left it, with its disk, without going through the library.

## 8. Keyboard, mouse and joysticks

### Input capture

| Key | Action |
|-----|--------|
| **F12** | Capture / release the keyboard and mouse. While captured, the menu is hidden, the host cursor disappears and every key goes to the Atari |
| **Middle mouse button** | Same as F12: click on the emulator screen to capture / release the keyboard and mouse |
| **Alt+Enter** | Enter / leave [full screen](#full-screen). Same as **Emulation ▸ Toggle full screen** |
| **F11** | Save a machine [snapshot](#10-snapshots-save-states) to the snapshots directory |
| **Shift+F11** | Save a PNG [screenshot](#11-screenshots) to the screenshots directory |
| **F10** | Step one instruction (inside the debugger) |

### Keyboard

Keys map to their Atari ST equivalents (letters follow the physical position, so the layout behaves like the original machine). Useful special mappings:

| Host key | Atari ST key |
|----------|--------------|
| Home | ClrHome |
| Insert / Delete | Insert / Delete |
| Numpad `.` | **Help** |
| Right Ctrl | Control |
| AltGr | Alternate |

### Joystick ports

The ST has two ports for controllers, under the front edge of the keyboard: **port 0**, where the mouse normally goes, and **port 1**, the joystick port. In ASE you choose what is plugged into each, as if you were swapping the plugs on the real machine.

They are set in **Emulation ▸ Configuration ▸ Input**, in the **Atari ports** card at the top of the tab: two dropdowns side by side, one per port, each marked with an icon instead of a name.

| Icon | Port | Takes |
|------|------|-------|
| 🖱️ mouse + 🕹️ joystick, on the left | **Port 0**, the mouse port | A mouse or a joystick |
| 🕹️ joystick, on the right | **Port 1**, the joystick port | A joystick. *Mouse* is greyed out in its list (hover it to see why) |

Each dropdown offers the same devices:

| Device | What drives it |
|--------|----------------|
| **Disconnected** | Nothing: the port reads as empty |
| **Mouse** | The host mouse. Port 0 only — the ST reads a mouse nowhere else |
| **Keys and Gamepad** | A joystick steered by the [keyboard joystick](#joystick-on-the-numeric-keypad) and the [gamepad](#gamepads) together |
| **Keys only** | A joystick steered by the keyboard joystick |
| **Gamepad only** | A joystick steered by the gamepad |

The default — the mouse in port 0, a joystick driven by keys and gamepad in port 1 — is the machine almost every game expects. The change applies as soon as you press *OK*, without a reset, like plugging a controller into a running ST, so you can rearrange the ports in the middle of a game.

Some setups worth knowing:

| You want to… | Port 0 (🖱️🕹️) | Port 1 (🕹️) |
|--------------|---------------|-------------|
| Play nearly any game, or use the GEM desktop | **Mouse** | **Keys and Gamepad** |
| Play a two-player game, one on the keyboard and one on the gamepad | **Keys only** | **Gamepad only** (or the other way round) |
| Play a two-player game with two gamepads | — | — *(not possible yet: ASE uses the first gamepad it finds and ignores the rest)* |
| Keep the keypad free for a game that uses it as keys | **Mouse** | **Gamepad only** |
| Stop a stray mouse movement from disturbing a joystick-only game | **Disconnected** | **Keys and Gamepad** |

What follows from the hardware:

- A joystick in port 0 is read as a joystick only once the program switches the keyboard processor to joystick mode. Until then the ST scans that port as a mouse, and the joystick's fire button acts as the **left** mouse button — just as the fire button of the joystick in port 1 is the **right** one while the mouse is being read: on the ST each pair is the same wire.
- When no port takes the keys, the keyboard joystick's keys go back to being ordinary keys (the numeric keypad, by default). With the mouse unplugged, the host mouse does nothing on the ST.
- Gamepad buttons mapped to Atari keys (Space, Y, N, T) work whatever the ports hold: they are keyboard keys, not joystick.

On the command line, `--port0=<device>` and `--port1=<device>` with `mouse`, `joystick` (keys and gamepad), `keys`, `gamepad` or `none`; `Port0Device` and `Port1Device` in the configuration file.

### Mouse

Move the host mouse while input is captured (**F12** or **middle mouse button**). Left/right buttons map to the ST mouse buttons. It needs the mouse in [port 0](#joystick-ports), where it is by default.

**Pointer speed** — how far the ST pointer travels for the same movement of your mouse, on the *Input* tab of the Configuration dialog. It is shown as a multiplier of the default: `×1.0` is what ASE ships with, values above it make the pointer faster and values below it slower. On the command line the same setting is a *divisor* instead (`--mouse-sensitivity=N`, and `MouseSensitivity` in the configuration file), so there a **higher** number means a **slower** pointer: `2` is the default `×1.0`, `1` is `×2.0` and `4` is `×0.5`.

### Joystick on the numeric keypad

The keyboard joystick drives whichever [port](#joystick-ports) is set to *Keys and Gamepad* or *Keys only* (port 1 by default), with the numeric keypad by default:

```
        8 (up)
4 (left)  5 (down)  6 (right)        0 = fire
```

The keys can be changed in the configuration file (`KeyJoy1Up`, `KeyJoy1Down`, `KeyJoy1Left`, `KeyJoy1Right`, `KeyJoy1Fire`).

### Gamepads

Any SDL-compatible game controller is detected automatically, including hot-plugging. ASE uses **one** gamepad — the first it finds — and ignores any others. The **D-pad and left stick** steer the joystick of the [port](#joystick-ports) that takes the gamepad (port 1 by default); the buttons (A, B, X, Y, LB, RB, LS, RS) can each be mapped in **Emulation ▸ Configuration ▸ Input** to one of:

- **Fire** — joystick fire button
- **Space**, **Y**, **N**, **T** — those Atari keys (handy for *"press space"*, *yes/no* prompts or *"trainer"* without touching the keyboard)
- **Up** — joystick up (jump in many platformers)

## 9. Configuration

**Emulation ▸ Configuration** has these tabs:

### Setup

- **Atari model** — STF/FM, STF/FM + Blitter, STE (the default). Changing the model changes the available hardware (blitter, DMA sound, 4096-colour palette, MMU behaviour) and the TOS the machine needs.
- **Memory** — 512 KB, 1 MB, 2 MB (the default) or 4 MB.
- **TOS image** — path to the ROM file; the default is the bundled EmuTOS, `emutos.rom`. ASE validates that the TOS version matches the selected model. For the best compatibility pick an original TOS dumped from your own machine (see [TOS ROM image](#tos-rom-image)).

Changing any of these requires a machine reset; ASE asks for confirmation.

### Hard disk

Attaches an ACSI hard disk image, a folder of your PC as a GEMDOS drive, or both, and chooses whether the machine may boot from the image. All of it takes effect on the next reset, which ASE offers when you press *OK*. The whole subject — which one to use, what each can and cannot do — is covered in [Hard disks](#6-hard-disks).

### Display

ASE renders through an OpenGL **CRT shader** that can be tuned live with sliders:

| Slider | Effect |
|--------|--------|
| Curvature | Barrel distortion of the tube |
| Vignette | Darkened corners |
| Scanline | Visible scanlines intensity |
| Aberration | Chromatic aberration at the edges |
| Bloom | Glow around bright areas |
| Mask | Phosphor / shadow-mask pattern |
| Noise | Analogue signal noise |

**Scanline** and **Mask** run past the usual `0`–`1`: Scanline from `-5` to `5` and Mask up to `2`,
so either can be pushed well beyond life-size — and a negative Scanline inverts the ripple,
brightening the lines instead of darkening them. `1` and `0.5` are the natural settings.

If you’re not into the whole CRT emulation thing — or the GPU is struggling — flip the **Disable all effects** switch: ASE then draws the picture with a plain shader that does no post-processing at all, for a clean, pixel-sharp image. This is faster than sliding every effect down to 0, because at 0 the GPU still runs the full shader for every pixel; it just has nothing to show for it. It makes a real difference on modest hardware such as a Raspberry Pi.

The slider values are remembered while the switch is on (they are simply greyed out), so turning it back off restores your CRT look. The setting can also be passed on the command line as `--no-effects` and lives in the configuration file as `DisableCrtEffects`.

Under the **Mask** slider, **Mask type** picks
the geometry of the phosphor mask: *aperture grille* (straight vertical stripes, the Trinitron
look), *slot mask*, or *shadow mask* (the default, and the look the slider always had). The mask is
drawn in screen pixels scaled to the display's DPI, so it keeps its size on a high-resolution
screen.

Everything that sits between the machine and the screen — the video signal, dithering
colorization, edge smoothing, anti-aliasing, scaling and phosphor persistence — has a tab of its
own, [Picture](#picture), with ready-made presets.

#### Monochrome monitor

The two **Monitor** cards at the top of the tab pick the display plugged into the machine: **Colour · SC1224 / TV** or **Monochrome · SM124**, the latter emulating an SM124-type high-resolution monitor. On boot the machine detects it exactly as real hardware does (through the MFP monochrome-detect line) and TOS comes up in **high resolution: 640×400, black and white, ~71 Hz** — the crisp mode used by GEM applications, DTP and programming tools. A colour monitor gives you the usual low/medium resolution games and demos.

Because the whole video system is different (resolution, refresh rate, image size), **changing the monitor type needs a reset**: when you press **OK** after changing it, ASE asks to confirm and reboots the machine. High resolution is always drawn with the plain shader: the CRT effects are bypassed and their controls disappear from the tab while a monochrome monitor is selected — your slider values are kept untouched and come back when you pick a colour monitor again. There are no borders either, so the *Show borders* option has no effect there. The options of the [Picture](#picture) tab all stay available, and *Colorize dithering* is where high resolution shows most, since every grey on an SM124 is a black and white pattern. The setting can also be passed on the command line as `--monochrome` and lives in the configuration file as `MonochromeMonitor`.

### Picture

The **Picture** tab holds everything that sits between the emulated machine and the screen — the
video signal, the corrections and the filters — and, at the top, a **Preset** that sets all of it
at once. If you only ever touch one control, make it that one:

| Preset | What it sets |
|--------|--------------|
| **Atari monitor** | The SC1224 on the desk: RGB signal, no correction, CRT effects on. The picture as the ST drew it, on a colour CRT |
| **Home TV** | The living-room television through a composite lead: composite signal, 25% persistence, CRT effects on. Colour bleeding sideways, a rainbow shimmer over dithered areas and the dot pattern crawling — the way most people actually saw these games |
| **Pixel perfect** | Every pixel exactly as drawn: RGB signal, integer scaling, no correction and no effect. For pixel art, and for a weak GPU |
| **Enhanced** | Beyond what the hardware could show: dithering blended into real colours, xBR edge smoothing, SMAA anti-aliasing, sharp scaling, CRT effects off. The heaviest on the GPU |
| **Custom** | Shown as soon as any option is changed by hand |

A preset decides whether the CRT effects are on or off, not how they look: the sliders on the
Video tab are left alone. The options under it are applied in this order, each independent of the
rest, and all off by default.

**Video signal** — what the ST is plugged into. *RGB monitor* is the picture exactly as the machine
drew it. *Composite* is a television through a composite lead: the colour travels down a single wire
together with the brightness, riding a 4.43 MHz subcarrier, and the set has to separate the two
again. What that costs is the **colour**, not the brightness — chroma is limited to about 1.3 MHz
against the ST's 8 MHz of pixels, so it smears sideways, and the PAL delay line halves its vertical
resolution — plus whatever detail sits near the subcarrier frequency and gets mistaken for colour:
*cross-colour*, the rainbow shimmer over fine dithering, with the dot pattern crawling from frame
to frame exactly as it did. The brightness is recovered the way a television recovers it, by
cancelling the decoded colour back out of the signal, so it stays sharp: down a composite lead a single
low-resolution pixel arrives practically whole. *RF* is the aerial socket — the same signal after a
modulator and a tuner, so it is softer, the colour smears further and the artefacts are stronger.

With a television signal the colour is already blended, so *Colorize dithering* and *Edge
smoothing* have nothing left to work on and are bypassed — the tab says so when it happens;
anti-aliasing still applies. On the command line `--video-signal=rgb|composite|rf`, in the
configuration file `VideoSignal`.

The two television signals differ in degree, not in kind, so what tells them apart is *detail*:
dithering, hatching and fine patterns — which games are full of — shimmer and smear far more
through the aerial. A screen of flat colour and text, like the GEM desktop, has almost nothing near
the subcarrier frequency for either signal to get wrong, and there the two look much alike. Judge
them on a game.

**Tuning the television look.** Each signal carries three numbers of its own, in the
[configuration file](#14-the-configuration-file) only — there is no control for them in the
window, they are there for whoever wants to go further:

| Number | What it changes | Composite | RF |
|--------|-----------------|-----------|-----|
| `…LumaSoftness` | How soft the picture is, `0`–`1` | `0.15` | `0.5` |
| `…ChromaRadius` | How far the colour smears sideways, `2`–`8` | `4` | `8` |
| `…Artefacts` | How much rainbow, crawl and colour fringing, `0`–`1` | `0.25` | `0.7` |

Each name takes the prefix of its own signal: `CompositeLumaSoftness`, `RfLumaSoftness`, and so on.
A few worked examples:

- **Want composite even crisper?** `CompositeLumaSoftness` at `0` is as sharp as the cable gets — a
  low-resolution pixel arrives untouched.
- **RF not "old television" enough?** Push `RfLumaSoftness` towards `0.7`.
- **Too much of everything** — rainbows all over a dithered sky, colour crawling on white text?
  Turn the `…Artefacts` of that signal down. It leaves the sharpness and the colour bleed alone,
  and at `0` you keep a television's bandwidth with none of its mistakes.
- **Want the colour to run like a really cheap set?** `…ChromaRadius` at `8` is the widest.

Edits to those numbers apply the next time ASE starts. Note that the configuration file is
rewritten in full whenever you press OK in the Configuration window, so edit it with ASE closed.

**Colorize dithering** — the ST puts 16 colours on screen out of 512
(4096 on an STE), so gradients and the shading of 3D polygons are drawn as two-colour patterns —
chequerboards and dot patterns. On the CRT of the day those merged into a single intermediate tone;
on a sharp modern screen you see the pattern instead. With this on, ASE recognises those patterns
and paints the tone they stood for as a **real RGB colour**, outside the ST palette altogether —
gradients come out smooth and shaded polygons gain the in-between tones the artist was aiming for.
It handles the flat dithered areas of gradients as well as the thin bands and contour lines of
alternating pixels that game artists shaded sprites with, and it only touches what is genuinely a
repeating pattern: text, sprite outlines and polygon edges are left as the ST drew them.

A second stage then goes further and **rebuilds the gradients themselves**. An ST artist paints a
sky as a stack of bands — flat colour, then a light dot pattern, then a denser one, then a
chequerboard — and colorizing each band gives it its own flat tone, so the pattern disappears but
the *steps* remain. This stage merges those steps into a continuous ramp, using the map of "here
there is a pattern and no detail" that the first stage leaves behind, so it can smooth broadly
without ever touching a sprite, a letter or an edge. Title screens and loading pictures are where
it shows: hundreds of shades where the machine only ever displayed a handful, and much closer to
what the artist saw on a CRT than to what the hardware put on the bus.

**It is off by default, and it is by far the most demanding thing ASE draws.** Both stages run on
the GPU once per emulated frame rather than once per screen pixel, which keeps them affordable on a
desktop or laptop of any recent vintage — but they are not for low-power machines: on a Raspberry
Pi, an Orange Pi, a Radxa Rock or any similar single-board computer, leave this off. If a driver
cannot give ASE the offscreen buffers the second stage needs, it is skipped on its own and you
still get the colorized picture. It can also be passed on the command line as `--colorize-dither`
and lives in the configuration file as `ColorizeDithering`.

**Edge smoothing** — the ST draws a diagonal or a curve as a staircase of whole pixels, and no
amount of scaling hides it. This redraws the picture at twice the resolution with the shape of
every edge read from its neighbours, so diagonals and curves come out as clean slopes while flat
areas, straight edges and single pixels are left exactly as they were. Two filters: **SuperEagle**,
the one MAME and the libretro front-ends have shipped for years, and **xBR** (Hyllian's), which
measures the direction of each edge more carefully and handles curves better — usually the one to
pick. Applied after the dithering colorization, so the two work together, and demanding: the pass
covers four times the pixels of the emulated screen. `--edge-smoothing=none|eagle|xbr`, and
`EdgeSmoothing` in the configuration file.

**Anti-aliasing** — the one meant for **3D games**. Starglider, Carrier Command, Stunt Car Racer and their kind draw
their polygons and lines straight into the 320×200 screen, so every edge that is not exactly
horizontal or vertical is a staircase of whole pixels. The dropdown blends along those edges the way
the anti-aliasing option of a modern game does — with one difference worth knowing: by the time the
picture reaches the graphics card there is no geometry left to work on, since the ST itself drew
the pixels. The two filters on offer are therefore the *image-space* ones, the family built
precisely to reconstruct the edges of an already-drawn picture:

- **FXAA** (NVIDIA's *Fast Approximate Anti-Aliasing*) is the quick one: a single pass that finds
  edges by their contrast and softens them. Lines come out smooth, but it also softens text and
  dithering patterns a little.
- **SMAA** (*Subpixel Morphological Anti-Aliasing*, by Jimenez et al.) is the better one for this
  kind of picture: it works out the shape of each edge — how long the step is and which way it
  turns at both ends — and blends exactly the amount that shape would have covered, so diagonal
  lines and polygon edges come out clean while flat areas, text and single pixels stay much closer
  to the original. Three passes, still cheap at the ST's resolution.

It is applied after *Colorize dithering* and *Edge smoothing*, so the three can be combined
in any way. Like them it is not a
CRT effect: it works with the effects on or off and on either monitor, and screenshots are taken
without it. On the command line it is `--anti-aliasing=none|fxaa|smaa` (or `--aa`), and in the
configuration file `AntiAliasing`. Two finer knobs live in the [configuration file](#14-the-configuration-file)
only, for those who want to tune the filters: `FxaaSubpix` (how much FXAA is allowed to soften
what is not an edge, default `0.5`) and `SmaaThreshold` (how much contrast SMAA needs to call
something an edge, default `0.1`). **MSAA, SSAA and TAA are deliberately not on the list**: the
first two need the scene's geometry, or a rendering of it at a higher resolution than 320×200, and
the third needs the picture to be drawn from a slightly different position every frame — none of
which an emulated ST can provide.

**Scaling** — how the picture is stretched to the window. *Smooth* is the bilinear filter ASE
always used: soft at any scale. *Sharp* keeps every pixel crisp whatever the window size: the
blend between two ST pixels is squeezed into the single screen pixel where they meet, so there is
neither the blur of bilinear scaling nor the shimmer of plain nearest-neighbour. *Integer* goes
one step further and letterboxes the picture so that every ST line is a whole number of screen
pixels (the width follows the 4:3 aspect and stays fractional, which the sharp sampling handles).
Free — it only changes how the final pass samples. `--scaling=smooth|sharp|integer`, `Scaling`.

*Sharp* has something to do only when the window gives the picture **more than one screen pixel
per ST pixel across**, and it is what tells you whether you will see it: with the borders shown the
ST screen is 832 columns wide, so a window about 950 pixels across draws it at 1.1× and squeezing
the blend into one screen pixel changes nothing at all. Full screen on a 1080p display is around
2.3× and the difference is plain. Downwards most windows have the room (that same window draws
each ST line over 2.5 screen pixels), so the top and bottom edges of things are where it shows
first. So: full screen or a large window for the whole effect, horizontal edges in a small one.

**Persistence** — blends each frame with the previous one, as the glow of a CRT's phosphor did.
Many ST pictures and demos alternate two frames at 50 Hz to show more colours than the palette
allows, and some games draw a sprite every other frame to make it translucent: on a flat screen
those flicker, with persistence they show as the steady mix they were designed as. The value is
the previous frame's share, 0–50%: 50% is a straight average of the two frames, exactly right for
flicker pictures; 20–30% suits a general television look. Anything above 0 leaves a short trail
behind whatever moves. `--persistence=N`, `Persistence`.

Screenshots are taken before any of this: they are what the ST really drew.

### Input

What is plugged into the two [joystick ports](#joystick-ports), mouse pointer speed, the keyboard-joystick summary and the gamepad button mapping described above. The ports apply as soon as you press *OK*, with no reset.

### Directories

Default folders used by the emulator:

| Directory | Used for | Default |
|-----------|----------|---------|
| **Screenshots (Shift+F11)** | Where PNG screenshots are saved | `Screenshots` folder next to the configuration file |
| **Snapshots (F11)** | Where F11 / File ▸ Save snapshot write their `.snap` files | `Snapshots` folder next to the configuration file |
| **Disk images** | Starting folder of the *Open disk image* dialog | none |
| **TOS ROMs** | Starting folder of the *Select TOS image* dialog | none |

Leave the screenshots/snapshots fields empty to go back to the defaults. The first two can also be set from the command line (`--screenshots-dir`, `--snapshots-dir`).

### MIDI

What the ST's MIDI sockets are plugged into - see [MIDI and the Roland MT-32](#midi-and-the-roland-mt-32) for the full picture:

- **Emulation** — *Not emulated*, *System managed MIDI* or *Built-in Roland MT-32 emulation*.
- **MIDI IN / MIDI OUT** (system mode) — the ports your operating system publishes. They are remembered **by name**, so an unplugged device keeps its setting (shown as *(not connected)*) instead of silently switching to another port, and the lists refresh every time you return to this mode.
- **MT32 ROMS** (built-in MT-32) — the folder holding the Roland control and PCM ROM images.
- **Volume** (built-in MT-32) — how loud the emulated module sits in the mix, in percent: the volume knob the real Roland had on its front panel. The MT-32 puts out a lower line level than the ST's own sound, so it starts boosted (200%) rather than at 100%; set it wherever the balance sounds right to you.

Changing the emulation mode or the ROM folder needs a machine reset; pressing **OK** asks for confirmation and reboots.

### MIDI and the Roland MT-32

Every Atari ST came with MIDI ports, and a good number of games and demos were composed for the **Roland MT-32** (and its CM-32L / LAPC-I relatives) plugged into them — not to mention the sequencers (Cubase, Notator, Pro 24…) that made the ST the studio computer of its era. ASE emulates the ST's MIDI interface (the second ACIA, at its real 31250-baud pacing) and lets you choose, on the [MIDI tab](#midi) of the Configuration window.

The **Built-in Roland MT-32 emulation** needs — no cables, no extra software: ASE embeds the module and mixes its output with the ST's own sound. Select MT-32 music in your game and it plays as composed, instead of falling back to the YM2149.

The synthesis of the built-in module is provided by **[Munt](https://github.com/munt/munt)**'s `libmt32emu` (LGPL v2.1 or later), the MT-32 emulation library. It comes **bundled with ASE** on Windows, macOS and Linux — unlike SDL2 on Linux, there is nothing for you to install.

What is *not* shipped are the **MT-32 ROM images**: exactly like TOS, they are copyrighted (by Roland here) and you will have to supply your own control and PCM ROMs. Put them together in a folder and point the MIDI tab at it — their file names do not matter, ASE identifies each image by its contents, and split ROM halves (`_l`/`_h`) are merged automatically.

What the MIDI port is wired to is decided when the machine powers on — MT-32 titles probe and initialise the module while loading — so changing the mode (or the ROM folder) reboots the machine; ASE asks for confirmation. Everything can also be set from the [command line](#13-command-line-options): `--midi`, `--midi-in`, `--midi-out`, `--mt32-roms`.

The built-in module also has a front panel of its own — its volume knob and its LCD, in a small window you can leave open beside the emulator: see [The MT-32 toolbox](#the-mt-32-toolbox). And it can do something no real MT-32 ever could: **replace the YM2149's voices in real time**, giving an MT-32 soundtrack to games that never supported MIDI — the toolbox section explains how, and how to keep the instruments you choose as a [profile for that game](#saving-a-mapping-as-a-game-profile).

### The MT-32 toolbox

**Emulation ▸ MT32 Toolbox** opens a small panel with the two things the real module wore on its front — its **volume knob** and its **LCD** — plus two no real MT-32 ever had: the power to **steal the ST's own sound chip**, and a memory for the instruments each of your games should be played with.

- **The knob**: Press the left mouse button on it and drag **left to lower, right to raise**; Pointing straight up is the 200% default, fully anticlockwise mutes the module and fully clockwise is the 400% ceiling. It drives the same setting as the *Volume* slider on the [MIDI tab](#midi) — move one and the other follows — and it applies live, so you can balance the module against the ST's own sound with the music playing.
- **The LCD** mirrors what the emulated module is displaying at that moment, exactly as the real front panel would: the greeting when it powers up, and the messages games, demos and sequencers push to it as they play. While you are turning the knob the display shows the volume instead, and hands itself back to the module as soon as you release the button. It is also where the window answers you: press the save button below and the display reads *Profile saved* for a moment before the module takes it back.
- **The 💾 button** in the title strip saves the instruments you have picked as the loaded game's own **profile**, so they come back by themselves next time you launch it. It only appears while the disk in the drive came from the [game library](#7-the-game-library) — see [Saving a mapping as a game profile](#saving-a-mapping-as-a-game-profile) below.

The window is **not modal** and does **not** pause the machine — unlike the rest of ASE's windows, it is only worth anything while something is playing, so leave it open next to the emulator. It can only be open once: the menu entry is greyed out while it is up and comes back when you close it. Its position is remembered between sessions.

If the LCD reads **MT-32 not running**, there is no module behind it: check that the MIDI tab is set to *Built-in Roland MT-32 emulation* and that the ROM folder holds a complete set — the console says exactly what is missing. Remember the MIDI mode is applied at power-on, so reset after changing it.

#### Replacing YM2149 voices with MT-32 instruments

The **YM #1 / #2 / #3** lists give the games that were never written for MIDI an MT-32 soundtrack of your own making. Each list is one of the YM2149's three voices; pick an instrument and, **live, while the music plays**, that voice stops sounding on the PSG and is played by the MT-32 instead — ASE reads the note the game programmed into the sound chip and sends it to the module in real time. Leave a list on **Not mapped** (the default) and that voice stays pure YM. Mix as you like: bass on the module, leads on the chip, or the full trio.

A few things happen automatically, so the substitution only takes what it can play faithfully:

- **Attack noise disappears, real noise stays.** Many tunes open every note with a tiny noise burst as its "pluck". On a mapped voice that burst never sounds: the module's own attack takes its place (and repeated notes of the same pitch are re-struck instead of merging into one). Only noise that *lasts* — explosions, sea, wind, engine drones — is treated as a real sound and handed back to the YM, or to the drums, below.
- **Digitized sound is never substituted.** Sampled drums and speech (digidrums, SID-voice effects) are the CPU writing the chip hundreds of times a second; ASE recognises the pattern and steps aside, and the voice returns to the module when the melody comes back.
- **Arpeggios become real chords.** The YM's signature trick — cycling the notes of a chord very fast to fake polyphony on three voices — would reach the MT-32 as a strange trill. ASE detects the pattern and holds the **actual chord** on the module instead, which is polyphonic and doesn't need the trick. Chip music arranged for an orchestra, so to speak.
- **Fades follow.** The YM tune's volume envelopes ride along to the module, so notes swell and die as the composer wrote them.

The **Noise ▸ Map to MT-32 drums** switch does the same for percussion: whenever a voice fires its noise generator, the module's **rhythm section** plays a hit instead (the drum chosen tracks the noise pitch, so a tune's kick and snare come out as different drums). It works with or without the melodic lists, and the same automatic exclusions apply.

The mapping needs the **built-in MT-32** selected on the [MIDI tab](#midi) — for a game with no MIDI support of its own that changes nothing else, the module simply sits there waiting. Mappings apply on the spot and are kept while the toolbox is closed, but they are a live mixing-desk setting rather than configuration: when ASE exits they are gone, unless you save them for the game (next section).

Expect it to shine on games with clean melodic soundtracks, and to sound odd on heavily effect-driven ones — buzzer basses, wild pitch slides and vibrato are quantized to the nearest semitone. Experimenting is the point: it costs one combo box to try.

#### Saving a mapping as a game profile

Finding the three instruments that suit a tune takes a while, and there is no reason to do it twice. The **💾 button** at the top of the toolbox stores the mapping showing in the panel — the three voices *and* the drums switch — as the **profile of the game currently in the drive**, and from then on ASE sets it up on its own every time you launch that game.

- **It only appears for games launched from the [library](#7-the-game-library).** The profile is written into the game's entry in the library catalogue (`Library.json`, in the library folder), so a disk opened with *Open disk image*, dropped on the window or loaded from the command line has nowhere to keep it and the button stays hidden.
- **What you hear is what gets saved.** Press it whenever the mix sounds right — the machine keeps running, nothing is interrupted.
- **The LCD confirms it** with *Profile saved*. If it reads *Save failed* instead, the console says why: the usual reasons are that the library folder is no longer where the settings point, or that the game has since been dropped from the catalogue (re-scan and it comes back).
- **Saving an empty mapping removes the profile.** Set the three lists back to *Not mapped*, turn the drums off, press save, and the game goes back to plain YM2149 sound.

Launching a game from the library then applies its profile **before** the reboot prompt, so the module comes up already holding the right instruments and the game's very first notes are in place. A game with **no** profile clears the mapping instead of inheriting the previous one — otherwise the harpsichord you chose for one title would follow you into the next. Ejecting the disk does the same.

Profiles only mean something when the [MIDI tab](#midi) is set to the built-in MT-32; in any other mode they are simply ignored, and saved profiles stay in the catalogue waiting for the day you switch back. And since they travel inside `Library.json` as plain instrument **names**, they survive being read — and edited — by hand.

## 10. Snapshots (save states)

A snapshot is a **complete photograph of the running machine**: CPU registers, RAM, TOS ROM, and the internal state of every chip (video, sound, timers, keyboard, floppy controller, blitter…). Restoring one puts the machine back at that exact instant — including which ST model and how much memory it had, no matter what is currently configured.

**Saving:** three ways:

- Press **F11** at any moment — no questions asked: the state is written to a timestamped `.snap` file in the snapshots directory (see [Configuration ▸ Directories](#9-configuration)). The emulation pauses for the instant it takes to write the file.
- **File ▸ Save snapshot** in the main window — same as F11.
- **Emulation ▸ Debug ▸ Memory tab ▸ Save snapshot…** — lets you pick the file name and location, e.g. to snapshot a precise instruction while stepping.

**Restoring:** three ways:

- **File ▸ Restore snapshot** in the main window
- `ASE --snapshot=<path>` on the command line — the emulator powers on directly into the saved state
- Snapshots also remember which disk images were inserted and re-insert them automatically **if the files still exist at the same paths**

**Good to know:**

- Snapshots include the TOS ROM, so they restore correctly even on a machine configured with a different TOS.
- The floppy **image contents are not stored** — only their paths. Keep the disk files around (and unchanged) for a faithful restore.
- A [hard-disk game from the library](#hard-disk-games-pputnik) is the exception: its disk only exists while the game runs, so the snapshot stores the whole disk (compressed, a few hundred KB) and restoring brings it back with the game. Your own ACSI image, like the floppies, is not stored.
- Because floppy writes are memory-only, a snapshot is the reliable way to preserve game saves between sessions.
- Avoid saving in the middle of a floppy load of a copy-protected (STX) game; the in-flight transfer is completed instantly at save time, which a timing-sensitive protection could notice.

## 11. Screenshots

Press **Shift+F11** to save the current picture as a **PNG** file, named with a timestamp, in the screenshots directory (default: a `Screenshots` folder next to the configuration file — change it in **Emulation ▸ Configuration ▸ Directories** or with `--screenshots-dir`). The emulation pauses for the instant it takes to write the file, so the capture is exactly the frame you were seeing. The status bar confirms the file name after each capture.

- The image is the clean emulator output — the CRT shader effects (curvature, scanlines, bloom…) are **not** applied, and neither is anything from the [Picture](#picture) tab (video signal, colorization, smoothing, anti-aliasing, persistence): a screenshot is what the ST really drew, dithering patterns and staircases included.
- The capture follows the `ShowBorders` setting: with borders on you get the full overscan picture (920×548), with borders off the classic display area (640×400). Scanlines are doubled so the PNG keeps the same aspect ratio as the screen.

## 12. The debugger

**Emulation ▸ Debug** opens the debugger and **pauses the emulation** (it resumes when the window closes). Three tabs:

### CPU tab

- **Disassembly listing** with the current instruction highlighted.
- **Step (F10)** executes one instruction. **Back to PC** re-centres the listing on the program counter.
- **Go** — type a hexadecimal address (with or without `$`) to disassemble anywhere.
- **Registers** — every register (PC, SP, A0–A6, D0–D7) is editable: type a hex value and press Enter. Editing PC correctly refills the CPU prefetch queue.
- **SR flags** — checkboxes for T, S, the interrupt mask and X/N/Z/V/C.
- **Breakpoint / Run until breakpoint / Clear breakpoints** — see [Breakpoints](#breakpoints) below.

### Breakpoints

Breakpoints let you stop the emulated CPU right before a chosen instruction executes, so you can inspect registers and memory at exactly that point. Everything happens from the **CPU tab**:

- **Set one** — click an instruction in the disassembly listing to select it, then click **Breakpoint**. The line turns red. Click **Breakpoint** again on the same line to remove it. You can arm as many breakpoints as you want at the same time, anywhere in RAM or ROM.
- **Breakpoints are always active** the moment they're set — you don't need to press anything to "start" them. **Run until breakpoint** (only enabled while at least one breakpoint exists) just closes the Debug window and resumes the machine at full speed; the emulator keeps watching for the armed addresses while you play normally.
- **When a breakpoint is reached**, ASE automatically pauses the machine and reopens the Debug window, with the CPU tab centred on the program counter — highlighted in blue — sitting on the guarded instruction, which has **not executed yet**. From there you can look at registers/memory, **Step (F10)** through it one instruction at a time, or click **Run until breakpoint** again to continue (it fires again only the next time execution reaches that same instruction).
- **Clear breakpoints** removes every breakpoint at once.
- Breakpoints are **not saved in snapshots** and are **cleared by a machine reset** (Emulation ▸ Reset), so they need to be set again after either.

### Memory tab

A full hex editor over the ST address space (RAM, ROM and hardware registers):

```
000000: 60 2E 30 39 00 04 00 06  46 FC 27 00 4E F9 00 FC |`.09....F.'.N...|
```

| Action | How |
|--------|-----|
| Move around | Arrow keys, PageUp/PageDown, Home/End, mouse wheel, click on a byte |
| Jump to an address | Type it in the address box and press Enter (`$` optional) |
| Go to start / end of memory | Ctrl+Home / Ctrl+End |
| Edit as hex | Click a byte in the hex columns and type hex digits |
| Edit as text | Click a character in the ASCII column and type; each character writes one byte |
| Switch hex ↔ ASCII editing | Tab |

Only **RAM is writable**; ROM and the I/O area are read-only in the editor (and reads never trigger hardware side effects, so it is always safe to browse). The status line shows the address and value under the cursor.

**Save snapshot…** lives on this tab — see [Snapshots](#10-snapshots-save-states).

### Bitmap explorer

The third tab draws **raw RAM as an Atari bitmap**, in the machine's own bitplane format and with its live palette. It is the tool for finding and lifting the graphics out of a game: sprites, tiles, fonts, title screens.

Reading never disturbs the machine — the explorer peeks at memory without triggering any hardware side effect — so it is always safe to browse.

**Setting up the shape**

| Control | What it does |
|---------|--------------|
| **Start address** | Address of the first byte of the dump, in hexadecimal (`$` and `0x` are accepted). The spinner arrows move exactly **one bitmap line** |
| **Bytes** | Bytes per bitplane on each line — 8 pixels per byte, so a 16-pixel-wide sprite is `2`, and a full screen line is `40` |
| **Planes** | Bitplanes interleaved per line: `1` = 2 colours, `2` = 4, `3` = 8, `4` = 16 |
| **Zoom** | Device pixels per ST pixel. One ST pixel drawn 1:1 is unreadably small on a modern screen, hence the default of `4` |

A line is **bytes × planes**, which is what lets the address spinner land on the next line whatever the shape: a 16-pixel-wide, 16-colour sprite is 2 bytes across 4 planes, so 8 bytes per line.

**Moving through memory** — with the mouse over the picture:

| Gesture | Step |
|---------|------|
| Wheel | One bitmap line |
| **Shift**+wheel | Eight lines — for covering ground quickly |
| **Ctrl**+wheel | A **single byte** — sprites rarely start on a line boundary, and this is what rolls one into phase |

**Single strip / Columns** — the switch under the picture. *Single strip* draws one column the width of a line. *Columns* fills the whole pane: when the dump reaches the bottom it carries on at the top of the next column, which is what turns a run of sprites into a **sprite sheet** you can read at a glance.

**Finding something to look at**

- **Screen base** jumps to the address the shifter is displaying from, which is the quickest way to confirm the palette and the shape are right — the picture on screen should appear in the pane.
- **From memory cursor** jumps to the byte the [Memory tab](#memory-tab) is parked on, so you can hunt in the hex editor and see the result here.
- The **palette strip** shows the 16 colours currently loaded in the ST, so you can tell a wrong palette from a wrong shape. In monochrome, entries 0 and 1 are forced to black and white.
- The **status line** under the picture reads out the pixel under the mouse: its x/y in the dump, the address of the **line** it belongs to and the address of the **byte** — point at the top-left corner of a sprite and it gives you the address to type into Start address.

**Export** writes the dump as a **PNG at 1:1** (one file pixel per ST pixel, whatever the zoom), into the screenshots folder by default — ready to cut sprites out of in an image editor.

## 13. Command-line options

```
ASE [options] [<file>]
```

`ASE --help` (or `-h`) prints the same list, grouped as below, and exits without starting the machine. An **unrecognised option does the same**, naming the offending one first — a typo never becomes a silent misconfiguration.

A **plain file path**, with no option in front of it, is opened by its extension: a disk image
(`.st`, `.msa`, `.stx`, `.zip`) goes into drive A and a `.snap` is restored as a
[snapshot](#10-snapshots-save-states). That is what makes a file opened from the file manager — or
dropped on the executable — start the emulator with it. An extension ASE does not know is reported
and otherwise ignored, and the machine starts as usual.

Options written `[=true|false]` also work bare, in which case they mean *true* (`--no-effects` = `--no-effects=true`). Those written `=true|false` need the value spelled out: a bare `--maxspeed` changes nothing.

**Machine**

| Option | Description |
|--------|-------------|
| `--tos=<path>` | TOS ROM image (192 KB for ST/Mega, 256 KB for STE), overriding the configured one |
| `--altconfig=<path>` | Load this configuration file instead of the default one |
| `--maxspeed=true\|false` | Run as fast as the host allows instead of at original ST speed |

**Media and directories**

| Option | Description |
|--------|-------------|
| `--floppy=<path>` | Start with a disk image (`.st`/`.msa`/`.stx`/`.zip`) in drive A |
| `--drive-b[=true\|false]` | Connect the external [drive B:](#drive-b) to the floppy port |
| `--floppy-b=<path>` | Start with a disk image in [drive B](#drive-b) (connects the drive) |
| `--acsi=<path>` | Attach an [ACSI hard disk image](#acsi-hard-disk-image) (raw, 512-byte sectors) and enable it |
| `--gemdos-dir=<path>` | Mount a folder of your PC as a [GEMDOS hard drive](#gemdos-drive-a-folder-of-your-pc) and enable it |
| `--boot-hd[=true\|false]` | Allow the machine to boot from the ACSI image (default: `true`) |
| `--snapshot=<path>` | Restore a machine [snapshot](#10-snapshots-save-states) (`.snap`) on startup |
| `--library-dir=<path>` | Folder of the [game library](#7-the-game-library) (disk images + `Library.json`) |
| `--snapshots-dir=<path>` | Where **F11** saves machine snapshots |
| `--screenshots-dir=<path>` | Where **Shift+F11** saves PNG screenshots |

**Display and input**

| Option | Description |
|--------|-------------|
| `--fullscreen[=true\|false]` | Start in [full screen](#full-screen) (**Alt+Enter** toggles it while running) |
| `--monochrome[=true\|false]` | Emulate a monochrome (SM124-type) monitor: 640×400 high resolution. Also `--mono` |
| `--no-effects[=true\|false]` | Bypass the [CRT shader](#display) and draw with a plain one — faster on weak GPUs |
| `--colorize-dither[=true\|false]` | Blend [dithering patterns](#picture) into real colours and rebuild gradients (demanding on the GPU) |
| `--video-signal=<signal>` | [Video signal](#picture): `rgb` (monitor), `composite` (television) or `rf` (aerial) |
| `--edge-smoothing=<filter>` | [Edge smoothing](#picture) at 2×: `none`, `eagle` (SuperEagle) or `xbr` (demanding on the GPU) |
| `--scaling=<mode>` | [Scaling](#picture) to the window: `smooth`, `sharp` or `integer` |
| `--persistence=N` | [Phosphor persistence](#picture): share of the previous frame blended in, `0`–`50` percent |
| `--anti-aliasing=<mode>` | [Anti-aliasing](#picture) of lines and polygon edges: `none`, `fxaa` or `smaa`. Also `--aa` |
| `--mouse-sensitivity=N` | [Mouse movement divisor](#mouse): higher is slower, e.g. `2.5` (default: `2`) |
| `--port0=<device>` | What is plugged into [port 0](#joystick-ports): `mouse`, `joystick` (keys and gamepad), `keys`, `gamepad` or `none` (default: `mouse`) |
| `--port1=<device>` | What is plugged into [port 1](#joystick-ports): `joystick` (keys and gamepad), `keys`, `gamepad` or `none` (default: `joystick`) |

**MIDI**

| Option | Description |
|--------|-------------|
| `--midi=<mode>` | [MIDI emulation](#midi-and-the-roland-mt-32): `none`, `system` or `mt32` |
| `--midi-in=<name>` | Host MIDI input port, by name, for system mode. Names carry spaces, so quote them: `--midi-in="USB MIDI"` |
| `--midi-out=<name>` | Host MIDI output port, by name, for system mode |
| `--mt32-roms=<path>` | Folder with the Roland MT-32 ROM images, for mt32 mode |
| `--mt32-volume=N` | Built-in MT-32 level in percent, `0`–`400` (default: `200`) |

**Timing (advanced)**

| Option | Description |
|--------|-------------|
| `--cycleexact[=true\|false]` | Cycle-exact bus wait states (default: on) |
| `--busphase=N` | Phase of the 4-cycle MMU bus grid, `0`–`3` (default: `0`) |
| `--mfpwait=N` | Extra wait cycles per MFP register access (default: `4`) |

**Diagnostics**

| Option | Description |
|--------|-------------|
| `--debug[=level]` | Console verbosity: `none`, `quiet`, `information`, `full` (bare `--debug` = full) |
| `--profile[=N]` | Print a [per-frame timing breakdown](#131-measuring-performance---profile) every N frames (default: 50) |
| `--console[=true\|false]` | **Windows only:** open a console window for the log. Pointless when you launched ASE from a console, which it already writes to |
| `--help`, `-h` | Show the options summary and exit |

Worth knowing:

- **Arguments are applied in the order you write them**, and `--altconfig` replaces the *whole* configuration loaded so far. Put it first: anything set before it is lost.
- Command-line values override the [configuration file](#14-the-configuration-file) **for that session only**. They end up written to disk only if you save settings from one of the emulator's dialogs while it is running.
- `--snapshot` is a launch-only argument and is never persisted.
- **On Windows ASE is a windowed program**, so it opens no console window of its own: double-clicking it (or launching it from a shortcut) just starts the emulator. Run from `cmd` or PowerShell it takes its options exactly as before and prints its log into that console — with one wrinkle Windows imposes on any windowed program: the shell does not wait for it, so the prompt comes back immediately and the log appears underneath it. Redirecting still works (`ASE.exe --debug=full > log.txt`), and it is the tidiest way to keep a log for a bug report.
- **`--console` gets the log back when there is no console**, which is the case when you start ASE by double-clicking it or from a shortcut: ASE then opens a console window of its own for the log. It is a diagnostic switch — put it in a copy of your shortcut when you need to see what the emulator says while it runs. The window has no close button on purpose: closing a console takes down everything attached to it, and that would kill the emulator on the spot. It goes away by itself when ASE exits.

### 13.1 Measuring performance (`--profile`)

If the emulator stutters, `--profile` tells you whether the machine is short of CPU or the
picture simply is not being presented evenly. It prints one line with the averages over the last
N frames (`--profile=N`, default 50 — about one line per second):

```
[Profile] 50 frames | work 6.16/20.0 ms (31%, max 6.88) | cpu 4.55 video 1.46 input 0.12 publish 0.00 other 0.03 | idle 13.79 | late 0 | GL 0.09 ms (tex 0.11 on 50/143), 143.4 fps
```

| Field | Meaning |
|-------|---------|
| `work` | What emulating one frame costs, against the 20 ms budget of a 50 Hz PAL frame, with the percentage and the worst frame of the batch |
| `cpu` | The 68000 and the chips it drives (MFP, PSG, FDC, blitter…) |
| `video` | Resolving each scanline and drawing it into the framebuffer |
| `input` | Draining the SDL event queue (keyboard, mouse, gamepad) |
| `publish` | Handing the finished frame to the renderer (a buffer swap, so it reads as 0.00) |
| `other` | Everything else in the frame loop |
| `idle` | What was left of the 20 ms after the work was done |
| `late` | Frames of the batch that went over budget — the direct measure of dropped frames |
| `GL` | CPU time per presented frame, of which `tex` is the texture upload, and the rate at which frames reach the screen. `on 50/143` means 50 of the 143 drawn frames carried a new emulated frame; the rest redraw the texture as it is, so `tex` is the cost of one real upload |

Reading it:

- **`work` near 20 ms, `idle` near zero, `late` climbing** — the host cannot keep up. The split
  tells you where the time goes.
- **Plenty of `idle` but the picture still stutters** — the emulation is fine and the problem is
  presentation. Note that 50 Hz emulation on a 60 Hz screen judders by construction, however much
  headroom there is.
- **`cpu` takes most of `work` and there is nothing left** — this is the one knob with real reach:
  `CpuSyncSliceCycles` in the [configuration file](#14-the-configuration-file). Raising it from the
  default `4` to `16` cut `cpu` by about 15% on my machine, and `64` by about 30%. The cost is
  coarser timer interrupts, so start at `16` and go back to `4` if a demo or game that depends on
  fine timing misbehaves.
- **`GL` frame rate well below the rest** — the [CRT effects](#9-configuration) are too much for
  the GPU. The cheapest fix is the **Disable all effects** switch (or `--no-effects`), which
  bypasses the shader entirely; turning individual sliders down helps far less, since the shader
  runs whole regardless of the values. The GPU works asynchronously, so an expensive shader shows
  up as a lower frame rate, not as a longer render time.

Measuring is not free: while enabled the profiler reads the clock about 60,000 times per second
(well under 1% even on a Raspberry Pi), and that cost is included in the numbers it prints. With
the option absent no clock is read at all.

## 14. The configuration file

Settings persist in a JSON file:

| Platform | Location |
|----------|----------|
| Windows | `%APPDATA%\ASE\config.json` |
| macOS / Linux | `~/.config/ASE/config.json` |

Everything in the Configuration dialog is stored there, plus a few options that have no UI yet:

| Key | Default | Meaning |
|-----|---------|---------|
| `MaxSpeed` | `false` | Uncapped emulation speed |
| `ShowBorders` | `true` | Show the screen borders (overscan area) around the 320×200 display. Set to `false` to crop to the classic picture (colour monitor only) |
| `FullScreen` | `false` | Start in [full screen](#full-screen). Updated whenever you toggle it with **Alt+Enter**, so ASE comes up the way you left it |
| `MonochromeMonitor` | `false` | Emulate an SM124-type monochrome monitor (640×400 high resolution) instead of a colour one. Same as the *Monitor* cards on the Video tab and `--monochrome`. Changing it reboots the machine |
| `DisableCrtEffects` | `false` | Bypass the CRT shader (plain blit). Same as the *Disable all effects* switch and `--no-effects` |
| `ColorizeDithering` | `false` | Turn dithering patterns into real intermediate colours and rebuild dithered gradients as smooth ones. Demanding on the GPU — not for single-board computers. Same as the *Colorize dithering* switch and `--colorize-dither` |
| `EdgeSmoothing` | `None` | 2× edge smoothing of diagonals and curves: `None`, `SuperEagle` or `XBR`. Demanding on the GPU — not for single-board computers. Same as the *Edge smoothing* dropdown and `--edge-smoothing` |
| `VideoSignal` | `RGB` | What the ST is plugged into: `RGB` (monitor), `Composite` (television) or `RF` (aerial). Same as the *Video signal* dropdown and `--video-signal` |
| `Scaling` | `Smooth` | Scaling to the window: `Smooth` (bilinear), `Sharp` (crisp pixels at any scale) or `Integer` (sharp, whole pixels per line). Same as the *Scaling* dropdown and `--scaling` |
| `Persistence` | `0` | Phosphor persistence: the previous frame's share of each frame, `0`–`50` percent. Same as the *Persistence* slider and `--persistence` |
| `MaskType` | `Shadow` | Geometry of the CRT phosphor mask: `Aperture`, `Slot` or `Shadow`. Same as the *Mask type* dropdown on the Video tab |
| `AntiAliasing` | `None` | Anti-aliasing of lines and polygon edges, for 3D games: `None`, `FXAA` or `SMAA`. Same as the *Anti-aliasing* dropdown and `--anti-aliasing` |
| `FxaaSubpix` | `0.5` | FXAA only, `0`–`1`: strength of its sub-pixel low-pass, the part that softens everything with local contrast and not just edges. `0` keeps only the edge reconstruction (text and dithering stay crisp, some stair-steps survive), `0.75` is the original's default, `1` is softest. Not in the Configuration window |
| `CompositeArtefacts` | `0.25` | Composite signal only, `0`–`1`: how much of the crosstalk between brightness and colour the television lets through — the rainbow shimmer on dithering, the dots crawling frame to frame, the coloured fringes on white text. **The knob to turn down when the effect is too strong**: it leaves the sharpness and the colour bleed alone, and at `0` the picture keeps a television's bandwidth and none of its mistakes. Not in the Configuration window |
| `CompositeChromaRadius` | `4` | Composite signal only, `2`–`8`: half-width, in emulated half-pixels, of the window the colour is decoded under. Wider smears the colour further sideways; narrower keeps colour edges tighter. Not in the Configuration window |
| `CompositeLumaSoftness` | `0.15` | Composite signal only, `0`–`1`: how soft the picture is. `0` is as sharp as the cable gets — a low-resolution pixel arrives untouched — and `1` is the brightness of a poor tuner. See the worked examples under [Picture](#picture). Not in the Configuration window |
| `RfArtefacts` | `0.7` | RF signal only: same as `CompositeArtefacts`, for the aerial, and higher because that is most of what makes RF look worse than a composite lead. Not in the Configuration window |
| `RfChromaRadius` | `8` | RF signal only: same as `CompositeChromaRadius`, for the aerial. Not in the Configuration window |
| `RfLumaSoftness` | `0.5` | RF signal only: same scale as `CompositeLumaSoftness`, higher because the modulator and the tuner lose bandwidth. Push it towards `0.7` if RF does not feel like an old television to you. Not in the Configuration window |
| `SmaaThreshold` | `0.1` | SMAA only, `0.01`–`0.5`: the contrast (largest channel difference, on a 0–1 scale) two neighbouring pixels need before SMAA treats the boundary as an edge. Lower catches subtler edges, such as the tones *Colorize dithering* produces; higher leaves low-contrast detail alone. `0.1` is the reference's *high* preset, `0.05` its *ultra*. Not in the Configuration window |
| `CycleExactBus` | `true` | Cycle-exact memory wait states. Needed by demos and games with cycle-counted raster code (e.g. Spectrum 512 pictures); costs a little performance |
| `CpuSyncSliceCycles` | `4` | CPU/peripheral interleave granularity in cycles. `4` = maximum compatibility, higher = faster but coarser timers (`16` ≈ 15% less CPU time, `64` ≈ 30%). The first thing to try on a slow host |
| `SampleRate` | `44100` | Audio output sample rate |
| `DriveBEnabled` / `FloppyBImagePath` | `false` / `""` | The external [drive B:](#drive-b) and the disk in it. Same as **File ▸ Connect drive B:**, `--drive-b` and `--floppy-b` |
| `AcsiImageEnabled` / `AcsiImagePath` | `false` / `""` | [ACSI hard disk image](#acsi-hard-disk-image) attached at power-on. Same as the Hard disk tab and `--acsi` |
| `GemdosDriveEnabled` / `GemdosDrivePath` | `false` / `""` | Host folder mounted as a [GEMDOS drive](#gemdos-drive-a-folder-of-your-pc). Same as the Hard disk tab and `--gemdos-dir` |
| `BootFromHardDisk` | `true` | Whether the machine may boot from the ACSI image. Same as the checkbox on the Hard disk tab and `--boot-hd` |
| `Mt32Volume` | `200` | Level of the built-in MT-32 in the mix, in percent. Same as the *Volume* slider on the MIDI tab, the knob in the [MT-32 toolbox](#the-mt-32-toolbox) and `--mt32-volume` |
| `Port0Device` / `Port1Device` | `Mouse` / `KeysAndGamepad` | What is plugged into the [joystick ports](#joystick-ports): `Disconnected`, `Mouse` (port 0 only), `KeysAndGamepad`, `KeysOnly` or `GamepadOnly`. Same as **Configuration ▸ Input ▸ Atari ports**, `--port0` and `--port1` |
| `KeyJoy1Up/Down/Left/Right/Fire` | numpad 8/5/4/6/0 | SDL scancodes for the keyboard joystick |
| `DebugMode` | `none` | Console verbosity (same values as `--debug`) |

The file is plain JSON — edit it with the emulator closed, or use `--altconfig` to keep several machine setups side by side (e.g. one for ST games, one for STE demos).

⚠️ **Saving settings always writes the default `config.json`**, even in a session started with `--altconfig`: the alternative file is read, never written. To change one of those setups, edit its file directly.

### Window positions and sizes

Where you leave the windows is **not** treated as configuration: it goes to its own `windows.json`, next to `config.json`, so it never travels with a settings file you copy to another machine or send along with a bug report. `--altconfig` does not affect it either.

| Window | What is remembered |
|--------|--------------------|
| Main window | Position, size and whether it was maximized |
| [MT-32 toolbox](#the-mt-32-toolbox) | Position (its size is fixed) |

Both are put back when the window opens. A remembered position that would no longer land on any connected screen is ignored: unplug the monitor a window was left on and it simply opens at its default place instead of somewhere you cannot reach it. A window closed while maximized comes back maximized, and keeps the size it had before, so un-maximizing gives you your window back. Delete the file to forget everything — ASE writes it again the next time a window closes. Whether you were in [full screen](#full-screen) is *not* part of this: that one is a setting, and lives in `config.json` as `FullScreen`.

## 15. Troubleshooting

**"TOS file … not found" and the emulator exits** — the configured TOS path is wrong. Fix it in **Emulation ▸ Configuration** or pass `--tos=<path>`. If the missing file is the bundled `emutos.rom`, check that it is still next to the ASE executable.

**A game or demo crashes, freezes or shows garbage with the default setup** — the default TOS is EmuTOS, which does not run everything the original TOS runs. Before anything else, try the same program with an original TOS dumped from your own ST (see [TOS ROM image](#tos-rom-image)), on the model that TOS belongs to.

**A hard-disk game boots to the desktop instead of starting** — that is what happens with EmuTOS or with a TOS older than 1.04: open drive C: and double-click `START.TOS` (or `RUNME.TOS`), or select an original TOS 1.04 or later so the game starts on its own (see [Hard-disk games](#hard-disk-games-pputnik)).

**Black screen / machine doesn't boot after changing model** — the TOS version must match the model: 1.00–1.04 for STF/Mega, 1.06–2.06 for STE. ASE validates this when you select the file, but a stale path in the config can slip through.

**Keys or mouse "don't work"** — you probably haven't captured input: press **F12**. Conversely, if your menu disappeared, press **F12** to release capture.

**The game doesn't see the joystick** — many games read the joystick only after switching the IKBD to joystick mode. Use the numeric keypad (or a gamepad) and make sure input is captured, and that **Configuration ▸ Input ▸ Atari ports** has a joystick in the port the game reads — port 1, the dropdown with the single joystick icon, for nearly every game. Remember that in mouse mode the fire button doubles as the right mouse button — that is how the real hardware behaves.

**A game/demo shows glitched rasters or drifting colour bars** — make sure `CycleExactBus` is on (it is by default) and `CpuSyncSliceCycles` is `4`.

**The MT-32 music is too quiet (or too loud) next to the ST's own sound** — use the **Volume** slider on the [MIDI tab](#midi), or the knob in the [MT-32 toolbox](#the-mt-32-toolbox) if you would rather keep it at hand while you play. Both work live, so you can balance the module against the music as it plays.

**An MT-32 game selects MIDI music but only the YM (or nothing) plays** — check the console output at startup. With the built-in module you should see a `MT-32: Munt … ready` line naming the control and PCM ROMs; a `MIDI: MT-32 emulation disabled — …` line instead tells you exactly what is wrong (usually the ROM folder: it must contain a complete set, control + PCM). Remember the MIDI mode is applied at power-on, so reset after changing it — and that many games only probe for the module at boot.

**I saved a game to disk but the file is gone next session** — floppy writes are never written back to the image file. Save a [snapshot](#10-snapshots-save-states) instead.

**"Could not restore snapshot"** — the `.snap` file is corrupt or from an incompatible version. If the snapshot references disk images that were moved, the machine state still restores, but re-insert the disk manually before it is accessed.

**Multi-disk game asks for disk 2** — if the disks came in one ZIP, use **File ▸ Change disk from ZIP**; otherwise insert the second image and answer **No** to the reboot question.

**A PPutnik game is not recognised as a hard-disk game, or is not found at all** — the zip or folder must sit directly in the library folder (not in a sub-folder of it), keep PPutnik's short name for it (the `Path` in `PPAdaptedGames.json`, e.g. `sundog.zip`), and hold `START.TOS` or `RUNME.TOS`; move or rename it and scan again (see [Hard-disk games](#hard-disk-games-pputnik)).

**The screen has been black for a while — is it still loading?** — watch the status bar: while the floppy is being read, the drive LED is lit and the activity indicator next to it (`A: T12 S05`) keeps changing track/sector. If the LED goes off and the indicator falls back to the disk's file name, the program is no longer reading the disk.

**On macOS: “ASE is damaged and can’t be opened”, or “Apple could not verify…”** — the app has no Apple developer signature, so macOS quarantines it on download. Authorize it once as described in [Installing on macOS](#installing-on-macos), or remove the quarantine attribute with `xattr -dr com.apple.quarantine /Applications/ASE.app`.

**On Linux ASE exits saying `SDL2` (or `libSDL2.so`) was not found** — SDL2 is not bundled on Linux. Install your distribution's runtime package (`libsdl2-2.0-0`, `SDL2`, `sdl2`…), see [Installing on Linux](#installing-on-linux).

**On Linux ASE exits saying `libICE.so.6` or `libSM.so.6` could not be loaded** — those are the X session-management libraries the user interface connects to before opening its window; they belong to X11, not to ASE, and a trimmed-down system can lack them. Install `libice6` and `libsm6` (or your distribution's equivalent), see [Installing on Linux](#installing-on-linux).

**On Linux nothing responds — no keyboard, no mouse, no gamepad** — ASE needs the X11 video driver (through XWayland inside a Wayland session). The startup line `SDL … — video driver x11` tells you which one was picked; anything other than `x11` there is the cause, and it means no X server was reachable when ASE started.

**On Linux ASE dies at startup with a segmentation fault, right after printing the config file line** — versions up to 1.9 crashed there when SDL ended up on the Wayland video driver, which happens on a Wayland session whose SDL2 is `sdl2-compat` (Arch and derivatives) or when `SDL_VIDEODRIVER` is exported in the environment. Update to a newer release, where the X11 driver is pinned; on 1.9 the workaround is to launch it with `SDL_VIDEODRIVER=x11 ./ASE`.

**On macOS the file dialogs show every file type** — this is intentional: macOS refuses to enable files whose extension has no registered type (`.st`, `.msa`, `.stx`, `.snap` would show up greyed out and unselectable if filtered), so ASE disables the extension filter there. Just pick the right file.

---

*Manual for ASE 1.x — The Bit Culture.*
