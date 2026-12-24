# Laminin LN Domain Conservation

## Project Start Date
29 November 2026

## Aim
To investigate the evolutionary conservation of laminin
LN domains across selected species using comparative
sequence and structural analysis, and to explore the
potential importance of conserved residues in laminin
polymerization.

## Objectives
- Retrieve laminin protein sequences from UniProt.
- Identify LN domains using InterPro.
- Perform multiple sequence alignment.
- Identify conserved amino acid residues.
- Analyse the structural location of conserved residues.
- Explore their potential functional significance.

## Tools and Databases
- UniProt
- Biopython
- InterPro
- Clustal Omega
- Jalview
- AlphaFold DB
- PyMOL

## Protein Sequence Data

### Human Laminin Beta-1 (LAMB1)

| Parameter | Details |
|---|---|
| Organism | Homo sapiens |
| Gene | LAMB1 |
| Protein name | Laminin subunit beta-1 |
| UniProt accession | P07942 |
| Review status | Reviewed |
| Protein length | 1786 amino acids |
| Domain | Laminin N-terminal |
| Domain start |31 |
| Domain end |270 |
| Domain length |240 |
| Annotation source |PROSITE-ProRule: PRU00466 |

Source: https://www.uniprot.org/uniprotkb/P07942/entry

### Cross-Species LAMB1 Dataset

| Species | UniProt ID | Review status | Protein length | LN start | LN end | LN length | Annotation source |
|---|---|---|---|---|---|---|---|
| Human | P07942 | Reviewed | 1786 |31 |270 |240 |PROSITE-ProRule: PRU00466 |
| Mouse | P02469 |Reviewed | 1786 |31 |270 |240 |PROSITE-ProRule: PRU00466 |
| Cow | F1MNT4 | Unreviewed |1786 |31 |270 |240 |PROSITE: PS51117 |
| Chicken | A0A8V0Y380 | Unreviewed |1785 |29 |268 |240 |PROSITE: PS51117 |
| Frog | A0A8J0QLR4 | Unreviewed |1782 |30 |269 |240 |PROSITE: PS51117 |
| Zebrafish | Q8JHV7 | unreviewed |1785 |27 |267 |241 |PROSITE: PS51117 |

## Multiple Sequence Alignment

### Objective

To identify conserved and variable amino acid regions
within the laminin beta-1 LN domain across six
vertebrate species.

### Methodology

- The extracted LN-domain sequences were combined
  into a single FASTA file.
- Multiple sequence alignment was performed using
  Clustal Omega.
- The resulting alignment was imported into
  Jalview (version 2.11.5.3).
- ClustalX colouring and conservation shading were
  applied to visualize conserved amino acid regions.
- The conservation annotation graph was enabled
  to examine conservation across alignment positions.

### Alignment Results

| Parameter | Result |
|---|---|
| Number of species | 6 |
| Alignment length | 241 columns |
| Alignment tool | Clustal Omega |
| Visualization tool | Jalview |
| Sequences retained | 6 |

### Conservation Visualization

<img src="alignment_results/LAMB1_LN_conservation.png.png" alt="LAMB1 LN Domain Conservation" width="100%">

**Figure 1:** Multiple sequence alignment of the laminin beta-1 LN domain across six vertebrate species, visualized using Jalview.


### Preliminary Observations

- Several amino acid regions were conserved across
  all six species.
- Human, mouse and cow showed extensive sequence
  similarity.
- Zebrafish displayed greater sequence variation
  compared with the mammalian sequences.
- Several cysteine residues were conserved across
  all six species.
- Most alignment gaps were observed near the
  C-terminal end of the extracted domains.

### Quantitative Conservation Analysis

#### Pairwise Sequence Identity

Pairwise sequence identity was calculated to quantify
the amino acid sequence similarity of the laminin
beta-1 LN domain across the six vertebrate species.

#### Methodology

- The Clustal Omega alignment was imported into
  Google Colab using Biopython.
- The alignment was converted into FASTA format
  while retaining the alignment gaps.
- Pairwise sequence identity was calculated using
  Python by comparing amino acids at corresponding
  alignment positions.
- Positions containing gaps in either sequence
  were excluded from the calculation.

