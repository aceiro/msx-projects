
# MSX Treasure Hunt

A simple treasure hunt game developed in MSX BASIC
for the MSX1 platform and compiled into a ROM
using MSXBAS2ROM.

## Objective

Move the white square across the screen and
capture the yellow treasure.

Each time a treasure is captured, a sound is
played and a new treasure appears at a random
position.

## Hardware

- Platform: MSX1
- Computer: Gradiente Expert
- CPU: Zilog Z80A
- VDP: TMS9128NL
- PSG: AY-3-8910A
- VRAM: 16 KB

## Features

- SCREEN 2 graphics mode
- 256 x 192 pixel resolution
- Two hardware sprites
- 8 x 8 pixel sprites
- Keyboard input
- Random treasure positioning
- Collision detection (AABB)
- Sound effects
- Continuous game loop

## Controls

| Key   | Action     |
|-------|------------|
| Up    | Move up    |
| Right | Move right |
| Down  | Move down  |
| Left  | Move left  |

## Project Structure

    treasure-hunt/
    ├── src/
    │   └── game.bas
    ├── roms/
    │   └── game.rom
    ├── Makefile
    └── README.md

## Requirements

- MSXBAS2ROM 1.4.3
- GNU Make
- MSX1 emulator or physical hardware

## Build

    make

## Clean

    make clean

## Rebuild

    make clean && make

## Output

    roms/game.rom

## Emulator

Test the ROM using WebMSX:

https://webmsx.org/

## Architecture

The game implements a simple game loop:

1. Read keyboard input.
2. Update player position.
3. Render the player sprite.
4. Detect collision.
5. Play sound and reposition the treasure.
6. Repeat.

## Known Limitations

- No frame rate control.
- No score system.
- No diagonal movement.
- No game over condition.

## Author

Erik Aceiro - 2026

Author of "Arquitetura de Valor: Desenhando Software de Valor com Arquitetura e Engenharia de Software" (2026)"
- [Arquitetura de Valor](https://www.arquiteturavalor.com.br/)
- [Website](https://www.erikaceiro.com.br/)
- [Linkedin](https://www.linkedin.com/in/erikaceiro/)
