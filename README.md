# HBB Variant Analysis

## Question
Where do pathogenic missense variants in *HBB* (beta-globin) cluster along the
protein, and do they fall in evolutionarily conserved regions?

## Background
Variants in *HBB* cause sickle cell disease and beta thalassemia, two of the
most common inherited blood disorders worldwide, including in India. This
project uses public ClinVar data to map where disease-causing variants occur
and tests whether they concentrate in conserved parts of the protein.

## Data
- ClinVar `variant_summary.txt.gz`, downloaded 6 December 2026, filtered to:
  gene HBB, GRCh38 assembly, single nucleotide variants, classified Pathogenic
  or Likely pathogenic, missense only.
- 8 start-loss variants at Met1 were excluded, leaving 108 variants.
- Beta-globin protein sequences for 11 species from UniProt (mammals, chicken,
  two frogs and zebrafish).

## Methods
1. Filtered ClinVar variants with Python (pandas)
2. Counted pathogenic variants per amino acid position and per 10-position block
3. Aligned each species' sequence to human beta-globin (Biopython, BLOSUM62)
4. Scored conservation at each position as the fraction of the other species
   with the identical amino acid
5. Compared conservation between positions with and without pathogenic
   variants (Mann-Whitney U test)

## Results
- Pathogenic missense variants are unevenly distributed: enriched at positions
  91-110, 141-147 and, to a lesser extent, 21-30. Positions 71-80 contain no
  reported pathogenic missense variants.
- Positions with a reported pathogenic variant are more conserved across
  species (median identity 0.90) than positions without one (0.70)
  (Mann-Whitney U, p = 0.0002).
- The block with no reported variants (71-80) is also the least conserved
  (mean identity 0.54).

![Variant density](hbb_variant_density.png)
![Conservation](hbb_conservation.png)

## Limitations
- ClinVar reflects what has been studied and reported, so well-studied regions
  may be over-represented.
- Most species used are mammals, so closely related species can inflate
  apparent conservation.
- Identity-based conservation is a simple measure, and neighbouring positions
  are not independent, so the p-value should be read cautiously.
- ClinVar numbering counts the initiator methionine as position 1, so
  positions differ by one from the numbering used in much of the literature.

## Files
- `01_variant_analysis.ipynb`: full analysis notebook
- `hbb_pathogenic_missense_noMet1.csv`: filtered variant table
- `*.png`: figures

## Status
Complete
