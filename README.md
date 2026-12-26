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

## Evolutionary Conservation Analysis Using ConSurf

### Background and Rationale

The initial multiple sequence alignment of six vertebrate species revealed substantial sequence conservation within the laminin beta-1 LN domain. However, sequence identity across a limited number of species does not necessarily reflect the evolutionary constraints acting on individual amino acid residues.

To extend the initial analysis, ConSurf was used to estimate residue-specific evolutionary conservation using a broader set of homologous protein sequences while accounting for their evolutionary relationships.

### Objectives

- To quantify residue-specific evolutionary conservation across the human LAMB1 LN domain.
- To investigate the spatial distribution of conserved and variable residues within the three-dimensional structure.
- To compare evolutionary conservation estimated by ConSurf with sequence conservation identified through the six-species multiple sequence alignment.
- To identify candidate residues for subsequent solvent accessibility and physicochemical analyses.

### Input Structure and Computational Tools

| Parameter | Description |
|---|---|
| Protein | Human laminin beta-1 (LAMB1) |
| UniProt accession | P07942 |
| Structural source | AlphaFold Protein Structure Database |
| Domain | Laminin N-terminal (LN) domain |
| Chain | A |
| Residue range | 31–270 |
| Total residues | 240 |
| Input structure | `LAMB1_LN_domain.pdb` |
| Evolutionary conservation tool | ConSurf |
| Quantitative analysis | Python, pandas |
| Graphical analysis | Matplotlib, matplotlib-venn |
| Structural visualisation | UCSF ChimeraX |

### Methodology

The extracted AlphaFold-predicted human LAMB1 LN domain structure was submitted to the ConSurf server for evolutionary conservation analysis.

ConSurf estimates residue-specific evolutionary conservation from homologous protein sequences while accounting for evolutionary relationships. The resulting normalised conservation scores are converted into nine conservation grades, ranging from grade 1 (variable) to grade 9 (highly conserved).

The original ConSurf output was processed using Python to extract residue positions, amino acid identities, normalised conservation scores, conservation grades and insufficient-data indicators.

Residue numbering was validated against the original human LAMB1 sequence positions. The processed dataset contained 240 unique residue positions spanning residues 31–270.

For quantitative interpretation, conservation grades were grouped into three analytical categories:

- Variable residues: grades 1–3
- Intermediate conservation: grades 4–7
- Highly conserved residues: grades 8–9

These categories were defined for the purposes of the present analysis.

### Quantitative Conservation Results

All 240 LN domain residues were assigned conservation grades. No residues were flagged by ConSurf as having insufficient data.

| Conservation Grade | Number of Residues | Percentage (%) |
|---|---:|---:|
| 1 | 13 | 5.42 |
| 2 | 9 | 3.75 |
| 3 | 19 | 7.92 |
| 4 | 27 | 11.25 |
| 5 | 37 | 15.42 |
| 6 | 24 | 10.00 |
| 7 | 43 | 17.92 |
| 8 | 33 | 13.75 |
| 9 | 35 | 14.58 |
| **Total** | **240** | **100.00** |

**Table:** Distribution of residue-specific evolutionary conservation grades within the human LAMB1 LN domain.

![ConSurf conservation grade distribution](consurf_analysis/LAMB1_LN_ConSurf_distribution.png)

**Figure:** Distribution of evolutionary conservation grades across the 240 residues of the human LAMB1 LN domain.

Grade 7 was the most frequently observed conservation grade, accounting for 43 residues (17.92%). A total of 35 residues (14.58%) received the highest conservation grade of 9.

The grouped conservation results are presented below.

| Conservation Category | Grade Range | Number of Residues | Percentage (%) |
|---|---:|---:|---:|
| Variable | 1–3 | 41 | 17.08 |
| Intermediate | 4–7 | 131 | 54.58 |
| Highly conserved | 8–9 | 68 | 28.33 |

**Table:** Classification of LN domain residues according to their evolutionary conservation grades.

