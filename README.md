# Supplementary Materials: R Markdown files
## How You Score Matters: Comparing Spelling Scoring Methods for Predicting Reading Comprehension of Korean EFL Learners

This repository contains R Markdown files for the analyses reported in a manuscript comparing eight spelling scoring methods with Korean middle school students learning English as a foreign language (EFL; N = 226, Grades 8–9). Each file reproduces the tables and figures for each research question.

## 🧠 Purpose
These analyses were developed as part of a study investigating:
- Differences in the distributional properties of spelling scoring methods that vary in scale (dichotomous vs. continuous), scorer (human vs. computer), and linguistic focus (orthographic vs. phonological)
- The contributions of each scoring method to reading comprehension beyond vocabulary
- Whether score distributions and contributions to reading comprehension differ between low and proficient decoders

## 📁 Repository Structure
File Naming Convention:
Files are organized by research question.

RQX.Rmd – Analysis code for Research Question X. Knitting each file produces a PDF with the tables and figures reported in the manuscript.
Note: Each file runs independently and ends with sessionInfo(), which records the R and package versions used.

## 📈 Analyses Included
1. RQ1.Rmd: Distributional properties of the scoring methods Descriptive statistics (Table 2), correlations among scoring methods and other literacy measures (Table 3), and score distributions (Figure 1)

2. RQ2.Rmd: Contributions to reading comprehension beyond vocabulary. Hierarchical regressions for each scoring method (Table 4) and for composites by scoring type and linguistic focus (Table A1), with paired bootstrap tests of differences between composites (Table A2)

4. RQ3.Rmd: Differences by decoding skill Zero scores on the dichotomous methods by decoding group (Table 5), within-group regressions for composites and Spelling × Group × Method interaction tests (Table 6), within-group regressions for individual methods (Table A3), and partial correlations by decoding group (Figure 2)

## 🔒 Data Availability
The data file (korean-english-spelling-deidentified-rawSum.xlsx) is not included in this repository because participant consent did not cover public data sharing. De-identified data are available from the corresponding author upon reasonable request. To run the analyses, place the data file in a data/ folder and update the path object in each file's import-data chunk.

## 📖 Citation
[placeholder]

DOI: [placeholder]

For questions, please contact: moonys@buffalo.edu
