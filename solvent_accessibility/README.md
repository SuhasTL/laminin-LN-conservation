# Solvent Accessibility Analysis

## Objective

To quantitatively investigate the solvent accessibility of the human LAMB1 LN domain and examine the structural environment of common conserved residues.

## Computational Method

Solvent-accessible surface area was calculated using the Shrake–Rupley algorithm implemented in Biopython, with a probe radius of 1.4 Å and 960 sampling points per atom.

Relative solvent accessibility was calculated using amino acid-specific maximum solvent-accessible surface area values reported by Tien et al. (2013).

Both the isolated LN domain and full-length AlphaFold-predicted protein structure were analysed to examine the influence of structural context.

Residues with full-protein relative solvent accessibility values of at least 25% were classified as exposed.

## Structural Visualisation Files

| File | Description |
|---|---|
| `LAMB1_LN_accessibility_cartoon.png` | Cartoon representation of exposed and buried common conserved residues |
| `LAMB1_LN_exposed_conserved_surface.png` | Molecular surface representation of conserved residue accessibility |
| `LAMB1_LN_exposed_ionisable_surface.png` | Structural mapping of exposed conserved residues containing potentially ionisable side chains |
| `LAMB1_LN_accessibility_mapping.cxs` | ChimeraX session containing the structural accessibility mapping |

## Analysis Status

Structural visualisations have been generated. Quantitative datasets, accessibility statistics and graphical outputs will be documented following verification of the computational results.

## Further Analysis

The exposed common conserved residues containing ionisable side chains will be investigated through computational prediction of pKa values and pH-dependent protonation behaviour.



- Cock PJA et al. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423.  
  https://doi.org/10.1093/bioinformatics/btp163

- Pettersen EF et al. (2021). UCSF ChimeraX: Structure visualization for researchers, educators, and developers. *Protein Science*, 30(1), 70–82.  
  https://doi.org/10.1002/pro.3943
