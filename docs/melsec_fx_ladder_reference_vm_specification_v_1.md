# MELSEC FX Ladder Reference VM Specification v1.0

> **Status**: Non-Normative / Reference Implementation
>
> **Purpose**: This document defines a *reference execution architecture* (VM / interpreter model) that implements the execution semantics defined in **MELSEC FX Ladder Execution Semantics Specification v1.0**.
>
> **Important**: This specification is **not normative**. Any implementation that conforms to the execution semantics may diverge from this VM design.

---

## 1. Design Goals

- Provide a concrete and deterministic execution model suitable for MCU and PC hosts
- Enable ladder simulation, debugging, and offline verification
- Preserve behavioral compatibility with MELSEC FX PLCs
- Allow alternative implementations (IR-based, graph-based, JIT) without violating semantics

---

## 2. VM Conceptual Model

### 2.1 Execution Context

The reference VM maintains the following execution context:

- **Program Counter (PC)**: Points to the current instruction
- **RLO Register**: Holds the Result of Logic Operation for the current network
- **Branch Stack**: Used to evaluate parallel ladder branches
- **Scan State**: Tracks scan phase (INPUT, EXECUTE, OUTPUT)

These elements are *implementation constructs* and are not visible at the language level.

---

## 3. Instruction Stream Model

### 3.1 Linearized Network Representation

Ladder networks are compiled into a linear instruction stream preserving:

- Network order
- Branch entry and merge points
- Instruction evaluation order equivalent to ladder diagram traversal

Each network begins with an implicit RLO = TRUE initialization.

---

## 4. Instruction Classes

### 4.1 Logical Instructions

| Instruction | Effect on RLO |
|------------|---------------|
| LD device  | RLO = device_value |
| AND device | RLO = RLO AND device_value |
| OR device  | RLO = RLO OR device_value |
| NOT       | RLO = NOT RLO |

### 4.2 Branch Control Instructions

| Instruction | Description |
|------------|-------------|
| MPS | Push current RLO onto branch stack |
| MPP | Pop RLO from branch stack |
| MRD | Read top of branch stack without popping |

These instructions support parallel branch evaluation.

---

## 5. Output and State Instructions

### 5.1 Output Instructions

| Instruction | Behavior |
|------------|----------|
| OUT device | device = RLO |
| SET device | if RLO == TRUE then device = TRUE |
| RST device | if RLO == TRUE then device = FALSE |

Writes update the appropriate device image as defined by the execution semantics.

---

## 6. Timer and Counter Mapping

### 6.1 Timer Invocation Model

Timer instructions are mapped as follows:

- Timer logic is evaluated when the instruction is executed
- Accumulated time is updated once per scan
- Timer completion updates an internal timer flag device

The VM does not directly model real-time; it relies on scan-time configuration.

### 6.2 Counter Invocation Model

- Counter increments are triggered on RLO rising edges
- Edge detection is performed within the VM context

---

## 7. STL Execution Mapping

### 7.1 Step Masking

The VM maintains a **Step Execution Mask**:

- Networks belonging to inactive steps are skipped
- RLO is forced to FALSE for skipped networks

### 7.2 Step Transition

- Step transition instructions modify the active step set
- Changes take effect immediately for subsequent networks

---

## 8. MC / MCR Mapping

- MC regions apply an output-enable mask
- Logic evaluation continues inside disabled regions
- Output instructions are conditionally suppressed

---

## 9. Scan Cycle Integration

A complete scan is executed as:

1. Latch input image
2. Execute instruction stream from PC = 0
3. Commit output image
4. Update timer and counter state

PC resets to 0 at the beginning of each scan.

---

## 10. Error Handling and Undefined Conditions

The reference VM defines the following behaviors:

- Stack underflow results in program execution fault
- Illegal instruction sequences abort the scan
- Undefined instruction combinations defer to execution semantics spec

---

## 11. Extensibility

This VM model may be extended to support:

- Instruction tracing and debugging
- Breakpoints and single-step execution
- Alternative backends (graph evaluator, JIT)

Such extensions must not alter externally observable behavior.

---

## Appendix A: Relationship to Official MELSEC FX Instructions

Each VM instruction corresponds to one or more MELSEC FX ladder constructs as defined in official manuals. This mapping is informational only and does not redefine instruction semantics.

---

## Appendix B: Non-Goals

- Defining opcode binary layouts
- Guaranteeing cycle-accurate timing
- Modeling PLC hardware interrupts

