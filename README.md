# Design of Mixing Characteristics of Dilution Air Injection in an RQL Combustion Chamber
### Semester Thesis | TUM – Assistant Professorship of Sustainable Future Mobility
### Vinay Parameshwar | Technical University of Munich (TUM)

---

## Overview

This project develops two **MATLAB-based computational tools** for the design and analysis of secondary air injection in a **Rich-Quench-Lean (RQL) combustion chamber** fuelled by hydrogen. The work focuses on optimising the dilution zone geometry to achieve sufficient jet penetration and effective mixing — a critical factor in reducing NOx emissions and improving combustion efficiency in sustainable aviation propulsion systems.

---

## Research Objectives

1. **Design Tool** — Develop a MATLAB tool to determine the optimal secondary flow injection geometry (number of orifices and diameter combination) for a given:
   - Inlet mass flow rate
   - Primary-zone equivalence ratio
   - Air split ratio

2. **Analysis Tool** — Identify the dilution zone configuration that most closely matches the optimum penetration depth from the set of available experimental test rig geometries

---

## Tools Developed

### Tool 1 — Dilution Zone Design Tool
- Accepts user-defined operating conditions as inputs
- Computes thermodynamic and fluid-mechanical properties governing **jet in crossflow** behaviour
- Sweeps equivalence ratios **(0.6 – 1.4)** and air split ratios **(0.4 – 0.6)**
- Outputs the optimum **orifice diameter** and **momentum flux ratio** for different numbers of orifices
- Integrated with **Cantera** for thermodynamic property calculations

### Tool 2 — Penetration Analysis Tool
- Evaluates all available injector configurations from the experimental test rig
- Identifies configurations that achieve the target penetration depth within **±5% tolerance**
- Generates an **Excel output** enabling direct mapping from the design space to lab hardware
- Specifically developed for the **experimental setup available at TUM** to obtain a **preliminary test matrix** before conducting physical experiments in the lab
- Supports experimental validation and test rig selection by narrowing down feasible configurations ahead of testing

---

## Key Findings

1. The required jet diameter is a **monotonically decreasing function** of:
   - Primary equivalence ratio
   - Air split ratio
   - Number of orifices
2. **Asymptotic behaviour** is observed with respect to primary equivalence ratio and orifice number
3. The **momentum flux ratio** exhibits a non-monotonic minimum as a function of air split ratio
4. Among all variables, **jet diameter** and **air split ratio** were identified as the most influential parameters governing penetration depth
5. Increasing air split ratio, equivalence ratio, number of orifices, or diameter all act to **reduce penetration depth**

---

## Technologies Used

| Tool | Purpose |
|---|---|
| **MATLAB** | Core development of both design and analysis tools |
| **Cantera** | Thermodynamic property calculations and chemical kinetics |
| **Excel** | Output generation for experimental configuration mapping |

---

## Skills Demonstrated

- Combustion engineering and RQL combustor design
- Jet in crossflow aerodynamics and fluid mechanics
- Thermodynamic analysis and parametric sweeping
- MATLAB tool development and integration with Cantera
- Analytical derivation of closed-form expressions
- Experimental data mapping and validation support

---

## Full Report & Results

A complete thesis report including detailed results, figures, and analysis is available upon request for academic purposes. Please feel free to reach out directly.

> The full MATLAB source code and report for this project are maintained in a private repository as they form part of ongoing research at TUM. This repository serves as a public academic overview of the work undertaken.

---

## Author

**Vinay Parameshwar**
GitHub: [github.com/VinayParameshwar](https://github.com/VinayParameshwar)
Institution: Technical University of Munich (TUM)

---

*Semester Thesis — TUM Assistant Professorship of Sustainable Future Mobility *
