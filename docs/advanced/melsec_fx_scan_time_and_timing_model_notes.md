# FX PLC Scan Time and Execution Timing Considerations

## Purpose of This Document

This document serves as an **engineering clarification and design warning**
for developers implementing FX-series PLC simulators, virtual machines,
JIT engines, or static (AOT) compilation pipelines.

It is especially intended for readers who are **new to PLC execution models**
and may incorrectly assume that PLC logic execution behaves like
cycle-accurate CPU instruction execution.

---

## Key Takeaway (Summary)

> **MELSEC FX PLC execution time is scan-based, not instruction-cycle-based.**

- Actual scan time **depends on program size and structure**
- There is **no guaranteed per-instruction cycle time**
- Timing behavior is **deterministic but not cycle-accurate**
- Engineering estimates are valid; absolute precision is not required nor expected

This is a deliberate design choice in industrial PLC systems.

---

## What Determines Actual Scan Time

In a real FX PLC, the scan time is affected by multiple factors:

- Number of ladder rungs
- Types of instructions used
- Memory regions accessed (M, D, T, C, etc.)
- Branches, jumps, and conditional logic
- I/O refresh overhead
- Internal system housekeeping

As a result:

	Scan Time ≈ Σ (Instruction Count × Typical Instruction Cost)
	+ I/O Refresh
	+ System Overhead


This value is **estimable**, repeatable, and stable — but **not exact** in a
CPU cycle sense.

---

## Why FX PLC Does NOT Guarantee Per-Instruction Timing

### 1. Ladder Logic Is Not a CPU Instruction Stream

Ladder programs describe **logical relationships**, not instruction pipelines.
Each scan evaluates logic as a whole, not as a sequence of real-time CPU events.

### 2. PLC Timers Are Logical, Not Hardware Timers

FX timers (e.g. TON, TOF):

- Accumulate time **per scan**
- Depend on scan duration
- Are not tied to hardware interrupts or clock ticks

This allows consistent behavior across different FX models and CPU speeds.

---

## Determinism vs. Precision

FX PLCs prioritize:

| Property | Importance |
|--------|-----------|
| Determinism | High |
| Repeatability | High |
| Cross-model consistency | High |
| Cycle-accurate timing | Not required |

The control system is designed to behave predictably,
not to expose raw CPU timing guarantees.

---

## Implications for VM, JIT, and AOT Implementations

### Scan-Based Execution Is Mandatory

Any compatible implementation **must**:

- Execute logic in full scan cycles
- Update timers and counters at scan boundaries
- Avoid event-driven or interrupt-driven ladder execution

### Instruction-Level Timing Emulation Is Incorrect

Implementations **should not**:

- Assume fixed cycle counts per opcode
- Tie timers directly to hardware clock ticks
- Execute ladder logic asynchronously per instruction

---

## Engineering Guidance for Implementers

### Correct Approach

- Model execution as:

	Read Inputs → Execute Logic → Update Outputs → Update Timers → Next Scan

- Use a configurable or measured scan tick duration
- Treat instruction costs as **relative**, not absolute

### Acceptable Approximations

- Fixed scan tick (e.g., 1 ms) for simulation
- Average instruction cost models
- Scan-time accumulation for timers

These match real-world PLC engineering practice.

---

## Common Beginner Mistakes (Avoid These)

- Treating ladder instructions as real-time CPU instructions
- Expecting cycle-accurate timer behavior
- Using hardware timers instead of scan-based accumulation
- Implementing ladder execution as event-driven logic

---

## Final Note

This behavior is not a limitation — it is a **foundational design principle**
of MELSEC FX PLCs.

Any implementation that respects the scan-based timing model will behave
closer to real hardware than one attempting cycle-level precision.

