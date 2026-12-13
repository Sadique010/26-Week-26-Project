# Week 02 — Mathematical Modelling of Aerospace Systems

![Week 02 concept illustration](../assets/week-02.svg)

**Project:** Aerospace Mathematical Modelling and Visualisation Toolkit  
**Programme position:** Week 2 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aerospace engineering uses mathematical models to describe motion and physical behaviour. Before building complex simulations, an engineer must understand vectors, derivatives, integrals, ordinary differential equations and numerical integration.

## 2. Project goal

Create a small Python toolkit that performs basic vector operations, numerically differentiates and integrates functions, and solves simple motion problems using more than one numerical method.

## 3. Concepts to understand

### 1. Vectors and coordinate systems

Distinguish scalars and vectors; calculate components, magnitude, direction, addition and subtraction in Cartesian coordinates.

### 2. Differentiation and integration

Interpret derivatives as rates of change and integrals as accumulated quantities; connect position, velocity and acceleration.

### 3. Ordinary differential equations

Understand dependent and independent variables, first- and second-order ODEs, initial conditions and physical state.

### 4. Numerical integration

Implement Euler and a Runge–Kutta method, study time-step size, numerical error and differences from analytical solutions.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Implement vector magnitude, addition, subtraction, dot product and component conversion.
- [ ] Create numerical differentiation and integration functions and test them on functions with known analytical results.
- [ ] Model one-dimensional free fall and two-dimensional projectile motion.
- [ ] Solve the same initial-value problem using Euler and fourth-order Runge–Kutta methods.
- [ ] Vary the time step and measure how the numerical solution changes.
- [ ] Present plots comparing analytical and numerical solutions where analytical solutions are available.

## 5. Mathematical foundations

Trigonometry, vectors, derivatives, definite integrals, first-order ODEs and introductory numerical methods.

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

A reusable aerospace-oriented numerical modelling toolkit with example notebooks or scripts, tests and comparison plots.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Vector operations pass hand-calculated test cases.
- [ ] Numerical differentiation and integration are tested against known functions.
- [ ] Euler and Runge–Kutta implementations are independently identifiable and documented.
- [ ] The effect of time-step size is demonstrated quantitatively.
- [ ] The student can explain what an initial condition is and why numerical solutions contain error.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional SymPy for symbolic checks.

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
