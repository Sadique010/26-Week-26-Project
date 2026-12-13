# Week 07 — Aircraft Drag and Performance Analysis

![Week 07 concept illustration](../assets/week-07.svg)

**Project:** Complete Aircraft Performance Analysis System  
**Programme position:** Week 7 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aircraft performance depends on the balance between aerodynamic drag, available thrust and aircraft weight. Designers use performance curves to estimate feasible flight conditions.

## 2. Project goal

Build a simplified aircraft performance analysis application that combines drag polar modelling with thrust-required and climb-performance calculations.

## 3. Concepts to understand

### 1. Types of drag

Understand parasite, skin-friction, pressure/form and induced drag, and recognise that a simple model groups complex effects.

### 2. Drag polar

Use a parabolic drag polar to relate lift and drag coefficients and identify zero-lift drag and induced contributions.

### 3. Flight performance

Calculate stall speed, thrust required, minimum drag and maximum lift-to-drag ratio under stated assumptions.

### 4. Performance envelope

Compare thrust available and thrust required, estimate excess power and calculate simplified climb performance.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define an aircraft mass, wing area, atmospheric condition and drag-polar parameters.
- [ ] Calculate lift coefficient required at a range of speeds for level flight.
- [ ] Calculate drag and thrust required across the speed range.
- [ ] Plot drag polar, thrust-required curve and power-required curve.
- [ ] Estimate stall speed and the speed for maximum lift-to-drag ratio.
- [ ] Use a defined thrust-available model to estimate climb capability and identify the model's limitations.

## 5. Mathematical foundations

Quadratic relationships, algebraic optimisation, dynamic pressure, energy rate and numerical root finding.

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

An aircraft performance analysis application with documented inputs, plots, scenario comparisons and an engineering report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The model satisfies lift equals weight for its assumed steady level-flight cases.
- [ ] The drag polar is documented and its coefficients are traceable.
- [ ] Stall speed and selected performance points are checked independently.
- [ ] Thrust-required and thrust-available curves are interpreted correctly.
- [ ] The student can explain how assumptions affect the estimated flight envelope.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib.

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
