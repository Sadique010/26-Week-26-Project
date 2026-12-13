# Week 05 — Airfoil Aerodynamics and Lift Generation

![Week 05 concept illustration](../assets/week-05.svg)

**Project:** Airfoil Aerodynamic Performance Simulator  
**Programme position:** Week 5 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

An airfoil produces aerodynamic forces through its interaction with the surrounding flow. Its performance depends on angle of attack, flow conditions and geometry, and simplified theories have limits.

## 2. Project goal

Build an airfoil analysis application that combines theoretical lift estimates with trusted aerodynamic polar data, calculates dimensional lift and drag, and clearly distinguishes theoretical predictions from measured or higher-fidelity results.

## 3. Concepts to understand

### 1. Pressure distribution

Understand static pressure, pressure coefficient, pressure differences and how pressure contributes to aerodynamic force.

### 2. Angle of attack

Define the angle between chord line and relative airflow; understand its effect on lift and the onset of stall.

### 3. Lift and drag coefficients

Understand coefficient definitions, dynamic pressure, reference area and the distinction between coefficients and forces.

### 4. Thin airfoil theory

Study circulation, the Kutta condition and idealised lift slope, including assumptions such as attached, incompressible, inviscid flow.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Implement dynamic pressure and lift/drag force calculations with explicit units and reference area.
- [ ] Implement the thin-airfoil lift-slope relationship within its assumptions.
- [ ] Import or obtain suitable airfoil polar data from a recognised tool or source.
- [ ] Plot lift coefficient, drag coefficient and lift-to-drag ratio against angle of attack.
- [ ] Compare theoretical estimates with the selected polar data.
- [ ] Identify where the theoretical model diverges and explain why stall and viscous effects require more detailed modelling.

## 5. Mathematical foundations

Pressure coefficient, dimensional analysis, dynamic pressure, circulation concepts and coefficient-based force equations.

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

An airfoil performance application that displays theoretical and reference aerodynamic behaviour and includes a comparison report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The program distinguishes theoretical predictions from external polar data.
- [ ] All coefficient definitions and reference quantities are documented.
- [ ] Lift and drag forces are checked with hand calculations.
- [ ] Plots identify the source and conditions of the polar data.
- [ ] The student can explain why thin-airfoil theory does not accurately predict stall or all viscous effects.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional XFOIL or XFLR5 and published aerodynamic data.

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
