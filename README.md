<p align="center"><img src="logo.png" width="640" alt="Claw: ReClawed"></p>

<h1 align="center">Claw: ReClawed</h1>

<p align="center">
<b>Captain Claw (1997) rebuilt as a native game, with online co-op, versus and a level editor.</b><br>
Windows · Linux · Retro handhelds
</p>

<p align="center"><a href="SCREENSHOTS.md">All screenshots</a> · <a href="#what-you-need">What you need</a> · <a href="#how-to-install">How to install</a> · <a href="#controls">Controls</a> · <a href="#playing-online">Playing online</a> · <a href="Level-Editor-Manual-EN.pdf">Level editor manual</a></p>

## Download v1.2.1

| System | Download |
|---|---|
| Windows 10 and 11, 64-bit | [claw-reclawed-v1.2.1-windows.zip](https://github.com/Axel-NL94/Claw-Reclawed/releases/download/v1.2.1/claw-reclawed-v1.2.1-windows.zip) |
| Linux, 64-bit PC | [claw-reclawed-v1.2.1-linux.zip](https://github.com/Axel-NL94/Claw-Reclawed/releases/download/v1.2.1/claw-reclawed-v1.2.1-linux.zip) |
| Handhelds with PortMaster, such as Anbernic | [claw-reclawed-v1.2.1-handheld.zip](https://github.com/Axel-NL94/Claw-Reclawed/releases/download/v1.2.1/claw-reclawed-v1.2.1-handheld.zip) |

You need your own copy of the original game. The game files are not included.

Captain Claw is back. ReClawed is a new engine, written in C with SDL2, that plays the original game from your own copy of the game files. Its behaviour was rebuilt by measuring the original game, so it should feel the way you remember it. On top of that comes a lot the original never had: play the adventure online with up to 16 pirates, race your friends, or build a level together.

## The whole adventure

- All **14 levels**, from La Roca to the Temple
- All **8 bosses**: Le Rauxe, Katherine, Wolvington, Gabriel, Marrow, Aquatis, Red Tail and Omar
- Sword, pistol, magic and dynamite, plus the power-ups, treasure, secrets and Booty screens
- Save points, saved games and three player profiles

| | | |
|---|---|---|
| ![Level 1](screenshots/levels/level01-2.png) | ![Level 2](screenshots/levels/level02-2.png) | ![Level 5](screenshots/levels/level05-2.png) |
| ![Level 8](screenshots/levels/level08-1.png) | ![Level 11](screenshots/levels/level11-1.png) | ![Level 14](screenshots/levels/level14-1.png) |
| ![Gabriel](screenshots/bosses/boss-gabriel-1.png) | ![Aquatis](screenshots/bosses/boss-aquatis-1.png) | ![Red Tail](screenshots/bosses/boss-redtail-1.png) |

## Online co-op for 2 to 16 players

- Play the original levels or custom levels together, one after another in a playlist
- Everyone has their own camera, lives, name and outfit colours
- **Lift and throw** your teammates, or keep an enemy in the air together
- Join a game that is already running
- Public rooms, rooms with a password, or a room code for your friends
- A server list with search, filters, sorting and ping
- Chat in the waiting room and during the game
- Missing a custom level? It is downloaded from the host automatically

<p align="center"><img src="gifs/throw-a-friend.gif" width="560" alt="One player lifts a teammate and throws him away"><br><i>Yes, you can pick up your friends. And throw them.</i></p>

![Eight players, each with their own colours](screenshots/multiplayer/coop-8-players-1.png)

<p align="center"><img src="gifs/three-players-jumping.gif" width="49%" alt="Three players jumping one after another"> <img src="gifs/juggle-an-enemy.gif" width="49%" alt="Two players keep an enemy in the air"></p>

![The server browser](screenshots/menus-and-editor/server-browser-2.png)

## Versus

- **Race**: everyone starts at the same time and the first to finish wins. You see the others as ghosts in their own colours.
- **Score**: collect the most points. Once someone finishes, the score of everybody still playing starts to drain. The host chooses after how many seconds that begins, or switches it off.
- **Curse scrolls**: grab one to hit all your opponents, for example by emptying their pistol or halving their health. The host can switch them off.

## Make Claw your own

Give the coat, trim, boots, trousers, gold, fur and eyes their own colours. The other players see them online too.

<p align="center"><img src="gifs/change-colours.gif" width="640" alt="Changing the colours of Claw's coat and fur"></p>

## Level editor

- Build with the tiles, enemies, bosses, treasure and moving platforms of the original game, and mix parts of different levels
- Ready-made styles that draw complete platforms and walls for you
- Press TEST and play your level right away
- **Build together online** with 2 to 16 players, even while one of you is playing the level
- Works with mouse, keyboard and controller
- Saves levels as `.claw` files with all ReClawed features, or as regular `.WWD` levels in a mode that is compatible with the original game
- Everything is explained step by step in the [level editor manual](Level-Editor-Manual-EN.pdf) (PDF)

<p align="center"><img src="screenshots/menus-and-editor/level-editor-4.png" width="49%" alt="Placing enemies and treasure"> <img src="screenshots/menus-and-editor/level-editor-5.png" width="49%" alt="Playing the same level"></p>

## Custom levels

- Play existing custom levels for Captain Claw (`.WWD`) and levels made in the ReClawed editor (`.claw`), alone or online

<sub>CrazyHook levels are not 100% compatible yet.</sub>

## And more

- Xbox controller support, and controls you can change yourself
- Fullscreen or windowed, up to the full resolution of your screen
- Stretch the picture, keep the original 4:3 shape, or play pixel perfect
- **Speedrun mode** with a timer and your best time per level
- **EXP mode**, just for fun: earn experience up to level 1000

## What you need

- **Your own copy of Captain Claw.** ReClawed does not include the original game files. It has been tested most with version 1.4.5.4. Other editions should work too, but have been tested less.
- A PC or a retro handheld that meets the requirements below
- An internet connection for online play. All versions can play together. All players need the same original version of the levels you play. If a level is different, the game tells you which one.

## Minimum requirements

| | PC | Retro handheld |
|---|---|---|
| **System** | Windows 10 or 11 (64-bit), or 64-bit Linux with SDL2 (glibc 2.17 or newer) | 64-bit Linux firmware with [PortMaster](https://portmaster.games) |
| **Processor** | Any 64-bit Intel or AMD processor | 64-bit ARM (aarch64) |
| **Memory** | 1 GB free | 1 GB |
| **Screen** | 640 × 480 | 640 × 480 recommended |
| **Storage** | 300 MB free | 300 MB free |
| **Controls** | Keyboard or controller | D-pad and buttons |

**Handheld systems:** Knulli, muOS, ROCKNIX and ArkOS, with PortMaster installed. ReClawed has been tested on Knulli. The other systems should work too, but have not been tested yet.

Handhelds with a 32-bit system, such as the Miyoo Mini, are not supported. Neither are Android, macOS and iOS.

## How to install

ReClawed needs the original game files from your own Captain Claw. You can use **either one** of these:

- **Option A:** the `Assets` folder, with `CLAW`, `GAME`, `STATES` and `LEVEL1` to `LEVEL14` in it
- **Option B:** the original `CLAW.REZ` file. No unpacking needed.

Look in the folder where Captain Claw is installed to see which one you have. If your `CLAW.REZ` is smaller than 1 KB it is empty, so use the `Assets` folder from that copy. If you have both, ReClawed uses `Assets`.

Is there a `Sounds` folder next to your `CLAW.REZ`? Copy that folder too, or you will only hear music.

**Windows**

1. Unpack the ReClawed zip.
2. Copy the `Assets` folder or `CLAW.REZ` next to `claw-game.exe`.
3. Start `claw-game.exe`.

```
Option A                     Option B

ReClawed                     ReClawed
├── claw-game.exe            ├── claw-game.exe
└── Assets                   └── CLAW.REZ
    ├── CLAW
    ├── GAME
    ├── STATES
    └── LEVEL1 ... LEVEL14
```

**Retro handhelds (PortMaster)**

1. Copy the contents of the `ports` folder from the zip to the `ports` folder of your handheld, usually on the SD card (`roms/ports` on most systems).
2. Put the `Assets` folder or `CLAW.REZ` in `ports/clawreclawed`.
3. Refresh the game list and start ClawReClawed under Ports.

**Linux**

1. Install SDL2 if you do not have it yet, for example with `sudo apt install libsdl2-2.0-0` on Debian, Ubuntu and Mint.
2. Unpack the ReClawed zip.
3. Copy the `Assets` folder or `CLAW.REZ` next to `claw-game`.
4. Double click `claw-game`. If your file manager does not start programs, open a terminal in the folder and type `./claw-game`.

**Custom levels:** put the `.WWD` and `.claw` files in a folder named `Custom`, next to the game files.

## Updating and your saved games

Your progress, settings and save points are in the `ClawSave` folder, next to the game. To update, unpack the new version over the old one and keep your `ClawSave`, `Custom` and `Assets` folders (or `CLAW.REZ`).

If Windows does not allow the game to write in its own folder, the saves are in `%APPDATA%\ClawReClawed` instead. On Linux that is `~/.local/share/ClawReClawed`.

## Controls

| Action | Keyboard | Xbox controller |
|---|---|---|
| Move, climb, duck | Arrow keys or W A S D | D-pad or left stick |
| Jump | Space | A |
| Attack | Ctrl or X | X |
| Fire the selected weapon | Alt | B |
| Pistol, magic, dynamite | 1, 2, 3 | |
| Choose a weapon | Shift | LB and RB |
| Lift and throw | Z | Y |
| Throw what you carry | F or Shift | Y |
| Chat (online) | T | |
| Pause | P | |
| Menu | Esc | Start |

You can change the controls under **Options → Controls**. Handhelds use the same buttons as the Xbox controller. In the menus, Back (Select) turns mouse control with the stick on and off.

## Playing online

You do not need an account and there is nothing to set up. See [Privacy](PRIVACY.md) for what is shared when you play online.

**Host a game**

1. Choose **Multiplayer → HOST GAME**.
2. Choose the number of players, the levels and the mode, then **CREATE ROOM**. You can set a password, or leave it empty for an open room.
3. Share the room code from the top of the waiting room with your friends.
4. Choose **START NOW** when everybody is there. In co-op, others can still join later.

**Join a game**

- **JOIN FROM LIST** shows the rooms you can join.
- **JOIN WITH CODE** takes you straight to a friend's room.

All versions can play together. The version is shown at the bottom left of the main menu. Custom levels are sent to players who do not have them, up to 16 MB per level and 64 MB per room.

## Help and bug reports

- **Windows warns about an unknown app:** ReClawed is not digitally signed, so Windows may show this the first time. Only continue if you downloaded the game from this page.
- **The game cannot find its files:** check that `Assets` or `CLAW.REZ` is in the right place, as shown under [How to install](#how-to-install).
- **Something goes wrong on a handheld:** look at `log.txt` in `ports/clawreclawed`.
- **Found a bug?** [Open an issue](https://github.com/Axel-NL94/Claw-Reclawed/issues) and tell us your system, the level and what happened. A screenshot helps. Did the game crash? Please attach the newest file from the `CrashLogs` folder. Please do not attach original game files.

## Good to know

**Terms of use:** ReClawed is free to download and play. Please do not sell it or upload changed versions. Sharing the unchanged download is fine. Parts made by others have their own licences, which are included in the download.

Thanks to the makers of CrazyHook, whose work inspired so many custom levels. Support for CrazyHook levels in ReClawed is our own work, and they are not involved in this project.

ReClawed is a hobby project by AxelNL, made out of love for this wonderful platformer. It was developed with the assistance of AI. It is not affiliated with or endorsed by Monolith Productions or the current rights holders. Captain Claw is copyright © 1997 Monolith Productions, Inc. Its characters, artwork and sounds belong to their respective owners. The screenshots show the original artwork running in ReClawed.

A big thank you to Monolith Productions for creating Captain Claw.

ReClawed uses [SDL2](https://www.libsdl.org), [Lua](https://www.lua.org), [Epic Online Services](https://dev.epicgames.com), [Monocypher](https://monocypher.org), [TinySoundFont](https://github.com/schellingb/TinySoundFont) and the TimGM6mb sound font by Tim Brechbill.
