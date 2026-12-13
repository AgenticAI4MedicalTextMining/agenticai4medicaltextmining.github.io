# Medical Text Mining for High-Stakes Agentic AI

**Volunteer research internships and open-source contribution opportunities for students and professionals.**

Students can gain hands-on experience in medical text mining, evidence annotation, and evaluating agentic AI workflows. Professionals can contribute through a focused review of published medical evidence or help develop the tools and methods behind the dataset.

**There are no application or participation fees at any stage.** We currently operate as a non-profit initiative. Participation is voluntary, and no money changes hands. The initiative does not pay contributors, and contributors do not pay the initiative.

[Express interest in an internship or contribution](https://docs.google.com/forms/d/e/1FAIpQLSfCC5j_AACTROQl6qrzakl0QDgRRI4tC6Z8syIzRBM5D3FvjQ/viewform?usp=publish-editor)

## First research project — Lung cancer CT and low-dose CT evidence dataset

Our starting point is a systematic evidence map of publications from medical science. For this project, we focus on lung cancer studies that use CT or low-dose CT. We distinguish studies that detect existing disease or assess pulmonary nodule malignancy from studies that estimate future lung cancer risk or address other clinical tasks.

We are building a structured dataset from published articles and supplementary materials. We record each finding, its clinical and imaging context, and its location in the original source. We retain conflicting findings and flag possible patient cohort reuse across publications. This phase requires no access to patient records or original CT scans.

- **Dataset development.** Annotate study populations, imaging methods, clinical and radiomics variables, AI models, outcomes, and validation procedures.
- **Temporal trend analysis.** Examine how clinical tasks, imaging methods, external validation, calibration, and decision-curve analysis have changed over time.
- **Meta-analysis where feasible.** Identify studies with comparable clinical questions and results, and assess whether statistical pooling is appropriate after checking for cohort overlap.

## What an annotation looks like

Suppose a paper reports that a low-dose CT model classified previously detected nodules as benign or malignant. In this illustrative example, the annotation would record the following details.

| Field | Example entry |
|---|---|
| Clinical task | Malignancy classification of existing pulmonary nodules |
| Imaging input | Low-dose CT |
| Source location | Methods section, model inputs and outcome definition |
| Reviewer check | Confirm how malignancy was established and whether the model was tested on an independent cohort. |

A student could extract these fields from one assigned paper and compare their draft with an AI-assisted extraction. A professional could review a small set of records for clinical or technical accuracy.

## Invitation to students

Undergraduate and postgraduate students can express interest in a **volunteer research internship or a project-based contribution**. We provide onboarding and practice tasks suited to the role.

| Background | Examples of hands-on work |
|---|---|
| **Medicine** | Identify study populations, clinical endpoints, and diagnostic or risk-prediction tasks. |
| **CT technology and radiography** | Extract CT acquisition and reconstruction details reported in papers. |
| **Biomedical engineering** | Document imaging methods, radiomics features, AI model inputs, and validation procedures. |
| **Bioinformatics** | Structure evidence records and compare AI-assisted extraction with human-reviewed annotations. |
| **Biotechnology and biological sciences** | Annotate biomarkers and molecular findings, including how they were used in each study. |

## Invitation to professionals

We welcome professionals who can review selected records, advise on study comparability, or help develop the extraction and quality-review workflow.

| Background | Examples of contributions |
|---|---|
| **Medicine** | Review clinical interpretation, outcome definitions, and whether studies address comparable questions. |
| **CT technology and radiography** | Verify the interpretation of reported scan protocols and reconstruction methods. |
| **Biomedical engineering** | Review imaging and radiomics methods, model evaluation, or technical quality checks. |
| **Bioinformatics** | Help design reproducible extraction workflows, dataset schemas, and data quality checks. |
| **Biotechnology and biological sciences** | Review biomarker and molecular evidence in its biological context. |

## Our team and contributor recognition

Our team of volunteer professionals and students contributes to literature review, evidence annotation, software development, and quality assurance.

- **GitHub recognition.** With your permission, we will acknowledge your accepted open-source contributions on the project’s GitHub contributor page, including annotation and review completed outside GitHub.
- **Collaboration with professionals.** Work alongside contributors from clinical, imaging, engineering, and life-science disciplines.
- **Hands-on agentic AI experience.** Depending on your role, learn how to test AI-assisted workflows for extracting evidence, tracing findings to their sources, and routing uncertain entries for human review.
- **Publication co-authorship.** Documented scholarly contributions may qualify for co-authorship on resulting publications under the applicable authorship criteria.

## Onboarding

We match applicants to roles based on demonstrated skills and the work available. Onboarding may include a short practical task relevant to the role.

[Express interest in an internship or contribution](https://docs.google.com/forms/d/e/1FAIpQLSfCC5j_AACTROQl6qrzakl0QDgRRI4tC6Z8syIzRBM5D3FvjQ/viewform?usp=publish-editor)
