# COEN 320 — Midterm Study Plan

> **Exam:** March 9, 2026 | **Duration:** 60 min | **Aids:** One 8.5×11 single-sided crib sheet + calculator
>
> **Coverage:** All material up to and including Priority-Driven Scheduling (Chapters 0–6)

---

## How to Use This Guide

This plan is organized by chapter. Each chapter lists:

1. **Topics** — what you need to know
2. **Question Types** — the kinds of problems to expect
3. **Key Formulas** — what to put on your crib sheet

Time budget for a ~4-hour study session is suggested at the bottom.

---

## Chapter 1: Introduction to Real-Time Systems

### Topics

- **What "real-time" actually means**: predictable (not just fast). Internal time must match the external time scale.
- **Embedded systems**: microcomputer embedded in a larger system for dedicated services (sensors → processor → actuators).
- **Functional requirements**: data collection (state variables) and direct digital control (actuating variables, control cycles).
- **Concurrency**: multiple tasks executing "simultaneously", each with its own control rate (multirate systems). RTOS scheduler is deterministic, not fair.
- **Task vocabulary**:
  - **Release time** — when a task becomes available
  - **Deadline** — when execution must finish
  - **Response time** = completion time − release time
  - **Tardiness** = max(0, completion time − deadline)
- **Hard vs. soft deadlines** — three perspectives:
  1. *Functional criticality*: hard = fatal fault on miss; soft = undesirable but tolerable
  2. *Usefulness of late results*: hard = drops abruptly to zero; soft = degrades gradually
  3. *Deterministic vs. probabilistic*: hard = never miss; soft = miss with acceptably low probability
- **RTOS vs. general-purpose OS**: RTOS enforces time-based process execution, provides time-related API, deterministic scheduling, resource management under timing constraints.
- **Predictability factors**: workload, processor power, RTOS support, priorities, scheduling algorithm, communication infrastructure.
- **Safety & reliability**: reliability = operation without failure; safety = freedom from accidents.

### Question Types

| Type | Example |
|------|---------|
| Definition / Short answer | "Define hard real-time vs. soft real-time." |
| True/False | "Real-time means the system must be as fast as possible." (False) |
| Classification | "Is a pacemaker hard or soft RT? Justify." |
| Compare & contrast | "Explain the three perspectives on hard vs. soft deadlines." |
| Conceptual | "Give an example where an early response is as bad as a late one." |

### Key Formulas

```
Response Time = Completion Time − Release Time
Tardiness     = max(0, Completion Time − Deadline)
```

---

## Chapter 2: Timers and Counters

### Topics

- **Causes of kernel rescheduling**: hardware interrupt, kernel call (e.g., `sleep()`, `MsgSendv()`), fault/exception.
- **Task types**: periodic (regular intervals), aperiodic (event-driven, no min inter-arrival), sporadic (event-driven, min inter-arrival time, hard deadline).
- **Sleep/wake-up procedure** (6 steps):
  1. Thread calls `sleep()`
  2. C library makes kernel call to put thread on hold
  3. Thread moved from RUNNING to waiting queue
  4. A timer is started
  5. Kernel receives regular hardware interrupts from clock
  6. Thread put back onto READY queue when sleep time elapses
- **time-of-day variable**: OS-maintained, incremented by clock ISR every tick; wake-up variables queued and sorted.
- **Free-running binary counter**: increments on each pulse; overflow triggers interrupt.
- **Prescaler**: divides base clock frequency by 2^N before feeding to counter.
- **Capture register**: latches counter value on external event; generates interrupt.
- **Three problems with precise wake-up**:
  1. *Timing resolution* — sleep time may not be a multiple of the tick
  2. *Concurrency* — task placed at end of READY queue behind others
  3. *Clock jitter* — sleep requests are asynchronous to clock source

### Question Types

