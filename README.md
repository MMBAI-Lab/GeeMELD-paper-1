# GeeMELD reproducibility dataset

Companion data repository for the manuscript:

> **GeeMELD: In silico folding of DNA G-quadruplexes guided by Circular Dichroism and pairing rules**
> Jokent Gaza‡, Santiago Pintos‡, Ari Zeida, Victoria Calzada, Gabriela da Rosa, Alberto Perez\*, Pablo D. Dans\*

This dataset provides all primary data needed to reproduce the analyses
in the paper, organized following FAIR principles
(**F**indable, **A**ccessible, **I**nteroperable, **R**eusable).

## Contents

```
repo/
├── README.md                                ← this file
├── LICENSE                                  ← CC-BY-4.0
├── CITATION.cff                             ← citation file (GitHub-standard)
├── metadata.json                            ← schema.org Dataset metadata
│
├── cd_spectroscopy/
│   ├── README.md
│   ├── manifest.csv                         ← sample inventory with conditions
│   └── delta_epsilon/                       ← processed Δε spectra (.csv)
│
├── structures/
│   ├── test_set/                            ← 20 systems × 4 sources
│   │   ├── manifest.csv
│   │   ├── exp/                             ← experimental reference (.pdb/.cif)
│   │   ├── geemeld/<PDBID>/                 ← best_ensemble + clusters c0–c3
│   │   ├── af3/<PDBID>/                     ← AlphaFold 3 models m0–m4 (.cif)
│   │   └── boltz2/<PDBID>/                  ← Boltz-2 models m0–m4 (.cif)
│   │
│   └── pdb_mining_set/                      ← unimolecular DNA G4 PDBs used for
│       ├── manifest.csv                       pairing-rules derivation
│       └── pdbs/                            ← .pdb / .cif files
│
└── analysis/
    ├── README.md
    ├── rmsd_core.csv                        ← Table 2 RMSD values (all models)
    ├── eltetrado_best_comparison_core.csv   ← elTetrado classification per source
    └── g4_classification.csv                ← gemmi-based χ-angle classifier
```

## Quick reference — file formats

| Folder                         | Format               | Notes                                          |
|--------------------------------|----------------------|------------------------------------------------|
| `cd_spectroscopy/delta_epsilon`| CSV (Chirascan-CSV)  | Wavelength vs Δε for ≥3 buffer conditions      |
| `structures/test_set/exp`      | PDB or CIF           | Original PDB depositions                       |
| `structures/test_set/geemeld`  | PDB                  | MELD trajectory frames + cluster centroids     |
| `structures/test_set/af3`      | CIF                  | AlphaFold 3 model 0 = top-ranked               |
| `structures/test_set/boltz2`   | CIF                  | Boltz-2 model 0 = top-ranked                   |
| `structures/pdb_mining_set`    | PDB / CIF            | First model only of each NMR ensemble          |
| `analysis/`                    | CSV                  | UTF-8, header row                              |

## Reproducing the key analyses

### Table 2 — RMSD_core and elTetrado classification
1. For each (PDB ID, source) pair: superimpose the structure on the
   experimental reference using the tetrad-core guanines
   (Kabsch optimal superposition, all heavy atoms).
2. Tetrad-G residue sets are encoded in the AMBER topology residue
   numbering of the MELD reference structures; see `analysis/rmsd_core.csv`
   columns for `n_core_atoms` per system.
3. Run `eltetrado` (Webba da Silva classifier) on the best-RMSD model of
   each source.

### Pairing rules derivation
1. Use the 118 / `pdb_mining_set` structures.
2. Annotate χ glycosidic torsion (anti/syn) per G in each tetrad
   (see `analysis/g4_classification.csv` for the gemmi-based output).
3. Group by topology family (Webba da Silva ONZM classes).
4. Tabulate the recurrent (i,j,k,l) anti/syn patterns; the resulting
   rules are reported in the manuscript (Equations 1–8) and Figure S3.

## Citation

If you use this dataset, please cite both the manuscript (NAR, 2026) and
this repository (see `CITATION.cff`).

## License

Data are released under the [Creative Commons Attribution 4.0 International
license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See
`LICENSE`.

## Contact

Corresponding authors:
- **Alberto Perez** — Quantum Theory Project, University of Florida
- **Pablo D. Dans** — Institute Pasteur of Montevideo / Universidad de la República (pdans@the-cellco.com)
