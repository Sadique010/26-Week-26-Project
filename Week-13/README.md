# Week 13 — Strength of Materials

![Week 13 concept illustration](../assets/week-13.svg)

**Project:** Aircraft Wing Structural Stress and Deflection Calculator  
**Programme position:** Week 13 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A structure must resist applied loads without exceeding allowable stress or deforming beyond acceptable limits. This project connects wing loading to material response.

## 2. Project goal

Build a simplified spar analysis tool that calculates bending stress, beam deflection and a basic factor of safety for selected materials and cross-sections.

## 3. Concepts to understand

### 1. Stress and strain

Distinguish normal and shear stress, normal strain and the stress–strain relationship.

### 2. Material properties

Understand Young's modulus, shear modulus, Poisson's ratio, yield strength and the difference between stiffness and strength.

### 3. Beam bending

Apply the flexure formula, identify the neutral axis and calculate second moment of area.

### 4. Structural deformation

Calculate elastic beam deflection, understand boundary conditions and estimate factor of safety against a stated failure criterion.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define material properties for at least two candidate materials using traceable sources.
- [ ] Implement second moment of area for selected simple cross-sections.
- [ ] Use the Week 12 loading model or a documented load case to calculate bending stress.
- [ ] Calculate beam deflection for a cantilever under a suitable load case.
- [ ] Estimate factor of safety using a stated allowable or yield criterion.
- [ ] Compare material and geometry alternatives and explain the trade-offs.

## 5. Mathematical foundations

Stress–strain relationships, section properties, beam equations and differential equations for deflection.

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

A structural spar calculator with material comparisons, stress and deflection plots, assumptions and a verification report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Material properties and units are sourced and documented.
- [ ] Cross-section properties are checked independently.
- [ ] Stress and deflection are compared with analytical beam solutions.
- [ ] The failure criterion and factor-of-safety definition are explicit.
- [ ] The student can explain why stiffness and strength are different design considerations.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional FreeCAD.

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