The analysis identified 68 highly conserved residues, representing 28.33% of the LN domain. The remaining residues exhibited varying degrees of evolutionary conservation, indicating that conservation is not uniformly distributed across the domain.

### Residue-Level Evolutionary Conservation Profile

To examine the distribution of evolutionary conservation along the primary amino acid sequence, residue-specific conservation grades were plotted against the original human LAMB1 residue positions.

![Residue-level evolutionary conservation profile](consurf_analysis/LAMB1_LN_ConSurf_profile.png)

**Figure:** Residue-level evolutionary conservation profile of the human LAMB1 LN domain. Residues assigned conservation grades 8 and 9 are highlighted in maroon, and the dashed horizontal line indicates the threshold selected for high conservation.

This analysis provides a residue-level representation of evolutionary conservation and enables the identification of highly conserved positions for subsequent structural investigation.

### Structural Visualisation of Evolutionary Conservation

The ConSurf-generated structural session was visualised using UCSF ChimeraX. Both cartoon and molecular surface representations were generated to examine the relationship between evolutionary conservation and the three-dimensional organisation of the LN domain.

#### Cartoon Representation

![ConSurf cartoon representation](consurf_analysis/LAMB1_LN_ConSurf_cartoon.png)

**Figure:** Cartoon representation of the AlphaFold-predicted human LAMB1 LN domain coloured according to ConSurf evolutionary conservation grades. Cyan represents lower conservation, white represents intermediate conservation, and maroon represents higher conservation.

The cartoon representation revealed that highly conserved residues were distributed across different structural elements, including beta-sheet and loop regions.

#### Molecular Surface Representation

![ConSurf molecular surface representation](consurf_analysis/LAMB1_LN_ConSurf_surface.png)

**Figure:** Molecular surface representation of the human LAMB1 LN domain coloured according to residue-specific evolutionary conservation grades.

The molecular surface representation revealed regions of high evolutionary conservation alongside regions of lower conservation. Several maroon-coloured patches were visible on the displayed molecular surface.

These observations provide a basis for investigating whether conserved residues are solvent-accessible and potentially involved in molecular interactions. Quantitative solvent accessibility analysis is required before drawing conclusions regarding residue exposure.

### Comparative Analysis of Sequence and Evolutionary Conservation

#### Rationale

The initial six-species multiple sequence alignment identified conserved stretches containing at least five consecutive identical amino acid residues. However, this approach and ConSurf use different criteria for identifying conservation.

A comparative analysis was therefore performed to investigate the overlap between the residues identified by these two approaches.

#### Methodology

Human LAMB1 residue positions corresponding to the previously identified conserved stretches were extracted from the six-species conservation dataset.

Residues assigned conservation grades 8 and 9 were extracted from the processed ConSurf dataset.

Python set operations were used to identify:

- Residues satisfying both conservation criteria.
- Residues belonging only to the selected six-species conserved stretches.
- Residues satisfying only the ConSurf high-conservation criterion.
- Residues satisfying neither criterion.

All comparisons were performed using the original human LAMB1 residue numbering.

#### Quantitative Comparison

| Parameter | Result |
|---|---:|
| Total LN domain residues | 240 |
| Six-species conserved stretch residues | 124 |
| ConSurf highly conserved residues | 68 |
| Common conserved residues | 45 |
| Six-species conserved stretches only | 79 |
| ConSurf highly conserved only | 23 |
| Neither criterion satisfied | 93 |
| Six-species conserved stretch residues assigned ConSurf grades 8–9 | 36.29% |
| ConSurf highly conserved residues within six-species conserved stretches | 66.18% |
| Common conserved residues as a percentage of the LN domain | 18.75% |

**Table:** Quantitative comparison between six-species sequence conservation and ConSurf evolutionary conservation.

![Comparison of sequence and evolutionary conservation](consurf_analysis/LAMB1_LN_ConSurf_overlap.png)

**Figure:** Venn diagram illustrating the overlap between residues within six-species conserved stretches and highly conserved residues identified by ConSurf.