| Type | Example |
|------|---------|
| Calculation | "Given 8 MHz clock, 3-bit prescaler, 16-bit counter: find interrupt interval." |
| Capture register calc | "Capture reads 0x304D. Clock = 8 MHz, prescaler = 3 bits. Find elapsed time." |
| Hex-to-decimal conversion | "Convert 0xC17E to decimal, then compute elapsed time." |
| Short answer | "List the 6 steps of sleep/wake-up." / "Name 3 reasons wake-up isn't precise." |
| Conceptual | "What is the role of a prescaler?" |

### Key Formulas

```
Effective Frequency = f_clock / 2^N            (N = prescaler bits)
Tick Period         = 1 / f_effective
Interrupt Interval  = 2^B / f_clock            (B = counter bits)
Max Measurable Time = (2^B − 1) × tick_period
Elapsed Time        = captured_count / f_effective
```

**Worked example template:**
- f_clock = 33 MHz, prescaler = 4 bits, capture = 0xC17E
- f_eff = 33×10⁶ / 2⁴ = 2,062,500 Hz
- 0xC17E = 49,534
- Elapsed = 49,534 / 2,062,500 = **0.024 s = 24 ms**

---

## Chapter 4: Reference Model of Real-Time Systems

### Topics

- **Three components of the reference model**: workload model, resource model, scheduler.
- **Task characterization**: temporal, functional, resource, interconnection parameters.
- **Periodic task model notation**:
  - Full: `T_i = (Φ_i, p_i, e_i, D_i)` — phase, period, execution time, relative deadline
  - Simplified: `T_i = (p_i, e_i, D_i)` when phase = 0
  - Further simplified: `T_i = (p_i, e_i)` when phase = 0 AND D_i = p_i
- **Hyperperiod**: `H = LCM(p_1, p_2, ..., p_n)` — the schedule repeats after one hyperperiod.
- **Number of instances per hyperperiod**: `N = Σ(H / p_i)`
- **Utilization**: per-task `u_i = e_i / p_i`; total `U = Σ u_i`
- **Precedence constraints**: directed acyclic graph G = (J, <); predecessor/successor relations.
- **Modeling sporadic tasks as periodic**: period = min inter-arrival time, execution = max execution time (worst-case).

### Question Types

| Type | Example |
|------|---------|
| Calculation | "Compute H, number of instances, and U for a given task set." |
| Modeling | "A sporadic task has inter-arrival ∈ [8,12] and exec ∈ [2,4]. Model it as periodic." |
| Diagram | "Draw the precedence graph for these task dependencies." |
| Conceptual | "Why do we only need to analyze one hyperperiod?" |

### Key Formulas

```
H = LCM(p_1, p_2, ..., p_n)
N = Σ (H / p_i)   for all tasks
u_i = e_i / p_i
U   = Σ u_i
```

---

## Chapter 5: Clock-Driven Scheduling ⭐ HIGH PRIORITY

### Topics

- **Core idea**: scheduling decisions at pre-determined time instants, computed offline, stored as a dispatching table `(t_k, T(t_k))`.
- **Frames**: fixed-length intervals; major cycle = H, minor cycle = f.
- **Three constraints for frame size f**:
  - **C1**: `f ≥ max{e_i}` — frame fits the largest task
  - **C2**: `H mod f = 0` — frame divides the hyperperiod evenly
  - **C3**: `2f − GCD(p_i, f) ≤ D_i` for all i — at least one frame boundary between release and deadline
- **Steps to build a cyclic schedule**:
  1. Compute H = LCM of all periods
  2. List candidate frame sizes (divisors of H that satisfy C1)
  3. Check C3 for each candidate → pick valid f
  4. Build the frame-by-frame schedule table
- **Task slicing**: when no valid frame size exists, split large tasks into sub-tasks to satisfy constraints. Minimize slices.
- **Aperiodic task handling**:
  - *Slack-time scheduling*: run aperiodic tasks in idle time. Slack = f − (time used by periodic tasks in frame).
  - *Slack stealing*: push periodic tasks to the end of their frames, run aperiodic tasks in freed-up time at the beginning. Better response time.
