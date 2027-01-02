# LEVAK validation framework
Jose F. Meneses-Echavez
2027-01-02

- [Background](#background)
- [Objective](#objective)
- [Workflow](#workflow)
- [Influenza vaccines](#influenza-vaccines)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety)
    - [First validation](#first-validation)
  - [Importing the dataset](#importing-the-dataset)
  - [Prompt](#prompt)
  - [Running the screening](#running-the-screening)
  - [Analysis](#analysis)
    - [Performance metrics (validation
      1)](#performance-metrics-validation-1)
      - [False positives analysis](#false-positives-analysis)
    - [Second validation](#second-validation)
    - [Third validation 3️⃣](#third-validation-three)
    - [Performance Metrics](#performance-metrics)
  - [Burden of disease and risk groups
    🫂](#burden-of-disease-and-risk-groups-people_hugging)
- [COVID-19 vaccines 💉](#covid-19-vaccines-syringe)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety-1)
  - [Burden of disease and risk groups
    🫂](#burden-of-disease-and-risk-groups-people_hugging-1)
- [Pneumococcal vaccines 💉](#pneumococcal-vaccines-syringe)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety-2)
  - [Burden of disease and risk
    groups](#burden-of-disease-and-risk-groups)
- [Attitudes toward vaccination & vaccine coverage
  🤔](#attitudes-toward-vaccination--vaccine-coverage-thinking)
  - [Primary research](#primary-research)
    - [Descriptive studies on attitudes toward vaccination & vaccine
      coverage](#descriptive-studies-on-attitudes-toward-vaccination--vaccine-coverage)
    - [False negative analysis](#false-negative-analysis)
    - [Effect studies on attitudes toward vaccination & vaccine
      coverage](#effect-studies-on-attitudes-toward-vaccination--vaccine-coverage)
  - [Secondary research](#secondary-research)
  - [Evidence synthesis on both attitudes toward vaccination &
    interventions to increase vaccine
    coverage/uptake](#evidence-synthesis-on-both-attitudes-toward-vaccination--interventions-to-increase-vaccine-coverageuptake)
- [Study design classification
  📊](#study-design-classification-bar_chart)
  - [Gemini-3.6-flash 🏆](#gemini-36-flash-trophy)
    - [🔍 Unique Categories
      Inspection](#mag-unique-categories-inspection)
    - [📈 Detailed Classification
      Report](#chart_with_upwards_trend-detailed-classification-report)
    - [🔀 Confusion matrix](#twisted_rightwards_arrows-confusion-matrix)

<div data-align="center">

<h1>

LEVAK validation framework
</h1>

<p>

<strong>A comprehensive approach to validate the LEVAK evidence
map</strong>
</p>

<p>

<strong>Prepared by:</strong> Jose F. Meneses-Echávez<br>
<strong>Collaborators:</strong> Rafael Nozal, Brita Askeland, Birgitte
Klüwer, Anna Hayman R, Ingvild Kirkehei, Kjersti Rydland
</p>

<p>

<em>Department of Infectious Disease Control and Vaccines</em><br>
Norwegian Institute of Public Health (NIPH), Oslo, Norway
</p>

<p>

<strong>Contact:</strong>
<a href="mailto:jose.meneses@fhi.no">jose.meneses@fhi.no</a>  \| 
<strong>Date:</strong> 07.05.2026 (living document, continuously
updated)
</p>

<!-- Badges -->
<p>

<img src="https://img.shields.io/badge/status-active-brightgreen?style=flat-square" alt="Status: Active" />
<img src="https://img.shields.io/badge/version-0.1.0-blue?style=flat-square" alt="Version" />
<img src="https://img.shields.io/badge/license-MIT-informational?style=flat-square" alt="License: MIT" />
<img src="https://img.shields.io/badge/built%20with-R%20%26%20Quarto-276DC3?style=flat-square&logo=r&logoColor=white" alt="Built with R, Quarto and Python" />
</p>

</div>

------------------------------------------------------------------------

> [!IMPORTANT]
>
> This validation repository is **being updated** 😉. We’d appreciate
> hearing from you! For **feedback** and queries, please contact
> `Jose F. Meneses-Echavez` at jose.meneses@fhi.no.

## Background

LEVAK is intended to be an interactive living evidence hub covering the
three vaccines included in the Adult Vaccination Program in Norway:
`COVID-19`, `influenza`, and `pneumococcal` vaccines alongside research
on `public attitudes toward vaccination` (including
`information disorders`) and interventions to
`increase uptake/coverage`. The LEVAK team collaborates with the content
experts (vaccine researchers) at the Norwegian Institute of Public
Health to prioritize the research questions. A peer-reviewed search is
run and deduplicated. The study selection (screening) is supported by
the [AIscreenR](https://mikkelvembye.github.io/AIscreenR/index.html)
package.

We evaluated the performance `AIscreenR` for title and abstract
screening, using a health technology assessment (HTA) of herpes zoster
vaccination (HZV) as a benchmark \[@HZV_FHI2026\]. The content experts
screened manually the 11,445 titles and abstracts, and their decisions
serve as the reference standard.

We prepared the reference library and developed prompts based on the
selection criteria used in the HTA. We present a confusion matrix and
report performance metrics, including recall and specificity.

For a step-by-step guide on how to use `AIscreenR`, please refer to the
[AIscreenR
documentation](https://mikkelvembye.github.io/AIscreenR/index.html) and
check our [proof-of-concept
evaluation](https://github.com/jmeneses90/LEVAK/tree/main/validation/HZV).
The reader will find a nuanced, stepwise workflow detailing how
references are uploaded, how the text file is processed, how the
screening process is run in `AIscreenR`, and how the results are
analyzed and reported. Details on the LEVAK methodological framework are
available at: https://osf.io/pmut5/overview.

The first validation case ([Influenza vaccines](#influenza-vaccines))
will be used as the example to describe every single step in the
validation framework. For further details or queries, please contact:
Jose Meneses-Echavez at: \[jose.meneses@fhi.no\].

## Objective

This **prospective** evaluation aims to assess the performance of
`AIscreenR` in screening references at the title and abstract level in
the different categories and folders presented in the living evidence
map for vaccine research [LEVAK](https://github.com/jmeneses90/LEVAK).
Manual screening by content experts is the gold-standard comparative
benchmark.

## Workflow

The following section provides a step-by-step guide to running
`AIscreenR` using our validation dataset. The workflow should be
reproducible in your local environment. Ensure that all file paths are
correctly specified before executing the commands 💻. If you need
further information or assistance, please do not hesitate to contact us
🤙

**Uploading the packages and libraries**

``` r
library(rsconnect)
library(AIscreenR)
library(writexl)
library(stringr)
library(dplyr)
library(synthesisr)
library(tibble)
library(revtools)
library(flextable)
library(tinytex)
library(tidyr)
library(ggplot2)
library(gt)
library(webshot2)
library(packrat)
library(rsconnect)
library(chromote)
library(readxl)
library(future)
library(readr)
library(openxlsx)
library(here)
library(reticulate)
library(quarto)

# install the most recent package update
# devtools::install_github("MikkelVembye/AIscreenR", quiet = TRUE)
```

**Set up**

Use the following commands to update `AIscreenR` to the latest version.
Once installed, restart the R terminal and VS Code to synchronize the
changes. For more detailed information about the updates, refer to the
official package
[website](https://mikkelvembye.github.io/AIscreenR/index.html).

``` r
# Update
# update.packages(oldPkgs = "AIscreenR")

# Check the package version
# packageVersion("AIscreenR")

## The following code chunk configures reticulate to use the local Python environment when Python integration is required.
# Sys.setenv(RETICULATE_PYTHON = "C:/Program Files/Python314/python.exe")
# py_config()
```

**API key**

> [!NOTE]
>
> We are using OpenAI’s LLMs (e.g., gpt-4o-mini or gpt-6-luna) for this
> validation. Check each screening command to find out which LLM is
> being used. Other LLMs are also available in `AIscreenR`, for which
> you’d have to get an API key and follow the package’s instructions for
> setting up the screening with each key. Visit the
> [website](https://mikkelvembye.github.io/AIscreenR/index.html) for
> further details.

``` r
get_api_key()
# Ensure that your API key is valid and your account has sufficient credits to make API requests.

## formals(AIscreenR::get_api_key)   # shows the variable read by AIscreenR: should be "OPENAI_API_KEY" if working with OpenAI's models
## usethis::edit_r_environ()         # to input a new API key, paste it in the file, and restart R
```

> [!IMPORTANT]
>
> The first prospective validation case is `influenza` vaccines, which
> is presented below in detail. The other validation cases are presented
> in a more concise manner to enhance readability.

# Influenza vaccines

The validation methods are presented separately for the two main
evidence pillars in LEVAK: a) vaccine effectiveness and safety, and b)
burden of disease and risk groups.

## Vaccine effectiveness and safety

### First validation

The literature searches yielded a total of 5451 unique references:

- 2023 (1733 references)
- 2024 (1553 references)
- 2025 (1731 references)
- 2026 (434 references)

References from 2026 are used in this validation 1️⃣. To develop a robust
prompt, we first evaluated `AIscreenR`’s performance by screening a
random sample of 200 references. During the second week of **April
2026**, two content experts (Birgitte Klüwer and Anna Hayman Robertson)
screened these references for eligibility based on predefined selection
criteria (available in the LEVAK protocol).

## Importing the dataset

The dataset is in RIS format. We will read the RIS file into a dataframe
and then rename some columns for better clarity.

``` r
# ref_inf_valid_1 <- read_ris_to_dataframe("validation/data/influensa/inf_es/Influensa_effekt_validering_1st200.txt")

# Rename U4 to "human_code"
# ref_inf_valid_1 <- ref_inf_valid_1 %>%
#   rename(human_code = U4)

#Rename record_id to "ID"
# ref_inf_valid_1 <- ref_inf_valid_1 %>%
#   rename(ID = record_id)

# colnames(ref_inf_valid_1) #checking the columns

# saving the references in the workspace
# saveRDS(ref_inf_valid_1, "validation/data/influensa/inf_es/ref_inf_valid_1.rds")
```

## Prompt

Following a first draft of the prompt prepared by Jose Meneses and
approved by the content experts, we ran the screening process in
`AIscreenR` as follows:

``` r
# prompt_inf_valid1 <-"Role: You are an expert systematic review screener expert in vaccinology and epidemiology. Task: Evaluate whether a study meets the following eligibility criteria: 1. Inclusion Criteria: A study must meet all the following criteria to be included:
# # Population: Human participants of any age, health status, or vaccination history. Intervention: The study evaluates the effects, efficacy, or safety of any influenza vaccine. The study must report data specifically on influenza vaccines.
# # Comparison: No restrictions (any comparator or no comparator is acceptable). Eligible Study Designs: Experimental studies: Randomized controlled trials (RCTs), non-randomized studies, quasi-experimental.
# # Observational: Prospective/retrospective cohort, population-based, registry-based, case-control, and nested case-control. Secondary/Other: Systematic reviews, meta-analyses, and post-marketing safety evaluations. Include guidelines only if explicitly based on systematic reviews. 
# # 2. Exclusion Criteria. Exclude the study if any of the following apply: Not conducted in humans; does not report results specific to influenza vaccines; cross-sectional studies; surveys or purely self-reported data without outcome validation;  qualitative studies; narrative (non-systematic) reviews; case reports, case series, editorials, commentaries, letters without original or synthesized data.
# # Evaluation Rule: Does the study meet all the inclusion criteria? Only include the study if every criterion is satisfied. Provide a rationale for your assessment"

# writeLines(prompt_inf_valid1, "validation/prompts/influensa/inf_es/prompt_inf_valid1.txt")
```

## Running the screening

``` r
#inf_valid1_screening <-  tabscreen_gpt(
  #data = references_inf_valid_1,
  #prompt = prompt_influensa_valid_1,
  #studyid = ID,
  #title = title,
  #abstract = abstract,
  #model = "gpt-5-mini",
  #reps = 1,
  #decision_description = TRUE
#)

# saving the screening results
# saveRDS(inf_valid1_screening, "validation/outputs/influensa/inf_es/inf_valid1_screening.rds")

# convert the rds file to Excel for result analysis
# write.xlsx(inf_valid1_screening,"validation/outputs/influensa/inf_es/inf_valid1_screening.xlsx")
```

## Analysis

### Performance metrics (validation 1)

We use the function `screen_analyzer` in `AIscreenR` to calculate the
performance metrics, as follows:

``` r
# loading the screeing result file
inf_valid1_screening <- readRDS("C:/Users/JOFM/Desktop/LEVAK/validation/outputs/influensa/inf_es/inf_valid_1_screening.rds")
# class(inf_valid1_screening) # checking the class: gpt, list

inf_valid1_analysis <- screen_analyzer(inf_valid1_screening, human_decision = human_code, key_result = FALSE)

## saving the analysis as an RDS file and Excel file
# saveRDS(inf_valid1_analysis, "C:/Users/JOFM/Desktop/LEVAK/validation/outputs/influensa/inf_es/inf_valid1_analysis.rds")
# inf_valid1_analysis_excel <- write.xlsx(inf_valid1_analysis, "C:/Users/JOFM/Desktop/LEVAK/validation/outputs/influensa/inf_valid1_analysis_excel.xlsx")
```

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 100% | `AIscreenR` captured all 38 references considered relevant by the human reviewers. No relevant study was missed (0 False Negatives). |
| Precision | 46.9% | Of the 81 references included by `AIscreenR`, 38 were also included by the human reviewers. The other 43 (False Positives) would still require manual review. |
| Specificity | 73.5% | `AIscreenR` correctly discarded 119 of the 162 references that the human reviewers excluded. |
| NPV | 100% | `AIscreenR` correctly excluded all the irrelevant studies (those excluded by human coders). |
| F2 score | 81.5% | The high value reflects the perfect recall, together with a moderate precision. |

#### False positives analysis

The LEVAK team is interested in understanding the reasons behind the
false positives. These are the studies that were included by `AIscreenR`
but excluded by content experts.

**Note**: We will analyze the false positives to identify any common
characteristics or patterns that may have led to their inclusion by
`AIscreenR`. This analysis will help us understand the limitations of
`AIscreenR` and provide insights for improving its performance in future
screenings.

The LEVAK team used the insights from this false negative analysis to
refine the prompt and put it to the test in a second round of screening.

### Second validation

The content experts (human_coders) independently read the remaining
`234 references` from 2026 (validation 2️⃣). We used the same approach as
described for the first validation above.

We first selected the remaining 234 references from 2026:

``` r
# references_inf_valid_2 <- read_ris_to_dataframe("data/Influensa_2d_2026_234_validering.txt")
```

**Screening**

To preserve validity, we used the same prompt:

``` r
# influensa_valid_2_screening <-  tabscreen_gpt(
#   data = references_inf_valid_2,
#   prompt = prompt_influensa_valid_1,
#   studyid = ID,
#   title = title,
#   abstract = abstract,
#   model = "gpt-5-mini",
#   reps = 1,
#   decision_description = TRUE
# )

# saveRDS(influensa_valid_2_screening, "influensa_valid_2_screening.rds")
# influensa_valid_2_screening <- readRDS("influensa_valid_2_screening.rds")

# # convert the rds file to Excel for result analysis (counting the number of included and excluded studies based on the AI screening results)
# write.xlsx(influensa_valid_2_screening,"influensa_valid_2_screening_results.xlsx")
```

**Analysis**

**Performance metrics**

**Note** explore the 4 `FN`s (human_in_gpt_ex)

**Previous analysis**

`AIscreenR` included 77 studies and excluded 157 studies based on the
screening process.

**Key results, second validation**

- `AIscreenR` had four false negatives. Besides, its **recall is 88%**,
  which means that it correctly identified almost all of the studies
  that were included by human reviewers (nine out of ten references).

- The **specificity** `AIscreenR` is **76%**, which means that it
  correctly excluded 76% of the studies that were excluded by human
  reviewers.

### Third validation 3️⃣

After detailed analysis of the previous screening results, the content
experts add *Immunogenicity* into the prompt. We test the results
comparing against the previous two evaluations above.

``` r
# prompt_influensa_valid_2 <- "Role: You are an expert systematic review screener specializing in vaccinology and epidemiology. Task: Evaluate the study meets the eligibility criteria below, based strictly on its title and abstract.
# Eligibility Criteria
# 1. Inclusion Criteria (Must meet ALL of the following):
# - Population: Human participants of any age, health status, or vaccination history.
# - Intervention: Explicitly evaluates the effects, efficacy, safety or immunogenicity of influenza vaccines. The study MUST report specific outcome data for influenza vaccines. Include immunogenicity studies only if they explicitly address the antibody response.
# - Comparator: Any comparator (e.g., no vaccine, placebo vaccine, another influenza vaccine, or vaccine against another disease).
# - Eligible Study Designs:
# • Experimental studies: Randomized controlled trials and quasi-experimental studies (non-randomized trials).
# • Observational studies: Post-marketing surveillance (Phase IV trials), case-control studies (traditional and test-negative), nested case-control, self-controlled case series, case-crossover studies, and cohort studies (prospective and retrospective).
# • Health-economic studies: Cost-effectiveness analysis (CEA), cost-utility analysis (CUA), cost-minimization analysis (CMA), cost-benefit analysis (CBA), and cost-consequence analysis.
# • Secondary research: systematic reviews (with or without meta-analysis), overviews of reviews, living evidence maps, and clinical guidelines explicitly based on systematic reviews.
# 2. Exclusion Criteria (Exclude if ANY of the following apply):
# - Missing Information: Insufficient details in the title/abstract to confirm eligibility; missing abstract (unless the title explicitly specifies an eligible study design); or missing title.
# - Out of Scope: Non-human studies; studies not evaluating/reporting specific effects, efficacy, or safety data for influenza vaccines.
# - Ineligible Study Designs: Cross-sectional studies; surveys or self-reported data lacking outcome validation; qualitative studies; narrative (non-systematic) reviews; scoping reviews; mapping reviews; case reports; case series; editorials; conference proceedings; commentaries; replies to editor; and letters without original data.
# Constraints & Rules
# - Base your decision ONLY on the provided title and abstract. Full-text evaluation is not possible to confirm eligibility.
# - Include a study ONLY if every inclusion criterion is met and no exclusion criterion applies.
# Required Output Format
# - Decision: [Include / Exclude]
# - Primary Reason: [Briefly state the core reason for the decision]
# - Rationale: [Provide a concise, step-by-step breakdown referencing specific criteria]"
```

### Performance Metrics

- **Confusion matrix**

  - True Positives (`human_in_gpt_in = 36`): Both the content experts
    and AIscreenR agreed on the inclusion of 36 articles.

  - True Negatives (`human_ex_gpt_ex = 129`): Both agreed on the
    exclusion of 129 articles.

  - False Negatives (`human_in_gpt_ex = 2`): Only 2 relevant articles
    included by the content experts were missed by AIscreenR.

  - False Positives (`human_ex_gpt_in = 33`): AIscreenR included 33
    articles that were originally excluded by the content experts.

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 94.7% | `AIscreenR` included 36 of the 38 references considered relevant by the content experts. The remaining 5.3% (the 2 False Negatives) were missed. |
| Precision | 52.2% | Of the 69 references included by `AIscreenR`, 36 were also included by the content experts. The other 33 (False Positives) would still require manual review. |
| Specificity | 79.6% | `AIscreenR` correctly discarded 129 of the 162 references that the content experts excluded. |
| NPV | 98.5% | Of the 131 references excluded by `AIscreenR`, 129 were truly irrelevant. Only 1.5% (the 2 False Negatives) were relevant studies wrongly excluded. |
| F2 score | 81.4% | A recall-weighted summary of performance. The high value reflects the high recall, together with a moderate precision. |

**Note** - The two `FN`s correspond to an scoping review
[https://dx.doi.org/10.1016/j.vaccine.2026.128341](#0) and 2) a research
letter without abstract (<https://dx.doi.org/10.1001/jama.2026.2173>)

## Burden of disease and risk groups 🫂

This validation repository is **being updated** 😉. We’d appreciate
hearing from you! For feedback and queries, please contact
`Jose F. Meneses-Echavez` at jose.meneses@fhi.no.

# COVID-19 vaccines 💉

This validation repository is **being updated** 😉. We’d appreciate
hearing from you! For feedback and queries, please contact
`Jose F. Meneses-Echavez` at jose.meneses@fhi.no.

## Vaccine effectiveness and safety

**Note** - The content experts have already completed manual screening.
Prospective validation is planned during mid-December.

## Burden of disease and risk groups 🫂

**Note** - The search strategies are being prepared by the information
specialist.

# Pneumococcal vaccines 💉

> [!IMPORTANT]
>
> This text is being updated 🙏

## Vaccine effectiveness and safety

Importing the references

``` r
# uploading the text file
# ref_PNK_ES_valid_1 <- read_ris_to_dataframe("validation/data/pnk/pnk_es/PNK_ef_valid.txt")
# colnames(ref_PNK_ES_valid_1)
```

Data cleaning

``` r
# # keeping only variables needed for AIscreenR and relevant metadata
# ref_PNK_ES_valid_1 <- ref_PNK_ES_valid_1 %>% 
#   select(abstract, keywords, author, doi, year, title, human_code, eppi_id, record_id)

# # Count references missing titles
# sum(is.na(ref_PNK_ES_valid_1$title) |
#       str_trim(ref_PNK_ES_valid_1$title) == "" |
#       ref_PNK_ES_valid_1$title == "No information") # 0 ref

# # Count references missing abstracts
# sum(is.na(ref_PNK_ES_valid_1$abstract) |
#       str_trim(ref_PNK_ES_valid_1$abstract) == "" |
#       ref_PNK_ES_valid_1$abstract == "No information") # 8 ref

# # Count references missing BOTH title and abstract
# sum(
#   (is.na(ref_PNK_ES_valid_1$title) | str_trim(ref_PNK_ES_valid_1$title) == "" | ref_PNK_ES_valid_1$title == "No information") &
#   (is.na(ref_PNK_ES_valid_1$abstract) | str_trim(ref_PNK_ES_valid_1$abstract) == "" | ref_PNK_ES_valid_1$abstract == "No information")
# ) # 0 ref
```

Prompt `effect & safety` screening

The prompt is optimized to specify that studies on children under 5 are
relevant only if they are at high risk due to underlying medical
conditions.

``` r
# prompt_PNK_ES <- "Role: You are an expert systematic review screener in vaccinology and epidemiology.
# Task: Evaluate whether a study meets the following eligibility criteria:
# Inclusion Criteria: A study must meet all of the following criteria to be included:
# • Population: Human participants aged 5 years or older, regardless of health status or vaccination history. Studies involving children younger than 5 years are included only if the children are at high risk of severe pneumococcal disease due to underlying medical conditions (comorbidities). 
# • Intervention: The study evaluates the effectiveness, efficacy or safety of any pneumococcal vaccine. The study must report data specifically on pneumococcal vaccines. 
# • Comparison: Any comparator (e.g., no vaccine, placebo vaccine, another pneumococcal vaccine, or vaccine against another disease).
# • Eligible Study Designs: 
# Experimental studies: Randomized controlled trials (parallel, cross-over, cluster, factorial, adaptive, and N-of-1 trials) and quasi-experimental studies (non-randomized trials, interrupted-time series, and difference-in-differences).
# Observational studies: Post-marketing surveillance (Phase IV trials), case-control studies (traditional, test-negative, indirect cohort/Broome method, nested case-control, self-controlled case series), case-crossover studies, and cohort studies (prospective and retrospective).
# Health-economic studies: Cost-effectiveness analysis (CEA), cost-utility analysis (CUA), cost-minimization analysis (CMA), cost-benefit analysis (CBA), and cost-consequence analysis.
# Secondary research: Systematic reviews (with or without meta-analysis), overviews of reviews, living evidence maps, and clinical guidelines explicitly based on systematic reviews.
# 2.    Exclusion Criteria: Exclude the study if any of the following apply: 
# Missing Information: Insufficient details in the title/abstract to confirm eligibility; missing abstract (unless the title explicitly specifies an eligible study design); or missing title; 
# Out of scope: Studies reporting on routine childhood vaccination; studies on the indirect effects of childhood pneumococcal conjugate vaccination; studies not conducted in humans; studies that only report on immunogenicity; studies that only focus on either otitis media or nasopharyngeal carriage; ecological impact studies without individual-level data.
# Ineligible study design: Cross-sectional studies; surveys or self-reported data lacking outcome validation; qualitative studies; narrative (non-systematic) reviews; scoping reviews; mapping reviews; case reports; case series; editorials; conference proceedings; commentaries; replies to editor; and letters without original data.
# Constraints & Rules
# - Base your decision ONLY on the provided title, abstract, and keywords. Full-text evaluation is not possible to confirm eligibility.
# - Include a study ONLY if every inclusion criterion is met and no exclusion criterion applies.
# Required Output Format
# - **Decision:** [Include / Exclude]
# - **Primary Reason:** [Briefly state the core reason for the decision]
# - **Rationale:** [Provide a concise, step-by-step breakdown referencing specific criteria]"

# ### saving the prompt
# writeLines(prompt_PNK_ES, "validation/prompts/pnk/pnk_es/prompt_PNK_ES.txt")
```

Screening command

``` r
# PNK_ES_screening1 <- tabscreen_gpt(
#   data = ref_PNK_ES_valid_1,
#   prompt = prompt_PNK_ES,
#   studyid = record_id,
#   title = title,
#   abstract = abstract,
#   model = "gpt-5-mini",
#   reps = 1,
#   decision_description = TRUE
# )

# # saving the screening results
# saveRDS(PNK_ES_screening1,"validation/outputs/pnk/pnk_es/PNK_ES_screening1.rds")

# # saving the screening results as an Excel file
# write_xlsx(as.data.frame(PNK_ES_screening1), "validation/outputs/pnk/pnk_es/PNK_ES_screening1.xlsx")
```

Analysing the screening results

Counting inclusion and exclusion from `AIscreenR`:

``` r
# # Count the number of included and excluded studies from AIscreenR
# PNK_ES_screening1$answer_data%>% 
# count(decision_binary)
```

`AIscreenR` included 61 studies, and excluded 189 studies.

Performance metrics

``` r
# screen_analyzer(PNK_ES_screening1, human_decision = human_code, key_result = TRUE)
# print(screen_analyzer(PNK_ES_screening1, human_decision = human_code, key_result = FALSE), width = Inf)

# PNK_ES_screening1_results <- screen_analyzer(
#     PNK_ES_screening1,
#     human_decision = human_code,
#     key_result = FALSE
# )
# print(PNK_ES_screening1_results) # visualising

# saveRDS(PNK_ES_screening1_results, "validation/outputs/pnk/pnk_es/PNK_ES_screening1_results.rds") # saving the R object
```

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 96.4% | `AIscreenR` included 27 of the 28 studies that were included by the content experts. |
| Precision | 44.3% | Of the 61 studies included by `AIscreenR`, 27 were also included by the content experts. The other 34 (False Positives) would still require manual review. |
| Specificity | 84.7% | `AIscreenR` correctly discarded 188 of the 222 studies that the content experts excluded. |
| NPV | 99.5% | Of the 189 studies excluded by `AIscreenR`, 188 were truly irrelevant. Only 0.5% (the 1 False Negative) was a relevant study wrongly excluded. |
| F2 score | 78.0% | A recall-weighted summary of performance. The high value reflects the very high recall, together with a moderate precision. |

## Burden of disease and risk groups

**Note** Brita Winje and Jacob Berild are screening manually for this
category 🫂. Expected completion date is mid-December 2026.

# Attitudes toward vaccination & vaccine coverage 🤔

As reported in our [LEVAK protocol](https://osf.io/pmut5/overview), this
evidence pillar consist of two categories: a) Attitudes toward
vaccination b) Interventions to increase vaccine coverage/uptake. For
details on the selection criteria within the categories, please visit
our [LEVAK protocol](https://osf.io/pmut5/overview).

Search strategies are built up differently for primary studies than for
secondary research. For example, the possibility of limiting the
searches to specific contexts and prioritized interventions differs
between primary studies and evidence syntheses. Therefore, we conducted
specific validations for primary studies and for secondary research
separately to better understand the performance of `AIscreenR` in each
of these two categories.

``` mermaid
graph TD;
    A[Attitudes toward vaccination & uptake]-->B[Primary research];
    A-->C[Secondary research];
    B-->D[Descriptive studies];
    B-->E[Effect studies];
    C-->F[Systematic reviews, umbrella reviews, evidence maps];
```

### Primary research

#### Descriptive studies on attitudes toward vaccination & vaccine coverage

**Validation 1**

We randomly selected 250 references from the search results from the
databases. These were manually screened, independently and blinded, by
Jose Meneses-Echavez and Angela Susan Labberton. A consensus meeting
took place on December 2d, in which the two content experts discussed
their decisions and resolved any disagreements. The final decisions were
used as the reference standard for evaluating the performance of
`AIscreenR`.

This prompt was first drafted by Jose Meneses-Echavez and then refined
by Angela Susan Labberton (content expert with experience in the field).

``` r
# prompt_hold_desc <- "Role: You are an expert systematic review screener in vaccinology and epidemiology. Task: Classify whether a study meets all eligibility criteria for inclusion. •   Inclusion Criteria (ALL required): • Population: Any demographic group, age, health status, or setting, including healthy populations and control groups with underlying conditions. • Exposure: Quantitative estimates (%) of public attitudes toward vaccines/immunization (e.g., trust, hesitancy, reactance, willingness, beliefs), vaccination coverage/uptake, or information disorders (e.g., skepticism, fake news, disinformation). • Study design: Cross-sectional studies, including those comparing coverage/uptake across timepoints. • Psychometric validations: Include ONLY if the abstract reports quantitative estimates (%) of vaccination attitudes or coverage/uptake. • Mixed-methods studies: Include ONLY if they report quantitative estimates (%) of vaccination attitudes or coverage/uptake AND do NOT evaluate interventions affecting those outcomes. • Data sources: In addition to outcomes reported by the study participants, include studies reporting attitude or coverage/uptake estimates via physicians, other healthcare providers, or administrative records (e.g., hospitals, clinics). • Countries: Data collected in World Bank high-income countries (HICs) as of 2026 (e.g., Western Europe, Oman, Hong Kong, Saudi Arabia, Australia, New Zealand). Multicountry studies qualify ONLY if the abstract clearly shows at least half of the countries are HICs.
# • Exclusion Criteria (EXCLUDE if ANY apply): • Missing information: Insufficient title/abstract detail to verify eligibility; missing abstract (unless the title explicitly states an eligible design); or missing title. • Secondary analyses of previously published studies. • Intervention evaluations aimed at changing vaccination attitudes or increasing coverage/uptake. • Ineligible designs: Experimental studies; prospective or retrospective cohort studies; narrative, systematic, scoping, or mapping reviews; case reports; case series; editorials; conference proceedings; commentaries; replies to editors; and letters without original data. • Unspecified country of data collection.
# • Constraints & Rules: • Evaluate ONLY the provided title, abstract, and keywords; do not assume full-text details. • Output Include ONLY if every inclusion criterion is met and zero exclusion criteria apply; otherwise output Exclude. Avoid tagging the reference as uncertain, decide either include or exclude.
# • Required Output Format: • Decision: [Include / Exclude] • Primary Reason: [One-sentence core justification alongside a concise step-by-step check against the numbered/named criteria above]"

#prompt_hold_desc <- here("validation", "prompts", "holdninger", "hold_deskriptiv_prim", "prompt_hold_desc.txt")
```

**Screening command**

> [!IMPORTANT]
>
> OpenAI has discontinued GPT-5 mini. We are therefore testing [GPT-6
> Luna](https://developers.openai.com/api/docs/models/gpt-6-luna),
> following a recommendation from Mikkel Vembye \[Date: 03.12.2026\].

``` r
# hold_desk_valid1 <- tabscreen_gpt(
#   data = ref_holddesk,
#   prompt = prompt_hold_desc,
#   studyid = record_id,
#   title = title,
#   abstract = abstract,
#   model = "gpt-6-luna",
#   reps = 1,
#   decision_description = TRUE
# )
```

Saving the screening object

``` r
# hold_desk_valid1 <- saveRDS(hold_desk_valid1, "validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_valid1.rds")
# hold_desk_valid1 <- readRDS("validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_valid1.rds")
# write.xlsx(hold_desk_valid1,"validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_valid1.xlsx")
```

Analysis - performance metrics

``` r
# # Run the analyzer function to estimate the metrics
# hold_desk_analysis1<-screen_analyzer(hold_desk_valid1, human_decision = human_code, key_result = FALSE)
# View(hold_desk_analysis1)

# print(screen_analyzer(hold_desk_analysis1, human_decision = human_code, key_result = FALSE), width = Inf)


# # Saving the analysis of the screening results
# saveRDS(hold_desk_analysis1, "validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_analysis1.rds")
# writexl::write_xlsx(hold_desk_analysis1, "validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_analysis1.xlsx")
```

The analysis yields the following metrics:

| Performance metric | Value | Interpretation |
|----|----|----|
| False Negatives | 58 | `AIscreenR` wrongly excluded 58 references (23% of all screened references, or 47% of those included by content experts). |
| Recall (Sensitivity) | 53% | `AIscreenR` missed almost half of the references included by the content experts. |
| Precision | 87% | `AIscreenR` was right in 87% of the inclusions. |
| Specificity | 92% | `AIscreenR` correctly discarded 92% of the references that the human reviewers excluded. |
| NPV | 67% | 2 out of 3 references excluded by `AIscreenR` were truly irrelevant. |
| F2 score | 41% | `AIscreenR` is acting as a strict, under-inclusive screener—rarely including irrelevant studies, but missing nearly half of the relevant ones. Low recall needs to be investigated. |

#### False negative analysis

Using the `AIscreenR`’s
[`disagreements`](https://mikkelvembye.github.io/AIscreenR/articles/generating-disagreement-reports.html)
function, we prepared a report of the discrepancies for the content
expert (Angela) for review and subsequent prompt optimization.

``` r
# hold_desk_valid1 <- read_excel("validation/outputs/holdninger/hold_deskriptiv_prim/hold_desk_valid1.xlsx")

# report_holdesk1 <- report(
#   data = hold_desk_valid1,
#   studyid = answer_data.record_id,
#   title = answer_data.title,
#   abstract = answer_data.abstract,
#   gpt_answer = answer_data.detailed_description,
#   human_code = answer_data.human_code,
#   final_decision_gpt_num = answer_data.decision_binary,
#   file = "Disagreements_holddesk1",
#   format = "docx", #pdf and html are also accepted
#   document_title = "Study Report - Disagreement Explanations_holddesk1",
#   directory = "validation/outputs/holdninger/hold_deskriptiv_prim", # where the output will be saved
#   open = TRUE
# )
```

xxx \[edits: Dec 30, 2026 - Jose Meneses\].

#### Effect studies on attitudes toward vaccination & vaccine coverage

Date: 09.11.2026 - Ingvild run the searches only in MEDLINE without the
search terms of setting. This search yields 792 references. The
references were exported in RIS format and saved in the folder
“data/holdninger/hold_tiltak_prim” with the name “Test LEVAK tiltak uten
setting.txt”. Bo and Angela will check a random sample of between 50-100
references to see how many relevant references could have been missed by
this search.

Update: 10.12.2026: Bo and Brita will start screening of the randomly
selected 250 refs by mid Jan. 2027.

``` r
# testref <- read_ris_to_dataframe("C:/Users/JOFM/OneDrive - Folkehelseinstituttet/Vaksinasjon av voksne og risikogrupper - LEVAK/LEVAK/validation/data/holdninger/hold_tiltak_prim/Test LEVAK tiltak uten setting.txt")

# view(testref)
# nrow(testref)

# saveRDS(testref, "C:/Users/JOFM/OneDrive - Folkehelseinstituttet/Vaksinasjon av voksne og risikogrupper - LEVAK/LEVAK/validation/outputs/holdninger/hold_tiltak_prim/testref.rds")
# write_csv(testref, "outputs/holdninger/hold_tiltak_prim/testref.csv")
```

### Secondary research

### Evidence synthesis on both attitudes toward vaccination & interventions to increase vaccine coverage/uptake

This section of the validation evaluates the performance of `AIscreenR`
in identifying the prioritized types of evidence synthesis reporting on
both estimates of public attitudes toward vaccination and effect studies
evaluating interventions to increase vaccine coverage and impact public
attitudes toward vaccination. In other words, this validation captures
secondary research on cross-sectional studies describing estimates of
public attitudes toward vaccination and vaccine coverage, and then, in
the effects section, it covers the interventions that impact them.

# Study design classification 📊

Here you can find the validation results for each classification model,
against the content experts’ classification.

## Gemini-3.6-flash 🏆

| Metric               | Value      |
|:---------------------|:-----------|
| **Total Rows**       | 174        |
| **Correct**          | 151        |
| **Incorrect**        | 23         |
| **Overall Accuracy** | **86.78%** |

------------------------------------------------------------------------

### 🔍 Unique Categories Inspection

- **Researchers Categories \[10\]:** `case-control`, `cohort`,
  `cross-sectional`, `health economic studies`, `non-randomized`,
  `other`, `rct`, `systematic review`, `umbrella reviews`, `unknown`
- **Tested Model Categories \[10\]:** `case-control`, `cohort`,
  `cross-sectional`, `evidence map`, `health economic studies`,
  `non-randomized`, `other`, `rct`, `systematic review`,
  `umbrella reviews`

> ⚠️ Categories found in prediction but not in ground truth:
> `{'evidence map'}`\
> ℹ️ Researcher categories never predicted by the model: `{'unknown'}`

------------------------------------------------------------------------

### 📈 Detailed Classification Report

| Category                    | Precision | Recall | F1-Score | Support |
|:----------------------------|:---------:|:------:|:--------:|:-------:|
| **case-control**            |   0.91    |  1.00  |   0.95   |   20    |
| **cohort**                  |   0.85    |  0.90  |   0.88   |   39    |
| **cross-sectional**         |   0.50    |  1.00  |   0.67   |    1    |
| **evidence map**            |   0.00    |  0.00  |   0.00   |    0    |
| **health economic studies** |   0.80    |  1.00  |   0.89   |    8    |
| **non-randomized**          |   0.33    |  0.50  |   0.40   |    2    |
| **other**                   |   0.62    |  0.42  |   0.50   |   12    |
| **rct**                     |   0.85    |  0.96  |   0.90   |   24    |
| **systematic review**       |   0.96    |  0.98  |   0.97   |   56    |
| **umbrella reviews**        |   1.00    |  1.00  |   1.00   |    3    |
| **unknown**                 |   0.00    |  0.00  |   0.00   |    9    |
|                             |           |        |          |         |
| **Accuracy**                |           |        | **0.87** | **174** |
| **Macro Avg**               |   0.62    |  0.70  |   0.65   |   174   |
| **Weighted Avg**            |   0.83    |  0.87  |   0.84   |   174   |

------------------------------------------------------------------------

### 🔀 Confusion matrix

*(Rows = Actual True Category, Columns = Predicted Category)*

| Actual  Predicted | case-control | cohort | cross-sectional | evidence map | health econ. | non-randomized | other | rct | systematic rev. | umbrella rev. | unknown |
|:---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **case-control** | **20** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **cohort** | 1 | **35** | 0 | 0 | 2 | 1 | 0 | 0 | 0 | 0 | 0 |
| **cross-sectional** | 0 | 0 | **1** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **evidence map** | 0 | 0 | 0 | **0** | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| **health economic** | 0 | 0 | 0 | 0 | **8** | 0 | 0 | 0 | 0 | 0 | 0 |
| **non-randomized** | 0 | 1 | 0 | 0 | 0 | **1** | 0 | 0 | 0 | 0 | 0 |
| **other** | 1 | 3 | 1 | 1 | 0 | 1 | **5** | 0 | 0 | 0 | 0 |
| **rct** | 0 | 1 | 0 | 0 | 0 | 0 | 0 | **23** | 0 | 0 | 0 |
| **systematic rev.** | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0 | **55** | 0 | 0 |
| **umbrella rev.** | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | **3** | 0 |
| **unknown** | 0 | 1 | 0 | 0 | 0 | 0 | 2 | 4 | 2 | 0 | **0** |

**Concluding remarks**

`Gemini` (Gemini-3.6-flash) achieved an overall accuracy of 87% compared
with the the LEVAK teams’ manual classifications. 23 references (13%)
misclassified.

Performance was highest for systematic reviews (F1 = 0.97), case-control
studies (F1 = 0.95), randomized controlled trials (RCTs; F1 = 0.90), and
cohort studies (F1 = 0.88). Conversely, residual categories (“other,” F1
= 0.50; “unknown,” F1 = 0.00) and categories with very few records
(non-randomized studies, cross-sectional studies, and evidence maps)
were poorly or unreliably classified.

The primary limitation of this analysis is the small and imbalanced
sample size across study designs. Therefore, we will prepare a larger,
more balanced sample for the upcoming analyses for this step in LEVAK.

`Case-control` studies achieve perfect recall (1.00), no true
case-control studies were missed. This is a positive result given how
common this design is in vaccine research (e.g., test negative designs
for vaccine effectiveness). Perfect recall is also observed for
`health economic` studies and `umbrella reviews`.

`Systematic reviews` are the best-classified major category, with a
precision of 0.96 and a recall of 0.98. Of note, `systematic reviews`
are overrepresented in this dataset and typically state their design
explicitly in the title or abstract, making them relatively
straightforward for an LLM to identify.

`Cohort studies` are the second-largest class, with a recall of 0.90 and
a precision of 0.85. The roughly six false positives make cohort studies
the main “attractor” class in LEVAK, absorbing records from other
categories (likely cross-sectional, non-randomized, “other,” and
“unknown”). This is expected, as *“cohort”* often serves as a default
label for observational designs involving follow-up or retrospective
data. We are currently inspecting these six misclassifications.

`RCTs` achieve a recall of 0.96 and a precision of 0.85. This indicates
that `Gemini` will rarely miss a true `RCT` in LEVAK, though roughly
four `non-RCTs` were mislabeled as `RCTs`. It is known that LLMs tend to
over-assign the `RCT` label when abstracts use trial-like phrasing
(e.g., “participants were allocated”) without explicitly confirming
randomization.

The `Unknown` category is challenging. This category was never correctly
predicted and accounted for 9 of the 23 discrepancies (~40%).
Conceptually, this category differs from specific study designs. LEVAK
operates only at title and abstract level, so missing and incomplete
information is common. The LEVAK team used `Unknown` when missing or
ambiguous information prevented classification. Because LLMs tend to
commit to a best guess rather than abstain, these records were assigned
to specific designs instead.

Sparse categories: `Non-randomized studies` had a precision of 0.33 and
a recall of 0.50, though this is inconclusive given the small count
($n = 2$). Similarly, estimates for `cross-sectional` studies (F1 =
0.67, $n = 1$) and `evidence maps` ($n = 0$) cannot be reliably
interpreted. For `evidence maps`, which had no reference cases, zero
scores reflect either a small number of false positives or default zero
metrics for an empty class.
