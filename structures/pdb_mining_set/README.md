# PDB mining set

Unimolecular DNA G-quadruplex structures retrieved from the Protein Data
Bank, used in the manuscript to derive topology-dependent pairing rules.

## Selection criteria (manuscript)

- Single-stranded (unimolecular) DNA only
- No protein/ligand complexes that distort the G-quadruplex backbone
- No Z-G4 (left-handed) topology
- Filtered to 118 unique structures from the larger initial set

## Notes

- Each `.pdb` / `.cif` file contains the original deposited coordinates
  (first model only for NMR ensembles).
- The χ glycosidic torsion classification (anti/syn) for each guanine
  was computed with the `g4_classify` script in
  `analysis/g4_classification.csv`.

See `manifest.csv` for the full table with sequence, length, G-count,
estimated topology, syn ratio, and original file path.