**Percentage Identity = (Number of identical residues /
Number of compared residues) × 100**

#### Pairwise Sequence Identity Matrix

The identity matrix represents the percentage of
identical amino acids between each pair of species.


#### Generated Files

| File | Description |
|---|---|
| [Aligned FASTA](alignment_results/LAMB1_LN_aligned.fasta) | Contains the aligned LN-domain amino acid sequences of six vertebrate species, with alignment gaps retained. Used for subsequent conservation and evolutionary analyses. |
| [Identity Matrix](alignment_results/LAMB1_LN_identity_matrix.txt) | Contains a 6 × 6 matrix of pairwise amino acid sequence identity percentages calculated using Python, excluding positions containing gaps in either sequence. |



| Species | Human | Mouse | Cow | Chicken | Frog | Zebrafish |
|---|---:|---:|---:|---:|---:|---:|
| Human | 100.00 | 98.29 | 98.71 | 90.83 | 83.69 | 83.75 |
| Mouse | 98.29 | 100.00 | 97.84 | 91.03 | 83.69 | 84.19 |
| Cow | 98.71 | 97.84 | 100.00 | 90.95 | 83.62 | 83.62 |
| Chicken | 90.83 | 91.03 | 90.95 | 100.00 | 85.84 | 84.58 |
| Frog | 83.69 | 83.69 | 83.62 | 85.84 | 100.00 | 82.40 |
| Zebrafish | 83.75 | 84.19 | 83.62 | 84.58 | 82.40 | 100.00 |

**Table 1:** Pairwise amino acid sequence identity (%)
of the laminin beta-1 LN domain across six vertebrate
species. Positions containing alignment gaps in either
sequence were excluded from the calculation.

#### Observations

- Pairwise sequence identity ranged from 82.40%
  to 98.71% between different species.
- Human and cow exhibited the highest pairwise
  sequence identity (98.71%).
- Mammalian sequences showed high identity,
  ranging from 97.84% to 98.71%.
- Frog and zebrafish exhibited the lowest pairwise
  sequence identity (82.40%).
- Despite evolutionary divergence, substantial
  sequence identity was retained across all six
  vertebrate species.

These findings suggest that the LN domain is
evolutionarily conserved. Further residue-level
analysis and structural mapping are required to
investigate the potential biological significance
of individual conserved regions.

### Residue-Level Conservation Analysis

#### Objective

To identify fully conserved amino acid regions across
the LN domains of six vertebrate species and map
these regions to the full-length human LAMB1 protein
(P07942).

#### Methodology

- Each alignment position was examined using Python
  and Biopython.
- Positions containing identical amino acids across
  all six species, without alignment gaps, were
  classified as fully conserved.
- Continuous stretches of at least five fully
  conserved amino acids were identified.
- Alignment positions were mapped to the corresponding
  residue positions in human LAMB1.

#### Conserved Regions

| Alignment Positions | Human LAMB1 Positions | Conserved Sequence | Length (aa) |
|---|---|---|---:|
| 2–16 | 32–46 | EGSCYPATGDLLIGR | 15 |
| 35–42 | 65–72 | CIVSHLQE | 8 |
| 67–79 | 96–108 | IENVVTTFAPNRL | 13 |
| 82–88 | 111–117 | WWQSENG | 7 |
| 90–96 | 119–125 | ENVTIQL | 7 |
| 98–119 | 127–148 | LEAEFHFTHLIMTFKTFRPAAM | 22 |
| 134–142 | 163–171 | YRYFAYDCE | 9 |
| 164–177 | 193–206 | RYSDIEPSTEGEVI | 14 |
| 181–185 | 210–214 | LDPAF | 5 |
| 201–205 | 230–234 | ITNLR | 5 |
| 210–222 | 239–251 | KLHTLGDNLLDSR | 13 |
| 227–232 | 256–261 | FKYYYA | 6 |

**Table 3:** Fully conserved amino acid stretches
and their corresponding residue positions in human
LAMB1.

#### Results and Interpretation

A highly conserved region of 22 consecutive amino
acids was identified between residues 127 and 148
of human LAMB1.

The presence of fully conserved regions across
evolutionarily divergent species suggests possible
structural or functional constraints within the
LN domain.

