# Diet, Inflammation, and Insomnia: Submission-Level Reproducibility Package

This repository accompanies the PLOS ONE manuscript on dietary traits, inflammatory markers, and insomnia-related outcomes.

The package is designed to reproduce and audit the submission-level materials that are publicly shareable:

- Supplementary Table S1 workbook inventory and CSV exports;
- S2 source-data archive extraction and column checks;
- Figure 2 and Figure 3 forest plots from the submitted source-data files;
- file hashes and session information for the deposited materials.

It does not redistribute restricted individual-level NHANES or CHARLS data beyond the study-generated source data already supplied for the manuscript figures. Full upstream analyses using original GWAS, FinnGen, NHANES, and CHARLS resources require access to the original data sources under their own terms.

## Repository Layout

```text
data/
  supporting_information/
    S1_File_Supplementary_Tables_PLOS_ONE.xlsx
    S2_Data_Source_Data.zip
  source_data/
    Figure_2_Source_Data.csv
    Figure_3_and_Table_2_Source_Data.csv
metadata/
  variable_dictionary_template.csv
outputs/
  figures/
  tables/
scripts/
  00_audit_files.ps1
  01_audit_supporting_files.R
  02_export_s1_workbook.R
  03_reproduce_source_data_tables.R
  04_generate_figures.R
  05_session_info.R
run_all.R
```

## Quick Start

From the repository root:

```r
source("run_all.R")
```

This will:

1. check that S1 and S2 are present;
2. compute file hashes;
3. export every S1 workbook sheet to CSV;
4. extract and validate S2 source data;
5. regenerate Figure 2 and Figure 3 as PDF and TIFF files;
6. write `outputs/sessionInfo.txt`.

On Windows, a lightweight file-level audit can also be run with:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/00_audit_files.ps1
```

## Expected R Packages

The scripts use:

- `readxl`
- `readr`
- `dplyr`
- `tidyr`
- `ggplot2`
- `stringr`
- `digest`
- `fs`
- `writexl`

The conda environment file `environment.yml` records a suitable computational environment.

## Data Availability Boundary

The repository includes study-generated supporting information and figure source data. The following upstream resources are not redistributed here:

- GWAS summary statistics from source consortia and IEU OpenGWAS;
- FinnGen insomnia follow-up resources;
- NHANES source XPT files;
- CHARLS source data.

Researchers should obtain those resources from the original providers and follow their access and citation requirements.

## Manuscript Code Availability Statement

Final cleaned analysis scripts and a computational environment file will be deposited in a permanent public repository before submission. Repository DOI/URL: `[INSERT PUBLIC REPOSITORY DOI OR URL BEFORE SUBMISSION]`.

Replace the placeholder above in the manuscript after this repository is publicly archived and the DOI or stable URL has been checked.
