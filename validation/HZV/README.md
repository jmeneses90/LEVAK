# AIscreenR as a second screener in LEVAK: proof of concept using a health technology assessment of herpes zoster vaccination


- [Summary](#summary)
- [Background](#background)
  - [AIscreenR 🤖](#aiscreenr-robot)
- [Objective](#objective)
- [Methods](#methods)
  - [Data requirements and quality](#data-requirements-and-quality)
  - [HZV use case](#hzv-use-case)
  - [AIscreenR workflow 🤖](#aiscreenr-workflow-robot)
- [HZV screening 1 ☑️](#hzv-screening-1-ballot_box_with_check)
- [Results (HZV screening 1)](#results-hzv-screening-1)
  - [Analyzing the results](#analyzing-the-results)
- [Conclusions (HZV screening 1)](#conclusions-hzv-screening-1)
  - [False Negative Analysis (GPT-4o-mini)
    🧐](#false-negative-analysis-gpt-4o-mini-monocle_face)
  - [Prompt optimization](#prompt-optimization)
  - [False Negative analysis using GPT-5-mini
    🧐](#false-negative-analysis-using-gpt-5-mini-monocle_face)
- [HZV screening 2 using GPT-4o-mini
  ☑️](#hzv-screening-2-using-gpt-4o-mini-ballot_box_with_check)
  - [HZV screening using GPT-5-mini
    ☑️](#hzv-screening-using-gpt-5-mini-ballot_box_with_check)
- [Conclusions](#conclusions)
- [Stability assessment of AIscreenR
  ♾️](#stability-assessment-of-aiscreenr-infinity)
  - [Stability assessment 1](#stability-assessment-1)
- [References](#references)

> **Prepared by:** Jose F. Meneses-Echavez\
> **Collaborators:** Rafael Nozal, Brita Askeland, Birgitte Klüwer, Anna
> Hayman R, Ingvild Kirkehei, Kjersti Rydland\
> **Affiliation:** Department of Infectious Disease Control and
> Vaccines, Norwegian Institute of Public Health, Oslo, Norway\
> **Contact:** jose.meneses@fhi.no\
> **Date:** 07.05.2026 \[continuously updated\]

# Summary

This proof of concept evaluates the performance of an AI-assisted
workflow for literature selection within the living evidence map for the
Adult Vaccination Program in Norway, referred to as **LEVAK** (in
Norwegian, *Levende Evidenskart for Vaksiner*). LEVAK is intended to be
an interactive living evidence hub covering the three vaccines included
in the national program: `COVID-19`, `influenza`, and `pneumococcal`
vaccines alongside research on `public attitudes toward vaccination`
(including `information disorders`) and interventions to
`increase uptake/coverage`.

We evaluated the performance `AIscreenR` for title and abstract
screening, using a health technology assessment (HTA) of herpes zoster
vaccination (HZV) as a benchmark ([Heen et al. 2026](#ref-HZV_FHI2026)).

Researchers at the Norwegian Institute of Public Health conducted the
original manual screening of 11,445 titles and abstracts. Their
screening decisions serve as the reference standard.

We prepared the reference library and developed prompts based on the
selection criteria used in the HTA. We present a confusion matrix and
report performance metrics, including recall and specificity.

The screening results presented in this report are the product of an
iterative process. An initial screening `HZV Screening 1` was conducted
using a first draft of the prompt with GPT-4o-mini. After inspecting the
false negatives, an optimized prompt was deployed in both GPT-4o-mini
and GPT-5-mini to compare their performance. Based on the results of
this iteration, we then conducted `HZV Screening 2` using both models.

The best screening performance was obtained using GPT-5-mini with the
optimized prompt, as follows:

**Key findings**

`AIscreenR` correctly identified 87% of the references included by the
HZV team ⭐ This performance exceeds the 75% threshold recommended in
the literature for implementation within evidence synthesis workflows
([Vembye et al., 2025](#references)).

`AIscreenR` reduced the screening workload by nearly 82% ⭐ It safely
identified and removed 9,337 references that had also been excluded by
the HZV team.

The LLMs tend to be over-inclusive, which allows us to safely
double-check the data. `AIscreenR` included 1,972 references (17%) that
were excluded by the HZV team. Therefore, the HZV team would have only
needed to screen 2,079 out of the 11,445 total references to identify
the 123 included studies ⌛

**Conclusion**

`AIscreenR` performed above recommended standards and did not miss any
relevant references that were included by our colleagues. These findings
translated into significant workload savings. The tool is promising for
effectively and safely prioritizing references during literature
selection workflows. Optimizing the prompts by discussing the false
negatives together with the team is crucial. Further more generalizable
validation studies will help us better understand the potential of
`AIscreenR` in prioritizing vaccine research.

> [!IMPORTANT]
>
> We are currently analyzing the stability of this screening workflow in
> the entire dataset \[Date: Dec 06, 2026\]. The results will be posted
> over the next days 📊

# Background

## AIscreenR 🤖

`AIscreenR` ([Vembye et al., 2025](#references)) is an R package
designed to streamline the title and abstract screening phase of
evidence synthesis by deploying Large Language Models (LLMs) through the
[OpenAI API](https://openai.com/nb-NO/api/). `AIscreenR` provides a
communication interface between researchers and large language models
(LLMs). Researchers instruct the LLM to assess the eligibility of a
study by using a prompt that mirrors the selection criteria. It is most
commonly used to reduce the immense manual workload of evidence
synthesis, particularly by serving as an efficient “second reviewer”
that can accurately identify and remove irrelevant studies ([Vembye et
al., 2025](#references)).

`AIscreenR`’s performance was validated in 2025, using as a benchmark
the screening decisions from 22 high-quality systematic reviews with
different levels of complexity ([Vembye et al., 2025](#references)).
`AIscreenR` showed that the LLM performed on par with, and in some cases
even better than, human reviewers in title and abstract screening. The
tool demonstrated high accuracy and reliability, especially when a
“human-in-the-loop” strategy was employed ([Vembye et al.,
2025](#references)).

# Objective

We aim to evaluate the performance of `AIscreenR` in screening
references at the title and abstract level, using a health technology
assessment on herpes zoster vaccination as the gold-standard comparative
benchmark.

# Methods

Our underlying intention with this proof-of-concept evaluation was to
better understand how `AIscreenR` could be deployed to select relevant
studies in vaccine research. We aim to deploy `AIscreenR` as the
screener for relevant vaccine research to be mapped into a living
evidence map (**LEVAK**). The methodological framework adheres to recent
guidance presented by Cochrane ([Gartlehner et al.
2026](#ref-Gartlehner2026)).

**Searches and data**: As detailed in the full HZV report ([Heen et al.,
2026](#references)), an experienced librarian searched in electronic
databases by an experienced librarian. Pairs of researchers manually and
independently screened the studies and resolved disagreements on
inclusion via consensus. The final list of included and excluded studies
was provided by the HZV project leader (Eli Heen) in a RIS file.

------------------------------------------------------------------------

### Performance metrics

Our approach to evaluate the performance of `AIscreenR` compared to the
final screening decisions from the HZV report ([Heen et al.,
2026](#references)) consists of the following two overarching steps:

#### Confusion matrix

In **step 1** we prepare a `confusion matrix`, which according to Ghosh
([2022](#ref-ghosh2022a)) helps us in:

- Error Analysis: Identifying misclassification patterns.

- Bias Detection: Understanding the balance between False Negatives (FN)
  and False Positives (FP).

- LLM Selection: Comparing different models based on their screening
  performance.

- Fine-tuning: Evaluating how the LLMs respond to different prompting
  approaches.

The `confusion matrix` visualizes the following performance metrics:

| Performance metrics | Interpretation |
|----|----|
| **True Positives (TP)** | The number of references correctly included by `AIscreenR` (i.e., references also included by the HZV team). |
| **True Negatives (TN)** | The number of references correctly excluded by `AIscreenR` (i.e., references also excluded by the HZV team). |
| **False Positives (FP)** | The number of references incorrectly included by `AIscreenR` (Type I errors). |
| **False Negatives (FN)** | The number of references incorrectly excluded by `AIscreenR` (Type II errors). |

> [!NOTE]
>
> **TN** are important for reducing workload, as they represent the
> number of references that a review team can avoid screening by using
> `AIscreenR`. In contrast, **FN** represent the relevant references
> that would have been missed without human verification 🤞

In **step 2**, we follow guidance from ([Vembye et al.
2025](#ref-vembye2025)) and ([Syriani et al.
2024](#ref-SYRIANI2024101287)) to report the following performance
metrics:

#### Inclusion metrics

These standard metrics help us understand `AIscreenR` ’s performance in
including relevant references.

- **Recall** (*Sensitivity* or *true positive rate*): The proportion of
  truly relevant studies correctly included by `AIscreenR`. Recall is
  the most critical metric. It tells us if any articles to be included
  have been missed.

$$Rec = \frac{TP}{TP + FN}$$

- **Precision**: The ability of `AIscreenR` to include only studies that
  should be included (i.e., f the included articles should have indeed
  been included).

$$Prec = \frac{TP}{TP + FP}$$

#### Exclusion metrics

Reducing unnecessary effort in reading studies that do not align with
LEVAK is fundamental. We want to understand `AIscreenR` ’s performance
in excluding irrelevant studies.

- **Specificity** (or *true negative rate*): The proportion of truly
  irrelevant studies correctly excluded by `AIscreenR`. High specificity
  help researchers stay focused on relevant studies. If specificity is
  low, researchers will have to manually screen too many irrelevant
  papers (False Positives).

$$Spec = \frac{TN}{TN + FP}$$

- **Negative predictive value (NPV).** NPV is the proportion of studies
  excluded by the classifier that were truly irrelevant. It measures how
  reliably the tool excludes only the articles that should be excluded,
  and is the counterpart of precision for the negative class. A low NPV
  means that relevant studies are being lost among the excluded records.

$$ NPV = \frac{TN}{TN + FN} $$

> [!IMPORTANT]
>
> Successful performance of `AIscreenR` in LEVAK should include as many
> relevant studies as possible (high recall), while keeping users
> focused with as few irrelevant studies as possible (high NPV) 👑

**F2 score.** The F1 score weights *precision* and *recall* equally. In
contrast, we are more interested in `AIscreenR` not excluding studies
that should have been included even if some irrelevant studies are
included (recall must be as high as possible). F2 score is therefore
chosen as it takes into account this asymmetry by giving recall greater
weight than precision. It ranges from 0 to 1, with higher values
indicating better performance.

$$ F_2 = 5 \cdot \frac{Prec \cdot Rec}{4 \cdot Prec + Rec} $$

> [!NOTE]
>
> Additional performance metrics can be obtained from `AIscreenR` 📉

The following sections of the document outline the data cleaning and
preparation, as well as the `AIscreenR` pipeline used to execute the
screening.

## Data requirements and quality

For the `AIscreenR` screening functions to operate successfully, the
dataset must contain at least three specific variables: a unique
identifier for each record (e.g., `studyid`), the article `title`, and
the `abstract`. A variable `human_code` containing previous human
screening decisions (0 for excluded, 1 for included) is needed to
validate the `AIscreenR`’s performance.

Before the screening phase, users must ensure data quality by filtering
out records with missing abstracts and resolving any character encoding
issues that could interfere with the API’s token processing in
`AIscreenR`.

The search results are saved in an EndNote library, and exported as a
RIS file before being brought into R. The `synthesisr::read_refs()`
function can parse the RIS file, maintaining the metadata structure
(titles and abstracts) required for the screening process. This function
belongs to the [`synthesisr`](https://github.com/mjwestgate/synthesisr)
package, which enables importing, exporting, and manipulating
bibliographic data in R.

## HZV use case

On 30 January 2026, the research librarian (Marita Heintz) provided the
literature search results in a RIS file (.ris) format. The results of
the title and abstract screening for the original Herpes Zoster vaccine
HTA were not available. Instead, Eli Heeen and Lene Juvet provided Jose
Meneses with the final list of included studies and those excluded at
the full-text stage.

To reconstruct the dataset for validation, Jose Meneses manually coded
these references in EndNote to establish the following classifications:

- **Title and abstract screening (TA)**

  - Included references (`Included_TA`)

  - Excluded references (`Excluded_TA`)

- **Full-text screening (FT)**

  - Included references (`Included_FT`)

  - Excluded references (`Excluded_FT`)

After manually coding the `Included_TA` references in EndNote, we
reconstructed the `Excluded_TA` set by subtracting the `Included_TA`
references from the complete library of references.

To replicate this in EndNote, follow these steps:

1.  Navigate to **Groups** \> **Create From Groups**.

2.  Name the new group (e.g., `Excluded_TA`).

3.  Under “Include References in,” select the **All References** group.

4.  Set the operator to **NOT** and select the `Included_TA` group in
    the dropdown.

5.  Click **Create**.

### Human_code variable 🎗️

The `human_code` variable allows us to validate `AIscreenR` ’s
performance, as it contains the screening decisions made by the HZV team
(i.e., the human reviewers).

We manually created a new field in EndNote to assign human assessments
to each reference. This `human_code` variable must be 0 for
`Excluded_TA` and 1 for `Included_TA`. To add this variable to each
reference in our RIS file, we must first create the custom field in
EndNote using the following steps:

**Step 1: Create the field in your references**

To make a tag “global,” you must first ensure the field exists within
your database records.

1.  Go to **Edit \> Preferences** (Windows) **\>** Select **Reference
    Types** from the menu **\> Modify Reference Types**.

2.  Find one of the empty columns (such as `Custom 1`) and type the name
    you want (e.g., *human_code*).

3.  Click **OK**. All your references will now have this new field
    available.

**Step 2: Bulk fill the field**

If you want this field (tag) to appear across all existing references
without typing them one by one:

1.  Select all your references (**Ctrl+A**).

2.  Go to the **Library** menu \> **Change/Move/Copy Fields**.

3.  In the **Change Fields** tab, select the field you just named (e.g.,
    *Custom 1*).

4.  Choose the option **Replace whole field with:** and type the text
    you want to appear (e.g, 1 for `Included_TA`).

5.  Press **OK**.

6.  Repeat these steps for the `Excluded_TA`.

**Step 3: Configure the RIS export format**

EndNote does not export custom fields by default. You must instruct it
to associate your new field with a RIS tag (such as `U1`).

1.  Go to **Edit \> Output Styles \> Edit “RefMan (RIS) Export”**.

2.  In the menu on the left, click on **Templates**.

3.  Locate the reference type you use most (e.g., *Journal Article*).

4.  You will see a list of tags like `AU  - Author`. Go to the end of
    the list and manually add:

    - Type `U1  -` and then click the **Insert Field** button to select
      your custom field (e.g., *Custom 1*).

5.  **Save your changes:** Go to **File \> Save As** and give it a name
    like `Custom RIS Export`.

**Step 4: Exporting the edited RIS file**

Ensure that when you clicked **File \> Export** in EndNote, you actually
select the new “`Custom RIS Export`” style, rather than the default
“RefMan (RIS) Export, to ensure the `U1` field is included in the final
file.

> [!NOTE]
>
> You do not need to conduct the previous steps if your reference
> database already includes the `human_code` variable 🙂

### Adjustment to references (optional)

We restricted the database to the variables required by `AIscreenR`: ID,
title, abstract, and `human_code`. The `human_code` variable is needed
only when human screening results are available.

## AIscreenR workflow 🤖

The following is a step-by-step description of the workflow:

### Package and data upload

We centralize all packages and functions used for the evaluation and
reporting into a dedicated code chunk.

``` r
# Load packages and libraries
library(AIscreenR)
library(writexl)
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
library(openxlsx)
library(languageserver)
library(knitr)
library(rsconnect)
library(here)

# devtools::install_github("MikkelVembye/AIscreenR") # most recent pakcage updates
```

### API Key 🔑

`AIscreenR` uses an API key to connect to a Large Language Model (LLM),
in this case, the OpenAI API to connect to ChatGPT. After obtaining your
API key (which is private and confidential), you can save it using the
following code:

``` r
# usethis::edit_r_environ() # Run this code to open your .Renviron file and  write CHATGPT_KEY=your_key. Thereafter, close and save the .Renviron file and restart RStudio (ctrl + shift + F10). From now on, the AIscreenR functions will automatically use get_api_key() to retrieve your API key from your R environment. 

# get_api_key() # To check the API Key was saved successfully.
```

### Importing the dataset

To import references for `AIscreenR`, we use the `synthesisr` or
`revtools` packages to convert standard bibliographic files (e.g., .ris,
.bib, or .txt) into an R-compatible data frame. The process begins by
reading the raw file into R, which generates a table where each row
represents a unique study ([Vembye et al. 2025](#ref-vembye2025)).

First, we import the references that will be screened by `AIscreenR`.

``` r
HZV_references<-read_excel(here("validation", "HZV", "data", "HZV_References.xlsx"))
# This is the main file from the search results and coded with the screening decision from the  human reviewers (content experts).

# In case you want to restrict the dataframe only to the variables required by AIscreenR: 
HZV_references <- HZV_references %>% 
  select(ID, human_code, title, abstract, studyid)

# saving the file in the data folder
saveRDS(
  HZV_references,
  here("validation", "HZV", "data", "HZV_references.rds")
)
```

### Missing titles check

Use the following code to ensure no references are missing a title.

``` r
sum(is.na(HZV_references$title)) # 0 - All the references have a title (No titles missing).
```

### Missing abstract check

> [!WARNING]
>
> Missing abstracts affect the performance of `AIscreenR`.

The abstract is the primary source of information used by the LLM to
determine whether a study meets the inclusion criteria. `AIscreenR`,
independent of the specific GPT model employed, tends to exclude
references by default when information is insufficient (e.g., when the
abstract is missing). Therefore, relevant studies without abstracts may
result in False Negatives (i.e., relevant evidence is overlooked),
leading to biased conclusions regarding the tool’s validation.

The abstracts in the database show `No information` instead of `NA`. Use
the following code to standardize the missing values to `NA`:

``` r
# Verify the "No information" items (missing abstracts).
sum(HZV_references$abstract == "No information", na.rm = TRUE) # 1616 abstracts are missing

# Convert "No information" to a real "NA".
HZV_references$abstract[HZV_references$abstract == "No information"] <- NA
```

We can check the number of missing abstracts now:

``` r
sum(is.na(HZV_references$abstract)) # check missing abstracts = 0 
```

Abstracts are missing for 1,616 references, representing 14% of the
11,445 total entries in the EndNote library.

# HZV screening 1 ☑️

> **Date:** 25 February 2026 \| **Operator:** Jose Meneses \|
> **Setting** Local workstation (NIPH, Oslo, Norway) \| **Purpose:**
> Initial exploratory screening to evaluate baseline prompt performance
> and threshold calibration.

### Prompt

The prompt is the set of instructions that the LLM follows to determine
the relevance of each study. It must mirror the selection criteria and
screening practices, defining the key inclusion and exclusion criteria
as clearly as possible. To ensure high accuracy, the prompt should be
detailed and thorough.

``` r
# HZV_prompt1 <- "Role: You are an expert systematic review screener specializing in vaccinology and epidemiology. 
# # Task: Evaluate whether a study meets the following specific inclusion criteria. 
# # Population: Adults aged fifty years or older. Include participants regardless of previous vaccination history, history of herpes zoster, or presence of comorbidities (e.g., cardiovascular disease, Alzheimer’s). 
# # Intervention: Recombinant Zoster Vaccine (RZV) (e.g., Shingrix, HZ/su) or Zoster Vaccine Live (ZVL) (e.g., Zostavax). 
# # Comparison/Control: Placebo, no vaccine, or an alternative vaccine (including head-to-head comparisons between RZV and ZVL). 
# # Study Design: Included: RCTs, non-randomized studies, observational studies (prospective/retrospective cohort, registry-based, quasi-experimental, case-control, nested case-control), and post-marketing safety evaluations. 
# # Secondary Research: Include systematic reviews, meta-analyses, and literature reviews. 
# # Excluded: Case studies and case series. 
# # Evaluation Rule: Does the study meet all the inclusion criteria? Only include the study if every criterion is satisfied."

# saving the prompt in the corresponding folder
# writeLines(HZV_prompt1, "validation/HZV/prompts/HZV_prompt1")
```

### Screening command

This is the screening command that integrates the dataset, the prompt,
and the LLM model to execute the screening process. Further details are
presented in the `AIscreenR` package documentation ([Vembye et al.,
2025](#references)).

``` r
#HZV_screening <- tabscreen_gpt(
  #data = HZV_references,
  #prompt = HZV_prompt1,
  #studyid = ID,
  #title = title,
  #abstract = abstract,
  #model = "gpt-4o-mini",
  #reps = 1,
  #decision_description = TRUE
#)
```

# Results (HZV screening 1)

Print the results of the screening done by `AIscreenR`. Check the
following variables:

- `decision_gpt`: the raw gpt decision - either “1”, “0”, “1.1” for
  inclusion, exclusion, or uncertainty.

- `detailed_description`: the detailed description of the given decision
  made by OpenAI’s GPT API models.

- `decision_binary`: the binary gpt decision, that is 1 for inclusion
  and 0 for exclusion.

``` r
HZV_screening <- readRDS(
  here("validation", "HZV", "outputs", "HZV_screening.rds")
)

# load the screening results

# Preview of the screening results data.
view(HZV_screening$answer_data) # inspect the data

# Distribution of LLM-generated screening decisions
HZV_screening$answer_data %>%  
  count(decision_binary)

#Saving the screening results file
saveRDS(
  HZV_screening, 
  here("validation", "HZV", "outputs", "HZV_screening.rds")
)
```

`AIscreenR` excluded 10,227 references and included 1,214.

We found that *four* references were marked as ‘NA’ by the software. We
checked these manually and reclassified them as excluded (0) as they are
not deemed relevant to the study.

``` r
#Assign 0 to the references with NA (n=4)
HZV_screening$answer_data$decision_binary[is.na(HZV_screening$answer_data$decision_binary)]<-0

#Check
HZV_screening$answer_data %>%
  count(decision_binary)
```

After cleaning the data, `AIscreenR` excluded 10,231 references and
included 1,214 references, as shown in
<a href="#tbl-HZV-screening-rawtable" class="quarto-xref">Table 1</a>.

<div id="tbl-HZV-screening-rawtable">

Table 1: AIscreenR screening results

<div class="cell-output-display">

| Decision | Frequency (n) | Percentage (%) |
|:---------|--------------:|---------------:|
| Excluded |         10231 |          89.4% |
| Included |          1214 |          10.6% |

</div>

</div>

Now that the data are clean with unique values of either included and
excluded by `AIscreenR`, we can proceed to the analysis.

## Analyzing the results

`AIscreenR` (and other AI tools) is seen as a diagnostic tool, detecting
relevant references for the review question and excluding irrelevant
ones. There are two primary entries: the binary inclusion/exclusion
decisions made by the HZV team (human reviewers) and those made by
`AIscreenR`.

**Confusion matrix**

To prepare the key metrics for the `confusion matrix`, we retrieve the
raw data (the distribution of decisions made by both `AIscreenR` and
humans), organize these into a data frame, and then generate the
confusion matrix table.

1.  Retrieve and prepare the raw data.

``` r
# Preparing the raw data for the metrics:
HZV_confusion <- table(
  Human = HZV_screening$answer_data$human_code,
  AI = HZV_screening$answer_data$decision_binary
)
```

2.  Organize the data in a data frame.

``` r
# Converting the raw data of the confusion matrix to a data frame (mandatory step in dplyr)
HZV_confusion_df <- as.data.frame(HZV_confusion)
colnames(HZV_confusion_df) <- c("human_code", "decision_binary", "n")

HZV_confusion_final <- HZV_confusion_df %>% # using the dataframe (df)
  mutate(
    Human = if_else(human_code == 1, "Included", "Excluded"),
    AIscreenR = if_else(decision_binary == 1, "Included", "Excluded")
  ) %>%
    pivot_wider(id_cols = Human, names_from = AIscreenR, values_from = n)
```

The evaluation of the HZV screening process (n = 11,445 references from
the searches) is shown in
<a href="#tbl-confusion-matrix" class="quarto-xref">Table 2</a>.

<div id="tbl-confusion-matrix">

Table 2: Confusion matrix AIscreenR vs HZV team

<div class="cell-output-display">

| Human reviewers | AIscreenR: Included | AIscreenR: Excluded |
|:----------------|--------------------:|--------------------:|
| Included        |                  75 |                  48 |
| Excluded        |                1138 |               10171 |
| Total           |                1213 |               10219 |

</div>

</div>

Interpreting the results (`AIscreenR` using gpt-4o-mini) 📊

- **True Negatives (TN)=** 10,171 references (88.9%) were correctly
  excluded by both the HZV team and `AIscreenR`. In other words,
  `AIscreenR` safely removed 89% of the irrelevant records.

- **False Negatives (FN) =** 48 references (0.4%) included by the HZV
  team but missed by `AIscreenR`.

- **True Positives (TP) =** 75 references. These are the relevant
  studies correctly identified by both HZV team and `AIscreenR`.

- **False Positives (FP) =** 1,138 references were included by
  `AIscreenR` but excluded by the HZV team. This represents the
  *“residual manual workload”* (i.e., the 1,138 papers the review team
  still needs to check manually to ensure they are truly irrelevant).

### Key performance metrics

Based on the key performance metrics in the confusion matrix, we can now
estimate the accuracy and the recall. The `screen_analyzer` function in
`AIscreenR` calculates the performance metrics.

``` r
# Run the analyzer function to estimate the metrics
HZV_analysis<-screen_analyzer(HZV_screening, human_decision = human_code, key_result = FALSE)
View(HZV_analysis)

# Saving the analysis of the screening results
saveRDS(HZV_analysis, here("validation", "HZV", "outputs", "HZV_analysis.rds"))
writexl::write_xlsx(HZV_analysis, here("validation", "HZV", "outputs", "HZV_analysis.xlsx"))
```

The following table presents the key performance metrics of `AIscreenR`
in screening the studies compared to the HZV team:

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 61.0% | `AIscreenR` captured 75 of the 123 references considered relevant by the HZV team. The remaining 39% (the 48 False Negatives) were missed. |
| Precision | 6.2% | Of the 1,213 references included by `AIscreenR`, only 75 were also included by the HZV team. The other 1,138 (False Positives) would still require manual review. |
| Specificity | 89.9% | `AIscreenR` correctly discarded 10,171 of the 11,309 references that the HZV team excluded. |
| NPV | 99.5% | Of the 10,219 references excluded by `AIscreenR`, 10,171 were truly irrelevant. Only 0.5% (the 48 False Negatives) were relevant studies wrongly excluded. |
| F2 score | 22.0% | A recall-weighted summary of performance. The low value is driven mainly by the low precision, which F2 penalizes even though recall is given more weight. |

> [!IMPORTANT]
>
> The LEVAK team will soon add the results of the screening performance
> analysis from the screen_analyzer function in `AIscreenR`.

# Conclusions (HZV screening 1)

- `AIscreenR` identified 61% of the references included by the HZV team,
  meaning it overlooked 48 relevant studies. This recall should be
  higher (at least 75% before full implementation in evidence synthesis
  workflows).

- `AIscreenR` resulted in a workload reduction of nearly 90% during the
  title and abstract screening of the 11,445 references retrieved from
  the databases.

- The HZV team could have safely excluded 90% of the total references by
  using `AIscreenR`.

## False Negative Analysis (GPT-4o-mini) 🧐

To address the low recall observed in the initial `AIscreenR` screening,
we must analyze the False Negatives (FNs) to identify potential
improvements for the prompt. The FNs are those relevant studies that
`AIscreenR` excluded but the humans had included.

A refined prompt should, in theory, improve `AIscreenR`’s recall by
providing the LLM with clearer inclusion and exclusion boundaries.

**Select the False Negatives**

The unit of analysis at this stage consists of all False Negatives
identified in the screening confusion matrix. We must create a dedicated
variable containing these FNs to inspect the exclusion reasons provided
by `AIscreenR`.

``` r
# Create the groups in the confusion matrix: TP, TN, FN, FP
HZV_screening_excel <- read_excel(
  here("validation", "HZV", "outputs", "HZV_screening_excel.xlsx")
  )

HZV_confusion<- HZV_screening_excel%>%  # new object
  mutate(result_type = case_when(
    human_code == 1 & decision_binary == 1 ~ "True Positive (TP)",
    human_code == 0 & decision_binary == 0 ~ "True Negative (TN)",
    human_code == 0 & decision_binary == 1 ~ "False Positive (FP)",
    human_code == 1 & decision_binary == 0 ~ "False Negative (FN)"
  ))
# view(HZV_confusion)

saveRDS(
  HZV_confusion,
  here("validation", "HZV", "outputs", "HZV_confusion.rds")
  )

# Extract the FNs from "HZV_confusion"
HZV_FN<- HZV_confusion%>%
  filter(result_type== "False Negative (FN)") 
# view(HZV_FN)
# This is the new variable containing all the False Negatives(FNs).

HZV_FN <- HZV_FN |> 
  dplyr::select(ID, title, abstract) #preparing the dataset for the next screening round

writexl::write_xlsx(HZV_FN, here("validation", "HZV", "outputs", "HZV_FN.xlsx"))
saveRDS(HZV_FN, here("validation", "HZV", "outputs", "HZV_FN.rds"))
```

With the False Negatives now stored in an object called ‘HZV_FN’, we
will export this dataset to review the exclusion reasons provided by
`AIscreenR` (column “detailed_description”). This analysis will directly
inform the necessary refinements to our screening prompt.

## Prompt optimization

Analysis of the exclusion reasons revealed that `AIscreenR` incorrectly
excluded references that did not specify the vaccine type, did not limit
participants to a specific age group, focused on vaccine safety and
studies on varicella/chickenpox vaccines.

After implementing these changes in the prompt, the optimised prompt is
now saved as a new variable in our R environment, as follows:

``` r
HZV_prompt2<-"Role: You are an expert systematic review screener specializing in vaccinology and epidemiology. 
Task: Evaluate whether a study meets the following specific inclusion criteria. 
Population: Adults of any age (18 years and older), with a specific focus on including middle-aged, older adults, and the elderly (e.g., 60–70 years, 80+ years, and beyond). Include individuals regardless of:  
Vaccination History: Including those with or without a previous history of vaccination (e.g., varicella/chickenpox). 
Medical History: Including those with or without prior episodes of herpes zoster. 
Health Status: Including participants with or without existing comorbidities or chronic conditions. This encompasses healthy populations as well as participants with conditions such as cardiovascular disease, organ or stem cell transplantation, Alzheimer’s disease, or other immunocompromising factors. 
Intervention: Studies evaluating the effectiveness and safety of either the Recombinant Zoster Vaccine (RZV; e.g., Shingrix, HZ/su), the Zoster Vaccine Live (ZVL; e.g., Zostavax), or unspecified zoster vaccines, such as those evaluated in national vaccination programs. 
Comparison/Control: Placebo, no vaccine, or alternative vaccines (including head-to-head comparisons between RZV and ZVL). 
Study Design: Randomized controlled trials (RCTs), non-randomized studies, and observational studies (prospective/retrospective cohort, population-based, registry-based, quasi-experimental, case-control, and nested case-control). Systematic reviews, meta-analyses, and post-marketing safety evaluations are also eligible. 
Exclude the following: Commentaries, narrative reviews, case studies, and case series. 
Evaluation Rule: Does the study meet all the inclusion criteria? Only include the study if every criterion is satisfied.
If you are uncertain about the inclusion of a study or if the study shows signs that the full text might meet the inclusion criteria,
choose INCLUDE to minimize the risk of missing relevant studies."

writeLines(
  HZV_prompt2, 
  here("validation", "HZV", "prompts", "HZV_prompt2")
  ) #saving the prompt in the corresponding folder
```

**Screening the False Negatives using the optimised prompt**

On February 27, 2026, the `FN`s were screened with the optimized prompt.
We hypothesized that the optimization would lead to fewer `FN`s. All the
screening command parameters are kept the same, except for the prompt
variable, which is now set to `HZV_prompt2`. The screening was conducted
using the gpt-4o-mini model.

``` r
# Screening command
# HZV_FN_screening <- tabscreen_gpt(  
#   data = HZV_FN,
#   prompt = HZV_prompt2,
#   title = title,
#   abstract = abstract,
#   studyid = ID,
#   model = "gpt-4o-mini",
#   decision_description = TRUE,
#   max_tries = 10,
#   reps = 1
#   )

HZV_FN_screening <- readRDS(here("validation", "HZV", "outputs", "HZV_FN_screening.rds"))

saveRDS(
 HZV_FN_screening, 
 here("validation", "HZV", "outputs", "HZV_FN_screening.rds")
 )
```

To evaluate the impact of the optimised prompt, we measured the
reduction in False Negatives (`FN`s). This is calculated by subtracting
the new `FN`s (optimized) from the `FN`s in the initial screening. This
equals the prompt’s effectiveness in capturing previously missed
relevant references, thereby improving recall.

``` r
# HZV_FN_screening$answer_data%>%  #view the results
#   count(decision_binary) 
```

The optimized prompt reduced the `FN`s rate by **60%** 👏

Briefly, the previous screening had 48 `FN`s, whereas in the optimized
prompt `AIscreenR` included 29 (`TP`s) references and excluded 19
references (`FN`s).

## False Negative analysis using GPT-5-mini 🧐

We evaluate the comparative performance of OpenAI’s recent model,
`GPT-5-mini`, which is optimized for high-volume requests and offers
greater speed than GPT-4o-mini. According to OpenAI’s technical
documentation ([OpenAI, 2026](#references)), GPT-5-mini excels in
efficiency, featuring a 400K token context window, which is a
significant increase over the 128K window found in GPT-4o-mini. Newer
models will be tested in future updates of this work.

To validate the performance of GPT-5-mini in controlling `FN`s, we
re-ran the original prompt on the identified FN cases and switched the
model variable to GPT-5-mini, and compared the results.

``` r
#HZV_FN_gpt5_screening <- tabscreen_gpt(  
 #data = HZV_FN,
  #prompt = HZV_prompt2,
  #studyid = ID,
  #title = title,
  #abstract = abstract,
  #model = "gpt-5-mini",  ## changing the model **
  #reps = 1,
  #decision_description = TRUE
  #)

# Distribution of LLM-generated screening decisions
HZV_FN_gpt5_screening <- readRDS(here("validation", "HZV", "outputs", "HZV_FN_gpt5_screening.rds"))

HZV_FN_gpt5_screening$answer_data %>%  
  count(decision_binary) #Checking the raw numbers

view(HZV_FN_gpt5_screening$answer_data) # inspect the data

#Saving the results file
saveRDS(
  HZV_FN_gpt5_screening, 
  here ("validation", "HZV", "outputs", "HZV_FN_gpt5_screening.rds")
  )
```

GPT-5-mini included 33 `FN` references (**69%** `FN` reduction rate),
relative to the 29 references included by GPT-4o-mini (**60%** `FN`
reduction rate). This represents a **9%** screening performance gain
with GPT-5-mini over GPT-4o-mini 👏

> [!NOTE]
>
> Given the positive performance of AIscreenR when used with
> `GPT-5-mini`, we then tested its performance with both `GPT-5-mini`
> and `GPT-4o-mini` to determine which model to choose for the final
> screening of the entire dataset. The results of this comparison are
> presented in the next section 👇

# HZV screening 2 using GPT-4o-mini ☑️

> **Date:** 27 February 2026 \| **Operator:** Jose Meneses \|
> **Setting** Local workstation (NIPH, Oslo, Norway) \| **Purpose:** The
> optimized prompt (`HZV_prompt2`), which improved screening performance
> during `FN` Analysis, is now used to re-run the entire screening
> process. This iteration is expected to enhance the overall recall of
> `AIscreenR` by reducing `FN`.

``` r
#HZV_screening2 <- tabscreen_gpt(
  #data = HZV_references,     #The same set of references.
  #prompt = HZV_prompt2, #This is the optimised prompt.
  #studyid = ID,
  #title = title,
  #abstract = abstract,
  #model = "gpt-4o-mini",
  #reps = 1,
  #decision_description = TRUE
  #)
```

In **HZV screening 2 using GPT-4o-mini**, `AIscreenR` included 1,367 and
excluded 10,065 references.

We prepare the `confusion matrix`:

The evaluation of the **HZV screening 2 using GPT-4o-mini** (n = 11,445
references from the searches) is shown in
<a href="#tbl-confusion-matrix2_gpt4omini"
class="quarto-xref">Table 3</a>.

<div id="tbl-confusion-matrix2_gpt4omini">

Table 3: Confusion matrix AIscreenR vs HZV team - optimiZed prompt using
`GPT-4o-mini`

<div class="cell-output-display">

| Human reviewers | AIscreenR: Included | AIscreenR: Excluded |
|:----------------|--------------------:|--------------------:|
| Included        |                  96 |                  27 |
| Excluded        |                1271 |               10038 |
| Total           |                1367 |               10065 |

</div>

</div>

Interpreting the results of **HZV screening 2 using GPT-4o-mini**:

- **True Negatives (TN)=** 10,038 references (88%) were correctly
  excluded by both the HZV team and `AIscreenR`. In other words,
  `AIscreenR` safely removed 89% of the irrelevant records.

- **False Negatives (FN) =** 27 references (0.2%) included by the HZV
  team but missed by `AIscreenR`.

- **True Positives (TP) =** 96 references. These are the relevant
  studies correctly identified by both HZV team and `AIscreenR`.

- **False Positives (FP) =** 1,271 references were included by
  `AIscreenR` but excluded by the HZV team. This represents the residual
  manual workload (i.e., the 1,271 papers the review team still needs to
  check manually to ensure they are truly irrelevant).

**Key performance metrics: HZV screening 2 using GPT-4o-mini** are shown
below:

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 78.0% | `AIscreenR` captured 96 of the 123 references included by the HZV team. The remaining 22% (the 27 False Negatives) were missed. |
| Precision | 7.0% | Of the 1,367 references included by `AIscreenR`, only 96 were also included by the HZV team. The other 1,271 (False Positives) would still require manual review. |
| Specificity | 89% | `AIscreenR` correctly discarded 10,038 of the 11,309 references that the HZV team excluded. |
| NPV | 99.7% | Of the 10,065 references excluded by `AIscreenR`, 10,038 were truly irrelevant. Only 0.3% (the 27 False Negatives) were relevant studies wrongly excluded. |
| F2 score | 25.8% | A recall-weighted summary of performance. The low value is driven mainly by the low precision, which F2 penalizes even though recall is given more weight. |

Key performance metrics in screening of AIscreenR vs HZV team: HZV
screening 2 using `GPT-4o-mini`

## HZV screening using GPT-5-mini ☑️

> **Date:** 01 March 2026 \| **Operator:** Jose Meneses \| **Setting**
> Local workstation (NIPH, Oslo, Norway) \| **Purpose:** The optimized
> prompt (`HZV_prompt2`), which improved screening performance during
> `FN` Analysis, is now used to re-run the entire screening process
> using `GPT-5-mini`. We hypothesize that this will lead to improved
> performance compared to the previous screening, (**HZV screening 2
> using GPT-4o-mini**). (HZV screening 2 using GPT-4o-mini).

Running the screening using the optimized prompt, the entire dataset &
`GPT-5-mini`:

``` r
# HZV_screening_5gpt <- tabscreen_gpt(
#   data = HZV_references,
#   prompt = HZV_prompt2,
#   studyid = ID,
#   title = title,
#   abstract = abstract,
#   model = "gpt-5-mini",
#   reps = 1,
#   decision_description = TRUE
# )
```

In **HZV screening using GPT-5-mini**, `AIscreenR` excluded 9,366
references and included 2,079. Of note, *two* references were marked as
‘NA’ by the software. We checked these manually and reclassified them as
excluded (0) as they are not deemed relevant to the study.

The evaluation of the **HZV screening using GPT-5-mini** is shown in
<a href="#tbl-HZV_confusion2_gpt5" class="quarto-xref">Table 4</a>.

<div id="tbl-HZV_confusion2_gpt5">

Table 4: Confusion matrix AIscreenR vs HZV team - optimized prompt using
`GPT-5-mini`

<div class="cell-output-display">

| Human reviewers | AIscreenR: Included | AIscreenR: Excluded |
|:----------------|--------------------:|--------------------:|
| Included        |                 107 |                  16 |
| Excluded        |                1972 |                9337 |
| Total           |                2079 |                9353 |

</div>

</div>

Interpreting the results of **HZV screening using GPT-5-mini**:

- **True Negatives (TN) =** 9,337 references (82%) were correctly
  excluded by both the HZV team and `AIscreenR`. In other words,
  `AIscreenR` safely removed 82% of the irrelevant records.

- **False Negatives (FN) =** 16 references (0.14%) included by the HZV
  team but missed (or wrongly excluded) by `AIscreenR`.

- **True Positives (TP) =** 107 references. These are the relevant
  studies correctly identified by both HZV team and `AIscreenR`.

- **False Positives (FP) =** 1,972 references (17%) were included by
  `AIscreenR` but excluded by the HZV team. This represents the
  *“residual manual workload”* (i.e., the 1,972 papers the review team
  still needs to check manually to ensure they are truly irrelevant).

**Key performance metrics (HZV screening using GPT-5-mini)**

We estimate the metrics using the `screen_analyzer` function in
`AIscreenR`.

| Performance metric | Value | Interpretation |
|----|----|----|
| Recall (Sensitivity) | 87% | `AIscreenR` included 107 of the 123 references considered relevant by the HZV team. The remaining 13% (the 16 False Negatives) were missed. |
| Precision | 5% | Of the 2,079 references included by `AIscreenR`, only 107 were also included by the HZV team. The other 1,972 (False Positives) would still require manual review. |
| Specificity | 82.6% | `AIscreenR` correctly discarded 9,337 of the 11,309 references that the HZV team excluded. This narrows down a large library, although less than in the previous prompts. |
| NPV | 99.8% | Of the 9,353 references excluded by `AIscreenR`, 9,337 were truly irrelevant. Only 0.2% (the 16 False Negatives) were relevant studies wrongly excluded. |
| F2 score | 21% | The low value is driven mainly by the low precision, which F2 penalizes even though recall is given more weight. |

Key performance metrics in screening of AIscreenR vs HZV team: **HZV
screening using GPT-5-mini**.

# Conclusions

The comparison of `GPT-4o mini` and `GPT-5 mini` using the optimized
prompt in both models revealed higher recall for `GPT-5 mini` (87%)
compared with `GPT-4o mini` (78%), whereas specificity was slightly
higher for `GPT-4o mini` (89%) than for `GPT-5 mini` (83%) 👍

Both models achieved a very high NPV (99.7% and 99.8%, respectively),
which suggested that the risk of missing relevant studies is very low 👍

The F2 score was slightly higher for `GPT-4o mini` (26%) than for
`GPT-5 mini` (21%), reflecting the trade-off between recall and
precision 👍

Overall, this proof of concept suggests that `AIscreenR` can be safely
used to prioritize relevant studies during title and abstract screening
of HZV vaccine research. We will use `GPT-5 mini` in our literature
selection pipelines as part of the Living Evidence Map of Vaccine
Research (**LEVAK**). The same pipeline presented in this document will
be used for subsequent validations in the diseases included in LEVAK:
influenza, COVID-19, and pneumococcal disease.

# Stability assessment of AIscreenR ♾️

***Why is stability important?*** 📆

The LLMs may give different answers over time, and these differences in
the screening decisions affect the robustness of the studies included in
LEVAK. This analysis aims to evaluate the stability of the screening
decisions made by `AIscreenR` by comparing the results from previous
iterations with new ones to assess their similarity. We hypothesized
that `AIscreenR` maintains a stable performance over time when using the
same set of references and the same judgments from content experts.

> [!WARNING]
>
> Thank you for visiting us. This **stability assessment** is being
> analyzed and reported 😉 A clean version is being prepared \[Dec 6,
> 2026\]. We’d appreciate hearing from you! For **feedback** and
> queries, please contact `Jose F. Meneses-Echavez` at
> jose.meneses@fhi.no.

## Stability assessment 1

#### Second iteration using GPT-5-mini

> **Date:** October 15, 2026 \| **Operator:** Jose Meneses \|
> **Setting** Local workstation (NIPH, Oslo, Norway) \| **Purpose:**
> Stability assessment of AIscreenR performance using the identical
> parameters as in the previous screening (**HZV screening using
> GPT-5-mini**).

**Step 1: Splitting the references into chunks** ✂️

We first split the entire set of references (11, 445 references) into
manageable chunks to optimize processing and efficiency. Otherwise, the
screening process may be slow or prone to errors due to the large volume
of data.

``` r
chunks <- split (HZV_references,
    ceiling(seq_len(nrow(HZV_references))/200))

length(chunks)       # nr of chunks
nrow(chunks[[1]])    # must be 200
```

**Step 2. Creating a folder to store chunks** 🗂️

This folder (directory) will store the screened chunks, which will be
combined later to create the final screening results. The folder is
created only if it does not already exist.

``` r
# dir.create("screening_chunks", showWarnings = FALSE)
```

**Step 3. Setting up the screening loop** ♾️

This loop processes all the chunks in sequence, with *i* being the chunk
number. The function `sprintf("chunk_%03d.rds", i)` names the files
(screened chunks) using a three-digit zero-padded format (e.g., `i = 1`
will be `chunk_001.rds`, and `i = 12` will be `chunk_012.rds`).

``` r
# for (i in seq_along(chunks)) {
#     f <- file.path("screening_chunks", sprintf("chunk_%03d.rds", i))  # naming the files
#   if (file.exists(f)) next       # skips completed iterations!
```

**Step 4. Screening pipeline** 🤖

This is the traditional screening command in `AIscreenR`, but wrapped in
a `tryCatch()` function to handle errors gracefully. The `tryCatch()`
function allows the screening process to continue even if an error
occurs in one of the chunks, preventing the entire process from
stopping. Further details are provided below:

`tryCatch(A, error = B)` means “try A, and if it produces an error, do B
instead of stopping all of R”.

- Part A is the same `tabscreen_gpt()` call we used in previous
  screenings, but with `data = chunks[[i]]`. It thus screens only that
  single chunk.

- Part B is a function that runs if an error occurs (for example, the
  text/html error). It prints a message stating which chunk failed and
  what the error was (`conditionMessage(e)`), and returns `NULL`
  (nothing). The result, whether it is a real result or `NULL`, is saved
  in `res`.

``` r
#   res <- tryCatch(
#     tabscreen_gpt(
#       data = chunks[[i]],
#       prompt = HZV_prompt2,
#       studyid = ID,
#       title = title,
#       abstract = abstract,
#       model = "gpt-5-mini",
#       reps = 1,
#       decision_description = TRUE
#     ),
#     error = function(e) { message("Bolk ", i, " feilet: ", conditionMessage(e)); NULL }
#   )
```

**Step 5. Saving the screened chunks** 💾

This command saves the screened chunk to a file named `chunk_001.rds`,
`chunk_002.rds`, etc. If the screening failed (i.e., `res` is `NULL`),
it does not save anything.

``` r
#   if (!is.null(res)) saveRDS(res, f)
# }
```

**Step 6. Combining the screened chunks and saving the outputs** 🫂

We now combine the screened chunks into a single dataset. The
`purrr::map()` function reads each chunk and extracts the `answer_data`
component, which contains the screening decisions. The
`purrr::list_rbind()` function then combines all the chunks into a
single data frame.

``` r
# # checking the structure of the chunks
# str(readRDS(files[1]), max.level = 1) 

# # putting the 'answer_data' together
# HZV_screening_5gpt_2 <- purrr::map(files, \(f) readRDS(f)$answer_data) |>
#   purrr::list_rbind()

# nrow(HZV_screening_5gpt_2) #checking the number of rows in the data
# dplyr::n_distinct(HZV_screening_5gpt_2$studyid) == nrow(HZV_references) # should be TRUE
# saveRDS(HZV_screening_5gpt_2, "validation/HZV/outputs/HZV_screening_5gpt_2.rds") # saving the screening results
# writexl::write_xlsx(HZV_screening_5gpt_2, "validation/HZV/outputs/HZV_screening_5gpt_2.xlsx") 
```

**Step 7. Checking the completeness of the screening** 🕵️

We check whether all the references were screened. The number of unique
`studyid`s in the combined dataset should match the total number of
references in `HZV_references`. If there are any missing references, we
can identify them using the `setdiff()` function.

``` r
# HZV_screening_5gpt_2 <- read_excel("validation/HZV/outputs/HZV_screening_5gpt_2.xlsx") 

# dplyr::n_distinct(HZV_screening_5gpt_2$studyid) == nrow(HZV_references) # should be TRUE
# setdiff(HZV_references$ID, HZV_screening_5gpt_2$studyid) # to see which studies were not screened*
```

The following code allows us to determine the chunks that were not
screened:

``` r
# done <- list.files("screening_chunks") # retrieves a list of the screened/complete chunks
# all_expected <- sprintf("chunk_%03d.rds", seq_along(chunks)) # creates a list of all chunks that should exist and formats them following the three-digit zero-padded format (to ensure consistency).
# setdiff(all_expected, done) # calculates the difference
```

**Note** We find 200 references from the chunk nr. 38 that were not
screened 🆘

Let’s screen them! We use the same screening command but only with the
missing chunk of references (chunk nr. 38).

**Screening the missing references**

``` r
# missing_ids_gpt5_2 <- setdiff(HZV_references$ID, HZV_screening_5gpt_2$studyid)

# HZV_missing_gpt5_2 <- dplyr::filter(HZV_references, ID %in% missing_ids_gpt5_2)
# nrow(HZV_missing_gpt5_2) # checking 

# # res_missing_gpt5_2 <- tabscreen_gpt(
# #   data = HZV_missing_gpt5_2,   - here we select only the missing ref.
# #   prompt = HZV_prompt2,
# #   studyid = ID,
# #   title = title,
# #   abstract = abstract,
# #   model = "gpt-5-mini",
# #   reps = 1,
# #   decision_description = TRUE
# # )

# res_missing_gpt5_2 <- readRDS("validation/HZV/outputs/res_missing_gpt5_2.rds")

# class(res_missing_gpt5_2)
# saveRDS(res_missing_gpt5_2, "validation/HZV/outputs/res_missing_gpt5_2.rds")
```

The following code allows us to combine/bind the results of the missing
references with the previous screening results.

``` r
# HZV_screening_5gpt_2 <- dplyr::bind_rows(
#   HZV_screening_5gpt_2,
#   res_missing_gpt5_2$answer_data
# )

# saveRDS(HZV_screening_5gpt_2, "validation/HZV/outputs/HZV_screening_5gpt_2.rds")
# class(HZV_screening_5gpt_2) 
```

This is the analysis command to evaluate the performance of `AIscreenR`
in the second iteration of screening using `GPT-5-mini`. The results are
saved for further review and comparison with previous iterations.

``` r
# HZV_analysis_it2 <-screen_analyzer(HZV_screening_5gpt_2, human_decision = human_code, key_result = FALSE)

# view(HZV_analysis_it2)
# saveRDS(HZV_analysis_it2, "validation/HZV/outputs/HZV_analysis_it2.rds")
```

# References

<div id="refs" class="references csl-bib-body hanging-indent">

<div id="ref-Gartlehner2026" class="csl-entry">

Gartlehner, Gerald, Susan Banda, Max Callaghan, et al. 2026. “Cochrane
Evaluation of (Semi-)automated Review Methods: Protocol for an Adaptive
Platform Study Within Reviews.” *Journal of Clinical Epidemiology*,
ahead of print. <https://doi.org/10.1016/j.jclinepi.2026.112390>.

</div>

<div id="ref-ghosh2022a" class="csl-entry">

Ghosh, Chandril. 2022. *Data Analysis with Machine Learning for
Psychologists*. Springer International Publishing.
<https://doi.org/10.1007/978-3-031-14634-3>.

</div>

<div id="ref-HZV_FHI2026" class="csl-entry">

Heen, Eli, Ingun Heiene Tveteraas, Joakim Øverbø, et al. 2026. *Vaksine
Mot Herpes Zoster i Voksenvaksinasjonsprogram: Fullstendig
Metodevurdering \[Herpes Zoster Vaccine to Elderly in a National
Immunization Program\]*. Metodevurdering. Folkehelseinstituttet -
Norwegian Institute of Public Health.

</div>

<div id="ref-SYRIANI2024101287" class="csl-entry">

Syriani, Eugene, Istvan David, and Gauransh Kumar. 2024. “Screening
Articles for Systematic Reviews with ChatGPT.” *Journal of Computer
Languages* 80: 101287.
https://doi.org/<https://doi.org/10.1016/j.cola.2024.101287>.

</div>

<div id="ref-vembye2025" class="csl-entry">

Vembye, Mikkel Helding, Julian Christensen, Anja Bondebjerg Mølgaard,
and Frederikke Lykke Witthöft Schytt. 2025. “Generative Pretrained
Transformer Models Can Function as Highly Reliable Second Screeners of
Titles and Abstracts in Systematic Reviews: A Proof of Concept and
Common Guidelines.” *Psychological Methods*, ahead of print, July 10.
<https://doi.org/10.1037/met0000769>.

</div>

</div>
