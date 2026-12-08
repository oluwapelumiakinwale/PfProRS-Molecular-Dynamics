# Molecular Dynamics Analysis of *Plasmodium falciparum* Prolyl-tRNA Synthetase (PfProRS)

## Project Overview

This project investigates the structural behaviour of *Plasmodium falciparum* prolyl-tRNA synthetase (PfProRS) in its apo form and in complex with selected ligands using molecular dynamics (MD) simulations.

The study uses the experimentally determined PfProRS crystal structure (PDB: [4WI1](https://www.rcsb.org/structure/4WI1)) as the structural basis for examining ligand-bound and unbound protein systems.

## Systems Studied

Five systems were compared:

- DB07967–PfProRS
- DB15310–PfProRS
- TCMDC-124506–PfProRS
- Halofuginone–PfProRS
- Apo PfProRS

## Simulation and Analysis

The simulation workflow involved local system preparation and equilibration up to the NVT stage, followed by 100 ns production simulations performed on an external high-performance computing (HPC) system.

The resulting trajectories were analysed locally using GROMACS.

The analyses included:

- **Root Mean Square Deviation (RMSD):** assessment of structural deviation over time.
- **Root Mean Square Fluctuation (RMSF):** examination of residue-level flexibility.
- **Radius of Gyration (Rg):** assessment of protein compactness.
- **Hydrogen Bond Analysis:** examination of protein–ligand hydrogen-bond interactions.
- **Solvent Accessible Surface Area (SASA):** assessment of solvent exposure.

## My Contribution

My work included preparation of the simulation systems, equilibration up to NVT, analysis of the production trajectories, and generation of comparative plots for the five systems.

Production simulations were carried out using external HPC resources.

## Repository Contents

The repository contains selected GROMACS analysis outputs (`.xvg` files) for the four ligand-bound systems.

```text
analysis/
├── rmsd/
├── rmsf/
├── radius_of_gyration/
├── hydrogen_bonds/
└── sasa/

figures/
methodology/

## Important Note

Molecular dynamics analyses provide computational evidence of structural behaviour and interactions. They do not, on their own, establish biological activity or experimental inhibitory efficacy.

## Tools

- GROMACS
- Molecular visualisation and trajectory analysis tools

## References

- [RCSB Protein Data Bank: PfProRS structure 4WI1](https://www.rcsb.org/structure/4WI1)
- Nakazawa Hewitt et al. (2016). *Biochemical and Structural Characterization of Selective Allosteric Inhibitors of the Plasmodium falciparum Drug Target, Prolyl-tRNA-synthetase*. ACS Infectious Diseases. [https://doi.org/10.1021/acsinfecdis.6b00078](https://doi.org/10.1021/acsinfecdis.6b00078)
