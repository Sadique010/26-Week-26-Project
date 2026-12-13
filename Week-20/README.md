# Week 20 — Aircraft Jet Propulsion

![Week 20 concept illustration](../assets/week-20.svg)

**Project:** Complete Turbojet Engine Performance Simulator  
**Programme position:** Week 20 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A turbojet produces thrust by accelerating a flow of air and combustion products. Its components exchange work and energy, and its performance changes with flight conditions and component assumptions.

## 2. Project goal

Build a station-by-station idealised turbojet cycle model that calculates thermodynamic states, component work, nozzle conditions and thrust.

## 3. Concepts to understand

### 1. Engine architecture

Understand the inlet, compressor, combustor, turbine and nozzle and the role of each component.

### 2. Engine thermodynamics

Model compression, heat addition, turbine work extraction and nozzle expansion using energy balances.

### 3. Thrust generation

Apply momentum and pressure thrust terms using consistent station definitions and mass-flow assumptions.

### 4. Engine performance

Calculate specific thrust and appropriate fuel-consumption and efficiency measures, defining each metric carefully.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define engine stations and a consistent station-numbering convention.
- [ ] Specify flight conditions, inlet assumptions, compressor pressure ratio, turbine inlet temperature and component efficiencies if using a non-ideal model.
- [ ] Calculate compressor outlet and combustor outlet conditions.
- [ ] Calculate turbine work balance and nozzle exit conditions.
- [ ] Calculate mass flow and thrust, including pressure thrust where appropriate.
- [ ] Sweep flight speed or design parameters and compare engine performance.

## 5. Mathematical foundations

Steady-flow energy equation, ideal-gas properties, momentum conservation, isentropic efficiency and thermodynamic cycle analysis.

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

A turbojet station-analysis and performance application with state tables, cycle plots and sensitivity studies.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Station numbering and assumptions are documented.
- [ ] Compressor and turbine work balance is checked.
- [ ] Mass-flow and thrust equations use consistent station definitions.
- [ ] The nozzle choking/expansion assumption is stated.
- [ ] Performance metrics are defined and results are checked against an independent simplified calculation.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional CoolProp.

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
