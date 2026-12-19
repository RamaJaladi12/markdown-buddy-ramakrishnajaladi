# Sales Data Cleaning Pipeline (R & dplyr)

AI Assistance Declaration: I used Gemini (Dec 18, 2026) for Markdown structure, formatting suggestions, and draft wording. Prompts used: Seed, refinement, and critique prompts for README sections, R Markdown formatting, and Markdown syntax validation. I verified outputs by previewing the rendered Markdown on GitHub and checking section structure against tidyverse repositories. All final edits are done by myself. I am responsible for the accuracy and originality of this work.

## Overview
An R workflow using `dplyr` and `stringr` to explore and clean `sales_data_dirty.csv` by handling missing values, deduplicating records, standardizing text casing, and filtering numeric outliers before reporting.

## Installation
```r
install.packages(c("dplyr", "stringr"))



## Example Usage

R

source("clean_sales_data.R")

Project Structure
README.md — Project overview, setup, and AI disclosure

script_docs.Rmd — R Markdown documentation for the cleaning script

Reflection.md — Personal reflection on AI-assisted documentation

License
Educational coursework for BDA400.

AI Assistance Disclosure
Tool: Gemini (Dec 18, 2026)

Main prompts: Seed, refinement, and critique prompts for README layout and Markdown syntax checks.

Manual edits: Replaced placeholders with the sales cleaning workflow, verified fenced code blocks, and checked GitHub preview rendering.


## Example Usage
```r
source("clean_sales_data.R")