#### Common Conserved Residues

A total of 45 residues satisfied both conservation criteria.

The corresponding human LAMB1 residue positions were:

34, 35, 37, 41, 42, 43, 45, 46, 65, 98, 111, 112, 113, 114, 116, 121, 127, 128, 131, 134, 135, 140, 142, 143, 144, 145, 147, 148, 165, 167, 170, 194, 195, 203, 205, 231, 232, 233, 234, 244, 245, 257, 259, 260 and 261.

The residue-specific details, including amino acid identities, conservation scores and conservation grades, are available in the [common conserved residues dataset](consurf_analysis/LAMB1_LN_common_conserved_residues.csv).

### Interpretation and Discussion


The comparative analysis demonstrated that 45 residues satisfied both the six-species conserved-stretch criterion and the ConSurf high-conservation criterion.

Approximately 66.18% of the highly conserved residues identified by ConSurf were located within the previously identified six-species conserved stretches. Conversely, 36.29% of the residues belonging to these conserved stretches received ConSurf grades of 8 or 9.

To further quantify the overlap between the two conservation approaches, the Jaccard similarity coefficient was calculated as the ratio of common conserved residues to the total number of unique residues identified by either approach. The resulting coefficient was 0.3061 (30.61%), indicating partial overlap between the two conservation criteria. This value provides a descriptive measure of similarity between the selected residue sets rather than a statistical validation of either approach.

The incomplete overlap is not necessarily indicative of disagreement between the methods. The six-species analysis identifies identical residues within selected contiguous sequence stretches, whereas ConSurf estimates evolutionary conservation at individual residue positions using a broader homologous sequence dataset.

The 23 residues identified exclusively by the ConSurf high-conservation criterion may represent conserved positions outside the previously selected contiguous stretches. Similarly, the 79 residues identified exclusively by the six-species conserved-stretch criterion may exhibit conservation within the selected vertebrate species without receiving the highest evolutionary conservation grades in the broader analysis.

The 45 common conserved residues were selected as candidates for subsequent structural and physicochemical investigation.

Further analysis of their solvent accessibility, structural environment and potential pH-dependent properties may help prioritise residues for future experimental investigation.
### Limitations of Evolutionary Conservation Analysis

- Conservation grades depend on homologous sequence selection, alignment quality and the evolutionary model employed.
- The broader ConSurf homologous sequence dataset may not consist exclusively of LAMB1 orthologues.
- The six-species analysis considers selected conserved stretches rather than every individually identical residue.
- The threshold of grades 8–9 represents an analytical choice for defining high conservation.
- The structural visualisations are based on an AlphaFold-predicted structure rather than an experimentally determined human LN domain structure.
- Evolutionary conservation and structural localisation alone do not demonstrate functional importance or involvement in laminin polymerisation.

### Data Availability and Reproducibility

The original ConSurf outputs, processed residue-level datasets, quantitative comparison tables, Python analysis notebook and structural visualisations are available in the [ConSurf Analysis](consurf_analysis/) directory.

## Solvent Accessibility Analysis

### Background and Rationale

The comparative conservation analysis identified 45 residues satisfying both the six-species conserved-stretch criterion and the ConSurf high-conservation criterion. However, evolutionary conservation alone does not provide information regarding the structural environment or solvent accessibility of these residues.

Solvent accessibility analysis was therefore performed to distinguish exposed and buried residues and identify candidates for subsequent pH-dependent physicochemical investigation.

### Objectives

- To calculate solvent-accessible surface area (SASA) and relative solvent accessibility (RSA) for all 240 LN domain residues.
- To compare residue accessibility between the isolated LN domain and the full-length LAMB1 protein.
- To investigate the solvent accessibility of the 45 common conserved residues.
- To identify exposed conserved residues containing potentially ionisable side chains.

### Computational Methodology

Solvent-accessible surface area was calculated using the Shrake–Rupley algorithm implemented in Biopython.

