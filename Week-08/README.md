# Week 08 — Fundamental Fluid Mechanics

![Week 08 concept illustration](../assets/week-08.svg)

**Project:** Fluid Flow Analysis and Venturi Simulator  
**Programme position:** Week 8 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Fluid mechanics describes how liquids and gases behave at rest and in motion. Conservation of mass and energy provide the basis for many preliminary aerospace flow calculations.

## 2. Project goal

Create a flow analysis application for a simplified Venturi tube that calculates changes in area, velocity and pressure and explains the assumptions behind the equations.

## 3. Concepts to understand

### 1. Fluid properties

Understand density, dynamic and kinematic viscosity, compressibility and Newtonian-fluid behaviour.

### 2. Fluid statics

Study pressure, hydrostatic pressure variation, pressure head and Pascal's principle.

### 3. Continuity equation

Apply conservation of mass to relate density, area and velocity for steady flow.

### 4. Bernoulli equation

Understand pressure, kinetic and elevation terms, energy conservation and the assumptions of the ideal equation.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Create functions for fluid properties and unit conversions.
- [ ] Calculate hydrostatic pressure for a selected fluid and depth.
- [ ] Model a Venturi with specified inlet and throat areas.
- [ ] Use continuity to calculate velocity changes for steady flow.
- [ ] Use Bernoulli's equation for a suitable idealised case and calculate pressure changes.
- [ ] Compare ideal predictions with a case that includes a stated loss coefficient, if time permits.

## 5. Mathematical foundations

Conservation of mass, energy equations, algebra and pressure-head relationships.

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

A Venturi and fundamental fluid mechanics calculator with clearly labelled assumptions and plots.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Mass flow is conserved in the ideal steady-flow model.
- [ ] Pressure and velocity trends are physically consistent for the chosen geometry.
- [ ] Bernoulli assumptions are stated and limitations are explained.
- [ ] At least one hand-calculated case is used for verification.
- [ ] The student can distinguish static pressure, dynamic pressure and total pressure.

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
