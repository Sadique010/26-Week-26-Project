# Week 16 — Aircraft Flight Dynamics

![Week 16 concept illustration](../assets/week-16.svg)

**Project:** Aircraft Flight Dynamics Simulator  
**Programme position:** Week 16 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aircraft move in three dimensions and have translational and rotational motion. A flight dynamics model describes how forces and moments change the aircraft's position, velocity and attitude.

## 2. Project goal

Implement a documented six-degree-of-freedom rigid-body simulation at an educational level, beginning with clearly defined coordinate frames and simplified force/moment models.

## 3. Concepts to understand

### 1. Coordinate frames

Define body and Earth/inertial frames, axis conventions and transformations between frames.

### 2. Six degrees of freedom

Represent three translational and three rotational degrees of freedom and identify the aircraft state variables.

### 3. Equations of motion

Understand Newton–Euler translational and rotational equations, moments of inertia and external forces.

### 4. Numerical simulation

Set initial conditions, integrate the state equations and assess time-step and model behaviour.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Choose and document a consistent body-axis and Earth-axis convention.
- [ ] Represent position, velocity, attitude and angular rates in a state vector.
- [ ] Implement coordinate transformations appropriate to the chosen attitude representation.
- [ ] Implement translational and rotational rigid-body equations with gravity and simplified external forces/moments.
- [ ] Integrate the equations using a suitable numerical method.
- [ ] Run basic test manoeuvres and plot trajectory, attitude, velocity and angular rates.

## 5. Mathematical foundations

Vector and matrix algebra, coordinate transformations, differential equations, rigid-body mechanics and numerical integration.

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

A basic 6-DOF aircraft dynamics simulator with documented equations, test cases, plots and limitations.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Coordinate conventions and units are unambiguous.
- [ ] The state equations are documented and independently checked.
- [ ] Simple no-force or constant-force test cases behave as expected.
- [ ] Attitude representation and singularity limitations are discussed.
- [ ] The student can explain how forces affect translation and moments affect rotation.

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
