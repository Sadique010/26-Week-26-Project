# Week 01 — Atmospheric Modelling and Aerospace Environment

![Week 01 concept illustration](../assets/week-01.svg)

**Project:** Build an Atmospheric Properties Calculator  
**Programme position:** Week 1 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

Aircraft performance depends on the properties of the surrounding atmosphere. Temperature, pressure, density and speed of sound vary with altitude, so an aerospace engineer needs a reliable way to estimate atmospheric conditions before analysing a vehicle.

## 2. Project goal

Develop a Python application that calculates standard-atmosphere properties over a defined altitude range, visualises the results and checks its outputs against recognised reference values.

## 3. Concepts to understand

### 1. Atmospheric structure

Understand the troposphere and stratosphere, atmospheric layers, temperature lapse rates, and geometric versus geopotential altitude.

### 2. Pressure and density

Study hydrostatic equilibrium, pressure variation with altitude, density and the relationship between atmospheric state variables.

### 3. Ideal gas law

Use the equation of state for air, the specific gas constant, temperature and pressure units, and dimensional consistency.

### 4. International Standard Atmosphere

Understand the ISA model, layer boundaries, lapse rates, assumptions and the limits of the model.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Research the ISA model and record its assumptions and valid altitude ranges.
- [ ] Implement altitude-dependent temperature, pressure and density calculations for the atmospheric layers included in your model.
- [ ] Calculate speed of sound from local temperature and appropriate gas properties.
- [ ] Allow a user to enter an altitude or generate a range of altitudes.
- [ ] Plot temperature, pressure, density and speed of sound against altitude.
- [ ] Compare selected outputs with trusted ISA reference values and report the differences.

## 5. Mathematical foundations

Algebraic rearrangement, exponentials, unit conversion, the hydrostatic equation and basic gas-law relationships.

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

A documented atmospheric calculator with reusable Python functions, plots, sample calculations, reference comparisons and a short engineering report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] The model clearly states its atmospheric assumptions and altitude limits.
- [ ] Units are explicit and internally consistent.
- [ ] At least three test altitudes are checked against a trusted reference.
- [ ] Plots have labelled axes, units, legends and meaningful ranges.
- [ ] The student can explain why pressure and density decrease with altitude and how temperature-layer assumptions affect the result.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional CSV data for reference comparisons.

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
