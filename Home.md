# ASE — User manual

ASE emulates the Atari STF/FM, Mega ST and STE on Windows, macOS and Linux. It includes the free **EmuTOS** operating system, so you can start without finding a ROM. For better compatibility with games and demos, use a TOS image dumped from your own Atari.

Beyond running disks, ASE can improve the Atari picture, give YM sound-chip music Roland MT-32 instruments, create bootable hard disks and connect players over a network. The sections below show how to use each feature.

## Contents

- [Video tutorials](#video-tutorials)
- [Start playing](#start-playing)
- [Install ASE](#install-ase)
- [Controls and screen](#controls-and-screen)
  - [Keyboard, joystick and gamepad](#keyboard-joystick-and-gamepad)
- [Disks and game library](#disks-and-game-library)
  - [Floppy disks](#floppy-disks)
  - [Hard disks and the ASEHD driver](#hard-disks-and-the-asehd-driver)
  - [Game library](#game-library)
  - [Game menu disks](#game-menu-disks)
  - [Hard-disk games in the library](#hard-disk-games-in-the-library)
- [Settings](#settings)
  - [Improve the picture](#improve-the-picture)
  - [Roland MT-32 music and instrument mapping](#roland-mt-32-music-and-instrument-mapping)
- [Save, rewind and record](#save-rewind-and-record)
  - [Snapshots and screenshots](#snapshots-and-screenshots)
  - [Time warp](#time-warp)
  - [Input recordings](#input-recordings)
- [Play online](#play-online-preview)
- [Debugger and bitmap explorer](#debugger-and-bitmap-explorer)
  - [CPU and breakpoints](#cpu-and-breakpoints)
  - [Memory](#memory)
  - [Bitmap explorer](#bitmap-explorer)
- [Advanced options](#advanced-options)
  - [Launch options](#launch-options)
  - [Settings file](#settings-file)
  - [Measure performance](#measure-performance)
- [If something goes wrong](#if-something-goes-wrong)

## Video tutorials

- [Basic setup and game library scraping](https://youtu.be/Ozin3MMEKZE?si=V-J0uLAg_xVI2eJ2)
- [MIDI emulation and MT-32 instrument remapping](https://youtu.be/CAV1XxJ_keY?si=3bg-nYO9yRYYyj5p)
- [Atari ST picture enhancement](https://youtu.be/536zKFJO-GU?si=JeVVlcDaQtGUBoXd)

## Start playing

1. Launch ASE. On a fresh install it starts as an STE with 2 MB of RAM and EmuTOS.
2. Open a floppy image with **File ▸ Open disk image**, or drag an `.st`, `.msa`, `.stx` or `.zip` file onto the window. Choose **Yes** when asked to reboot from it.
3. Press **F12** or the middle mouse button to send your keyboard and mouse to the Atari. Press it again to get the cursor and menu back.

**Emulation ▸ Reset** restarts the Atari at any time.

If a game does not run with EmuTOS, open **Emulation ▸ Configuration ▸ Machine**, select the right model and a compatible original TOS image. ST and Mega ST use TOS 1.00–1.04 (192 KB); STE uses TOS 1.06–2.06 (256 KB). Original TOS is not included.

## Install ASE

- **Windows:** unzip the release and run `ASE.exe`.
- **Linux:** unzip the release, install your distribution's SDL2 runtime and run `./ASE`. Minimal systems may also need `libICE` and `libSM`; Wayland desktops need XWayland. Video previews in the game library need VLC, but the rest of ASE works without it.
- **macOS 11 or later:** open the `.dmg` and drag `ASE.app` to Applications. The app is not Apple signed. If macOS blocks it, open **System Settings ▸ Privacy & Security ▸ Open Anyway** (macOS 15 or later), or Control-click the app and choose **Open** (earlier versions). You may need to repeat this after an update. Library video previews use VLC if installed.

When it starts, ASE asks GitHub whether there is a newer release and tells you if there is. Switch off **Check for updates** in **Help ▸ About ASE** to stop it.

## Controls and screen

| Key | Action |
|---|---|
| **F12** or middle mouse button | Capture or release keyboard and mouse |
| **Alt+Enter** | Toggle full screen |
| **F11** | Save a snapshot of the running machine |
| **Shift+F11** | Save a PNG screenshot |
| **Ctrl+Shift+←** | Go back five seconds, if Time warp is available |
| **Ctrl+Shift+F10** | Choose a moment in the Time warp window |
| **F10** | Step one instruction when the debugger is open |

### Keyboard, joystick and gamepad

ASE maps keys by their physical position, like the Atari keyboard. A few Atari keys have less obvious equivalents:

| Your keyboard | Atari ST key |
|---|---|
| **Home** | **ClrHome** |
| **Insert** / **Delete** | **Insert** / **Delete** |
| **Numeric keypad `.`** | **Help** |
| **Right Ctrl** | **Control** |
| **AltGr** (right Alt) | **Alternate** |

The numeric keypad acts as a joystick by default: **8** up, **5** down, **4** left, **6** right and **0** fire. Change these keys with **Redefine** under **Emulation ▸ Configuration ▸ Input ▸ Joystick mapped to keys**. If a game needs the keypad as ordinary Atari keys, set the joystick port to **Gamepad only** or **Disconnected**.

Most games expect a joystick in **port 1** and a mouse in **port 0**, which are the defaults. For a two-player game, set one port to **Keys only** and the other to **Gamepad only**. You can change ports on the **Input** page without resetting the Atari. The mouse only works in port 0 and while input is captured.

ASE uses the **first connected gamepad**; its D-pad or left stick moves the joystick. On the **Input** page you can map its buttons to **Fire**, Atari keys such as **Space**, or Time warp actions. A second gamepad is not supported yet, and neither are the STE's enhanced joypad ports.

The status bar shows the disk in each drive and lights up while ASE reads it. If a game seems stuck loading, check whether the drive activity is still changing.

## Disks and game library

### Floppy disks

Drive A accepts `.st`, `.msa`, `.stx` and `.zip` images. If a ZIP contains several disks, choose one when opening it and use **File ▸ Change disk from ZIP** later; **Eject disk image / ZIP** empties the drive. When swapping disks during a game, answer **No** to the reboot question. You can connect a second drive with **File ▸ Connect drive B**.

If a game asks you to put its second disk in **drive A:**, swap the image in A: even if the disk is labelled “B”. Connect drive B: when the game expects two drives at once.

**Floppy saves are temporary:** ASE keeps writes in memory and does not change the original disk image. Save a snapshot with **F11** if you want to continue later.

### Hard disks and the ASEHD driver

Open **Emulation ▸ Configuration ▸ Storage**. ASE offers two types of hard drive:

| Option | What it does | Saves to |
|---|---|---|
| **ACSI hard disk image** | Emulates a complete Atari hard disk. It needs a driver on the image and can boot the machine. | The image file |
| **GEMDOS drive** | Shows a folder on your computer as a drive on the Atari desktop. No driver is needed, but it cannot boot the machine. | Files in that folder |

You can use both together. The GEMDOS folder takes the next drive letter after the ACSI image's partitions. Unlike floppy writes, hard disk changes are permanent, so keep a copy of an ACSI image you care about. Changing hard disk settings requires a reset.

**Create a new ACSI disk:**

1. On the **Storage** page, click **Create image**. Choose a file and a capacity. **32 MB** is a simple starting size; the dialog accepts 1 MB to 1 GB. Many TOS hard disk drivers limit one partition to 512 MB.
2. Click **Create**. ASE formats one partition and installs its **ASEHD** driver automatically. The new image is selected and ACSI is enabled.
3. Leave **Boot from the hard disk** checked, confirm the settings and let ASE reset. Drive **C:** appears on the Atari desktop. Open it to copy or run files.

ASEHD is ASE's built-in Atari hard disk driver. ASE places its loader in the image's boot sector and the driver in reserved sectors before the partition. At Atari startup it makes the partitions available as drives C:, D: and so on; you do not need to install a program inside the emulated machine. With an original TOS, use **1.04 or later**. A newly created image has an empty C: drive. A floppy in A: can still be the source of programs or files to copy across.

To copy files from your computer onto the new disk, also enable a **GEMDOS drive** pointing at the computer folder that holds them. After a reset, open that drive on the Atari desktop (usually **D:** when the image only has C:) and copy the files to **C:**. They are then stored in the ACSI image.

To use an existing image, select it in the **ACSI hard disk image** field and enable ACSI. An image prepared with another Atari driver can keep that driver. **Reinstall driver** replaces its boot sector and driver area with ASEHD while keeping its partitions and files; use it only when you intend to replace the current driver. ASE checks that there is room and asks before writing. You cannot reinstall the driver while that image is attached to the running machine.

Uncheck **Boot from the hard disk** if you want the image available but need to start from a floppy. This does not erase the image. Reset after changing or swapping an ACSI image.

### Game library

The library turns a folder of disk images into a searchable game catalogue. In **File ▸ Configure Library**, choose the folder containing your `.st`, `.msa`, `.stx` and `.zip` files, placed directly in that folder. Enter a free [ScreenScraper](https://www.screenscraper.fr) account and click **Download metadata & artwork**. ASE looks up each game and can download its description, cover, screenshots and preview video. **Download media** controls whether artwork and video are fetched; VLC is optional for playing previews (on Windows, set its folder under **Game preview videos** if ASE does not find it). The password is only obfuscated in ASE's settings, so do not reuse a sensitive password.

Open **File ▸ Library** to search, inspect a game's details and launch it. Click a cover or select it with the arrow keys and press **Enter**. Press **Space** for details. You can add more disk images later and scan again: already catalogued games are skipped, and progress is kept if you cancel or reach ScreenScraper's daily limit. The library folder holds `Library.json`, downloaded media and a `Scraper YYYYMMDD.log` file for scan problems.

### Game menu disks

Many Atari ST menu disks from groups such as **Pompey Pirates**, **D-Bug** and **Automation** contain several games. ASE recognises the group and menu number from the disk image's **file name**, then checks its included `GameMenus.json` catalogue for the titles on that menu. During the scan, it asks ScreenScraper for **each title separately**. Titles found there get their own library entries, covers and descriptions, although they all launch the **same disk image**; choose the game from its menu after it boots. If ScreenScraper has no match for a title, check the scan log.

To make this work, name the image with a group prefix followed by the menu number. For example, `PP061.st`, `Pompey Pirates 061.st` and `Pompey Pirates Menu 061.st` all identify Pompey Pirates menu 061. `DB061.st` or `D-Bug Menu 061.st` identify D-Bug menu 061. Keep leading zeros exactly as the menu is numbered.

| Group | Short prefix | Other recognised prefixes |
|---|---|---|
| Automation | `AU` | `AUTO` |
| Cynix | `CY` | — |
| D-Bug | `DB` | `DBUG` |
| Electric Mouse | `EM` | `EMOUSE` |
| Flame of Finland | `FF` | `FOF` |
| Fuzion | `FZ` | — |
| Medway Boys | `MB` | `TMB`, `MEDWAY` |
| Pompey Pirates | `PP` | `POMPEY` |
| Pompey Pirates: Krappy Compacts | `PK` | `PPK`, `PPKC`, `KC`, `KRAPPY` |
| Sewer Doc Disk | `SD` | `SEWERDOC`, `SDD` |
| Spaced Out | `SO` | `SPACED`, `PSOU` |
| SuperGAU | `GG` | `SG`, `SGAU` |
| Superior | `SU` | — |
| T. E. R. Doc Disk | `TE` | `TERDOC`, `TERDD` |
| Vectronix | `VE` | `VECT` |

You may use a group's full name instead of its short prefix, optionally followed by **Menu**. Do not put **Menu** after a short prefix: use `AU061.st` or `Automation Menu 061.st`. For Krappy Compacts use **PK** or one of its alternative prefixes: the full name Pompey Pirates is reserved for the ordinary `PP` series.

- Case, spaces, dots, hyphens and underscores do not matter: `AU061.st`, `au 061.st` and `A.U.-061.st` match.
- Extra notes belong in **parentheses**, which ASE ignores: `PP061 (v2).st` matches; `PP061 Rev A.st` does not. The word **Disk** may appear outside parentheses.
- A multi-disk menu may use a trailing letter, such as `AU100A.st` and `AU100B.st`, or labels such as `Automation 100 (Part A).st` and `Automation 100 (Disk 1 of 2).st`.
- The name must identify a menu **present in `GameMenus.json`**. Ordinary single-game images need no group code; ASE looks them up by title.

### Hard-disk games in the library

The library also supports **PPutnik hard disk adaptations** as ZIP files or folders placed directly in the library folder. Keep their original short names (for example, `sundog.zip`), as listed in `PPAdaptedGames.json`, and make sure they contain `START.TOS` or `RUNME.TOS`. Scan the library, then launch them like other games. ASE creates a temporary hard disk for each game automatically; you need not create an ACSI image yourself.

With EmuTOS, open drive C: and run `START.TOS` or `RUNME.TOS` yourself if the game stops at the desktop. An original TOS 1.04 or later can start it automatically. The game's own saves are on its **temporary** disk and disappear when that session ends: use **F11** to save an ASE snapshot, which includes that disk.

## Settings

Open **Emulation ▸ Configuration**:

| Page | What you can change |
|---|---|
| **Machine** | Atari model, RAM and TOS image |
| **Video** | Colour or monochrome monitor, CRT effects, borders |
| **Picture** | Scaling, video signal and picture filters |
| **Input** | Mouse speed, joystick ports and gamepad buttons |
| **Storage** | ACSI image and GEMDOS folder |
| **Folders** | Where screenshots and snapshots are saved |
| **MIDI** | MIDI devices or the built-in Roland MT-32 |

Machine, monitor, storage and MIDI mode changes may require a reset; ASE will ask when needed. If the display is slow or you prefer a plain picture, select **Effects off** on the Video page.

The **Video** page can also switch to an **SM124 monochrome monitor**. This restarts the Atari in its 640×400 high-resolution mode for GEM applications and other software that needs it; most colour games expect the normal colour monitor.

**Show borders**, also on the Video page, shows the border around the 320×200 picture, where many demos draw. Turn it off to see only the picture; screenshots follow the same setting.

### Improve the picture

The **Picture** page has four ready-made looks. **Atari monitor** keeps the original RGB picture with CRT effects; **Home TV** recreates a softer composite television; **Pixel perfect** shows crisp pixels without effects; **Enhanced** combines ASE's colour and edge improvements. Start with **Enhanced** to see what the extra processing can do, then adjust individual options to suit the game.

- **Video signal** is what the Atari is plugged into: **RGB monitor** (sharpest), **Composite television** (softer, with colour fringes on fine patterns) or **RF (aerial television)** (softer still).
- **Colorize dithering** turns two-colour patterns into the intermediate colours they suggest. It can also turn stepped, dithered shading into a smooth gradient, while leaving text and outlines alone.
- **Edge smoothing** redraws curves and diagonals at twice the resolution. Choose **SuperEagle** or **xBR**; xBR usually handles curved shapes better.
- **Anti-aliasing** smooths remaining jagged edges in lines and polygons, useful in 3D games. **FXAA** is quicker; **SMAA** tends to preserve more detail.
- **Scaling** controls how the finished image fits the window: **Smooth**, **Sharp** or **Integer** for whole-pixel scaling. **Persistence** blends consecutive frames to reduce flicker in pictures that alternate colours.

These options can be combined. Colourizing dithering and edge smoothing work with **RGB monitor**; ASE bypasses them with **Composite television** or **RF**, which already blend the picture. The **Enhanced** preset uses RGB, colorization, xBR, SMAA and sharp scaling. It needs a capable GPU; if play becomes slow, turn off colorization first. The **Video** page separately controls the monitor type and CRT effects such as scanlines, curvature and glow. **Shift+F11** saves the unprocessed Atari picture, so a screenshot will not include these display improvements.

### Roland MT-32 music and instrument mapping

On the **MIDI** page, choose **Built-in Roland MT-32 emulation** and point **MT32 ROMS** to a folder containing both the control and PCM ROM images. These copyrighted ROMs are not included. Let ASE reset, then select MT-32 music in a game that supports it. You can instead choose **System managed MIDI** and pick devices on your computer under **MIDI IN** and **MIDI OUT** to connect them to the Atari's MIDI ports.

ASE can also give MT-32 instruments to games that only use the Atari's **YM2149** sound chip:

1. With the built-in MT-32 running, open **Emulation ▸ MT32 Toolbox** while the game's music plays.
2. The **YM #1**, **YM #2** and **YM #3** lists are the chip's three voices. Pick an instrument for any voice you want to redirect. **Not mapped** leaves that voice on the original chip, so you can mix both sounds. Changes take effect while the music plays.
3. Optionally turn on **Map to drums (experimental)** in the **Noise** row to send percussion to the MT-32 rhythm section. Use the toolbox's volume control to balance it with the Atari sound.
4. If you launched the game from the **library**, press the toolbox's save button to remember the mapping for that game. ASE restores it next time you launch that title. Saving with all voices set to **Not mapped** and drums off removes its profile.

ASE recognises sampled sound and leaves it on the YM chip, and it can turn fast YM arpeggios into sustained MT-32 chords. The result depends on the game's music, so try different instruments while listening. The toolbox is available only when the built-in MT-32 is running.

## Save, rewind and record

### Snapshots and screenshots

A **snapshot** saves the running Atari: its memory, ROM, hardware state, current game and inserted disk paths. Press **F11** or choose **File ▸ Save snapshot** to create a timestamped `.snap` file. Use **File ▸ Restore snapshot** to return to that exact moment, even after closing ASE. You can change the snapshot folder under **Configuration ▸ Folders**.

Keep the original floppy image files in place: snapshots refer to them by path. This is the practical way to keep floppy game saves, because ASE does not write them back to the `.st`, `.msa` or `.stx` files. Your own ACSI image is also stored separately and is written to directly; a snapshot does not make a backup of it. A library hard disk game is different: its temporary disk is included in the snapshot.

Press **Shift+F11** for a PNG screenshot. It captures the Atari's picture, without CRT effects or Picture page enhancements.

### Time warp

While you play, Time warp can keep a moment of the machine roughly once a second for the last minute. Press **Ctrl+Shift+←** to go back five seconds and carry on; press it again to go farther back. Or open **Emulation ▸ Time warp** (**Ctrl+Shift+F10**), choose a thumbnail with the mouse or **← →**, and press **Continue from here**. **Esc** leaves the game at its current moment. You can map a gamepad button to **Back 5 s**, **Back 10 s** or **Time warp** on the Input page.

Going back discards everything that happened after the chosen moment, including later floppy changes. Time warp cannot safely undo writes to a hard disk, so it is unavailable with ACSI or GEMDOS attached, with a library hard disk game, during input recording or during online play. It starts switched off on Raspberry Pi; its window has the **Time warp on/off** switch.

### Input recordings

Choose **Emulation ▸ Record input** to save a `.asrec` replay of your actions, then choose **Stop recording**. **Play back recording** reconstructs the starting machine and repeats the keyboard, mouse and joystick input. ASE checks whether the replay stays in sync. This feature was developed to test network play and is available to replay a session. It cannot record while your own ACSI image or GEMDOS folder is attached, because their contents can change outside the recording.

## Play online (preview)

ASE offers three ways to play with someone on another computer. Open **Online ▸ Online play** and choose **Host a game** or **Join a game**; **Your name** is what the other players see. The host picks a mode and presses **Start hosting**; each guest asks to join, and the host accepts them with **Let in**. The window shows the connected players and lets you leave or stop hosting.

Choose the mode that matches the game:

- **Together:** everyone plays on copies of the **host's Atari**. The host loads a game, accepts the others and presses **Play together**. Its model, TOS, game and disks are shared automatically. Each person can choose their own joystick port on the Input page; agree which player uses which port. Disk changes appear for everyone, while the host controls resets. The computers wait for one another when needed, so more network delay can make controls feel slower. This mode needs the **same ASE version** on every computer. The host must disconnect their own ACSI image and GEMDOS folder first; library hard disk games are supported.
- **MIDI cable:** each player loads their own copy of a MIDI network game, such as **MIDI Maze**. ASE links the virtual MIDI ports in a ring, as if the Ataris were connected by cables. Your usual MIDI device or built-in MT-32 is temporarily disconnected from those ports during the session.
- **Null-modem cable:** two players each load their own copy of a game with a serial link, such as **Stunt Car Racer**. ASE connects their virtual serial ports. Select the serial or null-modem option inside the game on both computers.

**On the same local network,** guests choose **On your network** and select the host from the list. No router setup is normally needed. The host's address can also be entered manually.

**Over the Internet,** the host chooses **Together, far away**, or **Create link** for either cable mode, then sends the invitation link to the guest. The guest chooses **Over the Internet**, pastes the link and presses **Join**; the host accepts the request. Each link works once and expires after ten minutes, so create a new one for another guest. If the website is unavailable, share the longer manual code shown in the window. If ASE asks for an **answer code**, the guest sends it back to the host, who pastes it into the host window.

The first time a guest joins over the Internet, ASE asks **Open invitation links in ASE?** With a yes, clicking an invitation link opens ASE with it filled in; you still press **Join**. The same question lets you take it out again.

Online play uses the network only while you host or join. Players connect directly and can see each other's IP addresses; game traffic is encrypted. Creating an Internet link contacts public STUN servers, asks your router to open a port when possible and stores a short-lived encrypted invitation on thebitculture.com. Some networks need UDP port **19850** forwarded on the host's router, or a shared VPN. On Windows, allow ASE through the firewall on private networks when asked. An Internet MIDI or serial cable may be slower than a local connection, depending on the game and network.

## Debugger and bitmap explorer

Choose **Emulation ▸ Debug** to pause the Atari and open three tabs. Press **Continue** to return to the game.

### CPU and breakpoints

The **CPU** tab shows the current instruction and the Motorola 68000 registers. **Step (F10)** runs one instruction at a time. Enter a hexadecimal address in the box and press **Go** to inspect code elsewhere; **Back to PC** returns to the instruction about to run. You can edit a register by entering a new value and pressing Enter.

To stop when the Atari reaches a particular instruction, select its line and click **Breakpoint**. Press **Run until breakpoint** to resume. ASE reopens the debugger when execution reaches that address, before running the instruction. Click **Breakpoint** again on that line to remove it, or **Clear breakpoints** to remove all of them. Right-clicking a line also offers **Run to this line** and **Set PC to this line**.

**Save listing** writes the disassembly to a text file that a 68000 assembler can re-assemble: an address range, or the code around the PC, optionally with the registers and a hex dump.

### Memory

The **Memory** tab shows Atari memory in hexadecimal and as characters. Enter an address and press **Go** to jump there. Click a byte and type to edit **RAM**; **Tab** switches between hex and text entry. ROM and hardware registers are read-only in this view. **Save snapshot** on this tab lets you choose a file name for the paused state, useful when investigating a problem.

### Bitmap explorer

The **Bitmap explorer** reads RAM as Atari graphics using the machine's current palette. It helps you find sprites, tiles and screen images without modifying the game.

1. Click **Screen base** to jump to the picture currently shown by the Atari. Alternatively, select a byte on the Memory tab and click **From memory cursor**.
2. Set **Bytes width** to the number of bytes per bitplane in each line and **Bitplanes** to the colour depth: 1, 2, 3 or 4 bitplanes give 2, 4, 8 or 16 colours. A 16-pixel-wide, 16-colour sprite uses **2 bytes width** and **4 bitplanes**.
3. Change **Start address** or use the mouse wheel over the image to search nearby memory. **Shift+wheel** moves eight lines; **Ctrl+wheel** moves one byte to align a graphic. Increase **Zoom** to inspect individual pixels.
4. Switch **Wrap** from **Single strip** to **Columns** to see a run of sprites as a sheet. Click **Export PNG** to save the image at its original pixel size.

## Advanced options

### Launch options

Start ASE from a terminal to pass options; `ASE --help` lists them all. On macOS the program is `/Applications/ASE.app/Contents/MacOS/ASE`. ASE prints its messages in that terminal; on Windows, add `--console` to get a message window when you start it from a shortcut.

| Option | What it does |
|---|---|
| `--floppy=<file>` | Start with a disk in drive A |
| `--snapshot=<file>` | Start from a saved snapshot |
| `--fullscreen` | Start in full screen |
| `--altconfig=<file>` | Use another settings file, for example one per machine setup |
| `--maxspeed=true` | Run as fast as your computer allows |
| `--profile` | Print performance figures (see below) |

### Settings file

ASE keeps its settings in `config.json`, in the same folder as the default Snapshots and Screenshots folders:

- **Windows:** `%APPDATA%\ASE`
- **macOS:** `~/Library/Application Support/ASE`
- **Linux:** `~/.config/ASE`

To go back to the default settings, close ASE and delete `config.json`. Window positions are kept apart, in `windows.json`. Two useful settings have no control in the window; edit them with ASE closed:

| Setting | Default | What it does |
|---|---|---|
| `CpuSyncSliceCycles` | `4` | `16` or `64` make emulation lighter on slow computers. Timing becomes less precise, so go back to `4` if a game or demo misbehaves. |
| `TimeWarpSeconds` | `60` | How many seconds back Time warp can go. `0` turns it off. |

### Measure performance

If a game stutters or the sound crackles, start ASE with `--profile`. Once a second it prints a line like this:

```
[Profile] 50 frames | work 6.16/20.0 ms (31%, max 6.88) | cpu 4.55 video 1.46 input 0.12 publish 0.00 other 0.03 | idle 13.79 | late 0 | GL 0.09 ms (tex 0.11 on 50/143), 143.4 fps
```

- **work** is the time your computer needs to emulate one frame. The Atari draws 50 frames a second, so it must stay below **20 ms**. **late** counts the frames that missed it.
- **cpu** is the Atari itself; **video** is drawing its picture. They show where the time goes.
- The **fps** at the end is how often your graphics card shows a new picture.

| What you see | What to do |
|---|---|
| **late** above 0, most of **work** in **cpu** | Your computer cannot keep up. Set `CpuSyncSliceCycles` to `16`, and disconnect the GEMDOS drive if you do not need it: it slows emulation down. |
| **late** at 0, but **fps** below 50 | The graphics card cannot keep up with the picture effects. Choose **Effects off** or the **Pixel perfect** look. Colorize dithering and edge smoothing are the heaviest. |
| Both fine, but movement still judders | Normal on a 60 Hz screen: it cannot show 50 frames a second evenly. |

`--profile=N` prints one line every N frames instead.

## If something goes wrong

| Problem | Try this |
|---|---|
| A game crashes or shows a black screen | Use an original TOS that matches the selected Atari model. Check that the ROM file still exists. |
| Keyboard, mouse or menu seems missing | Press **F12** to change input capture. |
| Joystick does not respond | Capture input and check **Configuration ▸ Input**. Most games use port 1. |
| A saved floppy file disappeared | Floppy writes are temporary; restore a snapshot instead. |
| A multi-disk game asks for another disk | Change the disk in drive A and answer **No** to reboot. |
| A menu disk is not split into its games in the library | Check its group prefix and exact menu number, including leading zeros; keep extra notes in parentheses, then scan again. |
| A hard disk game opens at the desktop | Open C: and run `START.TOS` or `RUNME.TOS`, or use original TOS 1.04 or later. |
| Games stutter or the sound crackles | See [Measure performance](#measure-performance). |
| Settings got into a bad state | Close ASE and delete `config.json` (see [Settings file](#settings-file)). |
| Linux reports a missing SDL2, `libICE` or `libSM` library | Install the matching runtime package from your distribution. |
| macOS blocks the app | Authorize it under **Privacy & Security** or Control-click it and choose **Open**. |

More technical information is available in the repository's Markdown files.

ASE is free software under the GNU General Public License v3. [Source code and releases](https://github.com/thebitculture/ase) · [The Bit Culture on YouTube](https://youtube.com/@thebitculture)
