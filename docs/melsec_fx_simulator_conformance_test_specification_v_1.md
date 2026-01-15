# MELSEC FX Simulator Conformance Test Specification v1.0

> **Status**: Draft
>
> **Purpose**: This document defines a systematic conformance test framework for validating a MELSEC FX–compatible ladder simulator against the execution semantics and behavior decisions defined in companion specifications.

---

## 1. Objectives

The conformance test framework aims to:

- Verify behavioral compatibility with MELSEC FX PLCs
- Detect regressions in simulator execution behavior
- Provide objective, reproducible validation results
- Support multiple FX profiles (FX, FX2N, FX3U, etc.)

Conformance is defined in terms of **observable device state evolution per scan**.

---

## 2. Normative References

This specification is normative with respect to:

- *MELSEC FX Ladder Execution Semantics Specification*
- *MELSEC FX Simulator Behavior Gap and Decision Log*

The reference VM specification is informational only.

---

## 3. Fundamental Test Model

Each conformance test case is defined by the tuple:

```
<TestProgram, InitialState, InputTrace, ExpectedTrace>
```

Where:

- **TestProgram**: Ladder program under test
- **InitialState**: Initial device state before scan 0
- **InputTrace**: Time-ordered input changes
- **ExpectedTrace**: Expected device states after each scan

---

## 4. Scan-Oriented Validation Principle

### 4.1 Scan as the Atomic Time Unit

- All validation is performed at scan boundaries
- Sub-scan timing is explicitly ignored
- Timer advancement is expressed in number of scans

This aligns with FX PLC observable behavior.

---

## 5. Device State Classification

### 5.1 Observable Devices

- X (input image)
- Y (output image)
- M, S (internal relays)
- T, C completion flags

### 5.2 Internal State (Non-observable)

- Timer accumulated value
- Counter current count
- VM internal registers

Only observable devices participate in conformance checks.

---

## 6. Test Program Categories

### 6.1 Basic Logic Tests

- NO / NC contact evaluation
- AND / OR / parallel branch behavior
- RLO reset between networks

### 6.2 Output Semantics Tests

- OUT vs SET / RST
- Multiple writes in one scan
- Y read-after-write

### 6.3 Timer Tests

- TON activation and reset
- Retentive timer behavior
- Scan-time dependency

### 6.4 Counter Tests

- Rising edge detection
- Reset precedence

### 6.5 STL Tests

- Step activation and masking
- Transition timing
- Output suppression

### 6.6 MC / MCR Tests

- Output masking
- Nested MC regions

---

## 7. Input Trace Definition

Input traces are defined as a sequence of scan-indexed events:

```
scan 0: X0=0, X1=0
scan 3: X0=1
scan 7: X0=0
```

Input values persist until changed by a subsequent event.

---

## 8. Expected Trace Definition

Expected traces specify observable device states at the end of each scan:

```
scan 0: Y0=0, M0=0
scan 1: Y0=0, M0=1
scan 2: Y0=1, M0=1
```

Partial traces are permitted; unspecified devices are ignored.

---

## 9. Pass / Fail Criteria

A test case passes if:

- For all specified scans
- All specified observable device values match the expected trace

Any mismatch constitutes a failure.

---

## 10. Profile-Based Testing

### 10.1 FX Profile Selection

Each test may specify a target profile:

- FX
- FX2N
- FX3U

Profile selection affects:

- Timer resolution
- Retentive device masks
- STL behavior differences

---

## 11. Automation and Tooling Expectations

A compliant simulator SHOULD support:

- Batch execution of test cases
- Deterministic scan stepping
- Export of device state traces

The test framework SHOULD be implementable in:

- Python
- C/C++
- CI pipelines

---

## 12. Regression Strategy

- All discovered bugs must result in a new test case
- Test cases must be immutable once accepted
- Behavior changes require updating the Decision Log

---

## 13. Example Test Case (Illustrative)

**Program**:
- X0 → TON T0 (3 scans)
- T0 → Y0

**Input Trace**:
- scan 0: X0=1

**Expected Trace**:
- scan 0: Y0=0
- scan 1: Y0=0
- scan 2: Y0=1

---

## 14. Conformance Statement

A simulator may claim:

> *"MELSEC FX Ladder Execution Semantics v1.0 – Conformant"*

Only if all mandatory test cases pass under the declared profile.

---

## Appendix A: Repository Structure Recommendation

```
/spec
  semantics.md
  reference-vm.md
  behavior-gap.md
  conformance-test.md
/tests
  logic/
  timer/
  counter/
  stl/
```

