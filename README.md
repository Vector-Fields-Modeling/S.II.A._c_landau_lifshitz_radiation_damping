# Landau-Lifshitz Radiation Damping — Electron Kinetics Simulation

This component implements the computational modeling and kinetic tracking of ultra-relativistic electron dynamics under intense static electric fields within an Ultra-High Vacuum (UHV) environment. It integrates the **1D classical Landau-Lifshitz correction term** to evaluate radiation reaction and energy damping mechanisms near the quantum threshold.

## 📊 Visual Output

The script simulates the temporal evolution of the system over a high-resolution attosecond time grid, rendering a diagnostic layout with two synchronized analytical profiles:
* **Relativistic Energy Dynamics ($\gamma$):** A continuous curve tracking the decay or stabilization of the Lorentz factor ($\gamma$) as a function of interaction time, illustrating the direct impact of radiative braking forces.
* **Quantum Parameter Scaling ($\chi_e$):** A secondary tracking plot that maps the evolution of the nonlinear quantum efficiency parameter ($\chi_e$) against the Schwinger limit field scale during the electron flight path.

## 🛠️Technical Details & Specifications

* **Mathematical Foundations:** Evaluates the net force on the charge carrier by balancing the pure classical Lorentz acceleration ($e_c \cdot E_{\text{static}}$) against the non-linear Landau-Lifshitz radiative damping fraction, which scales quadratically with both the field strength and energy envelope ($\propto E^2 \cdot \gamma^2$).
* **Core Dependencies:** `numpy`, `matplotlib`.
* **Execution Paradigm:** Runs a localized iterative kinetic loop using static sub-femtosecond stepping ($dt = 1\text{ as}$) to ensure computational convergence of highly relativistic trajectories.

## 🚀 Quick Start

1. Ensure you have the dependencies installed:
 ```bash
 pip install numpy matplotlib
 ```

2. Run the computational script:
 ```bash
 python landau_lifshitz_radiation_damping.py
 ```

## ⚖️ Legal Notice & Institutional Disclaimer

### Copyright & Intellectual Property
**Second Edition: Expanded and Revised**
© 2026, Javier Hidalgo Fernández. All rights reserved.
**ISBN:** 979-81-5319-284-0 
**D.L.:** CO 2406-2026

Without the written authorization of the copyright holder, the reproduction of this work, in whole or in part, is strictly prohibited. This explicitly includes the extraction, isolation, translation, or reuse for commercial purposes of the all-original Python source code scripts, and technical illustrations.

### Institutional Disclaimer & Academic Independence Statement
This academic work is an independent development that builds upon the public solution to the “Week 15: Maximal gravity” problem authored by David Morin (Department of Physics, Harvard University) on December 23, 2002. The simulations and adaptations to the electric field presented herein were designed, coded, and executed independently using Python, without the intervention of the original author.  This publication is an independent academic endeavor and is not affiliated with, sponsored by, or endorsed by David Morin or Harvard University.

### Digital Registry & Indexing
This volume and its associated technical supplements are officially registered in the **Safe Creative** international copyright registry under the verification tracking code: `2612208007842`. 

In strict compliance with global Open Science paradigms, the preliminary research manuscripts, source datasets, and executable computational models linked to this monograph are permanently archived and indexed for scholarly review across international scientific repositories, including **Zenodo (CERN)** and the **ResearchGate Scientific Network**.

* **Zenodo (CERN):** *https://zenodo.org/search?q=metadata.creators.person_or_org.name%3A%22Hidalgo%20Fern%C3%A1ndez%2C%20Javier%22&l=list&p=1&s=10&sort=bestmatch*

* **ResearchGate:**
*https://www.researchgate.net/profile/Javier-Hidalgo-Fernandez-2*

## 📄 Open-Source Code License

The computational Python source code contained in this repository is distributed openly under the **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)**.

Under the explicit legal provisions of this Creative Commons framework:
* **Attribution (BY):** You must give appropriate credit, provide a link to the license, and indicate if changes were made.
* **Non-Commercial (NC):** You may not use this material or the underlying source code for commercial purposes, commercial distributions, or direct financial gain.
* **No-Derivatives (ND):** If you remix, transform, or build upon the material, you may not distribute the modified material or derivative source code.
