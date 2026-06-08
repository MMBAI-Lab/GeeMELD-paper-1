<p align="center">
  <img src="figure_toc.jpg" alt="GeeMELD graphical abstract" width="600">
</p>

<p align="center">
  <a href="https://doi.org/10.5281/zenodo.20600170"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.20600170.svg" alt="DOI"></a>
  <a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg" alt="License: CC BY 4.0"></a>
</p>

# GeeMELD reproducibility dataset

Companion data repository for the manuscript:

> **GeeMELD: Integrative modeling of DNA G-quadruplex folding using circular dichroism and topology-derived pairing rules**
>
> Jokent Gaza<sup>1,2,‡</sup>, Santiago Pintos<sup>3,4,‡</sup>, Ari Zeida<sup>5</sup>, Victoria Calzada<sup>4</sup>, Gabriela da Rosa<sup>3</sup>, Alberto Perez<sup>1,2,\*</sup>, Pablo D. Dans<sup>3,6,\*</sup>
>
> <sup>1</sup> Department of Chemistry, University of Florida, Gainesville, Florida, United States.
> <sup>2</sup> Quantum Theory Project, University of Florida, Gainesville, Florida, United States.
> <sup>3</sup> Department of Biological Sciences, CENUR LN, Universidad de la República, Salto, Uruguay.
> <sup>4</sup> Centro de Investigaciones Nucleares, Facultad de Ciencias, Universidad de la República, Montevideo, Uruguay.
> <sup>5</sup> Departamento de Bioquímica and Centro de Investigaciones Biomédicas, Facultad de Medicina, Universidad de la República, Montevideo, Uruguay.
> <sup>6</sup> Bioinformatics Unit, Institute Pasteur of Montevideo, Montevideo, Uruguay.
>
> <sup>‡</sup> These authors contributed equally to this work.
> <sup>\*</sup> Corresponding authors: Alberto Perez ([perez@chem.ufl.edu](mailto:perez@chem.ufl.edu)), Pablo D. Dans ([pdans@pasteur.edu.uy](mailto:pdans@pasteur.edu.uy)).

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
├── figure_toc.jpg                           ← graphical abstract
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
1. Use the structures in `structures/pdb_mining_set/`.
2. Annotate χ glycosidic torsion (anti/syn) per G in each tetrad
   (see `analysis/g4_classification.csv` for the gemmi-based output).
3. Group by topology family (Webba da Silva ONZM classes).
4. Tabulate the recurrent (i,j,k,l) anti/syn patterns; the resulting
   rules are reported in the manuscript (Equations 1–8) and Figure S3.

## Related resources

- **Source code (GeeMELD pipeline)**: https://github.com/PDNALab/geemeld
- **Raw H,T-REMD trajectories**: deposited in Zenodo under DOI [10.5281/zenodo.20402020](https://doi.org/10.5281/zenodo.20402020).
- **This dataset on Zenodo (archived snapshot)**: [10.5281/zenodo.20600170](https://doi.org/10.5281/zenodo.20600170).

## Citation

If you use this dataset, please cite both the manuscript and this repository.
See [`CITATION.cff`](CITATION.cff) for the structured citation entry that
GitHub renders as "Cite this repository" on the sidebar.

## License

Data are released under the [Creative Commons Attribution 4.0 International
license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See
[`LICENSE`](LICENSE).

## Contact

Corresponding authors:
- **Alberto Perez** — Quantum Theory Project, University of Florida — [perez@chem.ufl.edu](mailto:perez@chem.ufl.edu)
- **Prof. Pablo D. Dans** — CENUR LN, Universidad de la República (Salto, Uruguay) /
  Bioinformatics Unit, Institute Pasteur of Montevideo —
  [pdans@pasteur.edu.uy](mailto:pdans@pasteur.edu.uy) ·
  [Danslab](https://www.danslab.xyz)