Further structural analysis is required to investigate
the biological significance of these conserved residues.

#### Generated Files

| File | Description |
|---|---|
| [Conserved Regions](alignment_results/LAMB1_LN_conserved_regions.csv) | Conserved amino acid stretches and their corresponding human LAMB1 residue positions. |
| [Analysis Notebook](LAMB1_LN_conservation_analysis.ipynb) | Python workflow for quantitative conservation analysis and residue position mapping. |

**Table 4:** Description of files generated during
residue-level conservation analysis.

Document residue-level conservation analysis and conserved regions


## Structural Analysis of the LN Domain

### Objective

To investigate the three-dimensional structure of
the human laminin beta-1 LN domain and evaluate
its local structural prediction confidence.

### Structure Retrieval

The predicted structure of human laminin beta-1
was obtained from the AlphaFold Protein Structure
Database.

| Parameter | Details |
|---|---|
| Protein | Laminin subunit beta-1 |
| Gene | LAMB1 |
| Organism | Homo sapiens |
| UniProt accession | P07942 |
| Structure source | AlphaFold Database |
| Model version | v6 |
| LN-domain positions | 31–270 |
| Domain length | 240 amino acids |
| Visualization tool | UCSF ChimeraX |

### Methodology

- The AlphaFold predicted structure was imported
  into UCSF ChimeraX.
- Residues 31–270 were selected based on the
  LN-domain boundaries used in sequence analysis.
- The LN domain was highlighted within the
  full-length protein.
- The domain was displayed separately for
  detailed structural visualization.
- Structural prediction confidence was visualized
  using AlphaFold pLDDT scores.

### LN-Domain Localization

![LN-domain localization](structure_analysis/LAMB1_LN_localization.png)

**Figure:** Localization of the LN domain
(residues 31–270), highlighted in blue within
the full-length human laminin beta-1 structure
shown in grey.

### Structural Prediction Confidence

![LN-domain confidence](structure_analysis/LAMB1_LN_pLDDT.png)

**Figure:** Predicted structure of the human
laminin beta-1 LN domain coloured according
to AlphaFold pLDDT confidence scores.

| pLDDT Score | Confidence Level |
|---|---|
| 90–100 | Very high |
| 70–<90 | High |
| 50–<70 | Low |
| Below 50 | Very low |

### Generated Files

| File | Description |
|---|---|
| [AlphaFold Structure](structure_analysis/AF-P07942-F1-model_v6.pdb) | Original predicted structure of human LAMB1. |
| [LN-Domain Localization](structure_analysis/LAMB1_LN_localization.png) | Structural localization of the LN domain. |
| [Confidence Visualization](structure_analysis/LAMB1_LN_pLDDT.png) | LN-domain structure coloured by pLDDT scores. |
| [ChimeraX Session](structure_analysis/LAMB1_LN_structure_analysis.cxs) | Saved molecular visualization session. |

Structural prediction confidence does not directly
establish the functional importance of conserved
amino acid residues.

### Quantitative Structural Confidence Analysis

To evaluate the structural prediction confidence of the human laminin beta-1 LN domain, per-residue pLDDT scores were extracted from the AlphaFold-predicted structure (UniProt accession: P07942) using the Biopython PDB module in Google Colab.

The analysis covered residues 31–270, corresponding to 240 amino acids. Descriptive statistics were calculated, and residues were classified into four structural confidence categories.

| pLDDT score | Confidence level |
|---|---|
| 90–100 | Very high |
| 70–<90 | High |
| 50–<70 | Low |
| <50 | Very low |

#### Structural Confidence Profile

![LAMB1 LN Domain Confidence Profile](structure_analysis/LAMB1_LN_confidence_profile.png)

**Figure:** Per-residue pLDDT confidence profile of the human laminin beta-1 LN domain. Dashed horizontal lines represent the thresholds separating the four structural confidence categories.

#### Quantitative Structural Confidence Results
Descriptive statistics were calculated from the per-residue pLDDT scores to evaluate the overall structural prediction confidence and its variation across the LN domain.

| Parameter | Value |
|---|---:|
| Total residues | 240 |
| Mean pLDDT | 86.07 |
| Minimum pLDDT | 50.28 |
| Maximum pLDDT | 96.31 |
| Standard deviation | 8.81 |

