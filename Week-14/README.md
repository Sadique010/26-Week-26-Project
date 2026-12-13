# Week 14 — Finite Element Analysis

![Week 14 concept illustration](../assets/week-14.svg)

**Project:** Build a Finite Element Analysis Solver  
**Programme position:** Week 14 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Complex structures cannot always be analysed with closed-form beam equations. Finite element analysis divides a structure into smaller elements and approximates its response using matrix equations.

## 2. Project goal

Implement a small educational finite element solver, beginning with a one-dimensional axial bar and extending to a beam or simple two-dimensional element if the foundational implementation is correct.

## 3. Concepts to understand

### 1. Finite element fundamentals

Understand nodes, elements, degrees of freedom, meshes and interpolation or shape functions.

### 2. Element stiffness

Derive or implement an element stiffness matrix and understand its dependence on geometry and material properties.

### 3. Assembly and boundary conditions

Assemble local element matrices into a global system, apply supports and loads, and solve for unknown displacements.

### 4. Post-processing and convergence

Recover strain and stress, visualise deformation and study the effect of mesh refinement.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Implement a one-dimensional axial bar element and derive its stiffness matrix.
- [ ] Create a mesh and assemble the global stiffness matrix.
- [ ] Apply boundary conditions and external loads.
- [ ] Solve for nodal displacements and recover element strain and stress.
- [ ] Compare with a hand-calculated axial bar solution.
- [ ] If time and understanding permit, extend to a beam element or simple 2D triangular element and compare with a trusted solver.

## 5. Mathematical foundations

Matrix algebra, linear systems, interpolation, numerical methods and basic continuum mechanics.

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

An educational FEA codebase with element derivation, mesh input, solver, post-processing and validation cases.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The element stiffness formulation is explained and tested.
- [ ] Assembly and boundary-condition handling are verified.
- [ ] The solver reproduces a simple analytical case.
- [ ] Mesh refinement behaviour is documented.
- [ ] Any extension beyond the axial bar is clearly distinguished from the validated core solver.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional CalculiX or another trusted FEA package for comparison.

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
