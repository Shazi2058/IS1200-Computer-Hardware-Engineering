<div align="center">

```
  ____ ____      _    _   _ ____    __  __    _    ___  _     _____ ____
 / ___|  _ \    / \  | \ | |  _ \  |  \/  |  / \  / _ \| |   | ____|  _ \
| |  _| |_) |  / _ \ |  \| | | | | | |\/| | / _ \| | | | |   |  _| | |_) |
| |_| |  _ <  / ___ \| |\  | |_| | | |  | |/ ___ \ |_| | |___| |___|  _ <
 \____|_| \_\/_/   \_\_| \_|____/  |_|  |_/_/   \_\___/|_____|_____|_| \_\
```

### 🚗 &nbsp;A bare-metal parking game for RISC-V &nbsp;🅿️

*No OS. No libc. No safety net. Just a car, a parking spot, and a row of switches.*

![Platform](https://img.shields.io/badge/platform-DTEK--V-1f6feb?style=flat-square)
![ISA](https://img.shields.io/badge/ISA-RV32IM-8250df?style=flat-square)
![Language](https://img.shields.io/badge/language-C%20%2B%20RISC--V%20asm-2ea043?style=flat-square)
![Display](https://img.shields.io/badge/VGA-320×240%20·%208--bit-e5534b?style=flat-square)
![Levels](https://img.shields.io/badge/levels-3-f2cc60?style=flat-square)

</div>

---

## ✦ About

**Grand Maover** is a top-down parking game that runs directly on the **DTEK-V** RISC-V board, written entirely from scratch in C with no operating system and no standard library. You steer a little car with the board's slide switches, dodge trees and walls, and try to park inside the glowing yellow bay before the clock runs out.

Everything you see and touch is hand-driven through memory-mapped hardware:

| What you do / see | How it works |
|---|---|
| 🎮 Drive the car | Slide switches, read from a memory-mapped register |
| 🖥️ See the game | VGA framebuffer, 320 × 240, 8-bit colour, double buffered |
| ⏱️ Race the clock | Hardware timer plus a countdown on the 7-segment displays |
| 💬 Read the messages | Game text over the JTAG UART console |

---

## ✦ How to Play

You start in **Level 1**. Get the car into the parking bay, come to a full stop, and the next level loads automatically. Crash into anything, or let the timer hit zero, and the screen flashes red and the level restarts.

### Controls

| Control | Action |
|:---:|---|
| **SW1** | 🟢 Accelerate in the direction the car is facing |
| **SW2** | 🔄 Rotate 90° clockwise (flip it up, once per turn) |
| **SW0** | 🔁 Restart the current level (flip it up) |
| **SW9 · SW8** + **Button** | 🗺️ Select a level, with SW0 **down**: `01` → L1, `10` → L2, `11` → L3 |

> 💡 The car has no reverse. It turns in 90° steps and stops dead when it rotates, so plan your approach.

### Winning

To park, the car must be **completely stopped** with at least **65 %** of its body inside the parking bay. 

### Levels

| # | Name | Obstacles | Time limit |
|:-:|---|---|:-:|
| 1 | **The Tree Line** | Two rows of trees, a straight shot to the bay | `20 s` |
| 2 | **The Channel** | Winding walled corridors with trees in the middle | `60 s` |
| 3 | **The Chicane** | Two offset walls to weave through | `75 s` |

Finish all three and the console prints your **total game time**, then the game loops back to Level 1. Your best time per level is tracked during the session.

---

## ✦ Under the Hood

### Physics

The car uses simple velocity-based movement with a bit of arcade feel:

```
accelerate  →  vₙ += 0.16
friction    →  vₙ *= 0.85
clamp       →  |v| ≤ 2.4
snap to 0   →  |v| < 0.05
```

### Collisions

- **Walls** use axis-aligned box overlap tests.
- **Trees** use circle-vs-box tests: find the closest point on the car's box to the tree's centre and compare the distance to the radius.
- The car's box swaps width and height when facing up or down, so the hitbox always matches what's on screen.
- Leaving the screen is a crash too.

### Rendering

Each frame is drawn into the hidden buffer, then swapped in with the VGA controller's back-buffer register, so there's no tearing. Cars, trees, walls and parking bays are all built from primitive `draw_rect` and `draw_circle` calls. No sprites, no images.

### Timer

The hardware timer fires every **3,000,000 cycles** (0.1 s). Ten timeouts make one game second, which is shown on the 7-segment displays as `MM:SS`.

### Memory Map

| Peripheral | Address |
|---|---|
| Timer status / control / period | `0x04000020` / `0x04000024` / `0x04000028–2C` |
| Slide switches | `0x04000010` |
| Push button | `0x040000D0` |
| 7-segment displays | `0x04000050` (+ `0x10` per digit) |
| JTAG UART | `0x04000040` |
| VGA buffer / back-buffer / status | `0x04000100` / `0x04000104` / `0x0400010C` |
| Framebuffers | `0x08000000`, `0x08000000 + 320×240` |

---

## ✦ Project Structure

```
Project/
├── main.c             # Game loop, level flow, win/lose screens, console messages
├── game.c / .h        # Car physics, collision detection, parking logic
├── input.c / .h       # Switch reading and edge detection
├── levels.c / .h      # Level layouts, spawn points, time limits, level select
├── display.c / .h     # VGA driver, double buffering, drawing primitives
├── timer.c / .h       # Hardware timer, 7-segment countdown
├── dtekv-lib.c / .h   # Board support: UART print helpers
├── boot.S             # Startup code and interrupt handler
├── dtekv-script.lds   # Linker script
├── softfloat.a        # Software floating point (the core has no FPU)
└── Makefile
```

---

## ✦ Build & Run

**Requirements:** a `riscv32-unknown-elf-` GCC toolchain and a DTEK-V board with the DTEK-V tools.

```bash
# Build main.bin (also writes a disassembly to main.elf.txt)
make

# Build and upload to the board
make run

# Clean up
make clean
```

Compiler flags: `-O3 -nostdlib -fno-builtin -mabi=ilp32 -march=rv32imzicsr`

Open the board's JTAG UART console while it runs to see the welcome message, level results and game-over notices.

---

## ✦ Authors

Made with care, caffeine and a lot of reboots by

**Muhammad Shahwaiz Abbasi** &nbsp;·&nbsp; **Samat Chowdhury**

| | Focus |
|---|---|
| **Muhammad Shahwaiz Abbasi** | VGA display and drawing, timer and 7-segment displays, level design |
| **Samat Chowdhury** | Car physics, collision detection, parking logic, input handling |

Both of us worked on `main.c` and the game loop together.

---

<div align="center">

*Park it. Stop it. Ship it.* 🏁

</div>
