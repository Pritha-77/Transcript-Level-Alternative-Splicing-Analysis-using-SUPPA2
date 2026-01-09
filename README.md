# Transcript-Level Alternative Splicing Analysis using SUPPA2

This repository contains an end-to-end **transcript-level alternative splicing analysis pipeline** using **SUPPA2**, applied to RNA-seq data from **KRAS pancreatic organoids with and without SPIB overexpression**. The workflow quantifies isoform expression, computes splicing inclusion levels (PSI), and identifies **differential splicing events** across biological conditions.

---

## Dataset

**GEO Accession:** GSE259357
RNA-seq data from KRAS pancreatic organoids:

| Sample ID  | SRA ID      | Condition                                |
| ---------- | ----------- | ---------------------------------------- |
| GSM8114727 | SRR28119113 | KRAS organoids – Replicate 1             |
| GSM8114728 | SRR28119112 | KRAS organoids – Replicate 2             |
| GSM8114729 | SRR28119111 | KRAS + SPIB overexpression – Replicate 1 |
| GSM8114730 | SRR28119110 | KRAS + SPIB overexpression – Replicate 2 |

---

## Overview of the Workflow

1. **Quality control and adapter trimming** using Trim Galore
2. **Transcript-level quantification** using Salmon
3. **Generation of splicing event definitions (IOE files)** with SUPPA2
4. **PSI (Percent Spliced-In) calculation** for multiple splicing event types
5. **Differential alternative splicing analysis** between conditions

The analysis focuses on major alternative splicing event classes, including exon skipping, alternative splice sites, intron retention, mutually exclusive exons, and alternative first/last exons.

---

## Software Requirements

* Conda (recommended)
* Python 3.8
* SUPPA2
* Salmon
* Trim Galore
* FastQC

### Environment Setup

```bash
conda create -n suppa2_env python=3.8 -y
conda activate suppa2_env
git clone https://github.com/comprna/SUPPA.git
conda install -c bioconda salmon trim-galore
```

---

## Reference Data

* Genome annotation: **Gencode GRCm38 (vM25)** GTF
* Salmon index generated from the corresponding transcriptome

Pre-built Salmon indices can be obtained from the Databio Refgenomes resource.

---

## Step 1: Quality Control and Trimming

Raw paired-end RNA-seq reads are processed using **Trim Galore** with FastQC enabled to remove adapters and low-quality bases.

---

## Step 2: Isoform Quantification with Salmon

Trimmed reads are quantified at the **transcript (isoform) level** using Salmon. Each sample produces a `quant.sf` file containing:

* TPM (Transcripts Per Million) values
* Estimated read counts per transcript

These transcript-level estimates serve as the foundation for downstream splicing analysis.

---

## Step 3: Generation of Splicing Event Definitions (IOE Files)

SUPPA2 is used to extract alternative splicing events directly from the GTF annotation.

Splicing event types analyzed:

| Event Code | Description                                |
| ---------- | ------------------------------------------ |
| SE         | Skipped Exon                               |
| SS         | Alternative 5′ / 3′ splice sites (A5 + A3) |
| MX         | Mutually Exclusive Exons                   |
| RI         | Retained Introns                           |
| FL         | Alternative First and Last Exons (AF + AL) |

Strict IOE definitions are used to ensure unambiguous transcript-event mappings and improve PSI interpretability.

---

## Step 4: PSI Calculation

PSI (Percent Spliced-In) values are computed using SUPPA2 (`psiPerEvent`) based on transcript-level TPM estimates.

* PSI is calculated **separately for each condition**
* Replicates are retained for downstream statistical testing
* PSI reflects the relative inclusion of alternative splicing events

---

## Step 5: Differential Splicing Analysis

Differential alternative splicing between **KRAS** and **KRAS + SPIB** conditions is performed using SUPPA2 (`diffSplice`) with an **empirical statistical model**.

Key features:

* Replicate-aware statistical testing
* Gene-level multiple testing correction
* ΔPSI estimation between conditions

### Output Files

The differential analysis produces:

* `.dpsi` file: ΔPSI values with p-values and FDR
* `.psivec` file: PSI values per sample for each splicing event

| Column   | Description                          |
| -------- | ------------------------------------ |
| event_id | Splicing event identifier            |
| gene_id  | Associated gene                      |
| dPSI     | Difference in PSI between conditions |
| p_value  | Statistical significance             |
| q_value  | FDR-corrected p-value                |

---

## Biological Interpretation

This pipeline enables the identification of **SPIB-associated splicing alterations** in KRAS-driven pancreatic organoids, highlighting transcript-level regulatory changes that may not be captured by gene-level expression analysis alone.
