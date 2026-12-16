# URSA data inventory: SH 29 manuscript revision

**December 2026.** This folder preserves the original study materials and adds the data behind the revised numerical results and the separate WorldCover audit. The revised manuscript, *Urban Expansion Along Texas’s SH 29*, is an author-review draft and has not been submitted; it is not distributed here.

[Study overview](../README.md) · [URSA research index](../../README.md) · [Data folder history](../../../VERSION_TIMELINE.md#folder-3)

## Start here

- **Reproduce the revised summaries:** start with the four annual LCMS CSVs. The WorldCover files are a separate supporting audit.
- **Trace the original study:** use the original CEO exports, project report, and V1 PDF (Superseded by V2). The [version timeline](#version-timeline) distinguishes these from the current public data record.

| Material | How to use it |
|---|---|
| [V1 manuscript (Superseded by V2)](JEOGA_Submission_URSA_Project.pdf) and [project data report](URSA_Project_Master_Data.pdf) | Original methods, figures, observations and estimates. Retained unchanged. |
| [Original CEO plot CSV](ceo-URSA2026-Austin-TX-plot-data-2026-04-30.csv), [spreadsheet](ceo-URSA2026-Austin-TX-plot-data-2026-04-30.xlsx), and [point CSV](ceo-URSA2026-Austin-TX-sample-data-2026-04-30.csv) | Original inventory of 37 plots with 100 interpreted points each. The manuscript retains the historical tally and documents regrouping sensitivity. |
| [Original WorldCover extraction notes](LC_accuracy_assessment_WC_extraction_downloadable_v171_uiLabel_panelBColorBy.pdf) | Historical product comparison context. Separate from the new point-frequency outputs. |
| [Annual land use](LCMS_Annual_Land_Use_1997-2025.csv), [land cover](LCMS_Annual_Land_Cover_1997-2025.csv), [disturbance](LCMS_Annual_Change_1997-2025.csv), [tree canopy](LCMS_Annual_Tree_Canopy_1997-2025.csv) | Four study-area summary exports. One row per year, 1997–2025, with mapped area shares or canopy percentages as labeled. These are aggregate exports, with no replacement for the original GIS polygon. |
| WorldCover [2020 v100](WorldCover_2020_v100_SH29_CEO_Sample_Envelope.tif), [2021 v200](WorldCover_2021_v200_SH29_CEO_Sample_Envelope.tif), and [point counts](WorldCover_SH29_CEO_Point_Class_Counts.csv) | Native-grid sample-envelope extracts and mapped class counts. Use the limits and attribution below. |

## Version timeline

Dates below are for file or revision milestones, not imagery dates, publication dates or submission receipts. Read oldest to newest.

| Date | Version or file | Status and what changed |
|---|---|---|
| 2026-04-30 | [Original CEO plot CSV](ceo-URSA2026-Austin-TX-plot-data-2026-04-30.csv) and [point CSV](ceo-URSA2026-Austin-TX-sample-data-2026-04-30.csv) | **Original inputs.** Date from the export filenames. Retained unchanged as the reference for the historical inventory. |
| 2026-12-08 | [Historical V1 manuscript PDF](JEOGA_Submission_URSA_Project.pdf) | **Superseded by V2.** Retained as a historical manuscript. This is the date this PDF was [added to GitHub](https://github.com/JBSpiritous/My-GIS-Projects/commit/210f9f41a17997b9e4d9d05a7b7ea012e06ff00a), not its original journal submission date. The original estimates and figures remain available for comparison. |
| 2026-12-15, early drafts | V2 working, expanded and literature drafts | **Superseded.** The revision added methods and literature, examined competing explanations, and renumbered the final questions as RQ1 (land use and cover) and RQ2 (disturbance). Intermediate manuscript files are not published here. |
| 2026-12-15, review and layout passes | V2 author-review, layout and proofreading drafts | **Superseded.** These passes incorporated the author’s layout, restored the side-by-side figures, and corrected text styling and page breaks. |
| 2026-12-15, after those passes | V2 conclusion-review draft, *Urban Expansion Along Texas’s SH 29* | **Current manuscript.** The conclusion now answers both research questions using the checked data and identifies the hydrology hypothesis as untested. The [24-page proof](../URSA_Manuscript_V2_JEOGA_Conclusion_Review.pdf) was added to GitHub on Dec. 16; V2 has not been submitted. |
| 2026-12-15, data release | [V2 reproducibility files on GitHub](https://github.com/JBSpiritous/My-GIS-Projects/commit/66c07bd89a63dbabc5a7c5caf832083486cfd7b3) | **Current public data record.** The four LCMS CSVs and WorldCover extracts/counts in the inventory above accompany the revision. Historical files remain unchanged. |
| 2026-12-16 | [V2 author-review draft PDF](../URSA_Manuscript_V2_JEOGA_Conclusion_Review.pdf) | **Current public manuscript draft.** V1 labeled superseded, with its original file and path unchanged. GitHub posting only; no journal submission. |
| 2026-12-16 | [V2 PDF, Table 2a correction](../URSA_Manuscript_V2_JEOGA_Conclusion_Review.pdf) | **Current public manuscript draft.** Caption moved directly above the sensitivity table and its reference corrected. Table values and footnotes unchanged. |

## Changes in the revised analysis

1. **Land use and cover (RQ1):** Developed land use rose from 4.53% to 21.66%; Forest land use fell from 52.39% to 33.08%; and Tree land cover fell from 54.95% to 35.70%. These are separate product fields, not interchangeable with percent canopy cover. Correlations compare 28 year-to-year differences and do not identify pixel transitions.
2. **Disturbance (RQ2):** Both disturbance classes peaked in 2022. Comparing 1997–2015 to 2016–2025, mean annual mechanical land transformation rose from 0.077% to 0.935%, and tree removal from 0.090% to 0.311%. Omitting 2022 gives 0.807% and 0.270% for the recent period. These are annual mapped shares, not cumulative area or evidence of a specific cause.
3. **Legacy values and figures:** The February 2016 and February 2026 comparison imagery remains historical context. The export stops at 2025, and the earlier 2026 developed-area estimate is not directly comparable without its original method, denominator and boundary. The revision adds a plot-label sensitivity check, annual-series figures, an imagery spot check and counterarguments. It treats downstream risk and the choice between avoidance and mitigation as hypotheses to test, not measured effects.
4. **Separate WorldCover audit:** Both public source tiles were N30W099. Each extract is a 326 × 281 raster on the native WGS 84 grid (NoData 0), clipped to the rectangular CEO sample envelope without resampling. The exact LCMS study polygon is unverified and is not represented by this rectangle. The frequency table contains 3,700 valid native-pixel lookups for each year. Points are clustered and can share a pixel. Frequencies are not agreement percentages, corridor area fractions or pixel-level transitions; the two WorldCover releases also use different classification versions.

## Data sources and attribution

- USDA Forest Service, [Landscape Change Monitoring System](https://data.fs.usda.gov/geodata/rastergateway/LCMS/index.php). The four CSVs are study-area aggregate exports, not the national raster archives. Source constraints and credits remain with the provider; the repository MIT license does not relicense third-party data.
- ESA WorldCover [2020 v100](https://doi.org/10.5281/zenodo.5571936) and [2021 v200](https://doi.org/10.5281/zenodo.7254221). [ESA data access and citation guidance](https://esa-worldcover.org/en/data-access); [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modifications here: rectangular cropping and class-frequency tabulation.
- Source map credit: © ESA WorldCover project, 2020 and 2021. The ESA WorldCover consortium processed modified Copernicus Sentinel data for each respective year.
