<div align="center">

<img src="docs/images/banner.webp" alt="Super Mango: run, jump and dodge your way through two pixel-art levels" width="100%" />

**A 2D platform game written in C++ with raylib, with no game engine behind it.**

<img src="https://img.shields.io/badge/C%2B%2B14-C8471B?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++14" />
<img src="https://img.shields.io/badge/raylib-C8471B?style=for-the-badge" alt="raylib" />
<img src="https://img.shields.io/badge/Windows-C8471B?style=for-the-badge" alt="Windows" />

[Play it](#play-it) · [Screens](#screens) · [Controls](#controls) · [How it works](#how-it-works) · [Build it](#build-it)

</div>

## Play it

1. Download [Super-Mango-Windows-v1.0.0.zip](https://github.com/MahmoudNagiubX/Super-Mango-Game/releases/download/v1.0.0/Super-Mango-Windows-v1.0.0.zip) (Windows).
2. Extract the whole ZIP.
3. Run `SuperMango.exe`. Keep it next to its DLL files and the `resources` folder.

## Screens

| Level 1 | Level 2 |
|---|---|
| <img src="docs/images/level-1.webp" alt="Outdoor level with platforms, coins and enemies" /> | <img src="docs/images/level-2.webp" alt="Castle level with platforms and hazards" /> |

<img src="docs/images/menu.webp" alt="Super Mango main menu" width="50%" />

## Controls

| Key | Action |
|---|---|
| `A` / `D` | Move left / right |
| `Left Shift` | Sprint |
| `Space` | Jump |
| `Esc` | Pause or resume |
| `Q` | Back to the menu while paused |

You can take three hits before losing a life. Coins add to your score, and score milestones give an extra life. Reach the star to finish a level.

## How it works

| File | What it does |
|---|---|
| `main.cpp` | Opens the window and runs the game loop |
| `Player` | Movement, jumping, gravity, camera, health, lives and score |
| `Levels` | Two maps stored as 17 × 130 character grids, plus collisions, coins and hazards |
| `Enemies` | Birds, spiders and flames |
| `Animations` | Sprite sheets and frame timing |
| `Menu` | Splash, main menu, controls, pause and ending screens |

## Build it

You need a C++14 compiler and **raylib 5.5**. raylib 5.0 doesn't compile this code, because one drawing function changed.

```bash
git clone https://github.com/MahmoudNagiubX/Super-Mango-Game.git
cd "Super-Mango-Game/Super Mango Game Main"
g++ -std=c++14 main.cpp Menu.cpp Player.cpp Levels.cpp Enemies.cpp Animations.cpp -o SuperMango.exe -lraylib -lopengl32 -lgdi32 -lwinmm
```

On Linux, link with `-lraylib -lGL -lm -lpthread -ldl -lrt -lX11` instead. Run the game from the folder that holds `resources/`.

## Limitations

- Movement is tied to the frame rate, so the game can feel different on a slow computer.
- The levels are written inside the C++ code, so changing a map means recompiling.
- There are no automated tests.

## Credits

Made with [raylib](https://www.raylib.com/). See [LICENSE.txt](Super%20Mango%20Game%20Main/LICENSE.txt) for the licence notice. Art, sounds and fonts from other people keep their own licences.

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
