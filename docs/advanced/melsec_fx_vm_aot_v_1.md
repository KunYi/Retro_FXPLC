# Static Translation AOT: FX PLC Bytecode → C/ASM with Embedded Runtime

## Overview

This specification defines a **static translation pipeline** that transforms Mitsubishi FX PLC bytecode into **C or assembly language**, targeting embedded MCUs (e.g., Cortex‑M) using GCC‑ARM toolchains.

Instead of interpreting bytecode at runtime, this translation produces native code that is linked with a lightweight runtime to provide deterministic, high‑performance execution suitable for resource‑constrained devices.

This approach enables:
- Reduced runtime overhead compared to VM interpretation.
- Smaller memory footprint.
- Native binary deployment on embedded platforms.
- Ability to store and replay native execution models compatible with FX PLC semantics.

> The specification leverages the existing VM semantic documentation (e.g., `melsec_vm_specification_v_1.md`). :contentReference[oaicite:1]{index=1}

---

## Goals

1. **AOT Code Generation**
   - Translate FX bytecode to readable and optimizable C/ASM constructs.
   - Maintain semantic equivalence with FX PLC behavior.

2. **Lightweight Runtime**
   - Define a minimal set of APIs to support timer/counter, IO access, data memory.

3. **Resource Embedding**
   - Support embedding the original bytecode as a resource (for back‑compatibility with tools like GX Works2).

4. **Compatibility**
   - Generated code should preserve PLC scan cycle semantics.

---

## Components

### 1. Bytecode Parser

- Input: compiled FX PLC bytecode format.
- Output: parse tree / intermediate representation (IR).

---

### 2. Intermediate Representation (IR)

IR must capture:
- Instruction semantics (arithmetic, logic, branch, control).
- Execution flow (jump, conditional).
- Data memory access patterns.

---

### 3. Code Translation Engine

#### Translation Targets

#### C Target

- Map IR into:
- structured C functions,
- switch‑case dispatch,
- static tables when applicable.

Example pattern:

```c
// VM op XYZ
void op_XYZ(RuntimeCtx *ctx) {
    ctx->D[operand1] = ctx->D[operand2];
}
```

#### Assembly Target

- Directly emit ARM Thumb/Thumb2 ASM.
- Organize basic blocks into .s files.

---

### 4. Runtime Abstraction Layer

The runtime provides essential APIs:

#### IO Abstraction

```c
typedef struct {
    volatile uint32_t *input_base;
    volatile uint32_t *output_base;
} IO_Map;
```

#### Timer / Counter

```c
void timer_update(RuntimeCtx *ctx);
void counter_update(RuntimeCtx *ctx);
```

#### Data Memory

- Support data registers, timers, counters, markers.

---

### 5. Scan Cycle Scheduler

Generated main loop follows:

```c
while(1) {
    read_inputs(&ctx);
    execute_logic(&ctx);
    write_outputs(&ctx);
    update_timers_counters(&ctx);
}
```

This ensures consistency with FX PLC scan semantics.

---

### 6. Embedding Bytecode as Resource

To maintain compatibility with tooling:

- Generate a bytecode blob resource.
- Store it in binary section (.rodata) with symbol.

Example:

```asm
.section .rodata
.global _fx_bytecode_start
_fx_bytecode_start:
    .incbin "program.fxbc"
```

This allows:

- Simulator to verify behavior.
- Tools (e.g., GX Works2) to read back original logic from devices.

---

### 7. Build System

- Use CMake to drive toolchain (GCC‑ARM).
- Provide target configurations for Cortex‑M.

---

### 8. Testing & Validation

Define test cases that:

- Cover instruction semantics.
- Validate timing and scan cycle behavior.
- Compare with official FX PLC execution where possible.

---

## Deliverables

- Bytecode‑to‑C/ASM translator tool.
- Runtime library (C).
- Cortex‑M example project build.
- Test suite with sample programs.
