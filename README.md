# Theoretical Data & Dielectric Tensor Projections: Organic Donor–Acceptor Cocrystals

This repository contains the theoretical crystal structures, dielectric tensor datasets, molecular-axis definitions ($\mathbf{M}, \mathbf{N}, \mathbf{L}$), and post-processing scripts accompanying the study:

> **Beyond the Edge: Charge‐Transfer Excitons in Organic Donor‐Acceptor Cocrystals**  
> *Advanced Functional Materials* (2025/2026)  
> DOI: [10.1002/adfm.202530499](https://doi.org/10.1002/adfm.202530499)

---

## Repository Structure

```text
adfm-202530499-cocrystal-dielectric/
├── README.md
├── LICENSE
├── CITATION.cff
├── environment.yml
├── data/
│   ├── structures/          # Relaxed / experimental crystal structures (.cif, .xyz, POSCAR)
│   ├── dielectric/          # Computed dielectric tensors per cocrystal system
│   └── molecular_axes/      # Orthonormal M, N, L basis vectors for donor & acceptor molecules
├── scripts/
│   └── project_dielectric.py
└── results/                 # Projected dielectric tensor components in the (M, N, L) frame
