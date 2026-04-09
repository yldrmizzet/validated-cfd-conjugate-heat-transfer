# Validated CFD Study: Turbulent Conjugate Heat Transfer

## Project Overview
This project presents a validated Computational Fluid Dynamics (CFD) analysis of turbulent flow with conjugate heat transfer in a circular pipe using ANSYS Fluent.

The study focuses on:
- Turbulence modeling
- Heat transfer analysis
- Numerical validation


## Objectives
- Perform CFD simulation of turbulent pipe flow
- Implement conjugate heat transfer (fluid + solid domain)
- Compare turbulence models:
  - k-epsilon
  - k-omega SST
- Conduct mesh independence study
- Analyze Y+ distribution
- Validate results using **Gnielinski correlation**


## Methodology
- Geometry: Circular pipe (L/D ≈ 50)
- Flow regime: Turbulent
- Solver: ANSYS Fluent
- Models:
  - k-epsilon
  - k-omega SST


## Validation Strategy
The numerical results will be compared against:
- Gnielinski correlation
- Empirical heat transfer relations

Error analysis will be performed to evaluate accuracy.


## Tools & Technologies
- ANSYS Fluent
- Microsoft Excel (validation calculations)
- Python (optional post-processing)


## Project Structure
geometry/
mesh/
results/
report/
validation/


## Project Status
Work in Progress (Started: April 2026)


## Author
İzzet Yıldırım  
Mechanical Engineering Student  


## Future Work
- DOI registration via Zenodo
- GitHub release with full documentation
- Extended CFD studies