- **Sporadic task acceptance test**:
  1. Decision at start of frame k+1
  2. Sum available slack in frames before deadline
  3. If slack ≥ execution time → Accept; else → Reject
- **Pros**: simple, no deadlock, low overhead, easy to validate.
- **Cons**: inflexible, all tasks must be known a priori, modification may require full reschedule.

### Question Types

| Type | Example |
|------|---------|
| Frame size calculation (VERY LIKELY) | "Given tasks, find H, then determine valid frame sizes using C1/C2/C3." |
| Schedule construction | "Build the schedule table for one hyperperiod." |
| Task slicing | "No valid f exists. Slice the offending task and redo." |
| Aperiodic + slack | "Aperiodic A arrives at t=2.5 with exec=3.5. Show when it runs in slack time." |
| Slack stealing | "Redo the above with slack stealing. Compare response times." |
| Sporadic acceptance | "Sporadic S arrives at t=7 with deadline=20, exec=0.8. Accept or reject?" |

### Key Formulas

```
H = LCM(p_1, ..., p_n)

C1: f ≥ max{e_i}
C2: H mod f = 0
C3: 2f − GCD(p_i, f) ≤ D_i   for all tasks i

Slack in frame k = f − x_k   (x_k = periodic work in frame k)
```

---

## Chapter 6: Priority-Driven Scheduling ⭐⭐ HIGHEST PRIORITY

### Topics

- **Core idea**: online, event-driven. Highest-priority ready task runs. Decisions at task release, resource release, or priority change.
- **Assumptions**: independent tasks, preemptive, no self-suspension, unlimited priority levels.

#### Fixed-Priority Algorithms

- **Rate-Monotonic (RM)**: shorter period = higher priority. Optimal among fixed-priority for D_i = p_i.
- **Deadline-Monotonic (DM)**: shorter relative deadline = higher priority. More general (handles D_i ≠ p_i). DM = RM when D_i = p_i.

#### RM Schedulability Test (Utilization Bound)

- Sufficient but **NOT** necessary.
- If `U ≤ n(2^(1/n) − 1)` → guaranteed schedulable.
- If `U >` bound → **inconclusive** (might still be schedulable — use TDA).
- Common values: n=2 → 0.828, n=3 → 0.780, n→∞ → ln(2) ≈ 0.693.

#### Time Demand Analysis (TDA) — Exact Test for RM

- Based on the **critical instant** (all higher-priority tasks release simultaneously).
- Time demand function for task T_i:
  ```
  w_i(t) = e_i + Σ_{j=1}^{i-1} ⌈t/p_j⌉ × e_j
  ```
- T_i is schedulable iff `w_i(t) ≤ t` for some `t ∈ (0, p_i]`.
- Test at scheduling points: multiples of higher-priority periods within [0, p_i], plus p_i itself.

#### Dynamic-Priority Algorithms

- **Earliest Deadline First (EDF)**: earliest absolute deadline = highest priority. **Optimal** on uniprocessor. Schedulable iff `U ≤ 1.0`.
- **Least Slack Time First (LST)**: slack = deadline − current_time − remaining_exec. Smaller slack = higher priority. Re-evaluated at each release.

#### Aperiodic Task Scheduling

- **Background**: lowest priority, runs in idle time. No harm to periodic tasks but worst response time.
- **Polling Server** T_s = (p_s, e_s): periodic task that services aperiodic queue. Budget **lost** if queue empty at poll time.
- **Deferrable Server** T_ds = (p_s, e_s): **preserves budget** until used or period expires. Can service aperiodic tasks anytime within the period. Better response time than polling.

#### Practical Factors

- **Nonpreemptivity**: causes priority inversion. Blocking time b_i(np).
- **Self-suspension**: task waits for I/O. Blocking time b_i(ss).
- **Context switches**: each task instance → 2 context switches. Adjusted exec time: e_i' = e_i + 2×CS.

