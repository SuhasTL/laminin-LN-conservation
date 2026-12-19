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

### Limitations

Differences in annotated LN-domain boundaries may
contribute to terminal alignment gaps. Quantitative
conservation analysis and structural mapping are
required before drawing conclusions about the
functional significance of conserved residues.

## Research Log

### Day 1 - 29 November 2026
- Initiated the research project.
- Defined the research aim and objectives.
- Set up the GitHub repository.

## Project Status
In progress.

