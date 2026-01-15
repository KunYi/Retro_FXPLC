# JIT‑Oriented FX PLC VM Implementation Specification

## Overview

This document defines requirements, architecture, and design for a Just‑In‑Time (JIT)‑based implementation of the Mitsubishi FX Series PLC VM specification for use in a **Linux/Windows simulator**.

The goal is to produce a runtime that:
- **Executes FX PLC ladder logic in native machine code** via dynamic translation (JIT).
- Provides high‑performance execution compared to an interpreter.
- Is accurate enough to match expected PLC program behavior and support integration with tools like GX Works2.

> Note: This spec assumes the existence of a complete VM specification (e.g., `melsec_vm_specification_v_1.md` in this repo) that details opcodes and semantics for FX ladder execution. :contentReference[oaicite:0]{index=0}

---

## Scope

- Target host environments: **Linux and Windows x86/x64**.
- JIT Engine: Generates and executes native code at runtime.
- Execution model must preserve the PLC scan cycle semantics.
- Integration with simulator IO model and scheduler.

---

## Requirements

### Functional Requirements

1. **Bytecode Loader**
   - Load FX PLC bytecode file format.
   - Validate format and version.
   - Pre‑parse structural control flow.

2. **Semantic IR Builder**
   - Convert loaded bytecode into an intermediate representation (IR).
   - IR should abstract VM instructions and control flow.

3. **JIT Compiler**
   - Translate IR into native machine code using dynamic code generation.
   - Use code generation backends such as LLVM OR asmJIT / DynASM.
   - Maintain ability to fallback to interpreter or hybrid mode.

4. **Execution Engine**
   - Manage runtime states (registers, memory images, timers, counters).
   - Implement scan cycle semantics consistent with FX PLC cycle.
   - Integrate with asynchronous IO and external events.

5. **Debug & Diagnostics**
   - Support stepping, breakpoints, and state inspection.
   - Provide integration points for simulator frontend.

---

## Architecture

┌───────────────────────────────────────────┐
│ Host Platform (Linux/Windows) │
│ ┌─────────────────────────────────────┐ │
│ │ FX PLC Simulator JIT VM │ │
│ │ │ │
│ │ Bytecode Parser -> VM IR │ │
│ │ │ │
│ │ IR → Native Code JIT Compiler │ │
│ │ │ │
│ │ Native Code Cache & Dispatcher │ │
│ │ │ │
│ │ Execution Control & Scheduler │ │
│ └─────────────────────────────────────┘ │
│ │
│ Simulator IO & Event Subsystem │
└───────────────────────────────────────────┘

---

## Execution Model

The FX PLC operates in **scan cycles**:
1. Read inputs.
2. Execute program logic.
3. Update outputs.
4. Update timers/counters.

This JIT runtime must preserve this model while executing translated code efficiently.

### JIT Code Cache Management

- **Block Granularity** — compile basic blocks or functions.
- **Invalidation** — manage changes e.g., IO affect control flow.
- **Fallback** — interpret blocks where necessary.

---

## JIT Backend

### LLVM Backend (Preferred)

- Use LLVM ORC or MCJIT APIs for code generation.
- Manage MemoryProtection for RWX pages.
- Use LLVM optimization passes (O1, O2, O3) for performance.

### Alternative Backends

- **asmJIT**
  - Lightweight, no external dependencies.
  - Emit native machine instructions directly.
- **DynASM**
  - Used widely for embedded language interpreters.

---

## Integration Requirements

1. **Simulator IO API**
   - Interfaces for external input changes and PLC output effects.

2. **Debug Hooks**
   - Support for breakpoints, nested viewer integration.

3. **Performance Monitoring**
   - Track hotspots and trace JIT compilation overhead.

---

## Test & Conformance

A comprehensive test suite should validate:
- Correctness of JIT generated code against reference interpreter.
- Conformance with VM specification semantics.
- Integration tests with real FX PLC sample bytecode.

---

## Deliverables

- JIT VM runtime library in C++.
- Build system (CMake).
- Simulator executable.
- Test suite with sample programs.

