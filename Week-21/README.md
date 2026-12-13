# Week 21 — Aerospace Heat Transfer and Thermal Protection

![Week 21 concept illustration](../assets/week-21.svg)

**Project:** Aerospace Thermal Protection System Simulator  
**Programme position:** Week 21 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aerospace components experience heating from conduction, convection and radiation. A thermal protection system limits heat transfer to sensitive internal structures.

## 2. Project goal

Build a one-dimensional transient heat-conduction model for a simplified heat-shield slab with configurable material properties and an imposed external thermal boundary condition.

## 3. Concepts to understand

### 1. Heat-transfer mechanisms

Distinguish conduction, convection and radiation and understand when each mechanism is important.

### 2. Thermal material properties

Understand thermal conductivity, density, specific heat and thermal diffusivity.

### 3. Transient heat conduction

Formulate the one-dimensional heat equation and understand initial and boundary conditions.

### 4. Thermal protection

Compare insulation/material configurations, temperature gradients and internal temperature limits.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Select and document material properties from traceable sources.
- [ ] Derive or document the one-dimensional transient heat equation.
- [ ] Implement a finite-difference solver with suitable initial and boundary conditions.
- [ ] Apply a prescribed external heat-flux or convection boundary condition and explain its meaning.
- [ ] Compare internal temperature histories for multiple materials or thicknesses.
- [ ] Perform a grid/time-step sensitivity check and discuss omitted physics such as ablation and chemistry.

## 5. Mathematical foundations

Energy balances, partial differential equations, finite differences, thermal diffusivity and numerical stability.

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

A thermal protection analysis application with temperature histories, material comparisons and a limitations report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Material properties and units are documented.
- [ ] Boundary conditions represent a clearly defined physical scenario.
- [ ] The numerical scheme's stability requirements are checked.
- [ ] Results are tested against a simple analytical or benchmark case where possible.
- [ ] The student does not present this conduction model as a complete atmospheric-entry aerothermodynamics simulation.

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
