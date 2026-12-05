# Bridging Symbols and Semantics: A Systematic Literature Review of Bidirectional Large Language Model–Knowledge Graph Integration

## 📄 Abstract

Large Language Models (LLMs) have advanced natural language understanding, yet remain prone to hallucinations, which undermines their reliability in safety-critical scenarios. Knowledge Graphs (KGs) offer a structured, verifiable, and explainable source of factual grounding, while LLMs can in turn help build and maintain KGs. This paper presents a Systematic Literature Review (SLR) of 34 studies published between 2023 and 2025 on bidirectional LLM–KG integration.

📌 We introduce a nine-class taxonomy grouped into three paradigms (KG-enhanced LLMs, LLM-assisted KG construction and evolution, and synergistic collaboration), derived with explicit assignment rules and checked by independent double coding of a subset of studies (mean κ = 0.84), and analyse the trade-offs and gaps of each class. We then examine how the classes in which the KG grounds or checks LLM output address hallucination: 15 of the 23 studies analysed report task-level gains over KG-free baselines, but none measures hallucination directly. We also review datasets, domains, LLM usage and evaluation metrics, and propose the Triadic Agentic Framework, a conceptual synthesis of autonomous agents, structured knowledge, and Human-in-the-Loop (HitL) supervision. Overall, this work offers a structured overview of LLM–KG integration, its main approaches, evaluation practices, and open challenges.

**Keywords:** Knowledge Graphs (KGs), Large Language Models (LLMs), Bidirectional LLM–KG Integration, Knowledge Grounded Reasoning, HitL, Hybrid Neuro-Symbolic Systems.

## ✍️ Authors

**Narimene Ayat**<sup>1,*</sup>, **Fouzi Harrag**<sup>1</sup> and **Nassir Harrag**<sup>2</sup>

<sup>1</sup> LRSD Laboratory, Farhat Abbas University of Setif 1, Setif, 19000, Setif, Algeria.
<sup>2</sup> Department of Biology, University of Farhat Abbas, Setif, Algeria.

<sup>*</sup> Corresponding author: narimene.ayat@univ-setif.dz

## 📖 Table of Contents

