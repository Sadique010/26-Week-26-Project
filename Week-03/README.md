# Week 03 — Aerospace Flight Physics

![Week 03 concept illustration](../assets/week-03.svg)

**Project:** Aircraft Flight Physics Simulator  
**Programme position:** Week 3 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

An aircraft's motion is governed by the forces acting on it. Lift, drag, thrust and weight determine whether it accelerates, maintains a steady condition, climbs or descends.

## 2. Project goal

Build a simplified two-dimensional aircraft force and motion simulator that makes the four principal forces visible and shows how changes in those forces affect motion.

## 3. Concepts to understand

### 1. Newton's laws

Understand inertia, net force, acceleration and action-reaction, with emphasis on Newton's second law.

### 2. Four forces of flight

Define lift, drag, thrust and weight, including their directions and physical origins.

### 3. Kinematics

Represent position, velocity and acceleration as time-dependent quantities.

### 4. Force equilibrium

Distinguish steady flight from accelerating flight and analyse simplified climb and descent conditions.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define a simplified aircraft state including mass, position and velocity.
- [ ] Represent thrust, drag, lift and weight as forces with clearly defined directions.
- [ ] Resolve forces into the chosen coordinate axes.
- [ ] Calculate net force and acceleration at each time step.
- [ ] Integrate the equations of motion for simple scenarios such as level acceleration, climb and descent.
- [ ] Plot the aircraft trajectory, velocity and force vectors, and compare balanced and unbalanced cases.

## 5. Mathematical foundations

Newton's second law, vector components, trigonometry, force equilibrium and numerical integration.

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

A two-dimensional flight-physics simulator with scenario controls, force diagrams, motion plots and an explanation of model assumptions.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The coordinate convention and force directions are documented.
- [ ] A balanced-force test produces zero acceleration within numerical tolerance.
- [ ] Changing mass or thrust produces physically explainable changes.
- [ ] The simulation distinguishes force balance from constant velocity correctly.
- [ ] The student can explain each force and the limitations of the simplified model.

## 9. Suggested tools

Python, NumPy, Matplotlib.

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
