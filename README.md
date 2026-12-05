# Living Evidence Map of the Adult Immunisation Program in Norway (LEVAK)

**Welcome to LEVAK!**
LEVAK is a living evidence map on vaccine research developed by the Department of Infectious Disease Control and Vaccines at the Norwegian Institute of Public Health. This site outlines the methods underpinning LEVAK and provides insights into the validation framework.

> [!IMPORTANT]
> This repository is being updated 😉 Thank you for visiting us.
We'd appreciate hearing from you! For feedback and queries, please contact Jose F. Meneses-Echavez at jose.meneses@fhi.no.

## Table of contents
- [LEVAK at a glance](#levak-at-a-glance)
- [How to navigate LEVAK's repository?](#how-to-navigate-levaks-repository)
- [Registration](#registration)
- [Objectives and scope](#objectives-and-scope)
- [Methods](#methods)
  - [LEVAK-workflow](#levak-workflow)
- [LEVAK status](#levak-status)
- [Acknowledgements](#acknowledgments-)
- [Feedback](#feedback)
- [References](#references)

> [!NOTE]
> Useful information that users should know, even when skimming content.

> [!TIP]
> Helpful advice for doing things better or more easily.

> [!IMPORTANT]
> Key information users need to know to achieve their goal.

> [!WARNING]
> Urgent info that needs immediate user attention to avoid problems.

> [!CAUTION]
> Advises about risks or negative outcomes of certain actions.

## LEVAK at a glance

This repository presents the development of a living evidence map for the Adult Immunisation in Norway, referred to as `LEVAK`. This will be a continually updated, interactive evidence map for the three vaccines in the national program: `COVID-19`, `influenza`, and `pneumococcal` vaccines alongside research on `public attitudes toward vaccination`, `information disorders`, and interventions to `increase uptake/coverage`.

LEVAK is co-developed with content experts who bring experience in vaccine research and evidence-driven policymaking. They collaborate with evidence synthesists and librarians to prioritize research questions and develop search strategies. The searches are peer-reviewed before being executed in MEDLINE and Embase for primary studies and supplemented with searches for systematic reviews in Epistemonikos and the Cochrane Database of Systematic Reviews.

Study selection in LEVAK is assisted by [AIscreenR](https://mikkelvembye.github.io/AIScreenR/). We have obtained optimal performance comparing `AIscreenR` with content experts (human reviewers) in a [proof-of-concept study](https://github.com/jmeneses90/LEVAK/tree/main/validation/HZV) and disease-specific validations for all evidence categories in LEVAK. Visit the LEVAK's [validation](https://github.com/jmeneses90/LEVAK/tree/main/validation) site for further details, including prompts, codes and analyses.

The resulting evidence hubs are digitized and presented via an interactive dashboard developed in `Python`. A user-experience analysis is planned to enhance the usability and scalability of LEVAK. Details regarding communication and retirement plans are also presented in our protocol.

## How to navigate LEVAK's repository?

> [!NOTE]
> The repository sections are **being updated** 🤓. New content will be uploaded over the next few weeks [Date: Dec 5, 2026].

This repository presents two main sections:

1️⃣ First, we recommend you navigate the [proof-of-concept study](https://github.com/jmeneses90/LEVAK/tree/main/validation/HZV). This is a detailed step-by-step descrpition of the LEVAK's validation framework. The validation of some evidence categories are ongoing; these are updated continuously.

2️⃣ [validation](https://github.com/jmeneses90/LEVAK/tree/main/validation), which describes the validations of all the different evidence categories in LEVAK, the data, scripts, and results.

3️⃣ The [living_updates](https://github.com/jmeneses90/LEVAK/tree/main/living_updates) hubs will show all the data in the corresponding updates of all the evidence categories. Visitors will find searches, prompts, databases, scripts, and results.

We plan to present another folder 🗂️ to present the briefs and reports derived from the updates. This will be updated after consolidation of LEVAK's own website.

## Registration 🪪
Preliminary versions of the LEVAK protocol are available in the [LEVAK site](https://osf.io/pmut5/overview) in Open Science Framework. This GitHub repository helps us keep the code and metadata accessible and updated. 

**Reporting standards** 🗎
The LEVAK methodological framework, validations, and reporting will adhere to the most recent guiding documents (ensured through living reviews of methodological standards), including the Responsible Use of AI in Evidence Synthesis [(RAISE)](https://osf.io/fwaud/overview), the Cochrane Handbook [^1], and pertinent PRISMA statements [^2].

## Objectives and scope 🎯
The overarching aim of LEVAK is to provide users with a timely and living overview of the peer-reviewed evidence for the prioritized vaccines and topics. The Norwegian Institute of Public Health will use LEVAK to inform recommendations for the Adult Immunisation Program.

LEVAK will also facilitate collaboration between the institute and other interest-holders (e.g., The Norwegian Ministry of Health and Care Services, The Norwegian Directorate of Health, Regional Health Authorities, municipalities, and academia). These collaborations may also extend to international organizations.

## Methods

### LEVAK workflow

<img src="images\Figure_1_workflow.png" alt="LEVAK Framework" width="650"/>

**What will you find in LEVAK?**: These are the topics covered by LEVAK:

1. Three vaccines in the Adult Immunisation Program in Norway: `COVID-19`, `influenza`, and `pneumococcal` vaccines.
2. Research on `public attitudes toward vaccination` (e.g., trust and hesitancy), `information disorders`, and interventions to `increase uptake`.

The boxes in the figure will correspond to the categories in LEVAK. Users will see them in the final tool as clickable folders.

<img src="images\Figure_2_structure.png" alt="LEVAK Framework" width="650"/>

For details about the definitions of these categories, visit the [LEVAK protocol](https://osf.io/pmut5/overview).

**Research prioritization**: The living approach in LEVAK begins with the prioritization of research questions in collaboration with content experts. First, the LEVAK team identified recently published systematic reviews on similar topics to draft research questions using the PICO (Population, Intervention, Comparison, Outcome) framework. These drafts were then refined during in-person meetings with the content experts, taking into account existing vaccine recommendations and risk groups already defined within the Norwegian VVP.

**Literature searchers**: Information specialist (Ingvild Kirkehei) conducted systematic literature searches in `MEDLINE` and `Embase` for primary studies and supplemented these with searches for systematic reviews in `Epistemonikos` and the `Cochrane Database of Systematic Reviews`. The search strategies, limitations, and search terms were discussed with the other LEVAK team members, who have also reviewed test searches where necessary. The content experts who contributed to the prioritization of research questions provided feedback to further refine the searches.

The searches incorporate index terms and free-text words (in the title and abstract) and were restricted to defined publication periods. All searches were peer-reviewed by another librarian at NIPH. An overview of the searches is provided in the [LEVAK protocol](https://osf.io/pmut5/overview) [Searches conducted during Nov-Dec 2026 are being uploaded]. We will publish all the search strategies in this LEVAK repository.

**Selection criteria**: This is an overview of the inclusion criteria in LEVAK. Visit our [LEVAK protocol](https://osf.io/pmut5/overview) for further details.

<img src="images\Figure_3_PICO.png" alt="LEVAK Framework" width="650"/>

**Study selection**: The resulting deduplicated file is used for study selection in the AI-supported screening tool, [AIscreenR](https://mikkelvembye.github.io/AIScreenR/). Before formal deployment for each evidence category in LEVAK, our team develops specific prompts together with the content experts to validate the performance of `AIscreenR` for study selection.

The [proof-of-concept study](https://github.com/jmeneses90/LEVAK/tree/main/validation/HZV) describes how `AIscreenR` is being used within LEVAK. Furthermore, visit our [validation](https://github.com/jmeneses90/LEVAK/tree/main/validation) hub for further details about how we are validating `AIscreenR` in or workflow.

The studies included by `AIscreenR` are then archived in the digital dashboard. Finally, feedback and insights will be iteratively gathered from end-users to ensure the LEVAK dashboard remains relevant and user-friendly. Technical details about the libraries and settings deployed in the final interactive dashboard are presented in the [LEVAK protocol](https://osf.io/pmut5/overview).

## LEVAK status

**Completed activities** ✅
- [x] Prepared and prioritized all **research questions** in collaboration with content experts in the different evidence categories ❓
- [x] A first draft of the research protocol is publicly available at the [LEVAK site](https://osf.io/pmut5/overview) in Open Science Framework. No major changes will be introduced.
- [x] Prospective validation of the screening process for the `effect & safety` category for the three vaccines. Visit the [validation](https://github.com/jmeneses90/LEVAK/tree/main/validation) hub for further details.

**Ongoing activities** ⌛
- [ ] Protocol submission (expected: December 2026) ✍️
- [ ] Statistical analysis and manual screening with colleagues for the evidence hubs on `public attitudes toward vaccination` (e.g., trust and hesitancy), `information disorders`, and interventions to `increase uptake`.
- [ ] Validation of the `Burden of disease and risk groups` category for all the three vaccines. We are screening systematic reviews on `pneumoccocal` vaccination.
- [ ] Repository maintenance 📝

**Upcoming** ⏩
- [ ] Website launch [Dec 2026/Jan 2027]
- [ ] Literature searches of the `Burden of disease and risk groups` category for `influenza` and `covid-19`.
- [ ] Living updates for the `effect & safety` category for the three vaccines [Jan/Feb 2027]. The remaining categories will be updated afterwards.
- [ ] Communication, user testing at NIPH and externally. Further user experience analysis along with interviews will be conducted [Jan-Jun 2027].

## Acknowledgments ✨
We warmly thank Mikkel Vembye and Thomas Olsen for their support with `AIscreenR`, our colleagues at NIPH for their insights in prioritizing the research questions and screening manually for the validations, and specially to the research librarian Ingvild Kirkehei for her invaluable work with the searches. And thank you, for visiting this site and your interest in LEVAK.

## Feedback
We'd appreciate hearing from you! For feedback and queries, please contact: Jose F.Meneses-Echavez at jose.meneses@fhi.no

---
### References
[^1]: Higgins JPT TJ, Chandler J, Cumpston M, Li T, Page MJ, et al, editor(s). Cochrane Handbook for Systematic Reviews of Interventions version 6.5 (updated August 2024). Cochrane; 2024 [Available from: www.cochrane.org/handbook].

[^2]: Akl EA, Khabsa J, Iannizzi C, Piechotta V, Kahale LA, Barker JM, et al. Extension of the PRISMA 2020 statement for living systematic reviews (PRISMA-LSR): checklist and explanation. BMJ. 2024;387:e079183.