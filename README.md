# 26 Weeks of Aerospace Engineering

![Aerospace roadmap overview](assets/week-26.svg)


**A project-based learning journey from aerospace fundamentals to multidisciplinary vehicle design.**

This repository contains 26 independent, week-wise aerospace engineering projects. The goal is not simply to complete 26 coding exercises. The goal is to understand the physics, derive and apply the mathematics, implement engineering models, run simulations, validate results and communicate design decisions.

## Programme at a glance

- **Duration:** 26 weeks
- **Projects:** 26 independent projects
- **Suggested commitment:** 15–20 hours per week
- **Primary programming language:** Python
- **Approach:** Understand → Derive → Calculate → Code → Simulate → Validate → Design
- **Primary outcome:** A documented portfolio demonstrating aerospace fundamentals, computational engineering and system-level thinking.

## What every project is expected to teach

Each week introduces a focused set of concepts. For every concept, the learner should work toward being able to:

1. Explain the physical phenomenon in their own words.
2. Define the variables, units and governing equations.
3. Derive or justify the equations at the level appropriate to the project.
4. State assumptions, boundary conditions and limitations.
5. Implement the model in code.
6. Run simulations and interpret the results.
7. Verify calculations against hand solutions, analytical solutions, reference data or trusted software.
8. Explain what the results mean for an aerospace engineering decision.

A visually convincing plot is not, by itself, evidence that a model is correct. Verification and validation are part of every project.

## Repository structure

```text
aerospace-26-week-roadmap/
├── README.md
├── Week-01/
│   ├── README.md
│   └── documentation.md
├── Week-02/
│   ├── README.md
│   └── documentation.md
...
└── Week-26/
    ├── README.md
    └── documentation.md
```

- The root `README.md` is the programme index and links to all 26 projects.
- Each `Week-XX/README.md` is the project brief: problem statement, goals, concepts, scope, tasks, deliverables and completion criteria.
- Each `Week-XX/documentation.md` is the learner's working engineering notebook/report. It is a template to complete while doing the project.
- Source code, data, CAD files, simulation outputs and images can be added by the learner as the project develops.

## Week-by-week index

| Week | Project | Main learning area |
|---:|---|---|
| 1 | [Build an Atmospheric Properties Calculator](Week-01/README.md) | Atmospheric Modelling and Aerospace Environment |
| 2 | [Aerospace Mathematical Modelling and Visualisation Toolkit](Week-02/README.md) | Mathematical Modelling of Aerospace Systems |
| 3 | [Aircraft Flight Physics Simulator](Week-03/README.md) | Aerospace Flight Physics |
| 4 | [NACA Airfoil Geometry Generator and Analysis Tool](Week-04/README.md) | Airfoil Geometry and Aerodynamic Fundamentals |
| 5 | [Airfoil Aerodynamic Performance Simulator](Week-05/README.md) | Airfoil Aerodynamics and Lift Generation |
| 6 | [Aircraft Wing Design and Aerodynamic Performance Calculator](Week-06/README.md) | Finite Wing Aerodynamics |
| 7 | [Complete Aircraft Performance Analysis System](Week-07/README.md) | Aircraft Drag and Performance Analysis |
| 8 | [Fluid Flow Analysis and Venturi Simulator](Week-08/README.md) | Fundamental Fluid Mechanics |
| 9 | [Boundary Layer Development Simulator](Week-09/README.md) | Viscous Flow and Boundary Layer Theory |
| 10 | [Numerical PDE Solver and Fluid Diffusion Simulator](Week-10/README.md) | Introduction to Numerical Fluid Mechanics |
| 11 | [Two-Dimensional Incompressible Flow Solver](Week-11/README.md) | Build Your First CFD Solver |
| 12 | [Aircraft Wing Load Analysis Tool](Week-12/README.md) | Engineering Mechanics and Structural Loading |
| 13 | [Aircraft Wing Structural Stress and Deflection Calculator](Week-13/README.md) | Strength of Materials |
| 14 | [Build a Finite Element Analysis Solver](Week-14/README.md) | Finite Element Analysis |
| 15 | [Aircraft Longitudinal Stability and Trim Analysis](Week-15/README.md) | Aircraft Static Stability and Trim |
| 16 | [Aircraft Flight Dynamics Simulator](Week-16/README.md) | Aircraft Flight Dynamics |
| 17 | [Gas Turbine Thermodynamic Cycle Simulator](Week-17/README.md) | Engineering Thermodynamics and Gas Turbine Cycles |
| 18 | [Compressible Flow and Shock Wave Calculator](Week-18/README.md) | Compressible Flow and Shock Waves |
| 19 | [Converging-Diverging Nozzle Design Simulator](Week-19/README.md) | Nozzle Design and Performance |
| 20 | [Complete Turbojet Engine Performance Simulator](Week-20/README.md) | Aircraft Jet Propulsion |
| 21 | [Aerospace Thermal Protection System Simulator](Week-21/README.md) | Aerospace Heat Transfer and Thermal Protection |
| 22 | [Aircraft Pitch Autopilot Simulator](Week-22/README.md) | Aerospace Control Systems |
| 23 | [Satellite Orbital Mechanics Simulator](Week-23/README.md) | Orbital Mechanics |
| 24 | [Earth Observation Satellite Mission Planner](Week-24/README.md) | Satellite Mission Design |
| 25 | [Design and Analyse Your Own Fixed-Wing UAV](Week-25/README.md) | Preliminary UAV Design |
| 26 | [Multidisciplinary Aerospace Vehicle Design and Simulation Environment](Week-26/README.md) | Integrated Aerospace Vehicle Simulation |

