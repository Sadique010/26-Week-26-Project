# Week 24 — Satellite Mission Design

![Week 24 concept illustration](../assets/week-24.svg)

**Project:** Earth Observation Satellite Mission Planner  
**Programme position:** Week 24 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A satellite mission must select an orbit that supports its observation objectives. Orbital geometry, Earth rotation, sensor field of view and revisit requirements influence mission usefulness.

## 2. Project goal

Build a simplified Earth-observation mission planner that generates ground tracks, estimates geometric coverage and compares candidate orbits against a stated mission objective.

## 3. Concepts to understand

### 1. Orbital elements

Understand semi-major axis, eccentricity, inclination, right ascension of ascending node and argument of perigee.

### 2. Earth-relative motion

Model Earth rotation, orbital period and the conversion from inertial position to Earth-fixed ground track.

### 3. Satellite coverage

Understand sensor field of view, swath geometry, visibility and simplified revisit estimates.

### 4. Mission constraints

Translate observation goals into orbit-selection criteria and compare trade-offs between candidate orbits.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Define a simple Earth-observation mission requirement and target region.
- [ ] Accept or define a set of orbital elements and propagate the orbit.
- [ ] Transform the satellite position into an Earth-fixed representation using a documented Earth-rotation model.
- [ ] Plot the ground track on a map or latitude-longitude projection.
- [ ] Estimate swath and visibility using a simplified sensor geometry.
- [ ] Compare candidate inclinations and altitudes against the mission objective and document limitations.

## 5. Mathematical foundations

Coordinate transformations, spherical geometry, orbital mechanics, trigonometry and time calculations.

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

A satellite mission planning tool with ground-track visualisation, coverage estimates and an orbit trade-study report.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Orbital elements and reference frames are defined.
- [ ] Earth rotation is included in the ground-track calculation.
- [ ] Coverage assumptions and sensor geometry are explicit.
- [ ] At least two candidate orbits are compared against the stated requirement.
- [ ] The student can explain why a ground track alone does not prove complete mission coverage.

## 9. Suggested tools

Python, NumPy, Matplotlib; optional Skyfield or poliastro.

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
