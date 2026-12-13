# Week 19 — Nozzle Design and Performance

![Week 19 concept illustration](../assets/week-19.svg)

**Project:** Converging-Diverging Nozzle Design Simulator  
**Programme position:** Week 19 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A converging-diverging nozzle accelerates gas by converting pressure and thermal energy into directed kinetic energy. Its performance depends on area ratio, upstream stagnation conditions and back pressure.

## 2. Project goal

Develop a quasi-one-dimensional ideal-gas nozzle simulator that calculates area–Mach relationships, choking and nozzle operating conditions.

## 3. Concepts to understand

### 1. Nozzle geometry

Understand converging and diverging sections, throat area, exit area and area ratio.

### 2. Choked flow

Understand sonic conditions at the throat, critical pressure ratio and the limiting mass-flow behaviour.

### 3. Area–Mach relationship

Solve the quasi-one-dimensional isentropic area–Mach relation and distinguish subsonic and supersonic branches.

### 4. Nozzle operating conditions

Distinguish ideally expanded, underexpanded and overexpanded operation and calculate momentum and pressure thrust contributions.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Generate a simple converging-diverging nozzle area profile.
- [ ] Implement the ideal-gas area–Mach relation and a numerical solver for both branches.
- [ ] Calculate throat conditions and choked mass flow for selected stagnation conditions.
- [ ] Calculate exit Mach number, pressure, temperature and velocity for a selected area ratio.
- [ ] Compare exit pressure with back pressure and classify the idealised operating condition.
- [ ] Plot area, Mach number and thermodynamic properties along the nozzle.

## 5. Mathematical foundations

Conservation of mass and energy, isentropic gas relations, nonlinear root finding and quasi-one-dimensional flow.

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

A nozzle geometry and performance simulator with property distributions, operating-condition comparisons and validation cases.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The quasi-one-dimensional and isentropic assumptions are stated.
- [ ] Subsonic and supersonic area–Mach roots are handled correctly.
- [ ] Choked-flow calculations are checked independently.
- [ ] Pressure thrust is included or explicitly excluded with justification.
- [ ] The student can explain how back pressure affects nozzle operation.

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
