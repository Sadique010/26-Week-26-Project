# Week 09 — Viscous Flow and Boundary Layer Theory

![Week 09 concept illustration](../assets/week-09.svg)

**Project:** Boundary Layer Development Simulator  
**Programme position:** Week 9 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Viscosity and the no-slip condition create a boundary layer near solid surfaces. Boundary layer behaviour affects skin-friction drag, transition and flow separation.

## 2. Project goal

Build a flat-plate boundary-layer analysis tool using classical laminar and turbulent correlations, and visualise boundary-layer growth and velocity profiles.

## 3. Concepts to understand

### 1. Viscosity and no-slip condition

Understand shear stress, velocity gradients, dynamic viscosity and the fluid velocity condition at a stationary wall.

### 2. Reynolds number

Interpret the ratio of inertial to viscous effects and select characteristic length and velocity consistently.

### 3. Boundary-layer properties

Study boundary-layer thickness, displacement thickness, momentum thickness and velocity profiles.

### 4. Laminar and turbulent flow

Understand transition, differences in velocity profiles, skin friction and the implications for drag.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Calculate Reynolds number along a flat plate.
- [ ] Implement suitable classical laminar flat-plate boundary-layer correlations.
- [ ] Implement an appropriate turbulent correlation and state its range of applicability.
- [ ] Generate velocity profiles at selected downstream positions.
- [ ] Plot boundary-layer thickness and local skin-friction trends.
- [ ] Compare laminar and turbulent estimates and explain the role of transition assumptions.

## 5. Mathematical foundations

Velocity gradients, dimensional analysis, empirical correlations and introductory differential-equation concepts.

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

A boundary-layer simulator with profile plots, thickness trends, correlation references and a limitations section.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Reynolds number uses consistent characteristic quantities and units.
- [ ] Correlation validity ranges are documented.
- [ ] Laminar and turbulent models are not mixed without a stated transition assumption.
- [ ] Plots show physically sensible downstream growth.
- [ ] The student can explain the no-slip condition and why boundary layers affect drag.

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
