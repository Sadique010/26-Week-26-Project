# Week 18 — Compressible Flow and Shock Waves

![Week 18 concept illustration](../assets/week-18.svg)

**Project:** Compressible Flow and Shock Wave Calculator  
**Programme position:** Week 18 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

At sufficiently high speeds, density changes become important and compressible-flow relationships must be used. Shock waves cause abrupt changes in pressure, temperature, density and velocity.

## 2. Project goal

Create a compressible-flow calculator for isentropic relations, normal shocks and introductory oblique-shock analysis, with clearly stated perfect-gas assumptions.

## 3. Concepts to understand

### 1. Mach number

Define speed of sound and Mach number and distinguish subsonic, transonic, supersonic and hypersonic regimes.

### 2. Isentropic flow

Calculate stagnation-to-static temperature, pressure and density relationships for ideal isentropic flow.

### 3. Normal shocks

Apply conservation of mass, momentum and energy across a normal shock and calculate downstream properties.

### 4. Oblique shocks

Understand shock angle, flow deflection, Mach angle and weak/strong solution branches for ideal-gas flow.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Implement speed-of-sound and Mach-number calculations.
- [ ] Implement perfect-gas isentropic property ratios.
- [ ] Implement normal-shock relations and verify limiting or reference cases.
- [ ] Implement an oblique-shock theta-beta-Mach solver using numerical root finding.
- [ ] Plot upstream and downstream property changes over selected Mach numbers.
- [ ] Document the perfect-gas, calorically perfect and inviscid assumptions and the limitations of the model.

## 5. Mathematical foundations

Algebra, trigonometry, conservation equations, nonlinear root finding and gas-dynamic relationships.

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

A compressible-flow calculator with isentropic, normal-shock and introductory oblique-shock modules and verification plots.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The gas model and specific-heat ratio assumptions are explicit.
- [ ] Normal-shock outputs satisfy the implemented conservation relationships within tolerance.
- [ ] Oblique-shock solver handles valid solution branches and reports invalid inputs.
- [ ] Reference cases are checked against a trusted gas-dynamics source.
- [ ] The student can explain why stagnation properties behave differently across a shock.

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