Both the isolated LN domain and the full-length AlphaFold-predicted human LAMB1 structure were analysed to examine the influence of neighbouring domains on residue accessibility.

| Parameter | Description |
|---|---|
| Protein | Human laminin beta-1 (LAMB1) |
| UniProt accession | P07942 |
| Residue range | 31–270 |
| Total residues | 240 |
| Common conserved residues | 45 |
| SASA calculation method | Shrake–Rupley algorithm |
| Solvent probe radius | 1.4 Å |
| Sampling points per atom | 960 |
| RSA reference values | Tien et al. (2013) |
| Primary structural context | Full-length AlphaFold-predicted LAMB1 |
| Exposure threshold | RSA ≥ 25% |
| Quantitative analysis | Python, Biopython, pandas |
| Structural visualisation | UCSF ChimeraX |

Relative solvent accessibility was calculated by dividing the observed residue-specific SASA by the corresponding amino acid-specific maximum accessible surface area and multiplying by 100.

Residues with RSA values of at least 25% were classified as exposed, while residues below this threshold were classified as buried. This threshold was selected for the purposes of the present analysis.

### Quantitative Solvent Accessibility Results

Solvent accessibility was evaluated for all 240 residues of the human LAMB1 LN domain. Residues were classified as exposed or buried using a relative solvent accessibility (RSA) threshold of 25% in the full-length predicted protein structure.

| Residue Group | Total Residues | Exposed | Buried | Exposed (%) | Buried (%) |
|---|---:|---:|---:|---:|---:|
| Entire LN domain | 240 | 106 | 134 | 44.17 | 55.83 |
| Common conserved residues | 45 | 4 | 41 | 8.89 | 91.11 |
| Other LN domain residues | 195 | 102 | 93 | 52.31 | 47.69 |

#### Accessibility Distribution

![Accessibility distribution](solvent_accessibility/LAMB1_LN_accessibility_distribution.png)

**Figure:** Comparison of solvent accessibility between common conserved residues and other residues within the LN domain.

#### Residue-Level Accessibility Profile

![RSA profile](solvent_accessibility/LAMB1_LN_RSA_profile.png)

**Figure:** Relative solvent accessibility across the human LAMB1 LN domain, highlighting common conserved residues and the selected 25% accessibility threshold.

#### Comparison of Isolated Domain and Full-Length Protein

![RSA context comparison](solvent_accessibility/LAMB1_LN_RSA_context_comparison.png)

**Figure:** Comparison of residue-level relative solvent accessibility calculated using the isolated LN domain and the full-length predicted LAMB1 structure.

### Identification of Potential pH-Sensitive Residues

Among the four exposed common conserved residues, one residue contained an ionisable side chain and was identified as an initial candidate for subsequent pH-dependent analysis.

| Parameter | Result |
|---|---|
| Residue | Aspartate (D245) |
| Human LAMB1 position | 245 |
| ConSurf conservation grade | 8 |
| ConSurf conservation score | −0.828 |
| Solvent-accessible surface area | 49.325 Å² |
| Isolated domain RSA | 25.557% |
| Full-length protein RSA | 25.557% |
| AlphaFold pLDDT | 77.38 |

Asp245 was selected for further investigation because of its evolutionary conservation, predicted solvent accessibility and ionisable carboxyl group.

### Interpretation and Discussion

The accessibility analysis revealed that 91.11% of the common conserved residues were classified as buried, compared with 47.69% of the remaining LN domain residues. This suggests that many of the conserved residues may contribute to maintaining the structural organisation and stability of the LN domain.

Only four of the 45 common conserved residues were classified as exposed. Among these, Asp245 was identified as an ionisable residue suitable for further computational investigation.

However, the RSA of Asp245 was only slightly above the selected accessibility threshold. Its classification should therefore be interpreted cautiously.

These findings provide a basis for subsequent pKa prediction and protonation analysis. They do not establish a direct role for Asp245 in laminin polymerisation or molecular interactions. Experimental validation would be required to determine its functional significance.

### Structural Visualisation of Conserved Residue Accessibility