### Question Types

| Type | Example |
|------|---------|
| RM Gantt chart (VERY LIKELY) | "Draw the RM schedule from 0 to H for these tasks." |
| EDF Gantt chart (VERY LIKELY) | "Draw the EDF schedule from 0 to H." |
| RM utilization bound test | "Compute U, compare with bound, conclude." |
| TDA step-by-step (VERY LIKELY) | "Compute w_i(t) at all scheduling points. Is T_3 schedulable?" |
| RM fails, EDF works | "Show task set not schedulable by RM (via TDA) but schedulable by EDF (U ≤ 1)." |
| Polling vs. Deferrable server | "Draw schedule with polling server. Redo with deferrable. Compare response times." |
| LST calculation | "Compute slack for each task at time t. Who runs?" |
| Context switch adjustment | "Add 2×CS to each exec time. Re-check schedulability." |

### Key Formulas

```
RM Utilization Bound:  U_RM(n) = n(2^(1/n) − 1)
   n=2: 0.828    n=3: 0.780    n→∞: ln(2) ≈ 0.693

TDA:  w_i(t) = e_i + Σ_{j<i} ⌈t/p_j⌉ · e_j
   Schedulable iff w_i(t) ≤ t for some t ∈ (0, p_i]

EDF Bound:  U ≤ 1.0  (necessary AND sufficient)

LST Slack:  slack = deadline − current_time − remaining_execution

Context Switch Adjusted:  e_i' = e_i + 2 × CS

Polling Server: budget lost if queue empty at replenishment
Deferrable Server: budget preserved until used or period ends
```

---

## Tutorials 2–4: QNX Programming (Lower Priority for Exam)

These are mostly programming/lab-oriented. Know the **concepts**, not the code.

### Tutorial 2 — Processes & Threads
- Process = passive container (memory, resources). Threads = active executors sharing address space.
- `pthread_create`, `pthread_join`, joinable vs. detached threads.
- Passing arguments to threads via `void *arg`.

### Tutorial 3 — Timers
- Timer workflow: create → set notification → configure timing → start.
- `timer_create()`, `timer_settime()`, `itimerspec` (it_value = initial delay, it_interval = period).
- One-shot (it_interval = 0) vs. periodic.
- Notification methods: SIGEV_PULSE, SIGEV_SIGNAL, SIGEV_THREAD.

### Tutorial 4 — Interprocess Communication
- QNX synchronous message passing: `MsgSend()` blocks until `MsgReply()`.
- Server: `name_attach` → `MsgReceive` loop → `MsgReply` → `name_detach`.
- Client: `name_open` → `MsgSend` → `name_close`.

---

## Master Formula Sheet (for your crib sheet)

```
═══════════════════════════════════════════════════
TIMERS & COUNTERS
═══════════════════════════════════════════════════
f_eff = f_clock / 2^N                     (prescaler)
Tick  = 1 / f_eff
Interrupt Interval = 2^B / f_clock        (counter overflow)
Elapsed Time = count / f_eff

═══════════════════════════════════════════════════
TASK MODEL
═══════════════════════════════════════════════════
T_i = (Φ_i, p_i, e_i, D_i)
H = LCM(p_1, ..., p_n)
N = Σ (H / p_i)
u_i = e_i / p_i       U = Σ u_i

═══════════════════════════════════════════════════
CLOCK-DRIVEN SCHEDULING
═══════════════════════════════════════════════════
C1: f ≥ max{e_i}
C2: H mod f = 0
C3: 2f − GCD(p_i, f) ≤ D_i  ∀i
Slack = f − x_k

═══════════════════════════════════════════════════
PRIORITY-DRIVEN SCHEDULING
═══════════════════════════════════════════════════
RM: shorter period → higher priority
DM: shorter relative deadline → higher priority
EDF: earliest absolute deadline → highest priority
LST: slack = d − t − x_remaining

RM Bound:    U ≤ n(2^(1/n) − 1)
  n=2: 0.828   n=3: 0.780   n→∞: 0.693

TDA:  w_i(t) = e_i + Σ_{j<i} ⌈t/p_j⌉ · e_j
  Schedulable iff ∃ t ∈ (0, p_i] : w_i(t) ≤ t

EDF Bound:  U ≤ 1.0  (exact)

e_i' = e_i + 2·CS   (context switch adjustment)
═══════════════════════════════════════════════════
```

