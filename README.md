# 2026-CD8-T_Eff2

Analysis code accompanying the manuscript:

**Nichols et al. Critical illness expands a transcriptionally distinct hypometabolic CD8+ T effector program associated with mortality.**

## Repository contents

This repository contains Jupyter notebooks for the computational analyses of CD8+ T cell subsets in human critical illness, including single-cell transcriptomic profiling, in silico metabolic flux, trajectory inference, clinical associations, and external validation.

Notebooks are named according to the corresponding manuscript figure. Where applicable, code for supplemental figures accompanies the associated primary figure. The `v1` notebooks represent the revised manuscript analyses.

## Usage

- Run the notebooks in a Python/Jupyter environment with the required packages installed.
- Execute the corresponding setup and preprocessing notebooks before downstream analysis notebooks.
- Modify local file paths to reflect the location of downloaded datasets and analysis outputs.
- Refer to the manuscript Methods for additional analytical details and software versions.

## Data availability

The processed discovery PBMC and CD8+ T cell single-cell RNA-sequencing datasets are available through GEO ([GSE290679](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE290679)). Raw sequencing data and patient-level metadata are available through controlled-access dbGaP (phs004258.v1.p1 and phs004377.v1.p1).

External datasets used in this study:

| Accession | Dataset |
| --- | --- |
| [GSE167118](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE167118) | Bronchoalveolar lavage scRNA-seq |
| [GSE279452](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE279452) | Sepsis PBMC scRNA-seq and TCR-seq |
| [GSE279448](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE279448) | Sepsis bulk PBMC RNA-seq |
| [GSE158055](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE158055) | COVID-19 PBMC scRNA-seq |
| [GSE174188](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE174188) | Systemic lupus erythematosus PBMC scRNA-seq (downloaded via [CELLxGENE](https://cellxgene.cziscience.com/collections/436154da-bcf1-4130-9c8b-120ff9a888f2)) |

## Contact

Matthew T. Stier, MD, PhD  
Vanderbilt University Medical Center  
[matthew.stier@vumc.org](mailto:matthew.stier@vumc.org)