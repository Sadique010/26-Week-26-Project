# Week 11 — Build Your First CFD Solver

![Week 11 concept illustration](../assets/week-11.svg)

**Project:** Two-Dimensional Incompressible Flow Solver  
**Programme position:** Week 11 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Incompressible fluid motion is described by conservation of mass and momentum. A CFD solver approximates these governing equations over a computational domain.

## 2. Project goal

Build an educational solver for the lid-driven cavity benchmark using a documented pressure-velocity solution approach, then compare its flow field with recognised benchmark results.

## 3. Concepts to understand

### 1. Navier–Stokes equations

Understand conservation of mass and momentum, incompressible assumptions and the physical meaning of convection, pressure and viscous terms.

### 2. Pressure-velocity coupling

Understand why pressure enforces incompressibility and how a pressure-correction or pressure-Poisson approach updates velocity.

### 3. Computational domain

Create a grid and define initial conditions, no-slip walls and the moving lid boundary condition.

### 4. CFD solution process

Study iterative solution, residuals, convergence, grid sensitivity and benchmark validation.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Write down the governing incompressible continuity and momentum equations.
- [ ] Define a two-dimensional cavity grid and implement boundary conditions.
- [ ] Choose and document a numerical pressure-velocity algorithm appropriate to the project scope.
- [ ] Implement iterative updates for velocity and pressure.
- [ ] Visualise velocity vectors, streamlines, pressure and vorticity.
- [ ] Run selected Reynolds-number cases and compare centreline velocity profiles with benchmark data.

## 5. Mathematical foundations

PDEs, finite differences, numerical linear algebra, iterative methods and conservation laws.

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

A self-written educational incompressible CFD solver with source code, benchmark plots, convergence evidence and a technical report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The numerical method and its assumptions are explained.
- [ ] Boundary conditions are implemented and tested.
- [ ] Residual or convergence criteria are reported.
- [ ] Grid sensitivity is investigated.
- [ ] Results are compared with a recognised lid-driven cavity benchmark; limitations are clearly stated.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib; optional benchmark data and ParaView for visualisation.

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
