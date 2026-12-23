# Online Companion: Certified Nonconvex Feasible-Region Aggregation for Unbalanced Distribution Systems With Discrete Operating States

This repository provides the standalone supplementary material, rigorous mathematical proofs, machine-readable case-study data, and complete 24-hour and stress-variant result figures for the manuscript:

> *Certified Nonconvex Feasible-Region Aggregation for Unbalanced Distribution Systems With Discrete Operating States*

## Repository Structure

```text
.
├── Online_Companion.tex          # Standalone IEEE-format supplementary proofs (LaTeX source)
├── Online_Companion.pdf          # Compiled PDF with full proofs, derivations, and data index
├── Supplementary_Figures.pdf     # Compiled PDF of all individual 24-h and stress-variant figures with explanations
└── data/                         # Frozen IEEE 123-bus case-study parameters and benchmark CSVs
    ├── case.json
    ├── hourly_source_load.json
    ├── main_device_parameters_dispatchable_q.json
    ├── main_gas_turbines_3units.json
    ├── pressure_main_dent.json
    ├── pressure_main_split.json
    ├── pressure_main_hole_v3.json
    ├── table01_stage2.csv
    ├── table02_stage3.csv
    └── IEEE123_device_parameters.md
```

## Contents

- **`Online_Companion.pdf`**
  - **Appendix A (Temporal Decoupling):** Formal proofs of the circular-capacity vertex-norm maximum (Proposition A.1), consistent shunt-voltage equilibrium via Brouwer's fixed-point theorem (Proposition A.2), horizon-wide disaggregation feasibility (Proposition A.3), the optional per-slot joint discrete-state budget linearization ($N_{\max}$), concave logarithmic tangent outer approximation for the product objective, and the flexible-load singleton property (Proposition A.4).
  - **Appendix B (Feasibility-Witness-Guided Lazy State Projection):** Tight big-$M$ derivation and equivalence proof for fixed-threshold uncovered-region search (Proposition B.1), per-state dual support upper-bound certificate with residual compensation (Proposition B.2), hierarchy of tolerances $(\tau,\theta,\eta)$, and global inner–outer containment with nonconvexity, connected-component, and interior-hole certification proofs (Proposition B.3).
  - **Appendix C (Minimum-Cover Representation):** Exactness of continuous cell-omission slack variables $e_a\in[0,1]$ (Proposition C.1) and cardinality dominance of overlapping over disjoint convex covers (Proposition C.2).
  - **Appendix D (Case-Study Data & Supplementary Index):** Summary of the modified IEEE 123-bus three-phase unbalanced feeder and three stress variants (dent, split, hole).
- **`Supplementary_Figures.pdf`**: Individual English figures (not packed contact sheets) with standalone captions and explanations covering all 24-hour device schedules, ESS active-power intervals, per-period PCC feasible regions, lossless/loss-budgeted 24-hour convex covers, and sensitivity grids across the main case and all three stress variants.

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