**Table:** Descriptive statistics of per-residue pLDDT scores across the human laminin beta-1 LN domain.

The 240 residues of the human laminin beta-1 LN domain were classified into four confidence categories based on their pLDDT scores.

| Confidence Level | pLDDT Range | Number of Residues | Percentage (%) |
|---|---|---:|---:|
| Very high | 90–100 | 97 | 40.42 |
| High | 70–<90 | 125 | 52.08 |
| Low | 50–<70 | 18 | 7.50 |
| Very low | <50 | 0 | 0.00 |
| **Total** | | **240** | **100.00** |

**Table:** Distribution of structural prediction confidence across the human laminin beta-1 LN domain.

#### Interpretation
The human laminin beta-1 LN domain exhibited a mean pLDDT score of 86.07, indicating high overall local structural prediction confidence. The scores ranged from 50.28 to 96.31, with a standard deviation of 8.81, reflecting variation in prediction confidence across the domain.

Of the 240 residues analysed, 222 (92.50%) exhibited high or very high structural prediction confidence. The remaining 18 residues (7.50%) exhibited low confidence, while no residues were classified as having very low confidence.

These findings support the use of the predicted LN domain structure for subsequent computational mapping of evolutionarily conserved residues. However, regions with lower pLDDT scores should be interpreted cautiously.

High structural prediction confidence does not independently establish functional significance or experimental structural accuracy.
#### Generated Files


| **File** | **Description** |
|---|---|
| `LAMB1_LN_confidence.csv` | Individual residue positions, amino acids and pLDDT scores. |
| `LAMB1_LN_confidence_summary.csv` | Distribution of residues across structural confidence categories. |
| `LAMB1_LN_confidence_statistics.csv` | Descriptive statistics of per-residue pLDDT scores. |
| `LAMB1_LN_confidence_profile.png` | Graphical representation of per-residue structural confidence. |
| `LAMB1_LN_structural_analysis.ipynb` | Python notebook containing the methodology and quantitative analysis. |

**Table:** Description of files generated during the quantitative structural confidence analysis of the human laminin beta-1 LN domain.

### Comparison with Experimentally Determined Structure

#### Objective

To assess the structural agreement between the AlphaFold-predicted human LAMB1 LN domain and an experimentally determined laminin beta-1 structure.

#### Methodology

The LN domain (residues 31–270) was extracted from the AlphaFold-predicted human LAMB1 structure (UniProt accession: P07942) using Biopython. An experimental structure was obtained from the RCSB Protein Data Bank.

Structural superposition was performed using the Matchmaker tool in UCSF ChimeraX. Root mean square deviation (RMSD) and the number of aligned residue pairs were recorded to assess structural similarity.

#### Structural Superposition

![Structural superposition of the LAMB1 LN domain](structure_analysis/LAMB1_LN_structural_superposition.png)

**Figure:** Structural superposition of the AlphaFold-predicted human LAMB1 LN domain (blue) and the experimental structure (orange).

#### Quantitative Structural Comparison

| Parameter | Result |
|---|---|
| Predicted structure | AlphaFold P07942 |
| Experimental PDB ID | Pending verification |
| Alignment tool | ChimeraX Matchmaker |
| Total aligned residue pairs | Pending verification |
| RMSD before pruning (Å) | Pending verification |
| Residue pairs retained after pruning | Pending verification |
| RMSD after pruning (Å) | Pending verification |

#### Generated Files

| File | Description |
|---|---|
| `LAMB1_LN_domain.pdb` | Extracted human LN domain structure |
| `LAMB1_LN_structural_superposition.png` | Structural superposition figure |
| `LAMB1_LN_structural_comparison.cxs` | Saved ChimeraX session |
| `LAMB1_LN_alignment_log.html` | Structural alignment log and RMSD results |

### Structural Mapping of Conserved Residues

#### Objective

To investigate the spatial distribution of conserved amino acid regions within the laminin beta-1 LN domain and examine their corresponding locations in predicted and experimentally determined structures.

#### Methodology

Conserved stretches identified through multiple sequence alignment of six vertebrate species were mapped onto the AlphaFold-predicted human LAMB1 LN domain using UCSF ChimeraX.

