# Code for "Examining the Prevalence and Persistence of Data Implicated in Article Retractions")
### Ashvin Narayan (divyanrn@umich.edu), updated 18 December 2026

This repository contains code used to perform the analysis used in the paper "Examining the 
Prevalence and Persistence of Data Implicated in Article Retractions" (unpublished as of 18 December 2026, 
[preprint available on MetaArXiv](https://osf.io/preprints/metaarxiv/fqezp_v2) ). 

## Datasets

This project relies primarily on two datasets: Version 2 of the ICPSR Bibliography of Data-Related Literature 
("ICPSR Bibliography", downloaded 27 September 2025 from [OpenICPSR](https://doi.org/10.3886/E218241V2)) and 
the Retraction Watch database (downloaded 26 September 2025 via [Crossref](https://gitlab.com/crossref/retraction-watch-data). 

The raw ICPSR Bibliography file (icpsr_bib.csv), the version of the file we used after pre-processing (icpsr_final.csv), 
and the README for the ICPSR Bibliography are contained in `data/icpsr/`. The raw data and README files 
were both retrieved from openICPSR. Similarly, the raw Retraction Watch data, the version of the data we used after 
preprocessing, and the README file for the dataset (retrieved from Retraction Watch via Crossref) are contained in 
`data/retraction-watch/`.

To approximate the number of citations to each of our nine remedied papers, we rely on citation report data from Web 
of Science (downloaded 14 October 2025) and Scopus (downloaded 19 December 2025). The raw data files are available 
in `data/citations/wos` and `data/citations/scopus` respectively. We merged citation reports for each paper, to avoid
double-counting citations - the merged data, with observations grouped by `file.id` (i.e. the cited publication) is
provided in `refs_merged.csv`.

The files `refs_same_year.csv` and `refs_same_year_final.csv` are used in determining whether a reference in `refs_merged.csv` 
occurred before or after retraction. `refs_same_year.csv` is output by `citations.Rmd`, and contains the references in 
`refs_merged.csv` that were published in the same year as the cited paper was remedied/retracted. `refs_same_year_final.csv`
includes the publication date information recorded manually according to information on the publisher website.

## Preprocessing files

The code used to perform data cleaning on the ICPSR Bibliography and Retraction Watch database is available in 
`preprocessing.R`, and the data used to pre-process and merge the Web of Science and Scopus citation reports is 
in `preprocessing_citations.R`. These are stored in the `preprocessing/` folder.

All three R files require the use of tidyverse library functions. **If running the code locally, you may need to 
modify the working directory for the files to be read/written appropriately. There is a comment, `# setwd(...)`, at an
appropriate location.**

## RMarkdown files

There are three RMarkdown files, `exploratory.Rmd`, `merge.Rmd`, and `citations.Rmd`. Knitted PDFs of these files 
are also available. `exploratory.Rmd` was used for evaluating missing data and computing initial descriptive 
statistics of the ICPSR and Retraction Watch data, informing the data cleaning/preprocessing performed in 
`Preprocessing.R`. `merge.Rmd` contains the code for merging the cleaned ICPSR and Retraction Watch datasets 
(`data/icpsr/icpsr_final.csv` and `data/retraction-watch/rw_final.csv`) - the merged dataset is written to `data/merged.csv`. 

`citations.Rmd` computes descriptive statistics and generates visualizations for the `refs_merged.csv` data (merged 
Web of Science and Scopus citation reports for each of the remedied papers in `merged.csv`). More detailed outlines 
regarding the computations performed in each RMarkdown file are available at the head of each file, under the 
**Outline** section.




