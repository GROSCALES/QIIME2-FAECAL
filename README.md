Antarctic Microbiome QIIME2 Pipeline

This repository contains the QIIME2 pipeline used for analyzing Antarctic seawater and sediment samples, including denoising, taxonomic assignment, and detection of fecal-indicator bacteria.

1. Overview

The pipeline performs the following main steps:

Data import: Paired-end sequencing data are imported into QIIME2.

Denoising with DADA2: Quality filtering, error correction, and removal of low-frequency sequences (singletons).

Taxonomic assignment: Using SILVA 138 Naive Bayes classifier.

Removal of unwanted sequences: Eukarya, Archaea, mitochondria, chloroplasts, and unassigned sequences are removed.

Fecal contamination filtering: Retains genera indicative of fecal contamination, e.g., Escherichia, Enterococcus, Bacteroides, etc.

Rarefaction and diversity normalization: Standardizes sequencing depth for downstream analyses.

2. Folder Structure
1-importing-data/       # Imported raw sequences and demux summary
2-denoise-DADA2/        # DADA2 outputs: denoising stats, table, representative sequences
3-singletons/           # Singleton-filtered tables and sequences
4-taxonomy/             # Taxonomic assignment and exported taxonomy
5-excluded/             # Table after filtering unwanted sequences
6-Fecal/                # Fecal indicator genera filtered table and barplots
7-Fecal-rarefy/         # Rarefied fecal table
8-rarefraction/         # Rarefied full table

3. Fecal Indicator Filtering

Classic fecal-indicator genera were used:
Escherichia, Enterococcus, Bacteroides, Clostridium, Streptococcus, Fusobacterium, Lactobacillus, Prevotella, Ruminococcus, Bifidobacterium

Only samples containing at least two genera were retained to reduce false positives.

Implemented using QIIME2 command:

qiime taxa filter-table \
  --i-table 5-excluded/filtered-table.qza \
  --i-taxonomy 4-taxonomy/taxonomy.qza \
  --p-include Escherichia,Enterococcus,Bacteroides,Clostridium,Streptococcus,Fusobacterium,Lactobacillus,Prevotella,Ruminococcus,Bifidobacterium \
  --o-filtered-table 6-Fecal/fecal-contamination-table.qza


If desired, the full QIIME2 code can also be provided on GitHub for reproducibility.

4. Visualizations

.qzv files can be visualized interactively at QIIME2 View

Includes:

Demux summary

DADA2 denoising stats

Taxonomy tables

Taxa barplots

Fecal indicator barplots

5. Dependencies

QIIME2 version 2024.10

SILVA 138 classifier

Metadata file: metadata.txt or equivalent

6. Notes

Singleton filtering ensures low-abundance noise is removed.

Manual curation of fecal indicators ensures only biologically meaningful samples are retained.

This pipeline provides a baseline for ARG studies in Antarctic marine environments.