- [🔍 Overview](#overview)
- [🌳 Repository Structure](#repository-structure)
- [🗃️ Folder Details](#folder-details)
  - [📁 Search_Strategy_and_interRate_Reliability](#search-folder)
    - [1-Search-Strings](#1-search-strings)
    - [2-Search-Results](#2-search-results)
    - [3-Includes-Studies](#3-includes-studies)
    - [Dual_Screening_kappa](#dual-screening-kappa)
  - [🗺️ Map and networks](#map-and-networks)
  - [📊 Supplementary tables](#supplementary-tables)
- [🔁 How to Reproduce the Results](#how-to-reproduce-the-results)
- [📦 Requirements / Dependencies](#requirements--dependencies)
- [⚖️ License](#license)
- [🙏 Acknowledgments](#acknowledgments)
- [✉️ Contact](#contact)

<a id="overview"></a>
## 🔍 Overview

This repository contains the full replication package for the survey entitled:

**"Bridging Symbols and Semantics: A Systematic Literature Review of Bidirectional Large Language Model–Knowledge Graph Integration"**

The purpose of this package is to provide full transparency and to enable the replication or verification of the search, selection, coding and analysis processes described in the associated publication. All raw data, search queries and result lists are provided in their original forms.

**Scope of the review.** The study explores the integration of LLMs and KGs as a means of addressing key limitations of current language models. It focuses on three integration paradigms: (i) *KG-augmented LLMs*, in which KGs serve as structured knowledge sources that support reasoning, improve factual consistency and enhance interpretability; (ii) *LLM-enhanced KGs*, in which LLMs facilitate KG construction, enrichment and contextualisation through knowledge extraction, refinement and generation; and (iii) *bidirectional and synergistic integration*, which establishes iterative feedback mechanisms between LLMs and KGs.

**Methodology.** To ensure methodological rigour, transparency and reproducibility, the review follows the guidelines of Kitchenham and Charters for systematic literature reviews, with the reporting process aligned with the PRISMA 2020 framework. The synthesis is descriptive and bibliometric: descriptive statistics summarise the frequency and distribution of studies across the identified categories, and bibliometric analysis examines publication trends and patterns.

<a id="repository-structure"></a>
## 🌳 Repository Structure

The repository is organised into two folders and five supplementary tables in `.csv` format.

```
.
├── Search_Strategy_and_interRate_Reliability/
│   ├── Search_Strategy/
│   │   ├── 1-Search-Strings/
│   │   ├── 2-Search-Results/
│   │   └── 3-Includes-Studies/
│   └── Dual_Screening_kappa/
│       ├── Study34_tableau_par_etude_first_screening-v2.csv
│       ├── second_coder_clean.csv
│       ├── kappa.py
│       ├── cohens_kappa_results.csv
│       └── disagreement_details.csv
├── Map and networks/
│   ├── country_collaboration_counts_standard.csv
│   ├── data_visualization_pipeline.md
│   ├── datamap.csv
│   ├── map.txt
│   └── network.txt
├── table_s1_tableau_domain_transferability.csv
├── table_s2_beyond_accuracy_per_study_expanded.csv
├── Table_S3_Design_Space_Coding.csv
├── Table_S4_Primary_Secondary_Classes.csv
├── table_S5_hallucination_evidence.csv
└── README.md
```

<a id="folder-details"></a>
## 🗃️ Folder Details

<a id="search-folder"></a>
### 📁 Search_Strategy_and_interRate_Reliability

This folder documents the search, the selection and the reliability of the taxonomy coding.

<a id="1-search-strings"></a>
#### 🔎 1-Search-Strings

**Purpose:** contains the final search strings (queries) used to query the digital libraries.

**Files:**
- `literature_search_protocol_search_strings.md`: the Boolean query used for each of the five databases, with the fields searched, the publication-year filter (2023–2025), the search date and the number of records retrieved per database.

**Format:** the file contains the exact strings, including field codes and date filters where applied.

<a id="2-search-results"></a>
#### 🗄️ 2-Search-Results

**Purpose:** stores the raw, unprocessed results exported from each digital library. The distribution of the 518 retrieved records across the five databases is reported here.

**Files:**

- `acl_anthology.ris`
- `ieee_xplore.ris`
- `scholar.bib`
- `sciencedirect.ris`
- `springer.csv`

**Note:** these files are stored as-is to ensure data provenance.

<a id="3-includes-studies"></a>
#### ✅ 3-Includes-Studies

**Purpose:** contains the final set of 34 studies selected for inclusion after the full screening process (title and abstract, then full text).

**Files:** 
`included_34_papers` 

<a id="dual-screening-kappa"></a>
#### 🤝 Dual_Screening_kappa

**Purpose:** contains the data and the script used to assess the reliability of the taxonomy coding. The first author coded all 34 included studies. A second author independently coded a subset of 12 studies (35% of the corpus) along four variables: primary class, direction of information flow, role of the KG, and human involvement.

| File | Description |
|---|---|
| `Study34_tableau_par_etude_first_screening-v2.csv` | Coding of the 34 included studies by the first coder |
| `second_coder_clean.csv` | Independent coding of the 12 double-coded studies by the second coder |
| `kappa.py` | Script computing Cohen's kappa and the list of disagreements |
| `cohens_kappa_results.csv` | Agreement and Cohen's kappa for each variable |
| `disagreement_details.csv` | Detail of the disagreements between the two coders |

**Results:**

| Variable | Agreements | Disagreements | Agreement (%) | Cohen's κ |
|---|---|---|---|---|
| Primary class | 11 | 1 | 91.7 | 0.91 |
| Direction of information flow | 10 | 2 | 83.3 | 0.74 |
| Role of the KG | 10 | 2 | 83.3 | 0.73 |
| Human involvement | 12 | 0 | 100.0 | 1.00 |
| **Mean (4 variables)** | | | | **0.84** |

The statistics are computed on the independent codings, before the consensus step. The five disagreements concern three studies (BEAR, BNKG and GraphCheck) and were resolved by discussion among the authors. The remaining 22 studies were coded by the first author only, and their classifications were reviewed and discussed among the authors.

<a id="map-and-networks"></a>
### 🗺️ Map and networks

**Purpose:** contains the data and the description of the pipeline used to produce the figure on the geographic distribution and international collaboration patterns of the analysed studies.

| File | Description |
|---|---|
| `country_collaboration_counts_standard.csv` | Number of studies and of collaborations per country |
| `datamap.csv` | Data of the geographic map |
| `map.txt` | Input of the map |
| `network.txt` | Input of the collaboration network |
| `data_visualization_pipeline.md` | Description of the pipeline used to build the figures |

<a id="supplementary-tables"></a>
### 📊 Supplementary tables

| Table | File | Description |
|---|---|---|
| S1 | `table_s1_tableau_domain_transferability.csv` | Application domains and transferability of the included studies |
| S2 | `table_s2_beyond_accuracy_per_study_expanded.csv` | Dimensions beyond accuracy, per study |
| S3 | `Table_S3_Design_Space_Coding.csv` | Detailed coding of the design space of the taxonomy |
| S4 | `Table_S4_Primary_Secondary_Classes.csv` | Primary and secondary class of each of the 34 studies |
| S5 | `table_S5_hallucination_evidence.csv` | Evidence levels (A to D) for the effectiveness against hallucination, per study |

<a id="how-to-reproduce-the-results"></a>
## 🔁 How to Reproduce the Results

To fully reproduce the search, selection and coding processes:

 **Run the queries.** Copy the strings from `1-Search-Strings/` into the advanced search interfaces of the respective digital libraries, using the same date range and filters.


<a id="requirements--dependencies"></a>
## 📦 Requirements / Dependencies

- To view `.bib` and `.ris` files, a reference manager (e.g., Zotero, Mendeley, JabRef) is recommended.
- To view `.csv` files, a spreadsheet viewer (e.g., Microsoft Excel, Google Sheets, LibreOffice Calc) is required.
- To run `kappa.py`: Python  and the packages ( `pandas`, `scikit-learn`).

<a id="how-to-cite"></a>
## 📚 How to Cite


<a id="license"></a>
## ⚖️ License



<a id="acknowledgments"></a>
## 🙏 Acknowledgments

We acknowledge all the authors of the primary studies included in this survey.

<a id="contact"></a>
## ✉️ Contact

Narimene Ayat, LRSD Laboratory, Farhat Abbas University of Setif 1, Algeria. narimene.ayat@univ-setif.dz;
