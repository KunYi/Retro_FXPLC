# MELSEC FX Ladder Execution Semantics Specification v1.0

> **Status**: Draft (Simulator-Oriented)
>
> **Scope**: This document defines the *execution semantics* of MELSEC FX Series Ladder Programs for the purpose of implementing a behaviorally compatible simulator on MCU or PC host systems.
>
> **Non-goal**: This document does **not** redefine MELSEC FX instructions, opcodes, or programming rules as defined in official Mitsubishi manuals.

---

## 1. Normative References

- Mitsubishi Electric, *MELSEC-F FX Series Programming Manual*
- GX Developer / GX Works2 Ladder Programming Manuals

All instruction names, device types, and programming constraints are defined by the above documents and are considered **normative**.

---

## 2. Execution Model Overview

### 2.1 Cyclic Scan Model

The PLC executes the ladder program in a cyclic scan consisting of the following phases:

1. **Input Image Update**
   - All physical inputs (X devices) are sampled and latched into the input image table.

2. **Program Execution**
   - Ladder networks are evaluated sequentially from the first network to the last.
   - Execution follows a *left power rail → right power rail* logical evaluation model.

3. **Output Image Commit**
   - Output image (Y devices) is written to physical outputs.

4. **Housekeeping**
   - Timer and counter internal states are updated.

The scan is repeated continuously while the PLC is in RUN state.

---

## 3. Device Model

### 3.1 Input Devices (X)

- X devices represent physical digital inputs.
- Values are latched at the beginning of each scan.
- Reads during program execution always return the latched value.

### 3.2 Output Devices (Y)

- Y devices represent physical digital outputs.
- Writes during program execution update the output image only.
- Physical outputs are updated at the end of the scan.

### 3.3 Internal Relays (M)

- M devices are internal boolean storage.
- Updated immediately during program execution.

### 3.4 Step Relays (S)

- S devices are used by STL (Step Ladder) control.
- Only networks associated with active steps are executed.

---

## 4. Network and Rung Semantics

### 4.1 Network Evaluation

Each ladder network is evaluated independently in sequence.

- Evaluation begins with an implicit **TRUE** logical state at the left power rail.
- Contacts modify the logical state through AND / OR / NOT operations.
- The final logical result is referred to as **RLO (Result of Logic Operation)**.

### 4.2 Contact Semantics

- **Normally Open (NO)**: RLO = RLO AND device_value
- **Normally Closed (NC)**: RLO = RLO AND (NOT device_value)

### 4.3 Parallel Branches

- Parallel branches represent logical OR operations.
- The RLO of parallel branches is combined using OR.

---

## 5. Coil and Output Instructions

### 5.1 OUT Instruction

- When RLO is TRUE, the target device is set to TRUE.
- When RLO is FALSE, the target device is set to FALSE.

### 5.2 SET / RST Instructions

- SET sets the target device to TRUE when RLO is TRUE.
- RST resets the target device to FALSE when RLO is TRUE.
- When RLO is FALSE, no action is taken.

---

## 6. Timer Semantics

### 6.1 TON (On-delay Timer)

- Timer starts counting when RLO transitions from FALSE to TRUE.
- Timer accumulates elapsed scan time.
- When accumulated time ≥ preset value, the timer contact turns ON.
- If RLO becomes FALSE, the timer is reset (non-retentive).

### 6.2 Retentive Timers

- Accumulated value is preserved when RLO becomes FALSE.
- Explicit reset instruction is required to clear the timer.

---

## 7. Counter Semantics

### 7.1 Count-up Counter (CTU)

- Counter increments on a rising edge of RLO.
- When count ≥ preset value, the counter contact turns ON.

### 7.2 Reset Behavior

- Reset instruction clears the count immediately when executed with RLO = TRUE.

---

## 8. STL (Step Ladder) Semantics

### 8.1 Step Activation

- STL defines step-based execution regions.
- Only networks belonging to active steps are evaluated.
- Networks outside active steps behave as if RLO = FALSE.

### 8.2 Step Transition

- Transition conditions are evaluated within the active step.
- Upon transition, the current step is deactivated and the next step is activated.

---

## 9. MC / MCR Semantics

- MC (Master Control) defines a control region.
- When MC condition is FALSE, outputs within the region are disabled.
- Internal logic evaluation still occurs unless explicitly prohibited by the official manual.

---

## 10. Undefined and Simulator-Defined Behavior

The following behaviors are not fully specified by official manuals and must be explicitly defined by the simulator:

- Multiple writes to the same Y device within one scan
- Timer resolution and scan-time dependency
- Instruction execution order in mixed STL / MC regions

Simulator implementations SHALL document their chosen behavior for these cases.

---

## 11. Conformance

A simulator is considered **behaviorally compatible** if:

- For all defined ladder programs, observable device states match those of a real MELSEC FX PLC under equivalent conditions.

---

## Appendix A: Relationship to VM / Interpreter Implementations (Non-normative)

This specification intentionally avoids defining internal execution mechanisms such as:

- Stack-based evaluation
- Accumulator registers
- Opcode encoding

These are considered implementation details and may vary between simulators.

