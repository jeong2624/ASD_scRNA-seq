# Single-Cell Transcriptome Analysis in Autism Spectrum Disorder

**Graduate Course 2022 Spring, Personal project at Analysis of Single Cell Genomics**

Single-cell RNA-seq analysis of Autism Spectrum Disorder (ASD) using public cortical tissue datasets.

![R](https://img.shields.io/badge/R-%E2%89%A54.1.1-276DC3?style=flat-square&logo=r&logoColor=white)
![Seurat](https://img.shields.io/badge/Seurat-4.0-3EC6E0?style=flat-square)
![Cell Ranger](https://img.shields.io/badge/Cell%20Ranger-6.1.2-6C63FF?style=flat-square)

## Background

- ASD is highly heritable and genetically heterogeneous ([Yin & Schaaf, 2017](https://doi.org/10.1002/pd.4942)), so analyzing its single-cell transcriptome profiles is important.
- Many theories have been proposed for the etiology of ASD. One of them is the excitation/inhibition (E/I) imbalance hypothesis, which proposes that ASD stems from an imbalance between excitatory and inhibitory neuronal activity ([Culotta & Penzes, 2020](https://doi.org/10.1186/s13229-020-00339-0)).
- **Aim**: Explore the expression patterns of ASD-associated genes across major cell types in control and ASD brain cortex to examine potential links with the E/I imbalance hypothesis.

## Workflow

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/workflow_dark.svg">
  <img src="./assets/workflow_light.svg" width="900" alt="scRNA-seq workflow: normal and ASD cortex data are processed into Seurat objects, integrated, and interpreted with the E/I imbalance hypothesis">
</picture>

</div>

## Study Design

1. **Normal group**: brain cortex data (Fluidigm C1, full-length based). Raw count matrices per sample were obtained from the GEO database and merged using Python.
2. **ASD group**: prefrontal cortex data (10x Genomics, UMI based). FASTQ files were obtained from the SRA database, and the raw count matrix was generated with Cell Ranger.
3. **Downstream analysis**: a Seurat object was created for each group, and cell markers were identified for each group. Cluster names were assigned from marker genes (The Human Protein Atlas and reference papers).
4. **Data integration**: the two datasets were integrated to find conserved cell type markers and differentially expressed genes across conditions.

ASD-associated genes were taken from [Culotta & Penzes (2020)](https://doi.org/10.1186/s13229-020-00339-0) and [MedlinePlus Genetics](https://medlineplus.gov/genetics/condition/autism-spectrum-disorder/).

## Data

| Dataset | Description | Platform | Source |
|---|---|---|---|
| GSE67835 | Healthy human brain cortex, raw count matrices | Fluidigm C1 | [Darmanis et al., 2015](https://doi.org/10.1073/pnas.1507125112) |
| SRR9262932 | ASD prefrontal cortex, FASTQ files (processed with Cell Ranger) | 10x Genomics | [Velmeshev et al., 2019](https://doi.org/10.1126/science.aav8130) |

## Results

| Analysis | Content |
|---|---|
| **1. Normal cortex** (Fluidigm C1) | Cluster visualization, markers of every cluster compared to all remaining cells, and a top marker expression heatmap |
| **2. ASD prefrontal cortex** (10x Genomics) | The same analyses as in the normal cortex |
| **3. Integrated data** (control + ASD) | Conserved cell type markers and differentially expressed genes across conditions |

ASD-associated genes highlighted among the markers: *ARID1B*, *ASH1L*, *CHD2*, *MECP2*, *CACNA1C* and *SHANK2* (results 1 and 2), and additionally *AFF2* and *ATRX* (result 3).

### Key figures

#### UMAP

<div align="center">

<img src="./assets/umap_integrated.png" width="860" alt="UMAP of the integrated control and ASD data colored by cell type">

<sub><b>Integrated data</b> (control + ASD): UMAP visualization</sub>

</div>

#### Dot plot

<div align="center">

<img src="./assets/dotplot_conserved_markers.png" width="860" alt="Dot plot of ASD-associated genes in each cell type and condition">

<sub><b>Conserved cell type markers</b> across conditions (control_c1 vs. ASD_10x)</sub>

</div>

#### Violin plot

<div align="center">

<img src="./assets/violin_conditions.png" width="760" alt="Split violin plots of ASD-associated genes across conditions">

<sub><b>ASD-associated genes</b> across conditions (ASD_10x vs. control_c1)</sub>

</div>

<details>
<summary><b>More figures</b></summary>

#### UMAP by dataset

<div align="center">

<img src="./assets/umap_control.png" width="860" alt="UMAP of the normal cortex data colored by cell type">

<sub><b>Normal cortex</b> (Fluidigm C1)</sub>

<img src="./assets/umap_asd.png" width="860" alt="UMAP of the ASD prefrontal cortex data colored by cluster">

<sub><b>ASD prefrontal cortex</b> (10x Genomics)</sub>

</div>

#### Heatmap

<div align="center">

<img src="./assets/heatmap_control.png" width="860" alt="Heatmap of the top marker genes of each cell type in the normal cortex">

<sub><b>Normal cortex</b>: top marker expression</sub>

<img src="./assets/heatmap_asd.png" width="860" alt="Heatmap of the top marker genes of each cell type in the ASD prefrontal cortex">

<sub><b>ASD prefrontal cortex</b>: top marker expression</sub>

</div>

#### Violin plot by dataset

<div align="center">

<img src="./assets/violin_control.png" width="860" alt="Violin plots of ASD-associated genes in each cell type of the normal cortex">

<sub><b>Normal cortex</b>: expression of ASD-associated genes in each cell type</sub>

<img src="./assets/violin_asd.png" width="860" alt="Violin plots of ASD-associated genes in each cell type of the ASD prefrontal cortex">

<sub><b>ASD prefrontal cortex</b>: expression of ASD-associated genes in each cell type</sub>

</div>

</details>

## Discussion

- The ratio of excitatory and inhibitory neurons expressing ASD candidate genes differed between the normal and ASD samples (results 1 and 2).
- In the integrated data, the ASD candidate genes were differentially expressed across conditions (result 3).
- These results are consistent with the E/I imbalance hypothesis.

**Limitation**
- The two datasets come from different platforms (Fluidigm C1 and 10x Genomics), so the results may contain errors when interpreted across conditions.

## Repository Files

| Path | Description |
|---|---|
| `scripts/01_control_c1.R` | scRNA-seq analysis code for healthy human cortex |
| `scripts/02_asd_10x.R` | scRNA-seq analysis code for ASD prefrontal cortex tissue |
| `scripts/03_integration.R` | scRNA-seq analysis code for the integrated data (healthy + ASD) |
| `objects/control_c1.rds` | Seurat object of the healthy brain cortex (Fluidigm C1) |
| `objects/asd_10x.rds` | Seurat object of the ASD prefrontal cortex tissue (10x Genomics) |
| `data/control_counts.csv` | Raw count matrix of the healthy brain cortex |
| `data/filtered_feature_bc_matrix/` | Raw count matrix of the ASD samples (Cell Ranger pipeline) |
| `assets/` | Result figures used in this README |

Run the scripts in order (`01` → `03`) from the repository root.

## Software & Package Versions

- R ≥ 4.1.1
- Cell Ranger 6.1.2
- Seurat 4.0
- Python (merging raw count matrices)

## References

1. Jiani Yin, Christian P. Schaaf (2017). *Autism genetics – an overview.* Prenatal Diagnosis, 37(1), 14–30. [https://doi.org/10.1002/pd.4942](https://doi.org/10.1002/pd.4942)
2. Lauren Rylaarsdam, Alicia Guemez-Gamboa (2019). *Genetic Causes and Modifiers of Autism Spectrum Disorder.* Frontiers in Cellular Neuroscience, 13, 385. [https://doi.org/10.3389/fncel.2019.00385](https://doi.org/10.3389/fncel.2019.00385)
3. Lorenza Culotta, Peter Penzes (2020). *Exploring the mechanisms underlying excitation/inhibition imbalance in human iPSC-derived models of ASD.* Molecular Autism, 11, 32. [https://doi.org/10.1186/s13229-020-00339-0](https://doi.org/10.1186/s13229-020-00339-0)
4. Spyros Darmanis et al. (2015). *A survey of human brain transcriptome diversity at the single cell level.* Proceedings of the National Academy of Sciences, 112(23), 7285–7290. [https://doi.org/10.1073/pnas.1507125112](https://doi.org/10.1073/pnas.1507125112)
5. Dmitry Velmeshev et al. (2019). *Single-cell genomics identifies cell type-specific molecular changes in autism.* Science, 364(6441), 685–689. [https://doi.org/10.1126/science.aav8130](https://doi.org/10.1126/science.aav8130)
6. MedlinePlus Genetics. *Autism spectrum disorder.* [https://medlineplus.gov/genetics/condition/autism-spectrum-disorder/](https://medlineplus.gov/genetics/condition/autism-spectrum-disorder/)
