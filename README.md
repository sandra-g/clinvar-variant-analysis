# Comparative Exploration of Genetic Variants in NAGLU, HEXA, and GAA Using ClinVar

## Description
Introductory project on bioinformatics data analysis using Python and pandas.

The genetic variant records of three genes (NAGLU, HEXA, and GAA) obtained from ClinVar are explored and compared to identify patterns in variant types and their germline clinical classifications.

## Objectives
- Explore the distribution of variant types in the three genes.
- Analyze the recorded germline clinical classifications.
- Compare the classifications between SNVs, deletions, and duplications.
- Represent the results visually using graphs.

## Used Tools
- Python
- pandas
- Matplotlib
- Jupyter Notebook

## Data Source
The data were obtained from [ClinVar](https://www.ncbi.nlm.nih.gov/clinvar/), a public database that compiles information on genetic variants and their clinical interpretations.

## Methodology
1. Loading of TSV files corresponding to each gene.
2. Initial exploration of the datasets.
3. Review and selection of relevant columns.
4. Analysis of the distribution of variant types.
5. Analysis of germline classifications.
6. Comparison of classifications according to variant type.
7. Visualization and interpretation of results.

## Main results
- SNVs, deletions, and duplications represent more than 96% of the records for each gene.
- Deletions show the highest proportion of pathogenic or probably pathogenic classifications in all three genes.
- SNVs show considerably lower proportions in this group.
- Similar patterns are observed among the genes, although there are differences in their percentages.

## Limitations
The analysis is descriptive and is based on the records available in ClinVar at the time of download. The classifications correspond to the interpretations recorded in that database and do not constitute an independent clinical evaluation.

## Project structure

```text
clinvar-variant-analysis/
│
├── (TSV files from ClinVar)
│
├── clinvar.ipynb
│
└── README.md
```

The original data files are not included in the repository. To reproduce the analysis, they must be downloaded from ClinVar and placed in the appropriate location.

## Learning goal
This project allowed for practice in a bioinformatics data analysis workflow: obtaining, exploring, cleaning, comparative analysis, and visualization of genetic data.
