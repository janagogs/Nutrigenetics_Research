GRPM Nutrigenetics Data Analysis
Project Overview
This project explores and analyzes the datasets produced by the GRPM
(Gene--rsID--PMID--MeSH) system, with a focus on nutrigenetics and the
integration of GRPM records with evidence from the GWAS Catalog.

The work is organized into two Jupyter notebooks:
1. GRPM Dataset Analysis --- exploratory data analysis (EDA),
   dataset quality checks, coverage comparisons, topic-level analysis,
   gene prioritization, and an FTO case study.
2. GWAS Deep Dive and Knowledge Base Preparation --- analysis of
   the GWAS-integrated dataset, effect-value distributions, semantic
   similarity, Gene Interest Index, GWAS traits and studies, and
   preparation of a structured export for a future Knowledge Base (KB).
The analysis is based on local Parquet dataset snapshots. It does not
currently implement automatic updates from external databases.
Repository Structure
The notebooks expect the following project layout:
project/
├── 01_GRPM_Dataset_Analysis_revised.ipynb
├── 02_GWAS_Deep_Dive_and_KB_revised.ipynb
└── data/
    ├── nutrigenetic_data/
    │   ├── grpm_nutrigen.parquet
    │   ├── grpm_nutrigen_int.parquet
    │   └── grpm_nutrigen_int_gwas.parquet
    └── processed/
        └── ... generated analysis outputs ...
The original notebooks are retained as the starting point for the
analysis. The revised notebooks reorganize and extend the work.
Datasets
Three Parquet datasets are used:
  Dataset                             Description
  grpm_nutrigen.parquet             The broader GRPM nutrigenetics
dataset, containing gene, rsID,
PMID, MeSH term, topic, and
interest_index.

  grpm_nutrigen_int.parquet         The integrated/filtered GRPM
nutrigenetics dataset with the same
six core fields.
grpm_nutrigen_int_gwas.parquet    The GRPM dataset integrated with
GWAS information, including GWAS
traits, mapped genes, study
identifiers, risk-allele
annotations, effect values,
semantic similarity, and GRPM Gene
Interest scores.
Dataset sizes observed in the original notebook
The following values are taken from the outputs saved in the original
EDA notebook. They describe the local dataset snapshots used at the time
of analysis and may differ if the source files are replaced or updated.
  Dataset                                  Rows                   Columns
  GRPM Nutrigen                1,903,456 before                         6
exact-duplicate removal;
1,903,455 after removal 

  GRPM Nutrigen INT                   1,171,249                         6
GRPM Nutrigen INT                     179,664                        15
GWAS
The original EDA found one exact duplicate row in
grpm_nutrigen.parquet, no exact duplicates in
grpm_nutrigen_int.parquet, and no exact duplicate rows in the
GWAS-integrated dataset.
Notebook 1 --- GRPM Dataset Analysis
File: 01_GRPM_Dataset_Analysis_revised.ipynb

This notebook focuses on understanding the structure, quality, coverage,
and biological research context of the GRPM datasets.
Main analyses
- Loading the three Parquet datasets and reviewing their dimensions
  and schemas.
- Inspecting sample records, data types, missing values, and exact
  duplicate rows.
- Comparing the broader Nutrigen dataset with the Nutrigen INT
  dataset.
- Measuring the overlap between Nutrigen INT GRPM combinations and the
  GWAS-integrated dataset.
- Examining the distribution of records across the ten nutrigenetics
  topics.
- Summarizing topics by record count, unique genes, rsIDs, PMIDs, and
  Gene Interest Index values.
- Aggregating records at gene level.
- Creating two complementary gene rankings:
  - GI-oriented ranking, emphasizing the Gene Interest Index.
  - Evidence-volume ranking, emphasizing the number of unique
    PMIDs and rsIDs.
- Ranking genes within individual topics.
- Visualizing gene representation across topics.
- Performing a focused case study of FTO, including its rsIDs,
  PMIDs, and associated GWAS traits.
Selected findings from the original analysis
- The broader Nutrigen dataset contained 1,903,456 rows before one
  exact duplicate was removed.
- The Nutrigen INT dataset contained 1,171,249 rows.
- The original full-key comparison found all Nutrigen INT rows
  represented in the broader Nutrigen dataset.
- The GWAS-integrated dataset contained 179,664 rows and 38,921 unique
  GRPM combinations.
- In the original comparison, 38,921 of 1,171,249 unique Nutrigen INT
  combinations were matched to the GWAS-integrated dataset
  (approximately 3.32%).
- The GWAS-integrated dataset contains repeated GRPM combinations.
  These are not necessarily erroneous duplicates: one GRPM combination
  can be associated with multiple GWAS studies, traits, or records.
- The FTO case study found 24,053 GRPM records, 309 unique rsIDs, and
  1,350 unique PMIDs for FTO in the broader Nutrigen dataset. The
  GWAS-integrated table contained 10,262 FTO records.
Outputs
The revised notebook is designed to export analysis tables to
data/processed/, including:
- top_30_genes_gi_ranking.csv
- top_30_genes_evidence_ranking.csv
- Topic-specific gene ranking outputs
The exact files produced depend on which cells are executed
successfully.
Notebook 2 --- GWAS Deep Dive and Knowledge Base Preparation
File: 02_GWAS_Deep_Dive_and_KB_revised.ipynb