---

## Recommended Study Schedule (~4 hours)

| Time | Block | What to Do |
|------|-------|------------|
| 0:00–0:20 | **Ch1 Review** | Read through definitions above. Make sure you can explain hard vs. soft RT (3 perspectives), task vocabulary (release, deadline, response, tardiness). Quick. |
| 0:20–0:50 | **Ch2 Timer Calculations** | Redo Assignment 1 Q6 and Q7 from scratch. Practice prescaler → effective freq → elapsed time. Practice interrupt interval calculation. Do 2–3 variants. |
| 0:50–1:10 | **Ch4 Reference Model** | Compute H, N, U for 2–3 task sets from tutorials. Practice drawing precedence graphs. Know the sporadic → periodic modeling rule (min period, max exec). |
| 1:10–2:00 | **Ch5 Clock-Driven** ⭐ | This is where you spend serious time. Redo Tutorial 5 Q1 (all 5 sub-problems of frame size selection). Then redo Assignment 2 Q3 (frame size with slicing) and Q4 (full schedule + aperiodic + slack stealing). Practice the acceptance test from Assignment 2 Q5. |
| 2:00–2:10 | **Break** | Walk around. Hydrate. |
| 2:10–3:10 | **Ch6 Priority-Driven** ⭐⭐ | Most important. Redo Tutorial 6 Q1 (draw RM and EDF Gantt charts). Redo Tutorial 6 Q2 (TDA for all 3 sub-problems). Redo Tutorial 6 Q3 (polling vs. deferrable server). These are your most likely exam problems. |
| 3:10–3:30 | **Crib Sheet** | Copy the Master Formula Sheet above onto your 8.5×11. Add any worked examples that help you remember the process (e.g., one TDA example, one frame-size example). |
| 3:30–3:50 | **Weak Spots** | Go back to whichever topic felt shakiest and do one more problem. |
| 3:50–4:00 | **Final Scan** | Skim the Tutorials 2–4 concepts (threads, timers, IPC) — just the vocabulary, not the code. Verify crib sheet is complete. |

---

## Top 10 Most Likely Exam Problems

| # | Problem Type | Source to Practice |
|---|-------------|-------------------|
| 1 | **TDA step-by-step** — compute w_i(t), check schedulability under RM | Tutorial 6 Q2, Assignment 2 concepts |
| 2 | **Draw RM schedule** (Gantt chart for one hyperperiod) | Tutorial 6 Q1a |
| 3 | **Draw EDF schedule** (Gantt chart for one hyperperiod) | Tutorial 6 Q1b |
| 4 | **Frame size selection** — compute H, check C1/C2/C3 | Tutorial 5 Q1, Assignment 2 Q3 |
| 5 | **Build clock-driven schedule table** + aperiodic in slack | Tutorial 5 Q2, Assignment 2 Q4 |
| 6 | **Timer calculation** — prescaler, effective freq, elapsed time | Assignment 1 Q6, Q7 |
| 7 | **Polling server vs. deferrable server** — draw schedule, compare | Tutorial 6 Q3 |
| 8 | **Sporadic task acceptance test** in clock-driven context | Assignment 2 Q5 |
| 9 | **Hyperperiod + utilization** computation | Assignment 2 Q2 |
| 10 | **Hard vs. soft RT definitions** + task classification | Assignment 1 Q1, Q2, Q3 |
