# Week 25 — Preliminary UAV Design

![Week 25 concept illustration](../assets/week-25.svg)

**Project:** Design and Analyse Your Own Fixed-Wing UAV  
**Programme position:** Week 25 of 26  
**Suggested effort:** 15–20 hours (adjust to the depth required)

## 1. Problem statement

A conceptual UAV must satisfy a mission while respecting constraints such as mass, payload, endurance, speed and structural feasibility. This requires coordinated preliminary estimates across multiple disciplines.

## 2. Project goal

Develop a preliminary fixed-wing UAV design from a defined mission statement, generate its conceptual geometry and evaluate whether its estimated aerodynamic, propulsion and structural characteristics meet the requirements.

## 3. Concepts to understand

### 1. Systems engineering and requirements

Define mission objectives, measurable requirements, constraints and verification criteria.

### 2. Aircraft conceptual design

Select configuration and estimate wing, fuselage, tail and centre-of-gravity arrangements.

### 3. Aerodynamic and propulsion sizing

Estimate wing loading, stall speed, thrust-to-weight ratio, cruise performance and propulsion requirements.

### 4. Design trade-offs

Compare mass, wing span, drag, payload, endurance and structural loads to understand competing design objectives.

## 4. What you must build

The implementation should address the following tasks:

- [ ] Write a mission statement with measurable requirements and assumptions.
- [ ] Create a preliminary mass budget and identify uncertain estimates.
- [ ] Select a configuration and generate a parameterised wing and aircraft geometry.
- [ ] Estimate aerodynamic performance and required thrust for the intended flight conditions.
- [ ] Estimate wing structural loads and perform a preliminary spar check.
- [ ] Compare at least two design alternatives and select one using explicit criteria.
- [ ] Produce CAD geometry and an engineering design report.

## 5. Mathematical foundations

Engineering estimation, constraint analysis, aerodynamic equations, mass budgeting and introductory optimisation.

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

A preliminary UAV design package containing mission requirements, calculations, CAD geometry, performance estimates and a design trade study.

## 8. Completion and assessment criteria

You can consider the project complete when the following are satisfied:

- [ ] Requirements are measurable and traceable to analyses.
- [ ] Mass and geometry assumptions are documented.
- [ ] Aerodynamic and propulsion estimates use consistent reference conditions.
- [ ] Structural checks identify their simplified assumptions.
- [ ] At least two design alternatives are compared and the final selection is justified.

## 9. Suggested tools

Python, NumPy, SciPy, Matplotlib, FreeCAD and XFLR5.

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