This notebook investigates the GWAS-integrated dataset in more detail
and prepares a structured dataset that can serve as an input to a future
Knowledge Base.
Main analyses
- Comparing unique genes, rsIDs, and PMIDs across the three datasets.
- Measuring the overlap of GWAS rsIDs with the two GRPM datasets.
- Reviewing missing values, data types, and unique values in the
  GWAS-integrated dataset.
- Examining the multiplicity of GWAS records per GRPM combination.
- Exploring the GWAS_OR-BETA field using descriptive statistics and
  distribution plots.
- Examining SEMANTIC_SIMILARITY and GRPM_GI distributions.
- Calculating Pearson and Spearman correlations between semantic
  similarity and GRPM GI.
- Reviewing the most frequent GWAS disease/trait terms, mapped traits,
  studies, and study identifiers.
- Aggregating GWAS evidence at gene level.
- Preparing a KB-ready table that preserves GRPM context alongside
  GWAS evidence fields.
- Exporting the prepared table and a JSON manifest.
Selected findings from the original analysis
The original GWAS deep-dive notebook reported:
- 385 unique genes, 944 unique rsIDs, and 7,278 unique PMIDs in the
  GWAS-integrated dataset.
- All 944 GWAS rsIDs were present in the broader Nutrigen dataset; 944
  were also reported as present in Nutrigen INT in the original
  output.
- GWAS_OR-BETA had 178,205 numeric values and 1,459 missing values.
- The observed GWAS_OR-BETA values ranged from 0 to 100, with a mean
  of approximately 1.039 and a median of approximately 0.251.
- SEMANTIC_SIMILARITY had a mean of approximately 0.942 and a
  standard deviation of approximately 0.029.
- GRPM_GI had a mean of approximately 0.429 and a standard deviation
  of approximately 0.300.
These are descriptive statistics from the saved notebook outputs, not
clinical interpretations.
Important interpretation notes
- The field GWAS_OR-BETA may contain Odds Ratios (ORs) and Beta
  coefficients. These measures have different interpretations and
  should not be treated as interchangeable.
- A value greater than or less than 1 is not, by itself, enough to
  identify the type of effect measure.
- A high semantic similarity score does not independently establish
  biological validity or clinical relevance.
- GRPM_GI is a GRPM-derived score and should not be interpreted as a
  direct estimate of genetic effect, disease risk, or clinical
  importance.
- Multiple GWAS records associated with the same GRPM combination may
  represent distinct studies or traits and should not automatically be
  removed.
Knowledge Base preparation
The revised notebook creates a KB-ready structured export from the
GWAS-integrated dataset. It retains available fields such as:
- GRPM gene, rsID, PMID, MeSH term, and topic
- GRPM Gene Interest Index
- Semantic similarity
- GWAS disease/trait and mapped trait
- GWAS mapped gene and context
- Strongest SNP-risk allele annotation
- GWAS OR/Beta field
- GWAS study name and study identifier
This is a preparation step, not a fully implemented or deployed
Knowledge Base. A production KB would still require a formal data model,
entity and relationship definitions, provenance tracking, stable
identifiers, versioning, and an update strategy.
Outputs
The revised notebook is designed to create the following files in
data/processed/:
- gwas_gene_summary.csv
- grpm_gwas_kb_ready.parquet
- grpm_gwas_kb_ready.csv
- grpm_gwas_kb_manifest.json
These files are generated when the corresponding notebook cells are
executed successfully.
How to Run the Notebooks
1. Set up the environment
The notebooks use Python and the following main libraries:
pip install pandas numpy matplotlib seaborn pyarrow jupyter
Depending on the environment, a compatible Python version and the
required Jupyter kernel should also be installed.
2. Place the data files
Make sure the three Parquet files are located in:
data/nutrigenetic_data/
3. Open and run the notebooks
Start Jupyter:
jupyter lab
Open the revised notebooks and run the cells from top to bottom.

The notebooks use relative paths from the project root. If the notebooks
are stored in another directory, update PROJECT_ROOT, DATA_DIR, or
the corresponding path variables.
Current Scope and Limitations
- The analysis uses local Parquet snapshots and does not automatically
  refresh data from PubMed, GWAS Catalog, or other external resources.
- The reported statistics depend on the exact versions of the input
  files.
- Record counts, publication counts, and gene rankings describe the
  available dataset and are not direct measures of biological effect
  or clinical significance.
- GWAS effect values require careful interpretation and, where
  possible, verification against the original study metadata.
- The revised notebooks have been reorganized and their code cells
  have been syntax-checked. They should still be executed against the
  actual local Parquet files to validate paths, schemas, outputs, and
  runtime behavior.
- The KB work currently produces a structured export for future
  development; it does not yet create a searchable graph database or
  deployed knowledge-base application.
Project Status
The work completed so far includes exploratory analysis of the three
GRPM datasets, data-quality checks, dataset-overlap analysis,
topic-level summaries, gene-level prioritization, an FTO case study,
deeper analysis of GWAS-associated records, and preparation of a
structured KB-ready export.

The next development stage can focus on validating the revised notebooks
end to end, refining the GWAS evidence interpretation, and defining the
data model and provenance requirements for a full Knowledge Base.