Sequence alignment between the predicted human structure and the experimental mouse structure (PDB ID: 4AQS) was used to establish residue correspondence. Residues without resolved experimental coordinates were excluded from the experimental structural visualisation.

Conserved stretches were highlighted in red, while the remaining residues were displayed in grey.

#### Mapping onto the Predicted Structure

![Conserved regions in the predicted LN domain](structure_analysis/LAMB1_LN_conserved_cartoon.png)

**Figure:** Cartoon representation of the human LAMB1 LN domain showing conserved amino acid stretches identified through multiple sequence alignment.

![Surface representation of conserved regions](structure_analysis/LAMB1_LN_conserved_surface.png)

**Figure:** Molecular surface representation showing the spatial distribution of conserved regions within the predicted LN domain.

#### Mapping onto the Experimental Structure

![Conserved regions in the experimental structure](structure_analysis/LAMB1_LN_experimental_conservation.png)

**Figure:** Structural mapping of corresponding conserved residues onto the experimentally determined mouse laminin beta-1 structure.
#### Mapping onto the Experimental Structure

**Observations:**

The mapped conserved residues were distributed across both beta-sheet and loop regions of the experimentally determined LN domain. Several conserved stretches were located within the central beta-sheet architecture. Five residues lacked resolved experimental coordinates and were therefore excluded from the structural mapping. These observations provide a basis for further investigation of residue conservation and solvent accessibility.
#### Quantitative Residue Mapping

| Parameter | Result |
|---|---:|
| Conserved stretches identified | 12 |
| Residues within conserved stretches | 124 |
| Successfully mapped experimental residues | 119 |
| Residues without resolved experimental coordinates | 5 |
| Successful mapping percentage | 95.97% |

The five residues without resolved experimental coordinates were excluded from the experimental visualisation. Structural mapping provides a basis for subsequent evolutionary conservation and solvent accessibility analyses.

#### Generated Files

| File | Description |
|---|---|
| `LAMB1_LN_conserved_cartoon.png` | Conserved regions on the predicted structure |
| `LAMB1_LN_conserved_surface.png` | Molecular surface representation |
| `LAMB1_LN_experimental_conservation.png` | Conserved regions on the experimental structure |
| `LAMB1_LN_residue_mapping.csv` | Correspondence between human and experimental residue positions |
| `LAMB1_LN_conserved_mapping.cxs` | Predicted structure mapping session |
| `LAMB1_LN_experimental_conservation.cxs` | Experimental structure mapping session |

#### Limitations

Sequence conservation and structural localisation alone do not establish the functional importance of individual residues. Further solvent accessibility analysis and experimental investigation are required to assess their potential involvement in laminin interactions.

### Evolutionary Conservation Analysis Using ConSurf

#### Objective

To assess residue-specific evolutionary conservation within the human LAMB1 LN domain using a broader set of homologous protein sequences and compare the results with the previous six-species conservation analysis.

#### Methodology

The extracted human LAMB1 LN domain structure (residues 31–270) was submitted to the ConSurf server for evolutionary conservation analysis. ConSurf assigns conservation grades ranging from 1 (variable) to 9 (highly conserved), accounting for evolutionary relationships among homologous sequences.

#### Analysis Status

The ConSurf analysis has been completed, and the generated files have been retrieved. Quantitative comparison with the previous conservation analysis is in progress.

The original output files are available in the [ConSurf Analysis](consurf_analysis/) directory.
### Limitations

Differences in annotated LN-domain boundaries may contribute to terminal alignment gaps. The sequence conservation analysis was limited to six selected vertebrate species and may not fully represent broader evolutionary diversity.

The structural analysis relies on an AlphaFold-predicted model rather than an experimentally determined structure. Although most residues exhibited high or very high pLDDT scores, regions with lower confidence require cautious interpretation.

Further evolutionary conservation analysis and structural mapping are required to investigate the potential significance of conserved residues. Sequence conservation and structural prediction alone cannot establish functional significance without experimental validation.
## Research Log

### Day 1 - 29 November 2026
- Initiated the research project.
- Defined the research aim and objectives.
- Set up the GitHub repository.

## Project Status
In progress.

