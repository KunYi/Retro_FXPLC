# MELSEC FX Simulator Behavior Gap and Decision Log v1.0

> **Status**: Simulator Design Record
>
> **Purpose**: This document enumerates behavior gaps, ambiguities, and undocumented rules encountered when implementing a MELSEC FX–compatible ladder simulator. For each item, an explicit simulator decision is recorded.
>
> **Normative Basis**: Official MELSEC FX Programming Manuals and observed GX Developer / GX Works behavior.

---

## 1. Scope and Philosophy

Official MELSEC FX documentation specifies instruction syntax and typical usage, but omits or under-specifies certain execution behaviors. A simulator must make deterministic choices in these areas.

This document:
- Identifies such gray areas
- Records chosen simulator behavior
- Provides rationale aligned with real PLC behavior where possible

---

## 2. Scan Cycle–Related Ambiguities

### 2.1 Multiple Writes to the Same Y Device in One Scan

**Observation**:
- Manuals do not specify precedence when multiple OUT/SET/RST instructions target the same Y within one scan.

**GX / Real PLC Behavior**:
- Later networks override earlier ones.

**Simulator Decision**:
- Last write in program order wins.

---

### 2.2 Reading Y After Writing Y in the Same Scan

**Observation**:
- Manuals are ambiguous whether Y reads return image or physical state.

**GX / Real PLC Behavior**:
- Reads reflect the output image updated during the scan.

**Simulator Decision**:
- Y reads return the current output image value.

---

## 3. Timer-Related Gray Areas

### 3.1 Timer Resolution

**Observation**:
- FX timers are documented in time units but scan dependency is not precisely defined.

**GX / Real PLC Behavior**:
- Timer increments are scan-based with resolution determined by PLC model.

**Simulator Decision**:
- Timer increments once per scan using a configurable scan-time parameter.

---

### 3.2 TON Reset Timing

**Observation**:
- Exact reset timing when RLO goes FALSE is unclear.

**GX / Real PLC Behavior**:
- TON resets immediately when RLO is FALSE.

**Simulator Decision**:
- Reset timer accumulation at the instruction execution point when RLO == FALSE.

---

## 4. Counter-Related Ambiguities

### 4.1 Edge Detection Basis

**Observation**:
- Manuals describe rising-edge counting but not the sampling mechanism.

**GX / Real PLC Behavior**:
- Edge detection is scan-based.

**Simulator Decision**:
- Rising edge detected when RLO was FALSE in previous scan and TRUE in current scan.

---

### 4.2 Counter Reset Priority

**Observation**:
- Interaction between count and reset in the same scan is unspecified.

**GX / Real PLC Behavior**:
- Reset takes precedence.

**Simulator Decision**:
- If reset condition is TRUE, counter is cleared regardless of count condition.

---

## 5. STL (Step Ladder) Ambiguities

### 5.1 Execution of Non-Active Steps

**Observation**:
- Manuals state inactive steps are not executed, but do not specify side effects.

**GX / Real PLC Behavior**:
- Logic is skipped; outputs are not updated.

**Simulator Decision**:
- Skip execution entirely; force RLO = FALSE; suppress all output instructions.

---

### 5.2 Step Transition Timing

**Observation**:
- Whether transitions affect the current or next network is not explicit.

**GX / Real PLC Behavior**:
- Transitions take effect immediately after evaluation.

**Simulator Decision**:
- Activate/deactivate steps immediately; affects subsequent networks in the same scan.

---

## 6. MC / MCR Region Ambiguities

### 6.1 Logic Evaluation Inside Disabled MC Region

**Observation**:
- Manuals emphasize output disable, but logic evaluation is unclear.

**GX / Real PLC Behavior**:
- Logic is evaluated; outputs are masked.

**Simulator Decision**:
- Evaluate logic normally; suppress output writes.

---

### 6.2 Nested MC Regions

**Observation**:
- Nesting rules are not fully specified.

**GX / Real PLC Behavior**:
- Nested MC behaves as logical AND of enable conditions.

**Simulator Decision**:
- Maintain MC enable stack; output enabled only if all active MC conditions are TRUE.

---

## 7. Instruction Ordering and Structural Constraints

### 7.1 Illegal Instruction Placement

**Observation**:
- Some instruction placements are rejected by GX tools but not documented.

**GX / Real PLC Behavior**:
- Program is invalid and will not compile.

**Simulator Decision**:
- Reject such programs at load/compile time.

---

## 8. Device Retention Across Power Cycles

### 8.1 Retentive Devices

**Observation**:
- Retention rules vary by device type and PLC configuration.

**GX / Real PLC Behavior**:
- M, S, T, C retention is model- and parameter-dependent.

**Simulator Decision**:
- Provide configurable retention masks per device class.

---

## 9. Divergence from Cycle-Accurate Hardware Behavior

The simulator does not attempt to model:

- Exact instruction execution timing
- Hardware interrupt latency
- I/O module update delays

Behavioral equivalence is defined solely by observable device states per scan.

---

## 10. Change Log

- v1.0: Initial behavior gap and decision record

---

## Appendix A: Usage in Validation and Compliance

This document should be:

- Version-controlled alongside the simulator source code
- Referenced in validation reports
- Updated whenever simulator behavior is modified

