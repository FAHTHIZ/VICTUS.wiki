# Getting Started

There are no prebuilt downloads yet, so you build from source. CMake fetches every dependency from
pinned, hash-verified archives.

```bash
git clone https://github.com/FAHTHIZ/gamut.git && cd gamut
tools/setup/install_deps.sh          # Linux or macOS toolchain (Windows: Visual Studio 2022)
python3 tools/setup/check_env.py     # tells you what is missing
cmake --preset release && cmake --build --preset release
```

The first build takes 20 to 40 minutes on a desktop and about an hour and a half on a 2-core
machine. [Building](https://github.com/FAHTHIZ/gamut/blob/main/docs/BUILDING.md) explains where the time goes and why later builds are short.

## Your first project

```bash
B=build/release/bin
$B/gamut new MyGame --template nocode3d
$B/gamut_editor MyGame                    # open it in Gamut Studio
$B/gamut run MyGame                       # or just play it
$B/gamut export MyGame --out MyGame-export && ./MyGame-export/MyGame
```

In Studio, choose New Project, pick No-Code Platformer and press Play (Ctrl+P or Alt+P). Stop,
select the Player and change Platformer Movement in the Inspector. Make the jump absurdly high; it
is tradition. File > Export Game writes a standalone build you can send to a friend.

## Templates

`gamut templates` lists them all. The ones most people start with:

| Template | Flag | What you get |
|---|---|---|
| No-Code Platformer | `nocode` | A side-scroller made only from Behaviours |
| No-Code 3D Adventure | `nocode3d` | A third-person obstacle course over lava |
| Hybrid 2.5D | `hybrid` | Pixel-art sprites on lit 3D islands |
| First-Person Explorer | `firstperson` | WASD, mouse look, coins and a goal |
| Empty 3D / Empty 2D | `empty` / `empty2d` | A camera, a light and a blank page |

When something goes wrong, the troubleshooting section of
[Getting started](https://github.com/FAHTHIZ/gamut/blob/main/docs/GETTING_STARTED.md) is the first place to look, and
`python3 tools/setup/check_env.py` is the second.
