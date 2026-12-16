[Español](README.md) · **English** · [日本語](README.ja.md)

# Desperado Enhanced

Enhanced version of **Desperado** (Topo Soft, 1987) for MSX, on a 128 KB ROM cartridge.

<img src="docs/portada.jpg" alt="Desperado Enhanced cover" width="400">

The base game is the Spanish tape release. This version is faster and fixes bugs. It has new sprites, colours and character set, simpler controls and its own palette on MSX2.

| | |
|---|---|
| ![Title](docs/capturas/02_titulo.png) | ![Stage 1](docs/capturas/03_fase1.png) |
| ![Stage 4](docs/capturas/06_fase4.png) | ![Ending](docs/capturas/08_final.png) |

## Download

[`releases/Desperado_Enhanced_v1.0.zip`](releases/Desperado_Enhanced_v1.0.zip) contains the ROM and the ZX0 licence.

| File | Size | SHA-1 |
|---|---|---|
| `Desperado Enhanced v1.0 (2026)(Amigos del Livro Fruto del MSX).rom` | 131072 | `807c43d08acd07636c63e9dde0199fca42a37f91` |

## Requirements

- MSX1 with 64 KB RAM, or any MSX2, MSX2+ or turbo R.
- Konami mapper without SCC (16 banks of 8 KB). openMSX and blueMSX detect it automatically.
- Tested in openMSX with Sony HB-20P (MSX1), Sony HB-F900 (MSX2), Panasonic FS-A1GT (turbo R) and C-BIOS.
- On a turbo R the game runs in Z80 mode, at the same speed as on an MSX1.

## Controls

| Action | Keyboard | Joystick |
|---|---|---|
| Move | cursor keys | port 1 |
| Fire | SPACE, SHIFT, CTRL, GRAPH or CODE | button 1 or 2 |
| Start | any fire key | button 1 or 2 |
| Pause | RETURN, STOP or ESC | — |
| Resume | any fire key | button 1 or 2 |

Keyboard and joystick work at the same time. There is no menu and no key redefinition.

## Changes from the original

### Speed

Time for the first 300 loops of the main loop on an MSX1 (HB-20P), with the same automatic game:

| Stage | Original | Enhanced | Loops per second |
|---|---|---|---|
| 1 | 49.1 s | 35.1 s | 6.1 → 8.6 (+40 %) |
| 2 | 43.4 s | 30.7 s | 6.9 → 9.8 (+41 %) |
| 3 | 40.7 s | 28.4 s | 7.4 → 10.6 (+43 %) |
| 4 | 53.5 s | 39.1 s | 5.6 → 7.7 (+37 %) |
| 5 | 37.5 s | 25.9 s | 8.0 → 11.6 (+45 %) |

- New scroll copy to VRAM. This change gives the largest gain (30 % faster).
- Sprite copy: sends 20 sprites instead of 32 and reads the patterns without an intermediate buffer.
- Shorter character copy (score) and other VRAM routines.
- New collision test between player bullets and enemies.
- Shorter routines: raft, fire, multiplication, enemy bullets, enemy control, random numbers, software sprites and collisions.

The game does not wait for the video interrupt, as in the original. Speed changes with the number of objects on screen.

### Bug fixes

- Enemies that leave the screen no longer leave half a sprite behind.
- The bullet that kills an enemy disappears.
- The first two steps of the player death use a sprite of the death animation.
- The screen clears correctly when the player loses all lives after stage 1.
- The bullet hole had its AND and OR masks swapped.
- The title music has its missing channel back.
- Note table recalculated for the MSX PSG clock: the music plays lower, as its composer asked. Sound effect notes follow the new table.
- The ending has its music back. The original did not use it.
- Stages 1, 2, 3 and 5: all enemies blink when they die.
- Stage 1: the boss starts at the correct horizontal position.
- Stages 2 and 3: two stars that the player could not reach are moved.
- Stage 4: one enemy now faces the direction it walks. Each enemy type has its own death, instead of one shared death.
- Stage 5: the buffaloes used a wrong graphics address. They now have four running frames and their own hit animation.

### Graphics

- Colour sprites: player and enemies had almost the same colours. Now each figure uses different colours.
- Sprites redrawn by Nenefranz.
- Character set by Nenefranz.
- Larger, easier to see bullet.
- One death animation for each enemy type, from patterns that the original did not use.
- Sprite flicker, so that sprites do not disappear when many share a line.
- Own palette on MSX2 and later.

### Controls and screens

- New input routine: cursor keys and joystick at the same time, five fire keys.
- New pause with RETURN, STOP or ESC.
- The menu (keyboard, joystick, redefine keys) is replaced by a "PULL TRIGGER TO START" screen. The cigar smoke, the sheriff badge and the rotating letters stay. Fire starts the game without waiting for the animations.
- Credits are written with their final colours, so they do not need a repaint.
- English texts and "© CAPCOM & TOPO SOFT 1987", as in the English release (GunSmoke).
- New credits on the title screen and in the end credits.

### Cartridge

- 128 KB ROM with Konami mapper. All data is compressed with ZX0.
- Starts with the Topo logo, as the tape does.
- Each stage unpacks from the ROM. There is no tape wait and no side B.
- The ROM includes bytes that count only for the Konami mapper. Emulators and flash cartridges do not confuse it with ASCII16.

## Comparison

Left: original (1987). Right: Desperado Enhanced.

![Credits and title](docs/comparativa/01_creditos_titulo.png)
![Stage 1](docs/comparativa/02_fase1.png)
![Stage 2](docs/comparativa/03_fase2.png)
![Stage 3](docs/comparativa/04_fase3.png)
![Stage 4](docs/comparativa/05_fase4.png)
![Stage 5](docs/comparativa/06_fase5.png)
![Ending](docs/comparativa/07_final.png)

## Screenshots

| | |
|---|---|
| ![Credits](docs/capturas/01_creditos.png) | ![Title](docs/capturas/02_titulo.png) |
| ![Stage 2](docs/capturas/04_fase2.png) | ![Stage 3](docs/capturas/05_fase3.png) |
| ![Stage 5](docs/capturas/07_fase5.png) | ![The End](docs/capturas/09_the_end.png) |
| ![End credits](docs/capturas/10_creditos_finales.png) | ![MSX2](docs/capturas/11_msx2_paleta.png) |

## Credits

**Desperado** (Topo Soft, 1987)

- Program: Carlos Arias
- Graphics: Miguel Blanco and Julio Martín
- Music: Gominolas

**Desperado Enhanced** (2026)

- Code and testing: Amigos del Livro Fruto del MSX
- Graphics: Nenefranz
- ZX0 decompressor: Einar Saukas (BSD-3 licence, in [`licenses/ZX0-LICENSE.txt`](licenses/ZX0-LICENSE.txt))

## Licence and notices

- The documentation and screenshots in this repository use the [CC BY-NC-SA 4.0](LICENSE) licence.
- Desperado and its graphics, music and texts belong to their owners (Topo Soft and its authors). GunSmoke and Capcom are trademarks of their owners.
- This repository does not contain the original game. The ROM in `releases/` is the enhanced version, distributed without profit.
- The ZX0 decompressor in the ROM uses the BSD-3 licence (Einar Saukas).
- This content will be removed if a rights holder asks.
