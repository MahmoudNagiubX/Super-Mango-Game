<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Super Mango: run, jump and dodge your way through two pixel-art levels" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/MahmoudNagiubX/Super-Mango-Game/releases/tag/v1.0.0"><img src="https://img.shields.io/badge/download-v1.0.0-C8471B?style=flat-square" alt="download: v1.0.0" /></a>
  <img src="https://img.shields.io/badge/platform-Windows-C8471B?style=flat-square" alt="platform: Windows" />
  <img src="https://img.shields.io/badge/language-C%2B%2B14-C8471B?style=flat-square&logo=cplusplus&logoColor=white" alt="language: C++14" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#screenshots"><b>Screenshots</b></a> &nbsp;•&nbsp; <a href="#controls"><b>Controls</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#how-it-works"><b>How it works</b></a>
</p>

<p align="center">
  <img src="docs/images/level-1.webp" alt="Outdoor level with platforms, coins and enemies" width="85%" />
</p>

## Overview

Super Mango is a 2D platform game written in C++ with raylib, with no game engine behind it. Reach the star at the end of each level, collect coins and stay clear of birds, spiders and flames.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/run-dark.svg" />
    <img src="docs/animated/run-light.svg" alt="A small hero runs, jumps over a gap and a flame, and passes coins." width="100%" />
  </picture>
</p>

## Features

| Feature | What it does |
| :--- | :--- |
| **Two levels** | An outdoor level and a castle, each with its own hazards |
| **Health and lives** | Three hits before you lose a life |
| **Score** | Coins add points, and score milestones give an extra life |
| **Animated characters** | Sprite sheets for the player and every enemy |
| **Menus** | Splash, main menu, controls, pause and ending screens |

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/menu.webp" alt="Super Mango main menu" width="100%" /><br />
      <sub><b>Main menu</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/level-2.webp" alt="Castle level with platforms and hazards" width="100%" /><br />
      <sub><b>Castle level</b></sub>
    </td>
  </tr>
</table>

## Controls

| Key | Action |
| :--- | :--- |
| `A` / `D` | Move left / right |
| `Left Shift` | Sprint |
| `Space` | Jump |
| `Esc` | Pause or resume |
| `Q` | Back to the menu while paused |

You can take three hits before losing a life. Coins add to your score, and score milestones give an extra life. Reach the star to finish a level.

## Getting started

### Play on Windows

1. Download [Super-Mango-Windows-v1.0.0.zip](https://github.com/MahmoudNagiubX/Super-Mango-Game/releases/download/v1.0.0/Super-Mango-Windows-v1.0.0.zip) (Windows).
2. Extract the whole ZIP.
3. Run `SuperMango.exe`. Keep it next to its DLL files and the `resources` folder.

### Build from source

You need a C++14 compiler and **raylib 5.5**. raylib 5.0 doesn't compile this code, because one drawing function changed.

```bash
git clone https://github.com/MahmoudNagiubX/Super-Mango-Game.git
cd "Super-Mango-Game/Super Mango Game Main"
g++ -std=c++14 main.cpp Menu.cpp Player.cpp Levels.cpp Enemies.cpp Animations.cpp -o SuperMango.exe -lraylib -lopengl32 -lgdi32 -lwinmm
```

On Linux, link with `-lraylib -lGL -lm -lpthread -ldl -lrt -lX11` instead. Run the game from the folder that holds `resources/`.

## How it works

The code is split into small classes, and `main.cpp` runs the game loop.

| File | What it does |
| :--- | :--- |
| `main.cpp` | Opens the window and runs the game loop |
| `Player` | Movement, jumping, gravity, camera, health, lives and score |
| `Levels` | Two maps stored as 17 × 130 character grids, plus collisions, coins and hazards |
| `Enemies` | Birds, spiders and flames |
| `Animations` | Sprite sheets and frame timing |
| `Menu` | Splash, main menu, controls, pause and ending screens |

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B14-C8471B?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++14" />
  <img src="https://img.shields.io/badge/raylib%205.5-C8471B?style=for-the-badge" alt="raylib 5.5" />
</p>

## Limitations

- Movement is tied to the frame rate, so the game can feel different on a slow computer.
- The levels are written inside the C++ code, so changing a map means recompiling.
- There are no automated tests.

## Credits

Made with [raylib](https://www.raylib.com/). See [LICENSE.txt](Super%20Mango%20Game%20Main/LICENSE.txt) for the licence notice. Art, sounds and fonts from other people keep their own licences.

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
