# MELSEC Virtual Machine Specification (VM-SPEC v1.0)

## 1. Purpose and Scope

This document defines a **scan-based PLC Logic Virtual Machine (LVM)** derived from FX-series PLC behavior (FX2N/FX3U compatible).

The specification is intended to be:

- **Implementation-ready** (for simulator, soft-PLC, or embedded runtime)
- **Compiler-friendly** (clear opcode, operand, and execution semantics)
- **Hardware-agnostic** (timing/IO abstracted as peripherals)

This specification deliberately separates **VM semantics** from **vendor-specific peripherals**.

---

## 2. VM Execution Model

### 2.1 Scan Cycle

The VM executes the user program cyclically:

1. Initialize execution context
2. Execute instructions sequentially
3. Update outputs and peripherals
4. Repeat next scan

All logic is evaluated within a **single scan**, unless explicitly stateful (Timer, Counter, STL).

### 2.2 Core Registers

| Register | Width | Description |
|--------|------|-------------|
| ACC | 1 bit | Accumulator / RLO (Result of Logic Operation) |
| ANBORB | 16 bit | Block logic stack (AND / OR nesting) |
| MPS | 16 bit | Branch stack (parallel ladder paths) |
| PC | 32 bit | Program counter |
| STL_OUT | 1 bit | Step Ladder output enable |
| MC_STATE | enum | Master Control state |

---

## 3. Instruction Encoding

### 3.1 Instruction Word Format

Each instruction occupies **one 16-bit word**, little-endian:

```
Bits 15..12 : TYPE (Primary Opcode)
Bits 11..0  : DATA (Operand / Sub-opcode)
```

```
+-------------------+---------------------+
| TYPE (4 bits)     | DATA (12 bits)      |
+-------------------+---------------------+
```

---

## 4. Primary Opcode Set

### 4.1 Primary Opcode Table

| TYPE | Mnemonic | Category | Description |
|-----:|---------|----------|-------------|
| 0x0 | FNC | Application | Standard function instruction |
| 0x1 | FNC_EXT | Application | Extended function instruction |
| 0x2 | LD | Contact | Load normally-open contact |
| 0x3 | LDI | Contact | Load normally-closed contact |
| 0x4 | AND | Contact | Series AND (NO) |
| 0x5 | ANI | Contact | Series AND (NC) |
| 0x6 | OR | Contact | Parallel OR (NO) |
| 0x7 | ORI | Contact | Parallel OR (NC) |
| 0x8 | — | Reserved | — |
| 0x9 | — | Reserved | — |
| 0xA | — | Reserved | — |
| 0xB | META | Pointer | Label / pointer definition |
| 0xC | OUT | Coil | Output coil |
| 0xD | SET | Coil | Latch set |
| 0xE | RST | Coil | Latch reset |
| 0xF | VCI | VM Control | VM meta-control instruction |

---

## 5. Contact and Coil Semantics

### 5.1 Contact Instructions

| Mnemonic | Logic |
|---------|-------|
| LD | ACC = bit |
| LDI | ACC = !bit |
| AND | ACC = ACC & bit |
| ANI | ACC = ACC & !bit |
| OR | ACC = ACC | bit |
| ORI | ACC = ACC | !bit |

### 5.2 Coil Instructions

| Mnemonic | Effect |
|---------|--------|
| OUT | bit = ACC & STL_OUT |
| SET | if (ACC & STL_OUT) bit = 1 |
| RST | if (ACC & STL_OUT) bit = 0 |

---

## 6. VM Control Instructions (VCI)

VCI instructions use **TYPE = 0xF**. DATA specifies sub-operation.

### 6.1 VCI Instruction Table

| DATA | Mnemonic | Category | Semantics |
|------|----------|----------|-----------|
| 0xFF8 | ANB | Block | ACC &= pop(ANBORB) |
| 0xFF9 | ORB | Block | ACC |= pop(ANBORB) |
| 0xFFA | MPS | Branch | push ACC → MPS |
| 0xFFB | MRD | Branch | ACC |= peek(MPS) |
| 0xFFC | MPP | Branch | ACC |= pop(MPS) |
| 0xFFD | INV | Unary | ACC = !ACC |
| 0xFFF | NOP | Meta | No operation |
| 0x7FF | RET | STL | Exit Step Ladder |
| other | STL n | STL | Step Ladder transition |

---

## 7. Function Instructions (FNC)

### 7.1 General Form

```
FNC = Opcode + Operand Stream
```

Operands follow immediately after the opcode.

---

## 8. Operand Encoding

### 8.1 Operand Word Structure

Operands are encoded using **two consecutive 16-bit words**:

| Word | Content |
|-----|---------|
| 1 | Type High + Value Low |
| 2 | Type Low + Value High |

### 8.2 Operand Types

| Type | Description |
|------|-------------|
| K | Decimal constant |
| H | Hex constant |
| BIT | Bit device (X, Y, M, S, T, C) |
| D | Data register |
| SD | Special register |
| T | Timer current value |
| C | Counter current value |

---

## 9. Function Instruction Classes

### 9.1 Flow Control

| Mnemonic | Description |
|---------|-------------|
| END | End program |
| FEND | End main routine |
| CJ | Conditional jump |
| CALL | Subroutine call |
| SRET | Subroutine return |
| IRET | Interrupt return |
| EI | Enable interrupt |

### 9.2 Loop and Block

| Mnemonic | Description |
|---------|-------------|
| MC | Master control start |
| MCR | Master control end |
| FOR | Loop start |
| NEXT | Loop end |

### 9.3 Data Transfer

| Mnemonic | Width |
|---------|-------|
| MOV | 16-bit |
| DMOV | 32-bit |

### 9.4 Arithmetic

| Mnemonic | Width |
|---------|-------|
| ADD | 16 / 32 |
| SUB | 16 / 32 |
| MUL | 16 |
| DIV | 16 |

### 9.5 Compare / Zone

| Mnemonic |
|---------|
| CMP |
| DCMP |
| ZCP |
| ZRST |

---

## 10. Timers and Counters (Peripheral VM)

Timers and Counters are **stateful peripherals**, not pure VM logic.

- Timers evaluate ACC on enable
- Counters increment on rising edge
- Contacts reflect peripheral state

Timer and Counter instruction formats are vendor-compatible extensions.

---

## 11. Step Ladder (STL)

STL implements a **state-machine overlay** on standard ladder logic.

- States are mutually exclusive
- STL_OUT gates all output instructions
- RET exits STL execution

---

## 12. Determinism and Constraints

- All instructions execute in-order
- Stack depth is fixed (16 levels)
- Undefined behavior if stacks overflow

---

## 13. Compliance Levels

| Level | Description |
|------|-------------|
| LVM-Core | Contact + Coil + VCI |
| LVM-FNC | Arithmetic + Flow |
| LVM-EXT | STL + Peripheral |

---

## 14. Design Rationale

This VM prioritizes:

- Deterministic scan behavior
- Minimal instruction set
- High compatibility with existing ladder tooling

---

## 15. Version History

- v1.0: Initial formal specification

