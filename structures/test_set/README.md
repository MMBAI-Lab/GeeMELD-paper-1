# Test-set structures (20 systems × 4 sources)

Per-system contents:

```
test_set/
├── exp/                ← experimental reference (.pdb or .cif)
├── geemeld/<PDBID>/    ← best_ensemble.pdb + cluster_c0..c3.pdb
├── af3/<PDBID>/        ← model_0.cif … model_4.cif (AlphaFold 3, ranked)
└── boltz2/<PDBID>/     ← model_0.cif … model_4.cif (Boltz-2, ranked)
```

| Topology     | n  | PDB IDs                                                       |
|--------------|----|---------------------------------------------------------------|
| Parallel     | 9  | 2KQH, 2L88, 2MGN, 4DA3, 5CCW, 6ZL9, 6ZTE, 7E5P, 7LL0          |
| Antiparallel | 8  | 2M6W, 5J4W, 5YEY, 6JKN, 6ZX7, 7OTB, 7Z9L, 8RW2                |
| Hybrid       | 3  | 2JSM, 5MTA, 8R6D                                              |

## Notes on file conventions

- **AF3**: model 0 is the top-ranked model by AF3's confidence scoring
  (pTM / iptm). Models 1–4 are the next 4 ranked.
- **Boltz-2**: same convention — model 0 is the top-ranked.
- **GeeMELD `best_ensemble.pdb`**: the trajectory frame with the lowest
  RMSD_core against the experimental reference, extracted from the
  H,T-REMD ensemble (replicas with lowest restraint energy).
- **GeeMELD `cluster_cN.pdb`**: representative (centroid) of the
  Nth-largest cluster from the CPPTRAJ hierarchical clustering of the
  five lowest-replica trajectories (second half).

See `manifest.csv` for original source paths and per-file notes.
