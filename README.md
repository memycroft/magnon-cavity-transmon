# magnon-cavity-transmon

QuTiP-based simulation of a hybrid quantum system consisting of a magnon mode and a transmon qubit coupled via a microwave cavity. This was exploratory code developed during a postdoctoral project at TU Wien funded by the Austrian Science Fund (FWF) under Project PAT-1177623.

## System Description
The microwave cavity acts as a mediator of the interaction between the magnon and the transmon qubit. The simulation explores a regime where the rotating wave approximation (RWA) cannot be applied, and the system is governed by an effective Hamiltonian that includes both excitation-preserving and counter-rotating interaction terms.
The open quantum system is modelled including dissipation via collapse operators for decay, excitation, and dephasing of both subsystems.

## Notebooks
Both notebooks use the same system parameters, defined in units of 100 MHz.

- **`Steady State.ipynb`** — Computes the steady-state density matrix using QuTiP's `steadystate` solver and plots expectation values of key observables as a function of the effective magnon-qubit coupling strength
- **`Time Evolution.ipynb`** — Computes the time evolution of the same observables from an initial excited state using QuTiP's `mesolve` solver

## Requirements
Install dependencies with:
```bash
pip install -r requirements.txt
```

## Background
This simulation was part of exploratory work investigating quantum correlations in hybrid magnon-qubit systems beyond the rotating wave approximation. The code is self-contained and does not reproduce results from a specific publication.
