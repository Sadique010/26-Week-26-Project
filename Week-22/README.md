# Week 22 — Aerospace Control Systems

![Week 22 concept illustration](../assets/week-22.svg)

**Project:** Aircraft Pitch Autopilot Simulator  
**Programme position:** Week 22 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

An aircraft control system uses feedback to make the aircraft follow a desired attitude despite disturbances. A PID controller is a useful starting point for understanding feedback control.

## 2. Project goal

Build a simplified pitch-control simulation that models aircraft response, implements a PID controller, and compares controller settings and disturbance rejection.

## 3. Concepts to understand

### 1. Control-system fundamentals

Understand open-loop and closed-loop systems, feedback, reference commands and error signals.

### 2. Dynamic system modelling

Represent a simplified aircraft pitch response using differential equations or a transfer function.

### 3. PID control

Implement proportional, integral and derivative actions and understand their individual effects.

### 4. Control performance

Measure rise time, overshoot, settling time and steady-state error, and investigate stability limitations.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Choose and document a simple pitch-axis plant model.
- [ ] Simulate the open-loop response to a command or disturbance.
- [ ] Implement a discrete or continuous PID controller.
- [ ] Tune gains systematically and compare responses.
- [ ] Introduce a disturbance and assess rejection performance.
- [ ] Plot reference, output, control effort and error, and discuss actuator saturation or integral windup if included.

## 5. Mathematical foundations

Differential equations, Laplace-transform concepts, transfer functions, numerical integration and feedback equations.

Do not treat this as a list of equations to copy. Define every variable, use consistent SI units, understand the assumptions and work through at least one example by hand.

## 6. Engineering assumptions and scope

Before implementation, write down:
- The physical model being represented.
- The assumptions that make the model manageable.
- The initial and boundary conditions, where relevant.
- The operating range in which the model is expected to be useful.
- Important physical effects that are not included.

The model must not be presented as more accurate or comprehensive than its assumptions allow.

## 7. Expected deliverable

An interactive or configurable pitch-autopilot simulator with controller comparisons and performance metrics.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The plant model and its limitations are documented.
- [ ] The controller is tested against a step command.
- [ ] Control effort and tracking error are both shown.
- [ ] Performance metrics are calculated consistently.
- [ ] The student can explain how each PID term changes system behaviour.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional python-control.

Use only the tools that help answer the engineering problem. Python should remain the primary environment for calculations and custom modelling.

## 10. Required project evidence

Before marking this week complete, add:
- A clear explanation of the physical concepts.
- Governing equations with variable definitions and units.
- At least one worked hand calculation.
- Source code and instructions to run it.
- Simulation plots or other relevant outputs.
- Verification / validation evidence appropriate to the model.
- A concise engineering interpretation and limitations section.

## 11. Documentation

Record your learning and results in [`documentation.md`](documentation.md).

---

**Engineering standard:** A project is not complete merely because the program runs. You must understand what it calculates, why the method is appropriate, how its output was checked and where its results should not be trusted.
