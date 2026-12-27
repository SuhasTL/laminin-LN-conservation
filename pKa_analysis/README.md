# pKa Prediction and pH-Dependent Protonation Analysis

## Objective

To investigate predicted residue-specific pKa values and pH-dependent protonation behaviour within the human LAMB1 LN domain and integrate these predictions with evolutionary conservation, solvent accessibility and structural confidence.

## Computational Tools

| Tool | Application |
|---|---|
| PROPKA | Residue-specific pKa prediction |
| AlphaFold Database | Predicted protein structures |
| Python | Computational data processing |
| Pandas and NumPy | Quantitative analysis |
| Matplotlib | Graphical visualisation |
| UCSF ChimeraX | Structural mapping |
| Google Colab | Reproducible computational workflow |

## Input Data

| File | Source |
|---|---|
| `LAMB1_LN_domain.pdb` | `structure_analysis/` |
| `AF-P07942-F1-model_v6.pdb` | `structure_analysis/` |
| `LAMB1_LN_SASA_RSA.csv` | `solvent_accessibility/` |

## Quantitative Results

| Parameter | Result |
|---|---:|
| Total residue records | 85 |
| Valid paired predictions | 78 |
| Excluded paired predictions | 7 |
| Successfully matched accessibility records | 85 |
| Mean pKa difference | 0.0404 |
| Mean absolute pKa difference | 0.1545 |
| Maximum absolute pKa difference | 2.3000 |
| Standard deviation of pKa differences | 0.4929 |
| Potentially pH-sensitive residues | 32 |
| Exposed pH-sensitive residues | 21 |
| Buried pH-sensitive residues | 11 |
| Common conserved pH-sensitive residues | 3 |
| Selected exposed candidates | 2 |

Seven cysteine records containing exceptional predicted pKa values of 99.99 were excluded from quantitative comparison.

## Selected Residues

| Residue | Predicted pKa | Classification |
|---|---:|---|
| Asp41 | 5.39 | Common conserved pH-sensitive |
| His135 | 5.14 | Common conserved pH-sensitive |
| Glu128 | 3.52 | Common conserved pH-sensitive |
| Glu204 | 5.02 | Exposed pH-sensitive candidate |
| Glu115 | 4.34 | Exposed pH-sensitive candidate |
| Asp245 | 2.23 | Comparison residue |

## Generated Files

### Original PROPKA Outputs

| File | Description |
|---|---|
| `LAMB1_LN_domain.pka` | Original PROPKA predictions for the isolated LN domain |
| `AF-P07942-F1-model_v6.pka` | Original PROPKA predictions for full-length LAMB1 |

### Quantitative Analysis Files

| File | Description |
|---|---|
| `LAMB1_LN_pKa_analysis.ipynb` | Computational analysis notebook |
| `LAMB1_LN_pKa_comparison.csv` | Complete comparison of residue-specific pKa predictions |
| `LAMB1_LN_valid_pKa_predictions.csv` | Valid paired predictions after exclusion of exceptional values |
| `LAMB1_LN_integrated_protonation.csv` | Integrated pKa, protonation, conservation, accessibility and confidence dataset |
| `LAMB1_LN_pH_sensitive_residues.csv` | Residues satisfying the protonation-change criterion |
| `LAMB1_LN_conserved_pH_sensitive_residues.csv` | Common conserved pH-sensitive residues |
| `LAMB1_LN_exposed_pH_sensitive_residues.csv` | Selected exposed candidates satisfying the additional screening criteria |
| `LAMB1_LN_selected_candidates.csv` | Final selected residues and comparison residue |
| `LAMB1_LN_pKa_statistics.csv` | Descriptive statistics and quantitative summary |

### Graphical Analysis Files

| File | Description |
|---|---|
| `LAMB1_LN_pKa_context_comparison.png` | Comparison of isolated and full-length pKa predictions |
| `LAMB1_LN_candidate_protonation_curves.png` | Predicted protonation curves of selected residues |
| `LAMB1_LN_protonation_heatmap.png` | Predicted protonated fractions at selected pH values |

### Structural Visualisation Files

| File | Description |
|---|---|
| `LAMB1_LN_pH_sensitive_cartoon.png` | Cartoon representation of selected residues |
| `LAMB1_LN_pH_sensitive_surface.png` | Molecular surface representation of selected residues |
| `LAMB1_LN_pH_sensitive_mapping.cxs` | ChimeraX structural mapping session |

## Reproducibility

1. Open `LAMB1_LN_pKa_analysis.ipynb` in Google Colab.
2. Install the required computational packages.
3. Upload the input protein structures and solvent accessibility dataset.
4. Perform PROPKA calculations for both structural contexts.
5. Extract and validate residue-specific pKa predictions.
6. Integrate the predictions with the solvent accessibility and conservation dataset.
7. Calculate protonation fractions and apply the exploratory screening criteria.
8. Generate the quantitative datasets and graphical outputs.

## Interpretation

A total of 32 residues exhibited a predicted protonation change of at least 20 percentage points between pH 7.4 and pH 4.0.

Three residues satisfied both conservation criteria, while two additional exposed residues were identified using a broader conservation threshold.

Asp245 exhibited limited predicted protonation change despite its conservation and solvent accessibility, highlighting the importance of considering residue-specific pKa values when identifying potentially pH-sensitive residues.

## Integration with Electrostatic Analysis

The predicted pKa values and pH-dependent
protonation profiles were used to select six
residues for subsequent electrostatic analysis.

Glu115 and Glu204 were prioritised based on
their solvent accessibility, predicted
protonation changes and structural confidence.

Subsequent APBS calculations indicated an
increase in local electrostatic potential
around both residues under acidic conditions.

Asp41 showed a substantial predicted change
but was represented by only one local
electrostatic sampling point. Its interpretation
was therefore limited.

These findings provide computational hypotheses
for further investigation rather than direct
evidence of involvement in laminin polymerisation.

The electrostatic analysis is documented in the
[electrostatic analysis folder](../electrostatic_analysis/).
## Limitations

The analysis relies on computationally predicted structures, empirical pKa estimates and approximate protonation calculations. The selected residues represent exploratory candidates rather than experimentally validated functional sites.

Structural mapping does not demonstrate pH-dependent conformational changes or electrostatic potential.

## Analysis Status

Quantitative pKa prediction, protonation analysis, candidate selection and structural mapping completed.

## References

1. Olsson MHM, Søndergaard CR, Rostkowski M, Jensen JH. (2011). PROPKA3: Consistent Treatment of Internal and Surface Residues in Empirical pKa Predictions. *Journal of Chemical Theory and Computation*, 7(2), 525–537. https://doi.org/10.1021/ct100578z

2. Søndergaard CR, Olsson MHM, Rostkowski M, Jensen JH. (2011). Improved Treatment of Ligands and Coupling Effects in Empirical Calculation and Rationalization of pKa Values. *Journal of Chemical Theory and Computation*, 7(7), 2284–2295. https://doi.org/10.1021/ct200133y

3. Pettersen EF et al. (2021). UCSF ChimeraX: Structure Visualization for Researchers, Educators, and Developers. *Protein Science*, 30(1), 70–82. https://doi.org/10.1002/pro.3943
