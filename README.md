CoIP-MS visualization tool
An interactive browser-based tool for visualization and statistical analysis of CoIP-MS data processed in MaxQuant/Perseus.

This tool was developed to support exploratory analysis and visualization of CoIP-MS datasets.It takes Perseus output files as input and provides interactive plots for quality control and enrichment analysis.

INPUT FILES
You will need the following files from Perseus
- PCA matrix
- matrix from correlation analysis with the Pearson correlation coefficient
- matrix from Volcano plot visualization (enrichment)

FEATURES
PCA - principal component analysis for sample QC
Correlation matrix - Pearson correlation between samples
Volcano plots - identification of significantly enriched proteins with adjustable thresholds
Venn diagrams - overlap of enriched proteins across conditions
GO term enrichment - Fisher's exact test-based enrichment analysis for biological process, molecular function, and cellular component (Perseus file needs to include the GO annotations)

DEVELOPMENT
The tool was developed with the assistance of Claude (Anthropic) to become a part of in-house CoIP-MS data analysis by Katerina Slanska (Chair of Biotechnology, TUM). The code is provided as-is for transparency and reproducibility.
