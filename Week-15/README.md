# Week 15 — Aircraft Static Stability and Trim

![Week 15 concept illustration](../assets/week-15.svg)

**Project:** Aircraft Longitudinal Stability and Trim Analysis  
**Programme position:** Week 15 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

An aircraft's longitudinal stability depends on how aerodynamic forces and moments change when its pitch attitude or angle of attack is disturbed. Trim describes a condition in which the relevant forces and moments balance.

## 2. Project goal

Build a simplified longitudinal stability and trim calculator using documented aerodynamic coefficient models and investigate the influence of centre-of-gravity location.

## 3. Concepts to understand

### 1. Aircraft reference points

Understand centre of gravity, aerodynamic centre, centre of pressure and the reference point used for moments.

### 2. Pitching moment

Calculate moments about the centre of gravity and understand pitching-moment coefficients and tail contributions.

### 3. Static stability

Interpret the sign of the pitching-moment slope, neutral point and static margin in a simplified longitudinal model.

### 4. Aircraft trim

Solve simplified force and moment equilibrium for a trimmed condition and investigate elevator effects.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define a simplified wing-tail aircraft model and document coefficient assumptions.
- [ ] Calculate the centre-of-gravity position for a selected mass distribution.
- [ ] Implement a pitching-moment model as a function of angle of attack and control deflection.
- [ ] Calculate static margin using a documented neutral-point model.
- [ ] Solve for a simplified trim condition.
- [ ] Move the centre of gravity and compare stability and trim results.

## 5. Mathematical foundations

Moments, derivatives of aerodynamic coefficients, linearisation and nonlinear equation solving.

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

A longitudinal stability and trim application with parameter studies and a report explaining the model assumptions.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] All reference points and moment sign conventions are defined.
- [ ] Static margin is calculated using consistent reference lengths.
- [ ] Trim is checked by evaluating force and moment residuals.
- [ ] Centre-of-gravity changes produce explainable trends.
- [ ] The student can distinguish static stability from dynamic stability.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional aerodynamic coefficient data.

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
