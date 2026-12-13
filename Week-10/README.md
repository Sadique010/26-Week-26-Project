# Week 10 — Introduction to Numerical Fluid Mechanics

![Week 10 concept illustration](../assets/week-10.svg)

**Project:** Numerical PDE Solver and Fluid Diffusion Simulator  
**Programme position:** Week 10 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Many fluid and heat-transfer problems are governed by partial differential equations that cannot be solved analytically for arbitrary conditions. Numerical methods approximate these equations on a computational grid.

## 2. Project goal

Implement finite-difference solvers for simple one-dimensional advection and diffusion problems, then extend one case to two dimensions and study accuracy and stability.

## 3. Concepts to understand

### 1. Partial differential equations

Distinguish ODEs and PDEs and identify spatial variables, time, dependent variables and physical meaning.

### 2. Finite difference method

Discretise derivatives using forward, backward and central difference approximations on a grid.

### 3. Stability and convergence

Understand time-step restrictions, grid resolution, numerical error and convergence under refinement.

### 4. Transport equations

Model diffusion and advection and interpret how each term changes a transported quantity.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Derive finite-difference approximations for the selected PDEs.
- [ ] Implement a one-dimensional diffusion solver with documented initial and boundary conditions.
- [ ] Implement a one-dimensional advection solver using a suitable explicit scheme.
- [ ] Extend the diffusion solver to a two-dimensional domain.
- [ ] Vary spatial grid size and time step and record stability and error behaviour.
- [ ] Compare against analytical solutions for cases where a known solution is available.

## 5. Mathematical foundations

Partial derivatives, Taylor-series reasoning, finite differences, PDEs and numerical stability concepts.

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

A small numerical PDE solver library with reproducible test cases, animations or plots and a convergence study.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The discretised equations are documented, not just copied into code.
- [ ] Initial and boundary conditions are explicit.
- [ ] The chosen numerical scheme's stability restrictions are discussed.
- [ ] Grid and time-step refinement results are recorded.
- [ ] At least one result is compared with an analytical solution or trusted benchmark.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional SciPy.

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
