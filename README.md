<div align="center">

# ⚙️ IS1200 · Computer Hardware Engineering

### From a single RISC-V instruction to a playable game on real hardware:
### assembly, C, memory-mapped I/O, interrupts, a processor in Logisim, and a VGA parking game

<br>

![RISC-V](https://img.shields.io/badge/RISC--V-RV32IM-283272?style=for-the-badge&logo=riscv&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Assembly](https://img.shields.io/badge/Assembly-6E4C13?style=for-the-badge)
![FPGA](https://img.shields.io/badge/DTEK--V-FPGA_Board-00A3E0?style=for-the-badge)
![Logisim](https://img.shields.io/badge/Logisim--evolution-4.1.0-2E7D32?style=for-the-badge)
![KTH](https://img.shields.io/badge/KTH-Royal_Institute_of_Technology-1954A6?style=for-the-badge)

<br>

[Overview](#-overview) ·
[Repository Map](#-repository-map) ·
[Lab 1](#-lab-1--risc-v-assembly) ·
[Lab 2](#-lab-2--c-and-memory) ·
[Lab 3](#-lab-3--io-timers--interrupts) ·
[Lab 4](#-lab-4--build-a-risc-v-processor) ·
[Project](#-project--grand-maover) ·
[Quick Start](#-quick-start) ·
[Authors](#-authors)

</div>

---

## ✨ Overview

This repository holds our work for **IS1200 – Computer Hardware Engineering** at **KTH Royal Institute of Technology**.

The course walks down (and back up) the whole hardware/software stack, and so does this repo:

```mermaid
flowchart LR
    L4["🔌 Lab 4<br/>Logic gates → CPU<br/><i>Logisim</i>"] --> L1["🧱 Lab 1<br/>Assembly<br/><i>RISC-V</i>"]
    L1 --> L2["🧮 Lab 2<br/>C, pointers, memory"]
    L2 --> L3["💡 Lab 3<br/>I/O, timers, interrupts<br/><i>on the board</i>"]
    L3 --> P["🎮 Project<br/>Grand Maover<br/><i>VGA game</i>"]
```

| Layer | What we did |
|---|---|
| **Hardware** | Built a working RISC-V processor (ALU, register file, control unit, datapath) in Logisim-evolution |
| **Machine level** | Wrote RISC-V assembly: string conversion, BCD clock logic, delays, stack discipline |
| **Systems C** | Pointers, memory layout, heap vs. stack, and bare-metal C on the **DTEK-V** board |
| **I/O & timing** | Memory-mapped LEDs, switches, buttons, 7-segment displays, hardware timer, **interrupts** |
| **Everything together** | A real-time, double-buffered **VGA game** driven by switches, with a hardware-timed countdown |

---

## 🗺 Repository Map

```text
IS1200-Computer-Hardware-Engineering
│
├── 🧱 Lab 1/                       RISC-V assembly
│   ├── lab1-files/                 analyze · hex2asc · timetemplate · surprise
│   └── time4riscv/                 Same code, built for the DTEK-V board
│
├── 🧮 Lab 2/                       C programming & memory
│   ├── lab2-files/                 prime · print-primes · sieves · pointers · surprise
│   └── riscv32tests/               Memory-layout experiments on the board
│
├── 💡 Lab 3/                       Memory-mapped I/O, timers, interrupts
│   ├── time4io/                    Polling switches, buttons, LEDs, 7-segment
│   ├── time4timer/                 Polling the hardware timer
│   ├── time4int/                   Timer interrupts
│   └── surprise_assignment/        Timer + button interrupts
│
├── 🔌 Lab 4/                       A RISC-V processor in Logisim
│   ├── processor_riscv.circ        Datapath, ALU, register file, control unit
│   ├── factorial.S / .txt          Test program (source + machine code)
│   └── test.S                      Instruction smoke test
│
└── 🎮 Project/                     Grand Maover: a VGA parking game
    ├── main.c                      Game loop & state machine
    ├── game.c / game.h             Physics, collision, parking detection
    ├── display.c / display.h       VGA driver, double buffering, drawing
    ├── levels.c / levels.h         Level layouts, switch & button input
    ├── input.c / input.h           Switch-based controls
    ├── timer.c / timer.h           Hardware timer & 7-segment countdown
    └── Makefile · boot.S · dtekv-script.lds · dtekv-lib.*
```

---

## 🧱 Lab 1 · RISC-V Assembly

Hand-written **RV32** assembly, first in the **RARS** simulator and then ported to the **DTEK-V** board.

| Program | What it demonstrates |
|---|---|
| `analyze.S` | Loops, `ecall` I/O, and experimenting with the step constant to see how the output changes |
| `hex2asc.S` | `hexasc`: converts a 4-bit value to its ASCII character (`0–9`, `A–F`) |
| `timetemplate.S` | `time2string` (BCD time → `"MM:SS"` string), `delay` (ms busy-wait), `tick` (BCD clock increment), and a **stack-based calling convention** with `PUSH`/`POP` macros |
| `surpriseassignment.S` | Extension of `time2string`: when the seconds digit is 2, print **`TWO`** instead of the number |

`time4riscv/` contains the same logic with the **DTEK macro syntax**, linker script and Makefile for running on the real board.

---

## 🧮 Lab 2 · C and Memory

C programs, plus a look at how C maps onto the machine.

| File | Topic |
|---|---|
| `prime.c` | Trial-division primality test |
| `print-primes.c` | Formatted output (6 columns) using `is_prime` |
| `sieves.c` | **Sieve of Eratosthenes** on a stack-allocated array |
| `sieves-heap.c` | The same sieve on the **heap** (`malloc` / `free`) |
| `pointers.c` / `pointers.S` | `copycodes`: copy a string into an `int` array, with the assembly equivalent. Includes an **endianness** experiment |
| `surprise_assignment.c` | Extends the sieve to compute the **average gap between primes** |
| `riscv32tests/` | Prints addresses and values of globals, locals and heap data **on the board** to explore the memory layout |

---

## 💡 Lab 3 · I/O, Timers & Interrupts

Bare-metal C talking directly to **memory-mapped peripherals**, in four steps of increasing sophistication.

| Step | Folder | Technique |
|---|---|---|
| 1 | `time4io` | **Polling** switches and the button: set seconds / minutes / hours via the switches and drive the 6-digit 7-segment clock and the LEDs |
| 2 | `time4timer` | **Polling the hardware timer** (`timeout` flag) instead of burning CPU in `delay()` |
| 3 | `time4int` | **Timer interrupts**: `handle_interrupt` ticks the clock once per second while `main` computes primes in the foreground |
| 4 | `surprise_assignment` | **Two interrupt sources**: timer *and* button. A button press adds **+2 seconds** to the clock |

<details>
<summary><b>📍 Memory map used across the labs and the project</b></summary>

<br>

| Peripheral | Address | Notes |
|---|---|---|
| LEDs | `0x04000000` | 10 LSBs |
| Switches | `0x04000010` | 10 switches |
| Timer status / control | `0x04000020` / `0x04000024` | `timeout` flag, start / continuous / interrupt-enable bits |
| Timer period | `0x04000028` (low) · `0x0400002C` (high) | 3,000,000 cycles → a **100 ms** tick |
| JTAG UART | `0x04000040` | `print()` output |
| 7-segment displays | `0x04000050 + n·0x10` | 6 digits, active-low encoding |
| Push button | `0x040000D0` | interrupt mask `0xD8`, edge capture `0xDC` |
| VGA controller | `0x04000100` · `0x04000104` · `0x0400010C` | buffer / back-buffer / status |
| VGA framebuffers | `0x08000000` | 320 × 240, 8-bit color |

</details>

---

## 🔌 Lab 4 · Build a RISC-V Processor

A working **processor built from logic components** in [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) 4.1.0.

```mermaid
flowchart LR
    PC([PC]) --> IM[Instruction<br/>memory]
    IM --> CU[ControlUnit]
    IM --> RF[RegisterFile]
    CU -- RegWrite · ALUSrc<br/>ALUControl · Branch --> DP
    RF --> ALU
    ALU -- Zero --> DP
    subgraph DP [Datapath]
        ALU
        RF
    end
    ALU --> RF
    DP --> PC
```

- 🧩 **Modular design.** Separate circuits for `ALU`, `RegisterFile`, `ControlUnit` and `Datapath`, wired together in `main`, with a `Tests` circuit.
- ➕ **ALU operations:** `A+B`, `A−B`, `A<B`, `A∧B`, `A∨B`, with a `Zero` flag for branches.
- 🧪 **Programs to run on it:**
  - `test.S`: a short smoke test for `addi`, `add` and `beq`.
  - `factorial.S`: computes **n!** with **no multiply instruction**, using nested loops of repeated addition. The machine code (`factorial.txt`, 15 words) loads straight into the instruction memory.

---

## 🎮 Project · Grand Maover

> **A switch-controlled parking game running bare-metal on the DTEK-V board.** Steer a car through three levels, park it in the marked spot, and beat the clock, all rendered to a VGA monitor with **no operating system and no graphics library**.

### 🕹 How to play

| Control | Action |
|---|---|
| **SW1** (up) | Accelerate in the direction the car is facing |
| **SW2** (flip up) | Turn the car **90° clockwise** (stops the car) |
| **SW0** (flip up) | Restart the current level |
| **SW9 / SW8** + **button** | Select a level: `01` → 1, `10` → 2, `11` → 3 (SW0 must be down) |

**Goal:** bring the car to a **full stop** with at least **65 %** of it inside the parking zone before time runs out.

| Level | Challenge | Time limit |
|---|---|---|
| **1** | Weave between rows of trees to the bay | 20 s |
| **2** | Navigate a winding, wall-lined channel | 60 s |
| **3** | Get around two staggered walls | 75 s |

- 💥 Hitting an obstacle, a screen edge, or running out of time → **red screen** and restart.
- ✅ Parking successfully → **green screen**, your time and best time are printed to the console, then the next level loads. Finishing level 3 also prints your **total time**.
- ⏱ The remaining time is shown live on the board's **7-segment displays** (MM:SS).

### 🏗 Architecture

```mermaid
flowchart TD
    M[main.c<br/>game loop & state] --> IN[input.c<br/>switches → InputState]
    M --> LV[levels.c<br/>level select · reset · drawing]
    M --> G[game.c<br/>physics · collision · parking]
    M --> T[timer.c<br/>hardware timer · 7-segment]
    M --> D[display.c<br/>VGA driver · double buffer]
    LV --> D
    G -.reads.-> LV
```

### 🔬 Engineering highlights

- **Double-buffered VGA.** Each frame is drawn into a hidden framebuffer, then `bufferSwap()` flips it on the hardware and waits for completion, giving flicker-free animation.
- **Hand-rolled physics.** Acceleration (`0.16`), friction (`0.85`), a speed cap (`2.4`) and a dead-zone that snaps tiny velocities to zero so the car can truly *stop*.
- **Collision detection.** Axis-aligned rectangles for walls and a **circle-vs-box** test for trees; the car's bounding box swaps width and height when it turns.
- **Parking by overlap area.** The parking check computes the rectangle intersection and requires ≥ 65 % of the car's area inside the bay, and the car must be stationary.
- **Hardware-timed countdown.** The timer peripheral raises a `timeout` flag every 100 ms; ten of them decrement the on-board clock by one second.
- **Edge-detected input.** Rotation and reset trigger on *rising edges* of switches and buttons, so a held switch can't spin the car or spam restarts.
- **Freestanding build.** Compiled with `-nostdlib -fno-builtin` for `rv32imzicsr`, with a custom boot file and linker script.

---

## 🚀 Quick Start

### Prerequisites

| Task | Tools |
|---|---|
| Lab 1 / 2 (simulator work) | [RARS](https://github.com/TheThirdOne/rars) for assembly · `clang` or `gcc` for host C |
| Lab 3, Project (board) | `riscv32-unknown-elf-gcc` toolchain · `dtekv-run` / `jtagconfig` · a **DTEK-V** board |
| Lab 4 | [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) **v4.1.0** |

### Build & run on the board

Each board-targeted folder (`Lab 1/time4riscv`, `Lab 3/*`, `Project`) ships its own Makefile:

```bash
cd Project            # or any Lab 3 folder
make                  # builds main.bin
jtagconfig            # check the board is connected
dtekv-run main.bin    # upload and run
```

### Run the C programs on your computer (Lab 2)

```bash
cd "Lab 2/lab2-files"
clang -g sieves.c -o sieves && ./sieves
```

### Run the processor (Lab 4)

1. Open `Lab 4/processor_riscv.circ` in Logisim-evolution.
2. Load `factorial.txt` (hex) into the instruction memory.
3. Enable the clock (or step manually) and watch the registers, `t2` holds the result.

---

## 🧰 Tech Stack

| | |
|---|---|
| **Languages** | RISC-V assembly · C |
| **Target** | DTEK-V board (RISC-V `rv32imzicsr`, `ilp32` ABI) |
| **Toolchain** | `riscv32-unknown-elf-gcc` · `ld` · `objcopy` · `objdump` |
| **Simulators** | RARS · Logisim-evolution 4.1.0 |
| **Concepts** | Calling conventions · memory-mapped I/O · polling vs. interrupts · framebuffers · datapath & control design |

---

## 👥 Authors

| | |
|---|---|
| **Muhammad Shahwaiz Abbasi** | Labs · Project (display, levels, timer) |
| **Samat Chowdhury** | Labs · Project (game logic, input) |

See the header comment in each source file for who wrote what.

---

## 🙏 Acknowledgements

Base templates, board libraries and lab skeletons are provided by the **IS1200** course staff at KTH (F. Lundevall, D. Broman, A. Podobas, W. Szczerek, P. Antunes) and carry their original headers and licenses (see the `COPYING` files).

## 🎓 Academic Integrity

This repository documents coursework for **IS1200** at KTH and is shared as a portfolio and reference. If you are a current student, please use it for inspiration only and follow your course's collaboration and plagiarism rules.

<div align="center">

<br>

**Made with ⚡, ☕ and a lot of `jal`s at KTH**

</div>
