# MELSEC FX Simulator Test Case DSL Specification v1.0

> **Status**: Draft
>
> **Purpose**: This document defines a declarative test case description format (DSL) for MELSEC FX ladder simulator conformance testing, as defined in the *Conformance Test Specification v1.0*.
>
> **Design Goals**:
> - Human-readable and diff-friendly
> - Easy to generate and parse
> - Independent of simulator implementation language

---

## 1. File Structure

Each test case is described in a single YAML or JSON document. YAML is the recommended format.

```
/testcases
  logic/basic_and.yaml
  timer/ton_basic.yaml
  stl/step_transition.yaml
```

---

## 2. Top-Level Schema

```yaml
id: string                # Unique test identifier
profile: FX | FX2N | FX3U

description: string

program:
  format: ladder-ir | gx-export | textual
  source: |
    ... ladder description ...

initial_state:
  M: { M0: 0, M1: 1 }
  Y: { Y0: 0 }
  T: { T0: 0 }
  C: { C0: 0 }

input_trace:
  - scan: 0
    X: { X0: 0 }
  - scan: 3
    X: { X0: 1 }

expected_trace:
  - scan: 0
    Y: { Y0: 0 }
  - scan: 2
    Y: { Y0: 1 }
```

---

## 3. Identification Fields

### 3.1 id

- Globally unique identifier
- Recommended format: `<category>.<feature>.<index>`

Example:
```
id: timer.ton.basic_01
```

---

### 3.2 profile

Specifies the target FX behavior profile.

Valid values:
- FX
- FX2N
- FX3U

---

## 4. Program Definition

### 4.1 program.format

Defines how the ladder program is expressed:

- `ladder-ir`: Simulator-native intermediate representation
- `gx-export`: GX Developer exported format
- `textual`: Simplified textual ladder notation

---

### 4.2 program.source

Multiline string containing the ladder program.

Example (textual):
```
LD X0
AND X1
OUT Y0
```

---

## 5. Initial State Definition

### 5.1 initial_state

Defines device values before scan 0.

Rules:
- Unspecified devices default to 0
- Retentive behavior depends on profile

Supported device classes:
- X (optional)
- Y
- M
- S
- T
- C

---

## 6. Input Trace Definition

### 6.1 input_trace

A list of scan-indexed input changes.

Rules:
- Scans are zero-based
- Values persist until changed
- Only X devices are allowed

Example:
```yaml
input_trace:
  - scan: 0
    X: { X0: 0 }
  - scan: 5
    X: { X0: 1 }
```

---

## 7. Expected Trace Definition

### 7.1 expected_trace

Defines expected observable device values at end of specified scans.

Rules:
- Only observable devices may be asserted
- Missing devices are ignored
- Missing scans are ignored

Supported device classes:
- Y
- M
- S
- T
- C

Example:
```yaml
expected_trace:
  - scan: 1
    Y: { Y0: 0 }
  - scan: 3
    Y: { Y0: 1 }
```

---

## 8. Partial and Negative Tests

### 8.1 Partial Assertions

Tests may assert only a subset of devices.

---

### 8.2 Expected Failure (Optional Extension)

```yaml
expect:
  result: fail
  reason: "Illegal instruction placement"
```

---

## 9. Timing and Scan Control

- Simulator must expose deterministic scan stepping
- Scan time is logical, not real-time
- Timer progression is scan-based

---

## 10. Validation Rules

A test case is invalid if:

- Required fields are missing
- Scan indices are not monotonic
- Non-X devices appear in input_trace

Invalid test cases must be rejected before execution.

---

## 11. Example: Complete Test Case

```yaml
id: logic.and_or.basic_01
profile: FX

description: AND / OR precedence test

program:
  format: textual
  source: |
    LD X0
    AND X1
    OR X2
    OUT Y0

initial_state:
  Y: { Y0: 0 }

input_trace:
  - scan: 0
    X: { X0: 1, X1: 0, X2: 0 }
  - scan: 1
    X: { X2: 1 }

expected_trace:
  - scan: 0
    Y: { Y0: 0 }
  - scan: 1
    Y: { Y0: 1 }
```

---

## Appendix A: JSON Compatibility

The YAML schema is directly mappable to JSON without semantic changes.

---

## Appendix B: Extension Points

Future extensions may include:

- Analog devices (D registers)
- Performance assertions
- Randomized input fuzzing

