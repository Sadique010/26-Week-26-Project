# Week 17 — Engineering Thermodynamics and Gas Turbine Cycles

![Week 17 concept illustration](../assets/week-17.svg)

**Project:** Gas Turbine Thermodynamic Cycle Simulator  
**Programme position:** Week 17 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Gas turbine engines convert energy through compression, heat addition and expansion. The Brayton cycle provides a useful idealised foundation for understanding gas turbine performance.

## 2. Project goal

Build an ideal Brayton-cycle calculator that evaluates state properties, work transfers and thermal efficiency, then compare ideal cycle behaviour across compressor pressure ratios.

## 3. Concepts to understand

### 1. Thermodynamic properties

Understand pressure, temperature, specific volume, internal energy, enthalpy and specific heat.

### 2. First law of thermodynamics

Apply energy conservation to closed systems and steady-flow control volumes, distinguishing heat and work.

### 3. Thermodynamic processes

Understand isentropic compression/expansion and constant-pressure heat addition, including ideal-gas assumptions.

### 4. Brayton cycle

Model compressor, combustor and turbine processes and calculate ideal thermal efficiency and net work.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define air properties and the ideal-gas assumptions used in the model.
- [ ] Calculate the four ideal Brayton-cycle state points for a selected pressure ratio and inlet condition.
- [ ] Calculate compressor work, turbine work, heat addition and net work per unit mass.
- [ ] Calculate ideal thermal efficiency.
- [ ] Plot the cycle on appropriate temperature–entropy or pressure–specific-volume diagrams, stating any plotting simplifications.
- [ ] Sweep compressor pressure ratio and discuss the effect on cycle performance.

## 5. Mathematical foundations

Energy balances, ideal-gas relationships, specific heats, isentropic relations and algebraic manipulation.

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

A Brayton-cycle simulator with state tables, cycle diagrams, performance plots and a technical explanation.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The four thermodynamic processes are identified correctly.
- [ ] Energy balances are internally consistent.
- [ ] All assumptions, including constant specific heats if used, are stated.
- [ ] Results are checked against an independent calculation or trusted reference.
- [ ] The student can explain why an ideal cycle differs from a real gas turbine.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional CoolProp for property comparisons.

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