The common conserved residues were mapped onto the AlphaFold-predicted LN domain structure using UCSF ChimeraX according to their calculated accessibility.

#### Cartoon Representation

![Structural mapping of conserved residue accessibility](solvent_accessibility/LAMB1_LN_accessibility_cartoon.png)

**Figure:** Cartoon representation of the human LAMB1 LN domain showing exposed common conserved residues in red, buried common conserved residues in blue and other residues in grey.

#### Molecular Surface Representation

![Molecular surface representation of exposed conserved residues](solvent_accessibility/LAMB1_LN_exposed_conserved_surface.png)

**Figure:** Molecular surface representation of the isolated LN domain highlighting the spatial distribution of conserved residues classified according to their full-protein relative solvent accessibility.

#### Mapping of Exposed Ionisable Residues

![Structural mapping of exposed conserved ionisable residues](solvent_accessibility/LAMB1_LN_exposed_ionisable_surface.png)

**Figure:** Molecular surface representation highlighting exposed common conserved residues containing potentially ionisable side chains in orange.

These residues provide candidates for subsequent computational investigation of pH-dependent protonation behaviour.

### Limitations

The accessibility calculations are based on an AlphaFold-predicted single-chain structure and do not account for the complete laminin heterotrimer or polymerisation complex.

The molecular surface visualisations represent the isolated LN domain, whereas the primary accessibility classification is derived from the full-length predicted protein.

Furthermore, residue-level solvent accessibility does not necessarily establish the accessibility of an individual ionisable side chain. Predicted accessibility and evolutionary conservation alone cannot demonstrate functional involvement in laminin interactions.

### Data Availability

The computational analysis, residue-level datasets and structural visualisations are documented in
## pKa Prediction and pH-Dependent Protonation Analysis

### Background and Rationale

Protein protonation states depend on environmental pH and the local molecular environment of ionisable residues. Changes in protonation can influence electrostatic interactions, hydrogen bonding and protein stability.

Following the evolutionary conservation and solvent accessibility analyses, residue-specific pKa predictions were performed to investigate potential pH-dependent behaviour within the human LAMB1 LN domain.

### Objectives

- Predict residue-specific pKa values using PROPKA.
- Compare predictions obtained from isolated and full-length structural contexts.
- Estimate residue protonation at different pH values.
- Integrate protonation predictions with evolutionary conservation, solvent accessibility and structural confidence.
- Identify potential candidates for further structural and functional investigation.

### Computational Methodology

| Parameter | Description |
|---|---|
| Protein | Human laminin subunit beta-1 |
| UniProt accession | P07942 |
| Domain | LN domain |
| Residue range | 31–270 |
| Structural source | AlphaFold Database |
| pKa prediction tool | PROPKA |
| Data processing | Python, Pandas and NumPy |
| Graphical analysis | Matplotlib |
| Structural visualisation | UCSF ChimeraX |
| Investigated pH values | 7.4, 6.0, 5.0 and 4.0 |

PROPKA calculations were performed independently using the isolated LN domain and the full-length LAMB1 structure. Residue-specific predictions were extracted and matched using amino acid identity, chain identifier and residue position.

Full-length LAMB1 predictions were used as the primary dataset for protonation calculations to retain the predicted influence of neighbouring protein regions.

Protonated fractions were estimated using the Henderson–Hasselbalch equation. Predictions were subsequently integrated with the conservation, solvent accessibility and AlphaFold confidence datasets generated during earlier stages of the project.

### Data Validation

A total of 85 ionisable side-chain records were obtained. All 85 records successfully matched the corresponding solvent accessibility data.

Seven cysteine records containing exceptional predicted pKa values of 99.99 were excluded from quantitative pKa comparison. These values were retained in the original dataset for transparency but were not interpreted as conventional physical pKa estimates.

| Parameter | Result |
|---|---:|
| Total residue records | 85 |
| Valid paired pKa predictions | 78 |
| Excluded paired predictions | 7 |
| Successfully matched accessibility records | 85 |
| Accessibility matching rate | 100% |

