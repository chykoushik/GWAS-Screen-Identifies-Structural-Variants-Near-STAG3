# A Computational Cancer GWAS Screen Highlights Structural Variation at the 7q22.1 Locus Near STAG3

**Author:** Koushik Chowdhury  
**Affiliations:** Universität des Saarlandes & Hochschule für Technik und Wirtschaft des Saarlandes, Germany  
**ORCID:** 0009-0007-6319-3769  
**Contact:** kchy494@gmail.com

---

## About

Structural variants larger than 50 base pairs are poorly captured by SNP genotyping arrays and remain less studied than single nucleotide variants in cancer genome-wide association studies. This study performed a computational screen across 31 meiosis-related genes using two complementary structural variant datasets: gnomAD v4.1, derived from short-read sequencing of approximately 63,000 genomes, and HPRC v1.0, derived from long-read PacBio HiFi sequencing of 47 haplotype-resolved assemblies.

Structural variants within the target gene windows were compared with 6,376 genome-wide significant cancer GWAS association records from the February 2025 release of the NHGRI-EBI GWAS Catalog, covering 300 cancer trait labels.

The analysis highlights a 442 base pair deletion at chr7:99,887,717–99,888,159 at the 7q22.1 colorectal cancer susceptibility locus. The deletion lies 383 base pairs upstream of the GWAS lead variant rs4727436 and 7,914 base pairs downstream of rs2527927.

STAG3, the meiosis-specific paralog of STAG2, lies approximately 289 kilobases downstream. GTEx v10 shows a significant STAG3 ieQTL in colon transverse epithelial cells. The relationship between the deletion, the GWAS signal, and STAG3 has not been established experimentally, and the analysis nominates STAG3 as a candidate gene for further study at this locus.

---

## Repository Structure

```text
.
├── dna_repair.ipynb
├── dna_repair_v2.ipynb
├── dna_repair_fix_Stag3_claim.ipynb
├── figures/
└── results/
```

`dna_repair.ipynb` contains the main analysis.

`dna_repair_v2.ipynb` contains the updated analysis, including the final statistical analyses.

`dna_repair_fix_Stag3_claim.ipynb` contains additional verification of the 7q22.1 locus and STAG3-related findings.

---

## Data Sources

All input datasets are publicly available. Raw data are not redistributed in this repository.

### gnomAD v4.1 structural variant callset

https://storage.googleapis.com/gcp-public-data--gnomad/release/4.1/genome_sv/gnomad.v4.1.sv.sites.vcf.gz

### HPRC v1.0 structural variant callset

```text
s3://human-pangenomics/pangenomes/freeze/freeze1/minigraph-cactus/hprc-v1.0-mc.grch38.vcfbub.a100k.wave.vcf.gz
```

The HPRC data can be downloaded using the AWS CLI with the `--no-sign-request` option.

### NHGRI-EBI GWAS Catalog

February 2025 release:

https://www.ebi.ac.uk/gwas/

---

## Dependencies

The analysis was performed in Google Colab using Python 3.12.

```text
pandas 2.1
numpy 1.26
matplotlib 3.8
seaborn 0.13
scipy 1.11
bedtools 2.31
bcftools 1.19
```

---

## Reproducing the Analysis

1. Clone this repository.
2. Download the gnomAD v4.1 structural variant callset.
3. Download the HPRC v1.0 structural variant callset.
4. Download the GWAS Catalog associations file.
5. Update the input file paths in the notebook.
6. Run the analysis cells in order.
7. Use `dna_repair_fix_Stag3_claim.ipynb` for the additional 7q22.1 locus verification.

The HPRC VCF is approximately 900 MB. Chromosomes containing the 31 target genes were extracted using bcftools before downstream filtering.

---

## Key Results

After filtering, 342 gnomAD and 258 HPRC structural variants were retained within the target gene windows, giving 600 dataset-specific structural variant records.

Comparison with the cancer GWAS data produced 1,843 dataset-specific SV–GWAS overlap records. These comprised:

- 871 deduplicated gnomAD SV–cancer trait pairs
- 972 raw HPRC overlap records
- 913 overlap records involving meiosis-enriched gene windows
- 665 overlap records involving 187 HPRC variants not matched in gnomAD under the specified matching criteria

Among the 258 HPRC structural variants within the target gene windows, 181 were located in meiosis-enriched gene windows. Of the 187 HPRC variants not matched in gnomAD, 140 were located in meiosis-enriched gene windows. A one-sided hypergeometric test showed enrichment beyond that expected by chance (`p = 0.006`).

Structural variants in the target gene windows were approximately eight times more likely to overlap a cancer GWAS locus than structural variants across the rest of the genome (`OR = 7.97`, `p = 2.6 × 10^-79`).

At the 7q22.1 colorectal cancer locus, a 442 bp deletion lies between the two GWAS lead variants within an approximately 8.7 kb intergenic interval. This represents positional co-occurrence. It should not be interpreted as evidence of linkage disequilibrium, colocalization, or causality.

STAG3 lies approximately 289 kb downstream and has a significant ieQTL in colon transverse epithelial cells in GTEx v10. These observations support STAG3 as a candidate gene for further investigation at the locus.

---

## Interpretation

The reported SV–GWAS overlap counts are not counts of independent genetic associations. Multiple GWAS records may represent related traits, correlated lead variants, or overlapping risk intervals.

HPRC variants described as "not matched in gnomAD" are defined operationally as variants without a gnomAD call of the same structural variant type within the same 1 kilobase genomic bin. This does not establish that these variants are globally novel or intrinsically undetectable by short-read sequencing.

The study is computational and hypothesis-generating. No functional experiments were performed, and linkage disequilibrium between the structural variants and GWAS lead variants could not be tested without paired individual-level genotype data.

---

## Processed Output

The filtered structural variants, gene coordinates, and SV–gene–GWAS overlap tables generated by the analysis are deposited in Harvard Dataverse.

**Chowdhury K. Processed Structural Variant–Gene–GWAS Overlap Dataset for Cancer Risk Loci. Harvard Dataverse.**

https://doi.org/10.7910/DVN/O4CV1E

---

## Code Availability

The analysis code and notebooks required to reproduce the computational workflow are provided in this repository.

---

## Citation

A journal submission is forthcoming.
