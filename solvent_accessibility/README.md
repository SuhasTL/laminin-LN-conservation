# Solvent Accessibility Analysis of the LAMB1 LN Domain

## Objective

The objective of this analysis was to evaluate the solvent accessibility of residues within the human laminin beta-1 (LAMB1) LN domain and investigate the relationship between evolutionary conservation and structural accessibility.

Particular attention was given to the 45 common conserved residues identified through six-species sequence alignment and ConSurf evolutionary conservation analysis. Exposed conserved residues containing ionisable side chains were identified for subsequent pH-dependent analysis.

## Computational Methodology

Solvent-accessible surface area (SASA) was calculated using the Shrake–Rupley algorithm implemented in Biopython. Calculations were performed for both the isolated LN domain and the full-length AlphaFold-predicted LAMB1 structure.

Relative solvent accessibility (RSA) was calculated by normalising residue-specific SASA values against the maximum accessible surface area values reported by Tien et al. (2013).

| **Parameter** | **Details** |
|---|---|
| Protein | Human laminin beta-1 (LAMB1) |
| UniProt accession | P07942 |
| Domain | Laminin N-terminal (LN) domain |
| Residue range | 31–270 |
| Total residues | 240 |
| Structural model | AlphaFold DB |
| SASA algorithm | Shrake–Rupley |
| Solvent probe radius | 1.4 Å |
| Sphere sampling points | 960 |
| RSA normalisation | Tien et al. (2013) |
| Accessibility threshold | 25% RSA |
| Primary structural context | Full-length predicted protein |
| Computational tools | Python, Biopython, Pandas and Matplotlib |
| Structural visualisation | UCSF ChimeraX |

Residues with RSA values of 25% or greater were classified as exposed, while residues below this threshold were operationally classified as buried.

## Quantitative Results

### Solvent Accessibility Distribution

| **Residue Group** | **Total Residues** | **Exposed** | **Buried** | **Exposed (%)** | **Buried (%)** |
|---|---:|---:|---:|---:|---:|
| Entire LN domain | 240 | 106 | 134 | 44.17 | 55.83 |
| Common conserved residues | 45 | 4 | 41 | 8.89 | 91.11 |
| Other LN domain residues | 195 | 102 | 93 | 52.31 | 47.69 |

The common conserved residues showed a lower proportion of solvent exposure compared with the remaining residues within the LN domain.

### Identification of Potential pH-Sensitive Residues

Among the four exposed common conserved residues, Asp245 was identified as an initial candidate for subsequent pKa prediction and pH-dependent protonation analysis.

| **Parameter** | **Result** |
|---|---|
| Amino acid | Aspartate (ASP) |
| Human LAMB1 residue position | 245 |
| Residue notation | D245 |
| ConSurf conservation grade | 8 |
| ConSurf conservation score | −0.828 |
| Solvent-accessible surface area | 49.325 Å² |
| Isolated domain RSA | 25.557% |
| Full-length protein RSA | 25.557% |
| AlphaFold pLDDT | 77.38 |

## Quantitative Analysis Files

| **File** | **Description** |
|---|---|
| `LAMB1_LN_solvent_accessibility_analysis.ipynb` | Computational analysis notebook |
| `LAMB1_LN_SASA_RSA.csv` | Integrated residue-level SASA, RSA, conservation and structural confidence data |
| `LAMB1_LN_accessibility_summary.csv` | Overall solvent accessibility statistics |
| `LAMB1_LN_common_residues_accessibility.csv` | Accessibility data for the 45 common conserved residues |
| `LAMB1_LN_common_accessibility_summary.csv` | Accessibility statistics of common conserved residues |
| `LAMB1_LN_exposed_ionisable_residues.csv` | Exposed common conserved residues containing ionisable side chains |
| `LAMB1_LN_acidic_pH_candidates.csv` | Initial candidates for acidic-pH analysis |
| `LAMB1_LN_accessibility_comparison.csv` | Accessibility comparison between common conserved and other residues |
| `LAMB1_LN_accessibility_distribution.png` | Comparative solvent accessibility distribution |
| `LAMB1_LN_RSA_profile.png` | Residue-level relative solvent accessibility profile |
| `LAMB1_LN_RSA_context_comparison.png` | Comparison of accessibility between the isolated domain and full-length protein |

## Structural Visualisation Files

| **File** | **Description** |
|---|---|
| `LAMB1_LN_accessibility_cartoon.png` | Cartoon representation of exposed and buried common conserved residues |
| `LAMB1_LN_exposed_conserved_surface.png` | Molecular surface representation of conserved residue accessibility |
| `LAMB1_LN_exposed_ionisable_surface.png` | Structural mapping of exposed conserved residues containing potentially ionisable side chains |
| `LAMB1_LN_accessibility_mapping.cxs` | ChimeraX session containing the structural accessibility mapping |

## Interpretation and Discussion

The analysis revealed that 91.11% of the common conserved residues were classified as buried, compared with 47.69% of the remaining LN domain residues. This observation suggests that many of the common conserved residues may contribute to maintaining the structural organisation and stability of the LN domain.

Asp245 was identified as an initial candidate for pH-dependent analysis based on its evolutionary conservation, predicted solvent accessibility and ionisable carboxyl group.

However, its RSA value was only slightly above the selected 25% threshold. Its accessibility classification is therefore sensitive to the threshold used.

These observations provide a computational basis for further investigation of the relationship between evolutionary conservation, structural accessibility and residue protonation.

## Limitations

- Solvent accessibility calculations were based on a predicted protein structure rather than an experimentally determined full-length structure.
- The 25% RSA threshold was selected as an operational classification criterion and does not represent a universal boundary between exposed and buried residues.
- The full-length LAMB1 model does not account for interactions with other laminin chains or extracellular matrix components.
- Residue-level solvent accessibility does not necessarily indicate direct accessibility of the ionisable side-chain group.
- Structural accessibility and evolutionary conservation alone cannot establish the functional involvement of individual residues in laminin polymerisation.
- Experimental validation is required to confirm the functional significance of the identified residues.

## Analysis Status

Quantitative solvent accessibility calculations, integration of evolutionary conservation data, structural visualisation and identification of potential pH-sensitive residues have been completed. The resulting computational datasets, graphical outputs and structural visualisations are documented in this directory.

## Further Analysis

Subsequent analysis will investigate residue-specific pKa values and predicted protonation behaviour at different pH conditions using PROPKA.

Particular attention will be given to Asp245, alongside other ionisable residues within the LN domain, to explore potential changes in protonation under acidic conditions.

## References

- Shrake A, Rupley JA. (1973). Environment and exposure to solvent of protein atoms. Lysozyme and insulin. *Journal of Molecular Biology*, 79(2), 351–371.  
  https://doi.org/10.1016/0022-2836(73)90011-9

- Tien MZ, Meyer AG, Sydykova DK, Spielman SJ, Wilke CO. (2013). Maximum Allowed Solvent Accessibilities of Residues in Proteins. *PLOS ONE*, 8(11), e80635.  
  https://doi.org/10.1371/journal.pone.0080635

- Cock PJA et al. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423.  
  https://doi.org/10.1093/bioinformatics/btp163

- Pettersen EF et al. (2021). UCSF ChimeraX: Structure visualization for researchers, educators, and developers. *Protein Science*, 30(1), 70–82.  
  https://doi.org/10.1002/pro.3943