### Comparison of Structural Contexts

| Statistical parameter | Result |
|---|---:|
| Mean pKa difference (full-length minus isolated) | 0.0404 |
| Mean absolute pKa difference | 0.1545 |
| Maximum absolute pKa difference | 2.3000 |
| Standard deviation of pKa differences | 0.4929 |

![Comparison of predicted pKa values](pKa_analysis/LAMB1_LN_pKa_context_comparison.png)

**Figure:** Comparison of residue-specific pKa predictions obtained from the isolated LN domain and full-length LAMB1 structure. The diagonal represents identical predicted pKa values.

The relatively small mean absolute difference indicates overall agreement between the two structural contexts for the retained residue predictions. However, the maximum difference demonstrates that individual residues may be sensitive to their surrounding structural environment.

### Identification of Potential pH-Sensitive Residues

Residues exhibiting a predicted protonation change of at least 20 percentage points between pH 7.4 and pH 4.0 were classified as potentially pH-sensitive.

This threshold was selected as an exploratory screening criterion for the present study.

| Parameter | Number of residues |
|---|---:|
| Potentially pH-sensitive residues | 32 |
| Glutamate | 17 |
| Aspartate | 8 |
| Histidine | 7 |
| Exposed residues | 21 |
| Buried residues | 11 |
| Common conserved pH-sensitive residues | 3 |

### Integration with Evolutionary Conservation and Solvent Accessibility

Three residues satisfied both the common-conservation and pH-sensitivity criteria.

An additional exploratory screen was performed to identify exposed candidates using a ConSurf grade of at least 7, relative solvent accessibility of at least 25%, pLDDT of at least 70 and a protonation change of at least 20 percentage points.

Two residues satisfied these additional criteria.

Asp245 was retained as a comparison residue because it had previously been identified as a common conserved and exposed ionisable residue.

| Residue | Predicted pKa | ConSurf grade | RSA (%) | pLDDT | Protonation change (pp) |
|---|---:|---:|---:|---:|---:|
| Asp41 | 5.39 | 8 | 5.81 | 89.44 | 95.12 |
| His135 | 5.14 | 8 | 22.54 | 90.88 | 92.70 |
| Glu128 | 3.52 | 8 | 16.81 | 85.44 | 24.86 |
| Glu204 | 5.02 | 7 | 34.97 | 91.75 | 90.87 |
| Glu115 | 4.34 | 7 | 32.34 | 92.06 | 68.54 |
| Asp245 | 2.23 | 8 | 25.56 | 77.38 | 1.67 |

*pp: percentage points. Protonation changes were calculated between pH 7.4 and pH 4.0.*

### Predicted Protonation Behaviour

![Predicted protonation curves](pKa_analysis/LAMB1_LN_candidate_protonation_curves.png)

**Figure:** Predicted protonation curves of six selected LN domain residues calculated using full-length LAMB1 pKa predictions.

![Protonation heatmap](pKa_analysis/LAMB1_LN_protonation_heatmap.png)

**Figure:** Predicted protonated fractions of selected residues at pH 7.4, 6.0, 5.0 and 4.0.

Asp41, His135 and Glu204 exhibited substantial predicted changes in protonation across the investigated pH range. Glu115 and Glu128 exhibited comparatively smaller changes.

Asp245 showed limited protonation change because its predicted pKa of 2.23 was below the investigated pH range.

### Structural Mapping of Selected Residues

Selected residues were mapped onto the predicted LN domain structure using UCSF ChimeraX.

![Cartoon representation of selected residues](pKa_analysis/LAMB1_LN_pH_sensitive_cartoon.png)

**Figure:** Cartoon representation showing the structural localisation of selected residues within the human LAMB1 LN domain.

![Molecular surface representation](pKa_analysis/LAMB1_LN_pH_sensitive_surface.png)

**Figure:** Molecular surface representation of selected residues within the human LAMB1 LN domain.

