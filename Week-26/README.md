# Week 26 — Integrated Aerospace Vehicle Simulation

![Week 26 concept illustration](../assets/week-26.svg)

**Project:** Multidisciplinary Aerospace Vehicle Design and Simulation Environment  
**Programme position:** Week 26 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aerospace vehicle performance emerges from interactions between aerodynamics, structures, propulsion, flight dynamics and control. Analysing each subsystem independently is not enough to understand the complete design.

## 2. Project goal

Integrate selected validated models from the previous projects into one parameter-driven analysis environment for the UAV designed in Week 25. The integrated model should expose subsystem inputs and outputs, run mission-level scenarios and support design trade studies.

## 3. Concepts to understand

### 1. Multidisciplinary engineering

Understand aerodynamic, structural, propulsion and flight-dynamics subsystems and how design choices affect more than one discipline.

### 2. Model integration

Define subsystem interfaces, inputs, outputs, units, reference conditions and data exchange.

### 3. Engineering optimisation

Choose design variables, objective functions and constraints and conduct a defensible trade study.

### 4. Verification and validation

Distinguish code verification from physical validation and perform sensitivity, uncertainty and reference comparisons.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Choose a clearly bounded set of subsystem models from earlier weeks and document their validity ranges.
- [ ] Define a common aircraft configuration and shared parameter file.
- [ ] Create explicit interfaces between aerodynamic, propulsion, structural and flight-dynamics models.
- [ ] Run an integrated mission or flight-condition scenario and record subsystem outputs.
- [ ] Perform sensitivity analysis on selected design variables such as mass, wing area or propulsion assumptions.
- [ ] Run an optimisation or structured trade study with explicit objectives and constraints.
- [ ] Verify model interfaces, compare subsystem outputs with their standalone versions and document uncertainty and limitations.
- [ ] Create a dashboard or visual report that communicates the integrated design.

## 5. Mathematical foundations

Coupled algebraic models, numerical integration, optimisation, sensitivity analysis, uncertainty concepts and engineering verification.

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

An integrated educational aerospace vehicle analysis environment with reusable code, model interfaces, scenario results, design trade studies and a final multidisciplinary report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The integrated project uses traceable models from earlier work rather than unrelated placeholder outputs.
- [ ] Subsystem interfaces, units and assumptions are documented.
- [ ] Standalone and integrated outputs are compared for consistency.
- [ ] At least one sensitivity or design trade study is completed.
- [ ] Verification and validation evidence is presented separately.
- [ ] The student can explain the system-level consequences of a design change and defend the final design within the model's limitations.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib, FreeCAD and selected open-source tools from earlier weeks.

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
