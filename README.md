# 8-Bit CPU in Logisim-evolution

An 8-bit CPU that I designed from scratch in [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) **v4.0.0**.
Almost everything is built at gate level: registers from NOR-latch flip-flops, the ALU from XOR/AND/OR gates, and a hard-wired control unit. The only exception is the RAM, which uses Logisim's built-in component.

➡️ Programs for this CPU are written with my Python assembler: [8-Bit_CPU-Assembler](https://github.com/Finnk07/8-Bit_CPU-Assembler)

---

## Specs at a glance

| Feature           | Value |
|-------------------|-------|
| Data width        | 8 bit |
| Address width     | 8 bit (256 bytes of memory) |
| Architecture      | Von Neumann: program and data share one RAM |
| Buses             | 8-bit data bus, 8-bit address bus, control bus |
| General registers | 4 (`R0`–`R3`) |
| ALU operations    | ADD, SUB, AND, OR, XOR (CMP = SUB without write-back) |
| Status flags      | 5: Zero, Positive, Negative, Overflow, Carry |
| Instruction size  | 1 byte, plus 1 byte for an immediate, address or offset |
| Control unit      | Hard-wired, with a 4-step clock sequencer (`Takt0`–`Takt3`) |
| Built with        | Logisim-evolution 4.0.0 |

---

## Getting started

1. Install **Logisim-evolution 4.0.0** or newer.
2. Open `CPU_Design.circ`.
3. Switch to the **`Flat_Design`** circuit. This is the complete, working CPU.
4. Load a program: right-click the **RAM** → **Load Image…** → choose a `.hex` file (`v2.0 raw` format, as produced by the assembler).
5. Set **Reset** once to clear all registers and the PC, then release it.
6. Set **Start** to enable the clock.
7. Run the clock with *Simulate → Auto-Tick Enabled* (`Ctrl+K`), or step it by hand with `Ctrl+T`.
8. Watch the LEDs on the control bus and the register values. Execution stops at `HALT`.

---

## Architecture

```
                 ┌──────────────────── Data bus (8 bit) ─────────────────────┐
                 │        │        │        │        │        │       │       │
              ┌──┴──┐  ┌──┴──┐  ┌──┴──┐  ┌──┴──┐  ┌──┴──┐  ┌──┴──┐ ┌──┴──┐ ┌──┴──┐
              │ R0  │  │ R1  │  │ R2  │  │ R3  │  │ PC  │  │ MAR │ │ IC  │ │ RAM │
              └─────┘  └─────┘  └─────┘  └─────┘  └─────┘  └──┬──┘ └──┬──┘ └──┬──┘
                 │                                             │       │       │
              ┌──┴───┐ ┌───────┐                               └─ Address bus ─┘
              │OPR_A │ │ OPR_B │                                       │
              └──┬───┘ └───┬───┘                                       ▼
                 └───┬─────┘                                  ┌────────────────┐
                  ┌──┴──┐   Flags (Z P N O C)                 │  Control Unit  │
                  │ ALU │ ─────────────────────────────────►  │  + CLK (Takt)  │
                  └─────┘                                     └───────┬────────┘
                                                                      │
                                               Control bus (Load_* / Write_* …)
```

All modules talk over a shared **data bus**. Each module drives the bus through tri-state buffers (*Controlled Buffer*), so only one module drives it at a time. The **MAR** holds the address and drives the **address bus**, which feeds the RAM.

### Modules (sub-circuits)

| Circuit       | Description |
|---------------|-------------|
| `Flat_Design` | **The complete CPU** with every module wired together. Start here. |
| `CU`          | Control unit: decodes the instruction from the IC, evaluates jump conditions against the flags, and generates all control signals |
| `CU_Tunnel`   | Control-signal logic of the CU: combines the decoded instruction with the clock steps `Takt0`–`Takt3` |
| `CLK`         | Step sequencer: two T flip-flops count through `Takt0`–`Takt3`. Has `Start` and `Reset` inputs. |
| `ALU`         | 8-bit arithmetic logic unit (ADD/SUB with a ripple-carry adder, AND, OR, XOR) and the 5 status flags |
| `OPR_A`, `OPR_B` | Operand latches that hold the two ALU inputs |
| `R0`–`R3`     | General-purpose 8-bit registers built from gate-level flip-flops, with tri-state bus output |
| `PC`          | Program counter with incrementer, jump load (absolute) and an add-offset path for relative jumps |
| `IC`          | Instruction register: holds the current opcode byte for the CU |
| `MAR`         | Memory address register that drives the address bus |
| `Memory`      | 256 × 8 bit RAM with a bidirectional data bus |
| `ROM_CU`      | *Experimental:* a ROM-based (microcoded) variant of the control unit |
| `CU_Falsch`   | *Old:* an earlier, broken CU version kept for reference |
| `main`, `test`| Empty placeholders |

### Control signals

The control unit drives the control bus (*SteuerBUS*). Signals follow this naming convention:

- `Write_X`: module **X puts its value on the data bus**
- `Load_X`: module **X latches the value from the data bus**

| Signal | Function |
|--------|----------|
| `Load_R0` … `Load_R3` / `Write_R0` … `Write_R3` | Read/write general registers |
| `Load_OPA`, `Load_OPB` | Latch ALU operands A and B |
| `Write_ALU` | ALU result onto the bus |
| `SUB_ALU` | Subtract instead of add (also used for `CMP`) |
| `Output_Calculation`, `Output_AND`, `Output_OR`, `Output_XOR` | Select the ALU result |
| `Load_MAR`, `Write_MAR` | Memory address register |
| `Load_RAM`, `Write_RAM` | RAM access |
| `Load_IC` | Latch the instruction byte |
| `Load_PC`, `Write_PC`, `Write_PC_OnData` | Program-counter jump/output |
| `Not_Increment_PC` | Stops the PC from auto-incrementing |
| `Start`, `Reset`, `RUN` | Global run control |

---

## Instruction set

### Instruction format

```
 bit:  7 6 5 | 4 3 | 2 1 | 0
       ------+-----+-----+---
       opcode|  Rd |  Rs | I/R
```

- **3-bit opcode**
- **2 × 2-bit register** fields, or a **4-bit jump condition** for jumps
- **1 bit Immediate / Relative-jump** flag. If set, the next byte is an immediate value or jump offset.

### Opcodes

| Opcode | Instructions |
|--------|--------------|
| `000` | `ADD Rd Rs` / `ADDI Rd imm` |
| `001` | `SUB Rd Rs` / `SUBI Rd imm` |
| `010` | `AND Rd Rs` / `ANDI Rd imm` |
| `011` | `OR  Rd Rs` / `ORI  Rd imm` |
| `100` | `XOR Rd Rs` / `XORI Rd imm` |
| `101` | `CMP Rd Rs` / `CMPI Rd imm` (flags only) |
| `110` | `JMP cond addr` / `JMPR cond offset` |
| `111` | `LOAD Rd addr` (`…000`), `LOADI Rd imm` (`…001`), `STORE Rs addr` (`…010`), `HALT` (`0xE4`) |

### Registers

| `R0` | `R1` | `R2` | `R3` |
|------|------|------|------|
| `00` | `01` | `10` | `11` |

### Jump conditions (4 bit)

| Code | Cond. | Jump if… | Code | Cond. | Jump if… |
|------|-------|----------|------|-------|----------|
| `0000` | –  | always       | `0110` | `NN` | not negative |
| `0001` | `Z`  | zero       | `0111` | `O`  | overflow |
| `0010` | `NZ` | not zero   | `1000` | `NO` | no overflow |
| `0011` | `P`  | positive   | `1001` | `C`  | carry |
| `0100` | `NP` | not positive | `1010` | `NC` | no carry |
| `0101` | `N`  | negative   |        |      | |

Codes `1011`–`1111` are free for future conditions.

For the full assembly syntax, examples and the complete encoding, see the [assembler README](https://github.com/Finnk07/8-Bit_CPU-Assembler).

---

## Example program

```asm
LOAD R0 x          ; R0 = 10
LOAD R1 y          ; R1 = 1
loop:
ADDI R1 1          ; R1++
CMP R0 R1
JMP NZ loop        ; repeat until R1 == R0
STORE R1 ergebnis  ; save result
HALT

x: WORD 10
y: WORD 1
ergebnis: WORD 0
```

Memory image (`v2.0 raw`):

```
v2.0 raw
e0 0c e8 0d 09 01 a2 c4 04 ea 0e e4 0a 01 00
```

---

## Glossary (German labels in the circuit)

Some labels in the circuit are in German:

| Label | Meaning |
|-------|---------|
| `DatenBUS` | data bus |
| `AdressBUS` | address bus |
| `SteuerBUS` | control bus |
| `Takt` | clock step / cycle |
| `UND` / `ODER` / `XODER` | AND / OR / XOR |
| `LadenSpeichern` | load/store |
| `Immer` | always (unconditional jump) |
| `Falsch` | wrong / broken |

---

## Roadmap

- [ ] Finish the ROM-based (microcoded) control unit
- [ ] Use the free jump-condition codes (e.g. subroutine call/return)
- [ ] Hardware support for `MUL` / `DIV`, or pseudo-instructions in the assembler
- [ ] Output device (e.g. 7-segment display or TTY)
