# Multi-Sample E. coli Comparative WGS Pipeline (Nextflow DSL2)

Parallel multi-sample comparative genomics workflow executed with **Nextflow DSL2** on **two real paired-end Illumina WGS samples (`SRR2584863` + `SRR2589044`, ~625 MB compressed, 5.32M raw reads)** from the Lenski Long-Term Evolution Experiment (*E. coli* B str. REL606, `CP000819.1`, `4,629,812 bp`).

## Pipeline Architecture (`main.nf`)
1. **`QC_TRIM`:** Parallel paired-end adapter and quality trimming with `fastp` (`Q >= 20`, `length >= 35`).
2. **`INDEX_REF`:** Single shared reference genome indexing with `bwa index` and `samtools faidx` (broadcast via `.first()`).
3. **`ALIGN_AND_SORT`:** Parallel `bwa mem` alignment + `samtools sort/index/flagstat`.
4. **`CALL_AND_FILTER`:** Parallel haploid calling (`bcftools call -mv --ploidy 1`), soft-filtered at `QUAL >= 30` and `DP >= 10`.
5. **Comparative Analysis (`Python` + `RStudio` / `ggplot2`):** Classifies PASS variants into shared vs strain-unique SNPs and Indels.

Run `nextflow run main.nf` inside the `bioinfo` conda environment.

## Cohort Summary
| Sample | Raw Reads (150 bp) | Raw Variants | PASS Variants | SNPs | Indels |
|---|---:|---:|---:|---:|---:|
| `SRR2584863` | `3,106,518` | `30` | **`27`** | `21` | `6` |
| `SRR2589044` | `2,214,180` | `15` | **`9`** | `6` | `3` |

## Shared vs Unique PASS Variants
- **Shared (both strains):** **`6`** (`5 SNPs`, `1 INDEL`) — `648692:C>T`, `1331794:C>A`, `1733343:G>A`, `3481820:A>G`, `4100183:A>G`, `4431393:TGG>T`
- **Unique to `SRR2584863`:** **`21`** (`16 SNPs`, `5 INDELs`)
- **Unique to `SRR2589044`:** **`3`** (`1 SNP`, `2 INDELs`)

<img src="results/comparative_variants_R.png" width="720" />

## Repository Structure
- `main.nf`, `nextflow.config` — Multi-sample Nextflow DSL2 pipeline
- `results/qc/` — `fastp` HTML/JSON reports for both samples
- `results/bam/` — `samtools flagstat` reports for both samples
- `results/variants/` — Raw/filtered VCFs and merged `combined_variants.tsv`
- `results/comparative_variants_R.png` — Comparative `ggplot2` figure

## Data Sources
- `SRR2584863`: `ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR258/003/SRR2584863/`
- `SRR2589044`: `ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR258/004/SRR2589044/`
- Reference `CP000819.1`: `https://www.ebi.ac.uk/ena/browser/api/fasta/CP000819.1?download=true`
