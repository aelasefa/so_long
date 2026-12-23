# so_long

A 2D tile-based game written in C for the 42 / 1337 curriculum. Navigate a map, collect every coin, avoid moving enemies, and reach the exit.

![Actual so_long gameplay showing the player, coins and enemies](docs/gameplay.png)

*Actual gameplay on Linux, captured from the bundled map with its final newline removed and local texture paths adjusted in an isolated build.*

## Features

- MiniLibX window and XPM sprites.
- Keyboard movement, wall collisions, collectible coins and exit logic.
- Animated coins, moving enemies and a move counter.
- Rectangular map validation with closed walls, one player, one exit and at least one collectible.
- Flood-fill reachability checks before entering the game.

## Build and run (Linux)

Requirements: C compiler, GNU Make, X11 and MiniLibX for Linux, with the MiniLibX header and library available to the compiler.

The current source expects a machine-specific absolute texture directory in `map_to_image.c`; a fresh checkout on another machine needs that prefix replaced with a relative path. To reproduce the screenshot in a disposable checkout, run the following from the repository root after installing MiniLibX:

```sh
python3 - <<'PY'
from pathlib import Path
p = Path("map_to_image.c")
p.write_text(p.read_text().replace("/home/ayelasef/Desktop/so_long/textures/", "textures/"))
Path("docs/demo.ber").write_bytes(Path("maps/map.ber").read_bytes().rstrip(b"\n"))
PY
make -C ft_printf FLAGS="-Wall -Wextra -Werror -Wno-error=type-limits"
make
./so_long docs/demo.ber
```

On GCC, the unsigned comparison in `ft_printf/print_unsigned.c` triggers a type-limits warning with `-Werror`; the first make command above builds that dependency with a targeted warning override. If needed, supply the MiniLibX include and library locations using `make CFLAGS="..." LIBXFLAGS="..."`. The map checker can also reject maps with a final newline, hence the demo copy above. Source and bundled maps are unchanged in the repository.

## Controls

| Input | Action |
| --- | --- |
| W / Up | Move up |
| A / Left | Move left |
| S / Down | Move down |
| D / Right | Move right |
| Esc | Exit |

## Map legend

| Symbol | Meaning |
| --- | --- |
| 0 | Empty tile |
| 1 | Wall |
| P | Player |
| C | Collectible |
| E | Exit |
| X | Enemy |

## Implementation

- Map parsing: `check_map.c`, `creat_2d_array.c`, `flood_fill.c`.
- Graphics: `map_to_image.c`, `draw_player_and_exit.c`, `coin_animation.c`, `textures/`.
- Game logic: `move_player.c`, `move_enemy.c`, `intialize.c`, `main.c`.
- Supporting utilities: `get_next_line.c`, `ft_printf/`, `free_map_or_game.c`.

This is an educational project by [aelasefa](https://github.com/aelasefa).