| Colour | Residue classification |
|---|---|
| Red | Common conserved pH-sensitive residues: Asp41, Glu128 and His135 |
| Orange | Exposed pH-sensitive candidates: Glu115 and Glu204 |
| Blue | Comparison residue: Asp245 |
| Grey | Remaining LN domain residues |

### Interpretation and Discussion

Integration of evolutionary conservation, solvent accessibility and predicted protonation behaviour revealed distinct characteristics among ionisable residues within the LN domain.

Asp41, His135 and Glu128 satisfied both conservation criteria and exhibited predicted pH-dependent protonation changes. However, all three were classified as buried according to the selected relative solvent accessibility threshold. These residues may represent candidates for investigating internal molecular interactions and structural stability.

Glu115 and Glu204 exhibited greater solvent accessibility, relatively high structural confidence and substantial predicted protonation changes. Although they did not satisfy the original common-conservation criterion, their ConSurf grades supported their selection under the broader exploratory screening approach.

Asp245 provided a contrasting result. Despite being common conserved and classified as exposed, its predicted pKa of 2.23 resulted in limited protonation change within the investigated pH range.

No residue simultaneously satisfied the original common-conservation, solvent-exposure and pH-sensitivity criteria. This observation demonstrates the importance of integrating multiple computational parameters rather than relying on conservation or solvent accessibility alone.

The identified residues represent computationally selected candidates for further investigation rather than experimentally established functional sites.

### Limitations

- PROPKA predictions were based on computationally predicted protein structures.
- Exceptional cysteine pKa values were excluded from quantitative comparison.
- Protonation fractions were estimated using an independent-site Henderson–Hasselbalch approximation.
- The selected conservation, accessibility and protonation thresholds were exploratory.
- Solvent accessibility was calculated using a predicted monomeric structure rather than the assembled laminin heterotrimer.
- The pH 4.0 condition represents an acidic computational test condition rather than a physiological extracellular environment.
- Structural visualisations demonstrate residue localisation and do not establish pH-induced conformational changes.
- Experimental validation is required to establish the functional relevance of the identified residues.

### Data Availability and Reproducibility

The original PROPKA outputs, processed quantitative datasets, graphical results, structural visualisations and analysis notebook are available in the [pKa_analysis](pKa_analysis/) directory.

### Limitations


Differences in annotated LN-domain boundaries may contribute to terminal alignment gaps. The sequence conservation analysis was limited to six selected vertebrate species and may not fully represent broader evolutionary diversity.

The structural analysis relies on an AlphaFold-predicted model rather than an experimentally determined structure. Although most residues exhibited high or very high pLDDT scores, regions with lower confidence require cautious interpretation.

Further evolutionary conservation analysis and structural mapping are required to investigate the potential significance of conserved residues. Sequence conservation and structural prediction alone cannot establish functional significance without experimental validation.

### Refrence
- Shrake A, Rupley JA. (1973). Environment and exposure to solvent of protein atoms. Lysozyme and insulin. *Journal of Molecular Biology*, 79(2), 351–371.  
  https://doi.org/10.1016/0022-2836(73)90011-9

- Tien MZ, Meyer AG, Sydykova DK, Spielman SJ, Wilke CO. (2013). Maximum Allowed Solvent Accessibilities of Residues in Proteins. *PLOS ONE*, 8(11), e80635.  
  https://doi.org/10.1371/journal.pone.0080635

- Cock PJA et al. (2009). Biopython: freely available Python tools for computational molecular biology and bioinformatics. *Bioinformatics*, 25(11), 1422–1423.  
  https://doi.org/10.1093/bioinformatics/btp163

- Pettersen EF et al. (2021). UCSF ChimeraX: Structure visualization for researchers, educators, and developers. *Protein Science*, 30(1), 70–82.  
  https://doi.org/10.1002/pro.3943

  ## Research Log

### Day 1 - 29 November 2026
- Initiated the research project.
- Defined the research aim and objectives.
- Set up the GitHub repository.

## Project Status
In progress.

