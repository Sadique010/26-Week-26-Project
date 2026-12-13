# Week 06 — Finite Wing Aerodynamics

![Week 06 concept illustration](../assets/week-06.svg)

**Project:** Aircraft Wing Design and Aerodynamic Performance Calculator  
**Programme position:** Week 6 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A real wing has finite span. Tip vortices and downwash create induced drag, and wing geometry affects loading, stall speed and aerodynamic efficiency.

## 2. Project goal

Develop a preliminary wing analysis tool that generates simple planforms and calculates geometric properties, wing loading, stall speed and induced drag using clearly stated finite-wing approximations.

## 3. Concepts to understand

### 1. Wing geometry

Define span, planform area, chord, mean aerodynamic chord and taper ratio.

### 2. Aspect ratio

Calculate aspect ratio and explain how span and area influence induced effects and design trade-offs.

### 3. Induced drag

Understand wingtip vortices, downwash, induced angle of attack, Oswald efficiency factor and induced drag coefficient.

### 4. Wing loading

Relate aircraft weight to wing area and understand its influence on stall speed and operational characteristics.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Create rectangular and tapered wing planform generators.
- [ ] Calculate wing area, aspect ratio, taper ratio and mean aerodynamic chord.
- [ ] Calculate wing loading for a specified aircraft mass and gravitational acceleration.
- [ ] Estimate stall speed using a stated maximum lift coefficient and atmospheric density.
- [ ] Estimate induced drag using a finite-wing approximation and document the efficiency-factor assumption.
- [ ] Compare at least three wing configurations and discuss performance trade-offs.

## 5. Mathematical foundations

Planform geometry, ratios, dynamic pressure, coefficient relationships and algebraic rearrangement.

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

A wing geometry and preliminary performance calculator with planform plots and comparison tables.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Geometric calculations are checked against hand calculations.
- [ ] The reference area and units are consistent.
- [ ] The induced-drag model states its assumptions and is not presented as a complete 3D aerodynamic solution.
- [ ] Stall-speed calculations use clearly stated mass, area, density and lift coefficient.
- [ ] The student can explain why aspect ratio influences induced drag.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional XFLR5.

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
