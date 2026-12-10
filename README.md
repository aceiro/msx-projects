
# MSX Projects

A retrocomputing research and educational project
focused on the MSX platform, exploring computer
architecture, software engineering, hardware,
game development, and digital preservation.

The experiments are developed in MSX BASIC,
compiled into ROM cartridges, and designed
to run on emulators and original MSX hardware.

## Objectives

- Explore MSX hardware and software architecture.
- Study Z80 processor and memory organization.
- Understand graphics, sprites, and video memory.
- Explore sound generation and keyboard input.
- Compare interpreted and compiled BASIC.
- Experiment with game architecture and design patterns.
- Develop hardware diagnostic tools.
- Preserve retrocomputing knowledge.

## Projects

| Project | Description | Documentation |
|---------|-------------|---------------|
| Color Test | Video diagnostics and color palette testing. | [README](colors/README.md) |
| Treasure Hunt | A simple game exploring sprites, collision detection, sound, and game loops. | [README](treasure/README.md) |

## Hardware Architecture

| Component | Specification |
|-----------|---------------|
| Computer | Gradiente Expert (1986) |
| Platform | MSX1 |
| CPU | Zilog Z80A |
| Clock | 3.58 MHz |
| VDP | Texas Instruments TMS9128NL |
| PSG | AY-3-8910A |
| PPI | Intel 8255 compatible |
| VRAM | 16 KB |
| Graphics | 256 x 192 pixels |

## Development Environment

- MSX BASIC
- MSXBAS2ROM 1.4.3
- GNU Make
- macOS / Apple Silicon
- Git and GitHub
- WebMSX Emulator
- Original MSX hardware

## Repository Structure

    msx-projects/
    ├── colors/
    │   ├── src/
    │   ├── roms/
    │   ├── Makefile
    │   └── README.md
    ├── treasure/
    │   ├── src/
    │   ├── roms/
    │   ├── Makefile
    │   └── README.md
    ├── .gitignore
    └── README.md

## Build

Clone the repository:

    git clone https://github.com/aceiro/msx-projects.git
    cd msx-projects

Build the Color Test:

    cd colors
    make

Build the Treasure Hunt:

    cd ../treasure
    make

The compiled ROM files are available in each
project's roms directory.

## Testing

The projects are designed to run on:

- WebMSX Emulator
- Original Gradiente Expert hardware
- Compatible MSX1 computers

## References

- [MSX Resource Center](https://www.msx.org/)
- [MSX Brasil](https://www.msxbrasil.com.br/)
- [MSXBAS2ROM](https://github.com/amaurycarvalho/msxbas2rom)
- [WebMSX](https://webmsx.org/)

## Author

Erik Aceiro - 2026

Author of "Arquitetura de Valor: Desenhando Software de Valor com Arquitetura e Engenharia de Software" (2026)"
- [Arquitetura de Valor](https://www.arquiteturavalor.com.br/)
- [Website](https://www.erikaceiro.com.br/)
- [Linkedin](https://www.linkedin.com/in/erikaceiro/)

## About

This repository is an ongoing research and
educational initiative connecting the foundations
of computer science with modern software
architecture and engineering practices.

Understanding the past helps us design the future.
