# Week 12 — Engineering Mechanics and Structural Loading

![Week 12 concept illustration](../assets/week-12.svg)

**Project:** Aircraft Wing Load Analysis Tool  
**Programme position:** Week 12 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

An aircraft wing carries aerodynamic loads and transfers them through its structure to the fuselage. Understanding reactions, shear force and bending moment is a prerequisite for structural sizing.

## 2. Project goal

Model a simplified wing as a cantilever beam and calculate support reactions, shear-force distribution and bending-moment distribution under multiple load cases.

## 3. Concepts to understand

### 1. Statics

Apply force and moment equilibrium and draw free-body diagrams for structural members.

### 2. Distributed loads

Represent uniform and varying loads and convert distributed loading into resultant forces where appropriate.

### 3. Shear force and bending moment

Understand internal shear and moment, sign conventions and the relationships between load, shear and moment.

### 4. Cantilever beams

Model fixed and free ends, support reactions and the effect of different loading distributions.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define a consistent beam coordinate and sign convention.
- [ ] Create uniform and linearly varying distributed load cases.
- [ ] Calculate support reactions using equilibrium equations.
- [ ] Numerically or analytically determine shear-force and bending-moment distributions.
- [ ] Plot loading, shear and bending moment on aligned axes.
- [ ] Compare a selected load case with a hand solution or a trusted beam-analysis reference.

## 5. Mathematical foundations

Statics, moments, integration, differentiation and piecewise functions.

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

A wing-beam loading calculator with free-body diagrams, load cases, shear/moment plots and verification.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The free-body diagram and sign convention are explicit.
- [ ] Force and moment equilibrium close within numerical tolerance.
- [ ] Shear and moment diagrams are consistent with the applied loading.
- [ ] Maximum bending moment is identified and checked.
- [ ] The student can explain how aerodynamic loading becomes internal structural loading.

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
