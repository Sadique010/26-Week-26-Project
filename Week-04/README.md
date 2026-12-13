# Week 04 — Airfoil Geometry and Aerodynamic Fundamentals

![Week 04 concept illustration](../assets/week-04.svg)

**Project:** NACA Airfoil Geometry Generator and Analysis Tool  
**Programme position:** Week 4 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Airfoil geometry is a foundational input to aerodynamic analysis. The shape of the upper and lower surfaces, camber and thickness influence how an airfoil interacts with the airflow.

## 2. Project goal

Implement a coordinate generator for selected NACA four-digit airfoils, visualise their geometry, calculate key geometric properties and export coordinates for later aerodynamic analysis.

## 3. Concepts to understand

### 1. Airfoil geometry

Identify leading edge, trailing edge, chord line, chord length, camber line, thickness and upper/lower surfaces.

### 2. NACA four-digit designation

Interpret maximum camber, location of maximum camber and maximum thickness from the four-digit designation.

### 3. Thickness and camber distributions

Implement the standard analytical distributions and understand how they combine to form upper and lower surface coordinates.

### 4. Geometric comparison

Compare symmetric and cambered airfoils and understand how geometry changes without prematurely assuming aerodynamic performance.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Study the standard NACA four-digit geometry equations and document their variables and assumptions.
- [ ] Implement a function that accepts a four-digit designation and chord length.
- [ ] Generate upper- and lower-surface coordinates using a chosen chordwise point distribution.
- [ ] Plot NACA 0012, 2412 and 4412 or other selected profiles on equal scales.
- [ ] Calculate maximum thickness and maximum camber and their chordwise locations.
- [ ] Export coordinate files in a format suitable for an external aerodynamic tool.

## 5. Mathematical foundations

Coordinate geometry, polynomial expressions, trigonometry and numerical sampling.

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

A NACA four-digit airfoil generator with plots, geometric comparisons, coordinate export and validation against reference coordinates.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The designation is parsed correctly and invalid inputs are rejected.
- [ ] The generated geometry has a documented coordinate convention and chord normalisation.
- [ ] Symmetric airfoils have zero camber within numerical tolerance.
- [ ] Maximum thickness and camber are checked against the requested designation.
- [ ] Coordinate files can be imported into a compatible external tool.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional XFOIL/XFLR5 for later use.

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
