# Helloo, I'm Lilian! 🦁

I'm currently majoring in Computational Biology at Columbia University. I want to explore how to bring data and biology together more efficiently. My long-term goal is to help advance biotechnology and speed up drug development by turning complex biological data into insights scientists can act on.

## Projects

### VariantAtlas
A full-stack web app, built with a teammate, for exploring ClinVar genetic variants, proteins, and AlphaMissense pathogenicity predictions. I developed the Flask routes, SQL queries, and interface, extended the PostgreSQL database with full-text search and a PL/pgSQL validation trigger, and wrote a Python pipeline that loaded 212K protein features from UniProt.
[Demo](https://project1-web-762346844715.us-east1.run.app/)
`Python` `Flask` `PostgreSQL` `SQL` `HTML/CSS`

### Long-Read Genome Analysis: Genotyping, Imputation & Polygenic Scores
An end-to-end pipeline for low-coverage Oxford Nanopore sequencing of four genomes (including a parent–child trio), run as parallel Slurm jobs on Columbia's HPC cluster. I aligned reads with minimap2, called genotypes with BCFtools, and compared uniform priors, population priors, imputation, and Clair3. Imputation cut genotype error (RMSE) from 0.617 to 0.192, and I used Mendelian inheritance in the trio to check accuracy. I also called 25,615 structural variants with Sniffles2, estimated ancestry with plink2, and computed a polygenic height score.
`Slurm` `minimap2` `samtools` `BCFtools` `Clair3` `Sniffles2` `plink2` `Python`

### Single-Cell RNA-seq: CD8 T Cells in COVID-19
Compared gene expression in 6,065 CD8 memory T cells from 7 COVID-19 patients and 6 healthy donors. I ran per-cell differential expression (Wilcoxon) and donor-level pseudobulk analysis (PyDESeq2), then compared the two to show which per-cell hits don't hold up once donor variation is accounted for. I also clustered the cells (Leiden, UMAP) and found a cluster of interferon-response genes.
`Python` `Scanpy` `PyDESeq2` `pandas`

### RNA-seq Pipeline Troubleshooting
Investigated why an RNA-seq differential expression analysis found almost no significant genes. I ruled out read quality and alignment problems, then used sample correlations, PCA, a permutation test across all 126 possible case/control splits, and an expression-based score to show that two samples' labels were swapped. Correcting them raised the significant genes from 2 to 12.
`HISAT2` `StringTie` `DESeq2` `Python` `scikit-learn`

### HTT Comparative Genomics
Studied the Huntingtin (HTT) gene across species. I pulled sequences through the UCSC Genome Browser API and NCBI Entrez, converted GenBank records to FASTA, found chimpanzee, mouse, and opossum homologs with BLAST, compared proteins to spot human-specific amino acid changes, and built a "humanized" mouse HTT sequence.
`Python` `Biopython` `BLAST` `MAFFT` `UCSC API`

## Skills
**Languages:** Python · SQL · Java
**Bioinformatics:** HISAT2 · StringTie · DESeq2 / PyDESeq2 · Scanpy · minimap2 · BCFtools · plink2 · BLAST · Biopython · AlphaFold
**Web & data:** Flask · PostgreSQL · Jinja · HTML/CSS · pandas · scikit-learn
**Tools:** Git · Slurm (HPC) · Google Colab · Claude Code

## Connect
📫 lhn2114@columbia.edu · [LinkedIn](https://www.linkedin.com/in/lilian-nguyen-98a016286/)
