# Week 23 — Orbital Mechanics

![Week 23 concept illustration](../assets/week-23.svg)

**Project:** Satellite Orbital Mechanics Simulator  
**Programme position:** Week 23 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A satellite's motion is governed primarily by gravity. Orbital mechanics uses Newtonian dynamics and conservation laws to describe circular and elliptical trajectories and transfers between orbits.

## 2. Project goal

Build a two-body orbital simulator that calculates basic orbital properties, propagates trajectories and demonstrates a simplified Hohmann transfer.

## 3. Concepts to understand

### 1. Gravitational mechanics

Understand universal gravitation, gravitational parameter, inertial frames and the two-body approximation.

### 2. Orbital velocity and energy

Calculate circular velocity, escape velocity, specific orbital energy and use the vis-viva equation.

### 3. Kepler's laws

Understand elliptical orbits, orbital period, angular momentum conservation and orbital geometry.

### 4. Orbital manoeuvres

Calculate idealised Hohmann transfer delta-v and understand the assumptions behind impulsive manoeuvres.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Implement Earth gravitational parameter and basic orbital calculations.
- [ ] Calculate circular orbit velocity and period for selected altitudes.
- [ ] Propagate a two-body orbit numerically and visualise circular and elliptical cases.
- [ ] Calculate orbital elements for a selected state vector if within scope.
- [ ] Implement the idealised two-impulse Hohmann transfer between circular coplanar orbits.
- [ ] Compare numerical propagation with analytical orbital properties and discuss perturbations omitted from the model.

## 5. Mathematical foundations

Newtonian mechanics, vector differential equations, conic sections, conservation of energy and angular momentum.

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

An orbital mechanics application with trajectory plots, orbital-property calculations and a Hohmann transfer analysis.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The two-body assumptions and coordinate frame are stated.
- [ ] Circular orbit velocity and period are checked analytically.
- [ ] Numerical propagation conserves energy and angular momentum approximately within expected numerical error.
- [ ] Hohmann transfer delta-v calculations are independently checked.
- [ ] The student can explain why real orbits deviate from the two-body idealisation.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional poliastro or Skyfield for comparisons.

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
