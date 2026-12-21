# NutriGenetics Research

## Overview

This repository contains the research and development work for a NutriGenetics AI project. The project focuses on exploring nutrigenetic data, integrating genetic associations from GWAS resources, and identifying candidate genes relevant to nutritional and genetic research.

The repository is used to document the research workflow, data processing, exploratory analysis, and future development of the project.

## Project Objectives

- Explore and analyze nutrigenetic datasets.
- Process and integrate genetic association data.
- Investigate relationships between genetic variants, genes, and nutritional traits.
- Identify and examine candidate genes.
- Prepare the research foundation for the development of a NutriGenetics AI chatbot.

## Repository Structure

```text
Nutrigenetics_Research/
│
├── data/
│   ├── gwas_data/
│   │   ├── gwas_catalog_processed.parquet
│   │   └── gwas_mesh_correspondance_nutrigen.csv
│   │
│   ├── nutrigenetic_data/
│   │   ├── grpm_nutrigen.parquet
│   │   ├── grpm_nutrigen_int.parquet
│   │   └── grpm_nutrigen_int_gwas.parquet
│   │
│   └── processed/
│       └── top_30_candidate_genes.csv
│
├── 01_GRPM_Dataset_Analysis.ipynb
├── queries.ipynb
├── .gitignore
└── README.md
```

## Datasets

The project currently includes the following datasets:

### GWAS Data
- `gwas_catalog_processed.parquet` – Processed GWAS Catalog data.
- `gwas_mesh_correspondance_nutrigen.csv` – Correspondence data related to nutrigenetic terms.

### Nutrigenetic Data
- `grpm_nutrigen.parquet` – Nutrigenetic dataset.
- `grpm_nutrigen_int.parquet` – Processed/intermediate nutrigenetic dataset.
- `grpm_nutrigen_int_gwas.parquet` – Nutrigenetic data integrated with GWAS information.

### Processed Data
- `top_30_candidate_genes.csv` – List of the top 30 candidate genes identified during the analysis.

## Current Progress

- [x] Initial repository setup.
- [x] Dataset organization.
- [x] GRPM dataset analysis notebook.
- [x] Initial data exploration.
- [ ] Further GWAS integration and analysis.
- [ ] Candidate gene investigation.
- [ ] Development of the NutriGenetics AI chatbot.
- [ ] Model evaluation and validation.

## Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Git
- GitHub
- Parquet

## Research Workflow

The research workflow is organized into several stages:

1. Dataset collection and exploration.
2. Data cleaning and preprocessing.
3. Integration of nutrigenetic and GWAS data.
4. Candidate gene identification and analysis.
5. Preparation of data for AI model development.
6. Future chatbot development and evaluation.

## Project Updates

This repository is continuously updated as the research progresses. New analyses, notebooks, data processing steps, and documentation will be added throughout the development process.

## Author

NutriGenetics Research Project - JG
