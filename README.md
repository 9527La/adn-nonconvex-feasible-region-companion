# Online Companion: Certified Nonconvex Feasible-Region Aggregation for Unbalanced Distribution Systems With Discrete Operating States

This repository provides the standalone supplementary material, rigorous mathematical proofs, machine-readable case-study data, and complete 24-hour and stress-variant result figures for the manuscript:

> *Certified Nonconvex Feasible-Region Aggregation for Unbalanced Distribution Systems With Discrete Operating States*

## Repository Structure

```text
.
├── Online_Companion.tex          # Standalone IEEE-format supplementary appendix (LaTeX source)
├── Online_Companion.pdf          # Compiled PDF with full proofs, derivations, and figure index
├── data/                         # Frozen IEEE 123-bus case-study parameters and benchmark CSVs
│   ├── case.json
│   ├── hourly_source_load.json
│   ├── main_device_parameters_dispatchable_q.json
│   ├── main_gas_turbines_3units.json
│   ├── pressure_main_dent.json
│   ├── pressure_main_split.json
│   ├── pressure_main_hole_v3.json
│   ├── table01_stage2.csv
│   ├── table02_stage3.csv
│   └── IEEE123_device_parameters.md
└── figures/
    ├── manuscript_figures/       # All 13 figures included in the main manuscript (PDF)
    ├── main_case_24h/            # Complete 24-h device schedules, PCC regions, SOC, and Stage-3 covers
    ├── stress_dent_24h/          # Complete 24-h atlas and sensitivity grids for the dent stress variant
    ├── stress_split_24h/         # Complete 24-h atlas and sensitivity grids for the split stress variant
    └── stress_hole_24h/          # Complete 24-h atlas and sensitivity grids for the hole stress variant
```

## Contents of `Online_Companion.pdf`

- **Appendix A (Temporal Decoupling):** Formal proofs of the circular-capacity vertex-norm maximum (Proposition A.1), consistent shunt-voltage equilibrium via Brouwer's fixed-point theorem (Proposition A.2), horizon-wide disaggregation feasibility (Proposition A.3), the optional per-slot joint discrete-state budget linearization ($N_{\max}$), concave logarithmic tangent outer approximation for the product objective, and the flexible-load singleton property (Proposition A.4).
- **Appendix B (Feasibility-Witness-Guided Lazy State Projection):** Tight big-$M$ derivation and equivalence proof for fixed-threshold uncovered-region search (Proposition B.1), per-state dual support upper-bound certificate with residual compensation (Proposition B.2), hierarchy of tolerances $(\tau,\theta,\eta)$, and global inner–outer containment with nonconvexity, connected-component, and interior-hole certification proofs (Proposition B.3).
- **Appendix C (Minimum-Cover Representation):** Exactness of continuous cell-omission slack variables $e_a\in[0,1]$ (Proposition C.1) and cardinality dominance of overlapping over disjoint convex covers (Proposition C.2).
- **Appendix D (Case-Study Data & Figure Index):** Summary of the modified IEEE 123-bus three-phase unbalanced feeder, three stress variants (dent, split, hole), and complete catalog of data files and 24-hour result atlases.

## Citation

If you use these proofs, parameters, or figures, please cite the main manuscript together with this companion repository:

```bibtex
@misc{OnlineCompanion2026,
  author       = {First Author and Second Author and Third Author},
  title        = {Online Companion: Certified Nonconvex Feasible-Region Aggregation for Unbalanced Distribution Systems With Discrete Operating States},
  year         = {2026},
  howpublished = {GitHub Repository},
  url          = {https://github.com/9527La/adn-nonconvex-feasible-region-companion}
}
```
