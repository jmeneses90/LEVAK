# LEVAK validation framework
Jose F. Meneses-Echavez
2026-12-06

- [Background](#background)
- [Objective](#objective)
- [Uploading the libraries and
  packages](#uploading-the-libraries-and-packages)
- [API key](#api-key)
- [Influenza vaccines](#influenza-vaccines)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety)
    - [First evaluation](#first-evaluation)
  - [Importing the dataset](#importing-the-dataset)
  - [Prompt](#prompt)
  - [Running the screening](#running-the-screening)
  - [Analysis](#analysis)
    - [Performance metrics (validation
      1)](#performance-metrics-validation-1)
    - [Second evaluation](#second-evaluation)
  - [Running the screening process](#running-the-screening-process)
  - [Analysis](#analysis-1)
    - [Performance metrics: analyzing the screening
      results](#performance-metrics-analyzing-the-screening-results)
    - [Confusion matrix](#confusion-matrix)
    - [Key results, second validation](#key-results-second-validation)
    - [Third evaluation](#third-evaluation)
    - [Performance Metrics
      Interpretation](#performance-metrics-interpretation)
- [COVID-19 vaccines](#covid-19-vaccines)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety-1)
  - [Burden of disease and risk
    groups](#burden-of-disease-and-risk-groups)
- [Pneumococcal vaccines](#pneumococcal-vaccines)
  - [Vaccine effectiveness and
    safety](#vaccine-effectiveness-and-safety-2)
  - [Burden of disease and risk
    groups](#burden-of-disease-and-risk-groups-1)
- [Attitudes toward vaccination & vaccine
  coverage](#attitudes-toward-vaccination--vaccine-coverage)
  - [Evidence synthesis on both attitudes toward vaccination &
    interventions to increase vaccine
    coverage/uptake](#evidence-synthesis-on-both-attitudes-toward-vaccination--interventions-to-increase-vaccine-coverageuptake)
  - [Attitudes toward vaccination & vaccine coverage: primary studies on
    effect of
    interventions](#attitudes-toward-vaccination--vaccine-coverage-primary-studies-on-effect-of-interventions)
- [Study design classification](#study-design-classification)
- [📊 Model Validation Results](#bar_chart-model-validation-results)
  - [Gemini-3.6-flash](#gemini-36-flash)
    - [🏆 Overall Binary
      Performance](#trophy-overall-binary-performance)
    - [🔍 Unique Categories
      Inspection](#mag-unique-categories-inspection)
    - [📈 Detailed Classification
      Report](#chart_with_upwards_trend-detailed-classification-report)
    - [🔀 Confusion matrix](#twisted_rightwards_arrows-confusion-matrix)

> **Prepared by:** Jose F. Meneses-Echavez\
> **Collaborators:** Rafael Nozal, Brita Askeland, Birgitte Klüwer, Anna
> Hayman R, Ingvild Kirkehei, Kjersti Rydland\
> **Affiliation:** Department of Infectious Disease Control and
> Vaccines, Norwegian Institute of Public Health, Oslo, Norway\
> **Contact:** jose.meneses@fhi.no\
> **Date:** continuously updated

> [!IMPORTANT]
>
> This document is a work in progress and will be continuously updated
> as the validation framework is refined and improved. The content is
> subject to change, and readers are encouraged to check for the latest
> version for the most accurate and up-to-date information.
>
> For a step-by-step guide on how to use `AIscreenR` for screening
> references, please refer to the [AIscreenR
> documentation](https://mikkelvembye.github.io/AIscreenR/index.html)
> and check our [proof-of-concept
> evaluation](https://github.com/jmeneses90/LEVAK/tree/main/validation/HZV).

## Background

The study selection (screening) process in the living evidence map for
the Adult Immunisation in Norway
[LEVAK](https://github.com/jmeneses90/LEVAK) is supported by the
[AIscreenR](https://mikkelvembye.github.io/AIscreenR/index.html)
package.

This document describes step-by-step the validation of `AIscreenR` in
each study selection (screening) process implemented in LEVAK. The
reader will find a nuanced, stepwise workflow detailing how references
are uploaded, how the text file is processed, how the screening process
is run in `AIscreenR`, and how the results are analyzed and reported.

The first validation case ([Influenza vaccines](#influenza-vaccines))
will be used as the example to describe every single step in the
validation framework. Some lines of code will be omitted in the other
validations to enhance readability.

For further details or queries, please contact: Jose Meneses-Echavez at:
\[jose.meneses@fhi.no\].

## Objective

The main aim is to prospectively evaluate the performance of `AIscreenR`
in screening references at the title and abstract level in the different
categories and folders presented in the living evidence map for vaccine
research [LEVAK](https://github.com/jmeneses90/LEVAK), using the
screening decision of content experts as the gold-standard comparative
benchmark.

## Uploading the libraries and packages

Centralizing all packages, libraries and functions used for the
evaluation and reporting into a dedicated chunk.

``` r
# Load packages and libraries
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

# install the most recent pakcage update
# devtools::install_github("MikkelVembye/AIscreenR", quiet = TRUE)
```

## API key

`AIscreenR` uses an API key to connect to a Large Language Model (LLM),
in this case, the OpenAI API to connect to ChatGPT. After obtaining your
API key (which is private and confidential), you can save it using the
following code:

``` r
# get_api_key()
```

# Influenza vaccines

The validation methods are presented separately for the two main
categories in LEVAK: a) vaccine effectiveness and safety, and b) burden
of disease and risk groups.

## Vaccine effectiveness and safety

### First evaluation

The literature searches yielded a total of 5451 unique references:

- 2023 (1733 references)
- 2024 (1553 references)
- 2025 (1731 references)
- 2026 (434 references)

References from 2026 are used in this validation.

Further details on the LEVAK methodological framework are available at:
https://osf.io/pmut5/overview.

To develop a robust prompt, we first evaluated `AIscreenR`’s performance
by screening a random sample of 200 references, from the 434 references
identified in 2026.

During the second week of **April 2026**, two content experts (Birgitte
Klüwer and Anna Hayman Robertson) screened these references for
eligibility based on predefined selection criteria (available in the
LEVAK protocol).

## Importing the dataset

Importing the dataset and preparing it for screening. The dataset is in
RIS format. We will read the RIS file into a dataframe and then rename
some columns for better clarity.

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

# glimpse(inf_valid1_analysis)
# saveRDS(inf_valid1_analysis, "C:/Users/JOFM/Desktop/LEVAK/validation/outputs/influensa/inf_es/inf_valid1_analysis.rds")
# inf_valid1_analysis_excel <- write.xlsx(inf_valid1_analysis, "C:/Users/JOFM/Desktop/LEVAK/validation/outputs/influensa/inf_valid1_analysis_excel.xlsx")
```

**Reporting the screening results**

The `screen_analyzer` function outputs a dataframe (one row with 25
columns, unreadable as a table). We need to pivot the dataframe to long
format (one row per measure), group the measures into sections, and
format the numbers.

**Step 1**. Create a lookup table that shows the section and display
name (how each metric is called in the report). Note that `var` is the
object name from `screen_analyzer`.

``` r
lookup <- tribble(
  ~section,                  ~var,                 ~name,
  "Setup",                   "model",              "Model",
  "Setup",                   "reps",               "Number of repetitions",
  "References",              "n_refs",             "Number of references",
  "References",              "n_screened",         "Number screened",
  "References",              "n_missing",          "Number missing",
  "Confusion matrix",        "human_in_gpt_in",    "Human includes, GPT includes (TP)",
  "Confusion matrix",        "human_ex_gpt_in",    "Human excludes, GPT includes (FP)",
  "Confusion matrix",        "human_in_gpt_ex",    "Human includes, GPT excludes (FN)",
  "Confusion matrix",        "human_ex_gpt_ex",    "Human excludes, GPT excludes (TN)",
  "Performance measures",    "accuracy",           "Accuracy",
  "Performance measures",    "p_agreement",        "Proportion agreement",
  "Performance measures",    "recall",             "Recall (sensitivity)",
  "Performance measures",    "specificity",        "Specificity",
  "Performance measures",    "precision",          "Precision",
  "Performance measures",    "npv",                "NPV",
  "Performance measures",    "bacc",               "Balanced accuracy",
  "Performance measures",    "F2",                 "F2",
  "Performance measures",    "mcc",                "Matthews Correlation Coefficient",
)
```

**Step 2**: Pivot the results to long format. Everything is converted to
text first, because the column must hold both numbers and text (GPT
model).

``` r
long <- inf_valid1_analysis |>
  mutate(across(everything(), as.character)) |>
  pivot_longer(everything(), names_to = "var", values_to = "value")
```

**Step 3** Join and format the numbers. Integers are shown without
decimals, and measures between 0 and 1 are shown with three decimals.

``` r
integers <- c("promptid", "reps", "n_refs", "n_screened", "n_missing",
              "human_in_gpt_in", "human_ex_gpt_in",
              "human_in_gpt_ex", "human_ex_gpt_ex")
text_vars <- c("model")

table_data <- lookup |>
  left_join(long, by = "var") |>
  mutate(
    value = case_when(
      var %in% text_vars ~ value,
      var %in% integers  ~ as.character(as.integer(as.numeric(value))),
      var == "top_p"     ~ as.character(as.numeric(value)),
      TRUE               ~ sprintf("%.3f", as.numeric(value))
    )
  )
```

**Step 4** Build the table with `knitr::kable()`

<div id="tbl-valid">

Table 1: **Performance metrics of the AIscreenR: Influenza
vaccines/effects & safety - validation 1**

<div class="cell-output-display">

| Section              | Measure                           |      Value |
|:---------------------|:----------------------------------|-----------:|
| Setup                | Model                             | gpt-5-mini |
|                      | Number of repetitions             |          1 |
| References           | Number of references              |        200 |
|                      | Number screened                   |        200 |
|                      | Number missing                    |          0 |
| Confusion matrix     | Human includes, GPT includes (TP) |         38 |
|                      | Human excludes, GPT includes (FP) |         43 |
|                      | Human includes, GPT excludes (FN) |          0 |
|                      | Human excludes, GPT excludes (TN) |        119 |
| Performance measures | Accuracy                          |      0.215 |
|                      | Proportion agreement              |      0.785 |
|                      | Recall (sensitivity)              |      1.000 |
|                      | Specificity                       |      0.735 |
|                      | Precision                         |      0.469 |
|                      | NPV                               |      1.000 |
|                      | Balanced accuracy                 |      0.867 |
|                      | F2                                |      0.399 |
|                      | Matthews Correlation Coefficient  |      0.794 |

</div>

</div>

*Note: FN = false negative, FP = false positive, NPV = negative
predictive value, TN = true negative, TP = true positive*

**Previous text**:

- `AIscreenR` included 81 studies and excluded 119 studies.

- `AIscreenR` had zero false negatives, which means that it excluded no
  relevant study. The **recall (sensitivity)** is **1**, which means
  that it correctly identified all of the studies that were included by
  human coders.

- `AIscreenR` included 43 studies (21%) that human coders had excluded
  (**false positives**).

- The **specificity** of `AIscreenR` is **73%**, which means that it
  correctly excluded 73% of the studies that were excluded by human
  coders. `AIscreenR` included 43 studies that human coders had
  excluded.

- The NPV of 1 suggested that `AIscreenR` correctly excluded all the
  irrelevant studies (those excluded by human coders).

- The overall agreement between human coders and `AIscreenR` was 78%,
  indicating a disagreement of 21%.

- The **precision**, the ability to include only references that should
  be included, was 47%.

#### False positives analysis

The LEVAK team is interested in understanding the reasons behind the
false positives. These are the studies that were included by `AIscreenR`
but excluded by human coders.

We will analyze the false positives to identify any common
characteristics or patterns that may have led to their inclusion by
`AIscreenR`. This analysis will help us understand the limitations of
`AIscreenR` and provide insights for improving its performance in future
screenings.

The LEVAK team used the insights from this false negative analysis to
refine the prompt and put it to the test in a second round of screening.

### Second evaluation

The content experts (human_coders) independently read the remaining 234
references from 2026. We used the same methodological approach as
described for the first evaluation above.

We first selec the remaining 234 references from 2026:

``` r
# references_inf_valid_2 <- read_ris_to_dataframe("data/Influensa_2d_2026_234_validering.txt")
```

Renaming U4 to ‘human_code’:

``` r
# references_inf_valid_2 <- references_inf_valid_2 %>% 
#   rename(human_code = U4)

#   # Rename record_id to "ID"
# references_inf_valid_2 <- references_inf_valid_2 %>%
#   rename(ID = record_id)
# colnames(references_inf_valid_2) # check the column names to ensure they are correctly renamed.
```

## Running the screening process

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

## Analysis

### Performance metrics: analyzing the screening results

``` r
#  Analysis - screen_analyzer 
# influensa_valid2_analysis <- screen_analyzer(influensa_valid2_screening, human_decision = human_code, key_result = FALSE ) 
# glimpse(influensa_valid2_analysis)
# saveRDS(influensa_valid2_analysis, "outputs/influensa_valid2_analysis.rds") 
# influensa_valid2_analysis_excel <- write.xlsx(influensa_valid2_analysis, "outputs/influensa_valid2_analysis_excel.xlsx")
```

``` r
## creating the screening results file in Excel 
# influensa_valid2_screening_results_excel <- read_excel("outputs/influensa_valid2_results_excel.xlsx")
# colnames(influensa_valid2_screening_results_excel)


# ## puling out the false positives (FP) from the screening results 
# FP_infvalid2 <- influensa_valid2_screening_results_excel%>% 
#   filter(answer_data.human_code == 0,
#   answer_data.decision_binary == 1)

# view(FP_infvalid2) # checking the file
# write.xlsx(FP_infvalid2,"outputs/FP_infvalid2.xlsx") # saving the file {r}
```

REVISAR LOS 4 human_in_gpt_ex

REVISAR LOS ROW DATA PORQUE NO APARECEN EXCLUIDOS POR AMBOS

**ANALYSIS PREVIO**

``` r
# # Step 1. Count the number of included and excluded studies based on the AI screening results
# influensa_valid_2_screening$answer_data%>%  
#   count(decision_binary)

# # Step 2. Analysis - screen_analyzer
# influensa_valid2_analysis <- screen_analyzer(influensa_valid_2_screening, human_decision = human_code) 
# view(influensa_valid2_analysis)
# # saving the analysis results
# saveRDS(influensa_valid2_analysis, "influensa_valid1_analysis.rds")
```

`AIscreenR` included 77 studies and excluded 157 studies based on the
screening process.

### Confusion matrix

### Key results, second validation

- `AIscreenR` had four false negatives. Besides, its **recall
  (sensitivity) is 88%**, which means that it correctly identified
  almost all of the studies that were included by human reviewers (nine
  out of ten references).

- The **specificity of** `AIscreenR` is **76%**, which means that it
  correctly excluded 76% of the studies that were excluded by human
  reviewers.

### Third evaluation

Immunogenicity is added into the prompt. We test the results comparing
against the previous two evaluations above.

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

``` r
# influensa_valid_3_screening <-  tabscreen_gpt(
#   data = references_inf_valid_1,
#   prompt = prompt_influensa_valid_2, 
#   studyid = ID,
#   title = title,
#   abstract = abstract,
#   model = "gpt-5-mini",
#   reps = 1,
#   decision_description = TRUE
# )

# influensa_valid_3_screening <- readRDS("influensa_valid_3_screening.rds")
# saveRDS(influensa_valid_3_screening, "influensa_valid_3_screening.rds")

# # convert the rds file to Excel for result analysis
# write.xlsx(influensa_valid_3_screening,"influensa_valid_3_screening.xlsx")
```

``` r
# influensa_valid_3_screening_results <- readRDS("C:/Users/JOFM/OneDrive - Folkehelseinstituttet/Vaksinasjon av voksne og risikogrupper - LEVAK/Influensa_LEVAK/Influensa_AIScreenR_validering/influensa_valid_3_screening.rds")
```

``` r
# screen_analyzer(influensa_valid_3_screening_results, human_decision = human_code, key_result = FALSE)
```

recall 0.95 and specificity 0.80

``` r
# print(screen_analyzer(influensa_valid_3_screening_results, human_decision = human_code, key_result = FALSE), width = Inf)
```

``` r
# glimpse(screen_analyzer(influensa_valid_3_screening_results, human_decision = human_code, key_result = FALSE))
```

\[insert table - Jose\]

``` r
# creating the object
# influenza_valid3_results <- screen_analyzer(
#     influensa_valid_3_screening_results, 
#     human_decision = human_code, 
#     key_result = FALSE
# )
```

Text

``` r
# false_negatives_valid3 <- influenza_valid3_results %>%
#    filter(human_in_gpt_ex)
```

Text

``` r
# Creating the object (table)
# influenza_valid3_resultstable <- influenza_valid3_results %>%
#    select(n_screened, n_missing, human_in_gpt_ex, human_ex_gpt_in, human_ex_gpt_ex, human_in_gpt_in, accuracy, p_agreement, precision, recall, npv, specificity, bacc, F2, mcc, irr) %>%
#   pivot_longer(
#     cols = everything(), 
#     names_to = "Metric",      
#     values_to = "Value"        
#   )

# Inserting the table in the report
# influenza_valid3_resultstable %>%
#   gt() %>%
#   tab_header(
#       title = "Influenza validation 3 - screening performance metrics",
#       subtitle = "Evaluation of AIscreenR against content experts"
#   ) %>%
#   fmt_number(
#       columns = Value,
#       decimals = 2 # adjusting two decimals
#   )
```

### Performance Metrics Interpretation

- **Classification Breakdown**:

  - **True Positives (`human_in_gpt_in = 36`)**: Both the content
    experts and AIscreenR agreed on the inclusion of 36 articles.

  - **True Negatives (`human_ex_gpt_ex = 129`)**: Both agreed on the
    exclusion of 129 articles.

  - **False Negatives (`human_in_gpt_ex = 2`)**: Only 2 relevant
    articles included by the content experts were missed by AIscreenR.

  - **False Positives (`human_ex_gpt_in = 33`)**: AIscreenR included 33
    articles that were originally excluded by the content experts.

- **Sensitivity / Recall (`0.95`)**: AIscreenR included 95% of all
  articles included by the content experts.

- **Specificity (`0.80`)**: AIscreenR correctly ruled out 80% of
  irrelevant references, which suggests a robust filtering barrier
  against unwanted records.

- **Precision (`0.52`)**: Indicates that roughly half of the articles
  selected by AIscreenR were deemed relevant by the content experts,
  reflecting a tendency to cast a wider net to ensure high sensitivity.

- **Negative Predictive Value (`0.98`)**: Reflects high reliability when
  AIscreenR decides to exclude an article, as 98% of references excluded
  by AIscreenR aligned with the content experts’ decisions.

- **Overall Agreement (`p_agreement = 0.82`)**: Highlights a strong
  overall consensus of 82% between AIscreenR and the content experts.

- \*\*\*\*\*\*\*\*\*\*\*

- Los dos falsos negativos son 1) una scoping review
  [https://dx.doi.org/10.1016/j.vaccine.2026.128341](#0)

y 2) un Research Letter que no tenía abstract
(<https://dx.doi.org/10.1001/jama.2026.2173>)

# COVID-19 vaccines

## Vaccine effectiveness and safety

Insert text

## Burden of disease and risk groups

Insert text

# Pneumococcal vaccines

## Vaccine effectiveness and safety

Importing the references

``` r
# uploading the text file
# ref_PNK_ES_valid_1 <- read_ris_to_dataframe("validation/data/pnk/pnk_es/PNK_ef_valid.txt")
# colnames(ref_PNK_ES_valid_1)
```

Rename U4 to “human_code”

``` r
# ref_PNK_ES_valid_1 <- ref_PNK_ES_valid_1 %>%
#   rename(human_code = U4)

# # checking that column "human_code" exists
# colnames(ref_PNK_ES_valid_1)

# # saving the references
# write_xlsx(ref_PNK__ES_valid_1, "validation/outputs/pnk/pnk_es/ref_PNK_ES_valid_1.xlsx")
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

Prompt \_ PNK ES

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

Counting inclusion and exclusion from AIscreenR

``` r
# # Count the number of included and excluded studies from AIscreenR
# PNK_ES_screening1$answer_data%>% 
# count(decision_binary)
```

`AIscreenR` included 61 studies, and excluded 189 studies.

Detailed analysis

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

Screen_analyzer yields the following results: n references: 250 screened
Model: gpt-5-mini Recall: 96% Specificity: 85% Precision: 44% Negative
predictive value: 99% F2: 0.38 false negatives: 1 - called as
“human_in_gpt_ex” false positives: 34 - called as “human_ex_gpt_in” true
positives: 27 - called as “human_in_gpt_in” true negatives: 188 - called
as “human_ex_gpt_ex”

## Burden of disease and risk groups

Insert text

# Attitudes toward vaccination & vaccine coverage

As reported in our [LEVAK protocol](https://osf.io/pmut5/overview), this
evidence pillar consist of two categories: a) Attitudes toward
vaccination b) Interventions to increase vaccine coverage/uptake

For details on the evidence mapped out within the categories, please
visit our [LEVAK protocol](https://osf.io/pmut5/overview).

Search stratgies are built up differenlty for primary studies than for
secondary research. The search terms specific to the interventions
prioritzed in LEVAK.

### Evidence synthesis on both attitudes toward vaccination & interventions to increase vaccine coverage/uptake

This section of the validation evaluates the performance of `AIscreenR`
in identifying the prioritized types of evidence synthesis reporting on
both estimates of public attitudes toward vaccination and effect studies
evaluating interventions to increase vaccine coverage and impact public
attitudes toward vaccination. In other words, this validation captures
secondary research on cross-sectional studies describing estimates of
public attitudes toward vaccination and vaccine coverage, and then, in
the effects section, it covers the interventions that impact them.

### Attitudes toward vaccination & vaccine coverage: primary studies on effect of interventions

Date: 09.11.2026 - Ingvild run the searches only in MEDLINE without the
search terms of setting. This search yields 792 references. The
references were exported in RIS format and saved in the folder
“data/holdninger/hold_tiltak_prim” with the name “Test LEVAK tiltak uten
setting.txt”. Bo and Angela will check a random sample of between 50-100
references to see how many relevant references could have been missed by
this search.

``` r
# library(AIscreenR)
# testref <- read_ris_to_dataframe("C:/Users/JOFM/OneDrive - Folkehelseinstituttet/Vaksinasjon av voksne og risikogrupper - LEVAK/LEVAK/validation/data/holdninger/hold_tiltak_prim/Test LEVAK tiltak uten setting.txt")

# view(testref)
# nrow(testref)

# saveRDS(testref, "C:/Users/JOFM/OneDrive - Folkehelseinstituttet/Vaksinasjon av voksne og risikogrupper - LEVAK/LEVAK/validation/outputs/holdninger/hold_tiltak_prim/testref.rds")
# write_csv(testref, "outputs/holdninger/hold_tiltak_prim/testref.csv")
```

# Study design classification

# 📊 Model Validation Results

Here you can find the validation results for each classification model,
against the human researchers’ classification.

## Gemini-3.6-flash

### 🏆 Overall Binary Performance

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
