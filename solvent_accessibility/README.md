# Solvent Accessibility Analysis

## Objective

To quantitatively investigate the solvent accessibility of the human LAMB1 LN domain and examine the structural environment of common conserved residues.

## Computational Method

Solvent-accessible surface area was calculated using the Shrake–Rupley algorithm implemented in Biopython, with a probe radius of 1.4 Å and 960 sampling points per atom.

Relative solvent accessibility was calculated using amino acid-specific maximum solvent-accessible surface area values reported by Tien et al. (2013).

Both the isolated LN domain and full-length AlphaFold-predicted protein structure were analysed to examine the influence of structural context.

Residues with full-protein relative solvent accessibility values of at least 25% were classified as exposed.

## Reference

Tien MZ et al. (2013). Maximum Allowed Solvent Accessibilities of Residues in Proteins. PLOS ONE, 8(11), e80635.

https://doi.org/10.1371/journal.pone.0080635
