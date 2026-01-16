# PLC Scheduler Simulation on RTOS

## Overview

This document explains how to simulate a **PLC deterministic scheduler** on a preemptive RTOS using **critical sections, unit-time enforcement, and static priority-based execution**. It clarifies the difference between traditional RTOS scheduling and PLC scheduling, and provides a practical approach to approximate PLC behavior on RTOS.

---

## 1. Design-Time Analysis

**Design-time analysis** is a core principle of PLC task scheduling. It ensures that every task can complete execution within its assigned time slots in the worst-case scenario.

### Key Points

1. Engineer determines for each Task:
   - Period
   - Worst-Case Execution Time (WCET)
   - Static Priority
2. Compute if all tasks are schedulable under worst-case execution conditions.
3. Adjust task periods, priorities, or groupings as necessary.
4. Outcome guarantees:
   - High-priority tasks always execute first.
   - Low-priority tasks still get time to execute.
   - Deterministic execution sequence is preserved.

> **Note:** This analysis is done during design, not at compile-time or runtime.

---

## 2. PLC Priority vs RTOS Priority

| Feature                  | PLC Scheduler                     | RTOS Scheduler                     |
|--------------------------|---------------------------------|----------------------------------|
| Priority type            | Static                           | Static or Dynamic                |
| Preemption               | Run-to-completion per Task       | Can preempt at any point         |
| Determinism              | Fully predictable               | Non-deterministic in general    |
| Task starvation          | Avoided by design-time analysis | May occur unless using priority aging |
| Time-slot allocation     | Priority decides who gets next slot | Priority decides who currently gets CPU |

**Summary:** PLC static priority is primarily a **time-slot allocation mechanism**, not a preemption mechanism like in RTOS.

---

## 3. RTOS-Based PLC Simulation Strategy

To simulate PLC behavior on RTOS:

1. **Unit Time**
   - Define the smallest execution unit (Time Slot / Tick) based on shortest Task period or WCET.
2. **Critical Section (Mutex)**
   - Ensure run-to-completion behavior.
3. **Execution Check**
   - Before entering the critical section:
     - Check if the Task has already executed in the current unit time.
     - If yes → sleep until the next unit time.
     - If no → take the mutex and execute.

### Pseudocode Example (RTOS Simulation)

```c
void plc_task_wrapper(Task* t) {
    uint64_t now = get_unit_time(); // Current simulation unit time

    // Check if Task already executed in this unit
    if (t->last_exec_unit == now) {
        // Sleep until next unit time to simulate PLC time-slot allocation
        uint64_t sleep_duration = get_next_unit_time() - get_current_time();
        rtos_sleep(sleep_duration);
        return;
    }

    // Enter Critical Section to simulate run-to-completion
    take_mutex(plc_kernel_mutex);

    // Record execution for this unit
    t->last_exec_unit = now;

    // Execute the task
    run_all_programs_in_task(t);

    release_mutex(plc_kernel_mutex);
}
```

---

## 4. Behavior Achieved

- Run-to-Completion: Mutex guarantees that a task cannot be interrupted mid-execution.
- Priority-based Insertion: High-priority tasks are executed first at task boundaries.
- Time Slot Simulation: Each task runs at most once per unit time, preventing starvation of low-priority tasks.
- Deterministic Scheduling: Matches PLC static-priority scheduling principles.

---

## 5. Notes and Considerations

- Unit Time Selection: Should be small enough to capture the finest execution granularity.
- Priority: Remains static; only decides order of task execution in the next time slot.
- RTOS Role: Provides CPU scheduling; mutex + unit-time check + static priority → approximates PLC behavior.
- Design-Time Analysis: Critical for guaranteeing schedulability; runtime alone cannot enforce deterministic execution.

---

## 6. Limitation

This RTOS-based simulation method can approximate PLC deterministic scheduling but **cannot fully enforce true PLC schedulability on its own**. Ensuring schedulability requires collaboration with design-time tools such as:

1. Editor / IDE support

	- Automatically insert critical section wrappers, unit-time checks, or rtos_sleep() calls.
	- Provide warnings if Task WCET exceeds unit time or may cause missed execution slots.

2. Compiler / Static Analysis

	- Generate Task wrapper code automatically with proper unit-time enforcement.
	- Support WCET annotations to help verify schedulability.
	- Ensure that high-priority Tasks do not indefinitely block lower-priority Tasks.

> In short, design-time analysis combined with compiler/editor support is required to reliably simulate PLC scheduling behavior in an RTOS environment.

---

## 7. Timeline Diagram

Legend:

- Green: High-Priority Task (run-to-completion, mutex locked)
- Yellow: Low-Priority Task (run-to-completion, mutex locked)
- Unit Time Slots: Smallest execution time units
- Arrows: Execution flow and switch to next task
- Execution per unit enforced to simulate PLC time-slot allocation