## Learning blocks

| Weeks | Block | Focus |
|---|---|---|
| 01–03 | Aerospace foundations | Atmosphere, mathematical modelling and flight physics |
| 04–07 | Aerodynamics | Airfoil geometry, lift, finite wings and aircraft performance |
| 08–11 | Fluid mechanics and CFD | Fluid fundamentals, boundary layers, numerical PDEs and a first CFD solver |
| 12–14 | Aerospace structures | Structural loading, strength of materials and finite element analysis |
| 15–17 | Flight mechanics and thermodynamics | Stability, flight dynamics and gas turbine cycles |
| 18–21 | Compressible flow, propulsion and thermal engineering | Shock waves, nozzles, turbojets and thermal protection |
| 22–24 | Control and space engineering | Autopilot, orbital mechanics and satellite mission planning |
| 25–26 | Aerospace systems engineering | UAV conceptual design and multidisciplinary integration |

## Suggested weekly workflow

A suggested 15–20 hour allocation:

- **Theory and concept learning:** 4–5 hours
- **Mathematics and derivations:** 3–4 hours
- **Programming and implementation:** 4–5 hours
- **Simulation and validation:** 2–3 hours
- **Documentation and showcase:** 2–3 hours

The allocation is flexible. Do not move on simply because a week has ended if the governing concepts or validation are not understood. The aim is to complete the defined scope properly, not to rush through 26 folders.

## Standard project workflow

1. Read the weekly project brief.
2. Identify prerequisites and learn the required concepts.
3. Work through the equations and at least one hand calculation.
4. Define the model, assumptions, units and boundary conditions.
5. Implement the model in small, testable steps.
6. Run simulations and vary meaningful parameters.
7. Verify and validate the results.
8. Record findings, limitations and possible improvements.
9. Update the weekly documentation and add a demonstration.

## Technical principles

- Prefer transparent, understandable models before using large black-box tools.
- Keep units explicit and check dimensional consistency.
- Cite external equations, datasets, material properties and reference results.
- Separate model assumptions from observed results.
- Never claim experimental validation when only a numerical comparison has been performed.
- Report limitations honestly, especially for simplified educational models.

## Tools

Python is the primary environment. Depending on the project, the learner may use NumPy, SciPy, Matplotlib, SymPy, FreeCAD, XFLR5, XFOIL, CalculiX, OpenFOAM, SU2, ParaView, Skyfield or other appropriate tools. Not every tool is required for every week.

## Final outcome

By Week 26, the repository should show a progression from fundamental physical models to an integrated educational aerospace vehicle analysis environment. The final work should include model explanations, code, simulation evidence, verification, design trade studies and a clear account of limitations.

**This is an educational engineering portfolio, not a claim of flight-ready or certified aerospace hardware.**

## How to use the documentation files

Each week's `documentation.md` is a **blank answer sheet and accountability log**. It contains only prompts, headings, and empty tables for you to complete. Record your own explanations, equations, implementation details, test results, evidence, limitations, and weekly review. The project instructions and required tasks are in that week's `README.md`.


## Visual assets

Each weekly project brief includes an original schematic illustration in `assets/`. These are conceptual learning diagrams, not engineering-grade simulation outputs or design drawings.
