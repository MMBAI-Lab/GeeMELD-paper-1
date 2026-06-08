# Circular dichroism spectroscopy data

Processed circular dichroism (CD) spectra for the oligonucleotides analysed
in the GeeMELD paper.

## Format

Each `*_DE.csv` in `delta_epsilon/` is a Chirascan-CSV export with Δε values
(M⁻¹ cm⁻¹) as a function of wavelength (nm), for each buffer condition tested.

## Experimental conditions

- Instrument: Applied Photophysics Chirascan V100
- Sample concentration: 20 µM (post-dilution from 40 µM stock)
- Path length: 1 mm
- Temperature: 25 °C
- Number of scans: 3 per condition (averaged, buffer-subtracted)
- Wavelength range: 200–300 nm
- Step size: 1 nm

## Buffer conditions

| Code | Composition                          |
|------|--------------------------------------|
| BF1  | 40 mM Tris-HCl (pH 7.5)              |
| BF2  | BF1 + 10 mM KCl                      |
| BF3  | BF1 + 10 mM LiCl                     |
| BF4  | BF1 + 280 mM NaCl                    |
| BF5  | BF1 + 10 mM MgCl₂                    |

## Sample manifest

See `manifest.csv` for the full list of samples, their classification (G4
test set, aptamer control, non-G4 control), and the buffer conditions
recorded for each.
