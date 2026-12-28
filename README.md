# Custom 8-Bit CPU & Bare-Metal Snake Game

## Overview

This project is a full-stack **Hardware–Software Co-Design** build that goes from RTL design in Verilog to a custom Python assembler and a playable bare-metal game:

- **Hardware (`Verilog RTL`):** A custom **Von Neumann CPU** with an **8-bit external data bus**, **16-bit ALU**, and **16-bit address space (64KB byte-addressable RAM)**, featuring a multi-cycle control unit, hardware LFSR, and Memory-Mapped I/O (MMIO), synthesized in **Xilinx Vivado** (7-series target).
- **Tooling (`Python`):** A **custom assembler** that translates human-readable assembly (with variable and label allocation) into raw binary machine code (`memory.mem`) for RAM initialization, plus a **Pygame virtual I/O bridge** acting as the CPU's display and keyboard interface.
- **Software (`Custom Assembly`):** A **Snake game** written entirely in custom assembly running bare-metal with a 10×10 framebuffer mapped directly to RAM.

> *Note: This repository is a public documentation showcase; full RTL and tooling source code are kept private and available for walkthroughs upon request.*

---

![Snake Game Demo](assets/Snake.gif)

---

## Architecture

### Top-Level Computer Diagram (Vivado RTL Schematic)
![Computer RTL Schematic](assets/ComputerModules.png)
*Note: The `RTL_INV` feedback loop is an elaboration artifact of the simulation-only clock generator in `Computer.v`; `RAM`, `inputDevice`, and `outputDevice` are marked `(* black_box *)` for schematic clarity.*

### CPU Internal Architecture (Vivado RTL Schematic)
![CPU Internal RTL Schematic](assets/CPU_Internal_RTL_Schematic.png)

### Core Specifications
| Feature | Specification |
| :--- | :--- |
| **Architecture** | Von Neumann (shared RAM for instructions and data) |
| **Data Bus Width** | 8-bit |
| **Operand / ALU Width** | 16-bit (fetched/written across two consecutive 8-bit RAM addresses as per little-endian) |
| **Opcode Width** | 8-bit |
| **Address Space** | 16-bit (64KB RAM) |
| **Control Logic** | Multi-cycle FSM (`ControlUnit`) driving internal/external control buses |
| **Target Toolchain** | Xilinx Vivado (7-series FPGA target) |

### Internal CPU Units
- **Buses:** 16-bit Address Bus, 8-bit Data Bus, and Control Buses driven by the Control Unit.
- **ALU:** Two 16-bit operand registers, 4-bit instruction register, 16-bit output, and 8-bit flag register. Supports addition, subtraction, multiplication *(inferred as a hardware `DSP48E1` slice during Vivado synthesis)*, increment, decrement, negation, NOT, complement, bitwise shifts, and standard bitwise operations.
- **Program Counter (`PC`):** Points to the current instruction address in RAM.
- **Stack Pointer (`SP`):** Tracks return addresses in RAM for nested function calls (`CALL` / `RETURN`).
- **LFSR (Linear Feedback Shift Register):** Hardware pseudo-random number generator supporting the `RAND` instruction.
- **Control Unit:** Multi-cycle FSM that reads the data bus and flags, fetches instructions via the Program Counter, and orchestrates control signals across clock cycles.

---

## Custom ISA & Assembly Syntax
- **Opcode Table:** See [instructions.md](instructions.md) for the full instruction set and opcode encoding.
- **Assembly Syntax:** See [syntax.md](syntax.md) for language rules, prefixes (`0b`, `&`), label placement, and assembler directives.

*Note: Although the external data bus is 8 bits wide, the CPU operates on **16-bit values** by reading and writing two consecutive byte addresses in RAM.*

---

## Software Stack & MMIO Bridge

1. **Custom Assembler (`Python`):**
   - Converts custom assembly source (`code.txt`) into binary machine code (`memory.mem`) used to initialize the CPU's 64KB RAM.
   - Handles **variable allocation**, **label resolution**, and **opcode encoding**.
   - Supports inline `<label>` targets, `0b` binary literals, `&` direct RAM addressing, and the optional `__START_CODE_FROM` directive to place instructions at a chosen starting RAM address.
2. **Virtual I/O Bridge (`Python` + `Pygame`):**
   - Interfaces with simulation-only `inputDevice` / `outputDevice` testbench wrappers via memory-mapped files (`cpu_in.mem` and `cpu_out.mem`).
   - Renders the **10×10 game framebuffer** and sends live keyboard inputs back into the memory-mapped address space.
3. **Bare-Metal Snake Game:**
   - Written entirely in custom assembly using dedicated MMIO addresses for input and display.
   - Manages snake body pointers, movement, food spawning (via hardware `RAND`), and collision/game logic without an operating system.

---

## Synthesis & Verification Notes

- **Vivado Synthesis (`CPU` module only, Xilinx 7-series target):**

    | Resource | Count |
    | :--- | ---: |
    | LUT | 1135 |
    | FF | 165 |
    | DSP48E1 | 1 |
    | BUFG | 1 |

- **Simulation vs. Hardware Split:** Clock generation, initial RAM loading, and file-based I/O (`cpu_in.mem` / `cpu_out.mem`) are isolated inside non-synthesizable testbench wrappers (`Computer`, `inputDevice`, `outputDevice`).

![Simulation Waveforms](assets/waveform.gif)

---

## Module Hierarchy
```text
Computer (Computer.v)
├── ram : RAM (RAM.v)
├── cpu : CPU (CPU.v)
│   ├── alu : ALU (ALU.v)
│   ├── programCounter : ProgramCounter (ProgramCounter.v)
│   ├── stackPointer : StackPointer (StackPointer.v)
│   ├── flagReg : FlagReg (FlagReg.v)
│   ├── controlUnit : ControlUnit (ControlUnit.v)
│   └── lfsr : LFSR (LFSR.v)
├── inputDevice : inputDevice (inputDevice.v)
└── outputDevice : outputDevice (outputDevice.v)
```

## Contact

Built by **Aarunya Kumar** — feel free to reach out on [LinkedIn](https://www.linkedin.com/in/aarunya-kumar-0ab971418/).