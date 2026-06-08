# Analysis tables

| File                                       | Description                              |
|--------------------------------------------|------------------------------------------|
| `rmsd_core.csv`                            | Kabsch RMSD of tetrad-core heavy atoms between each prediction (15 models per system: 5 AF3 + 5 Boltz-2 + best_ensemble + c0–c3) and the experimental reference. 300 rows (20 systems × 15 models). |
| `eltetrado_best_comparison_core.csv`       | elTetrado (Webba da Silva) topological classification on the best-RMSD model per source. Includes loop class, loop progression, GBA, and ONZM for EXP, GeeMELD, AF3, Boltz-2. |
| `g4_classification.csv`                    | χ-angle anti/syn classifier output for all experimental structures, both test set and mining set. Source: gemmi-based custom script. |

## Reproducing rmsd_core.csv

1. For each (system, source, model), open the structure with `gemmi`.
2. Select heavy atoms of tetrad-participating guanines using the
   AMBER-topology residue numbering of the corresponding MELD reference.
3. Compute the Kabsch optimal superposition RMSD vs the experimental
   reference.

The selection mask for each system corresponds to the `:N-M,...` CPPTRAJ
mask in `prep/ref.pdb` of the original MELD analyses (rms.in files).
