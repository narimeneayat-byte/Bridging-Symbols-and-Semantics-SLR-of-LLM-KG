# Bridging Symbols and Semantics: A Systematic Literature Review of Bidirectional Large Language Model–Knowledge Graph Integration

## Abstract

Large Language Models (LLMs) have advanced natural language understanding, yet remain prone to hallucinations, which undermines their reliability in safety-critical scenarios. Knowledge Graphs (KGs) offer a structured, verifiable, and explainable source of factual grounding, while LLMs can in turn help build and maintain KGs. This paper presents a Systematic Literature Review (SLR) of 34 studies published between 2023 and 2025 on bidirectional LLM–KG integration. We introduce a nine-class taxonomy grouped into three paradigms (KG-enhanced LLMs, LLM-assisted KG construction and evolution, and synergistic collaboration), derived with explicit assignment rules and checked by independent double coding of a subset of studies (mean κ = 0.84), and analyse the trade-offs and gaps of each class. We then examine how the classes in which the KG grounds or checks LLM output address hallucination: 15 of the 23 studies analysed report task-level gains over KG-free baselines, but none measures hallucination directly. We also review datasets, domains, LLM usage and evaluation metrics, and propose the Triadic Agentic Framework, a conceptual synthesis of autonomous agents, structured knowledge, and Human-in-the-Loop (HitL) supervision. Overall, this work offers a structured overview of LLM–KG integration, its main approaches, evaluation practices, and open challenges.

**Keywords:** Knowledge Graphs (KGs), Large Language Models (LLMs), Bidirectional LLM–KG Integration, Knowledge Grounded Reasoning, HitL, Hybrid Neuro-Symbolic Systems.

## Authors

**Narimene Ayat**<sup>1,*</sup>, **Fouzi Harrag**<sup>1</sup> and **Nassir Harrag**<sup>2</sup>

<sup>1</sup> LRSD Laboratory, Farhat Abbas University of Setif 1, Setif, 19000, Setif, Algeria.
<sup>2</sup> Department of Biology, University of Farhat Abbas, Setif, Algeria.

<sup>*</sup> Corresponding author: narimene.ayat@univ-setif.dz

## Table of Contents

1. [Overview](#overview)
2. [Repository Structure](#repository-structure)
3. [Folder 1: Search Strategy and Inter-Rater Reliability](#folder-1-search_strategy_and_interrate_reliability)
   - [1-Search-Strings](#1-search-strings)
   - [2-Search-Results](#2-search-results)
   - [3-Includes-Studies](#3-includes-studies)
   - [Dual_Screening_kappa](#dual_screening_kappa)
4. [Folder 2: Map and Networks](#folder-2-map-and-networks)
5. [Supplementary Tables](#supplementary-tables)
6. [Reproducing the Agreement Analysis](#reproducing-the-agreement-analysis)
7. [How to Cite](#how-to-cite)
8. [License](#license)
9. [Contact](#contact)

## Overview

This repository contains the full replication package for the survey entitled *Bridging Symbols and Semantics: A Systematic Literature Review of Bidirectional Large Language Model–Knowledge Graph Integration*.

Its purpose is to provide full transparency and to enable the replication or verification of the search, selection, coding and analysis processes described in the associated publication. All raw data, search queries and result lists are provided in their original forms.

The review followed the PRISMA 2020 reporting guideline and the methodological guidance of Kitchenham and Charters. [Adjust this sentence to match Section 3 of the paper.]

## Repository Structure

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

## Folder 1: Search_Strategy_and_interRate_Reliability

This folder documents the search, the selection and the reliability of the taxonomy coding.

### 1-Search-Strings

**Purpose.** Contains the final search strings (queries) used to query the digital libraries.

**Files.**
- `literature_search_protocol_search_strings.md`: the Boolean query used for each of the five databases, together with the fields searched, the publication-year filter (2023–2025), the search date, and the number of records retrieved per database.

**Format.** The file contains the exact string, including field codes (e.g., `TITLE-ABS-KEY`) and date filters where applied.

### 2-Search-Results

**Purpose.** Stores the raw, unprocessed results exported from each digital library. The distribution of the 518 retrieved records across the five databases is reported here.

**Files.** [List here the exported files, one per database, e.g. `scopus.csv`, `ieee_xplore.csv`, `acm.csv`, `springer.csv`, `web_of_science.csv`; adapt to the actual names and formats.]

### 3-Includes-Studies

**Purpose.** Contains the final set of 34 studies selected for inclusion after the full screening process (title and abstract, then full text).

**Files.** [List here the file(s), e.g. `included_studies.csv`, with the fields extracted from each study.]

### Dual_Screening_kappa

**Purpose.** Contains the data and the script used to assess the reliability of the taxonomy coding. The first author coded all 34 included studies. A second author independently coded a subset of 12 studies (35% of the corpus) along four variables: primary class, direction of information flow, role of the KG, and human involvement.

**Files.**

| File | Description |
|---|---|
| `Study34_tableau_par_etude_first_screening-v2.csv` | Coding of the 34 included studies by the first coder |
| `second_coder_clean.csv` | Independent coding of the 12 double-coded studies by the second coder |
| `kappa.py` | Script computing Cohen's kappa and the list of disagreements |
| `cohens_kappa_results.csv` | Agreement and Cohen's kappa for each variable |
| `disagreement_details.csv` | Detail of the disagreements between the two coders |

**Results.**

| Variable | Agreements | Disagreements | Agreement (%) | Cohen's κ |
|---|---|---|---|---|
| Primary class | 11 | 1 | 91.7 | 0.91 |
| Direction of information flow | 10 | 2 | 83.3 | 0.74 |
| Role of the KG | 10 | 2 | 83.3 | 0.73 |
| Human involvement | 12 | 0 | 100.0 | 1.00 |
| **Mean (4 variables)** | | | | **0.84** |

The statistics are computed on the independent codings, before the consensus step. The five disagreements concern three studies (BEAR, BNKG and GraphCheck) and were resolved by discussion among the authors. The remaining 22 studies were coded by the first author only, and their classifications were reviewed and discussed among the authors.

## Folder 2: Map and Networks

**Purpose.** Contains the data and the description of the pipeline used to produce the figure on the geographic distribution and international collaboration patterns of the analysed studies.

**Files.**

| File | Description |
|---|---|
| `country_collaboration_counts_standard.csv` | Number of studies and of collaborations per country |
| `datamap.csv` | Data of the geographic map |
| `map.txt` | Input of the map |
| `network.txt` | Input of the collaboration network |
| `data_visualization_pipeline.md` | Description of the pipeline used to build the figures |

## Supplementary Tables

| Table | File | Description |
|---|---|---|
| S1 | `table_s1_tableau_domain_transferability.csv` | Application domains and transferability of the included studies |
| S2 | `table_s2_beyond_accuracy_per_study_expanded.csv` | Dimensions beyond accuracy, per study |
| S3 | `Table_S3_Design_Space_Coding.csv` | Detailed coding of the design space of the taxonomy |
| S4 | `Table_S4_Primary_Secondary_Classes.csv` | Primary and secondary class of each of the 34 studies |
| S5 | `table_S5_hallucination_evidence.csv` | Evidence levels (A to D) for the effectiveness against hallucination, per study |

## Reproducing the Agreement Analysis

```bash
cd Search_Strategy_and_interRate_Reliability/Dual_Screening_kappa
python kappa.py
```

**Requirements.** [Python version and packages, e.g. `pandas`, `scikit-learn`.]

## How to Cite

[Authors. *Bridging Symbols and Semantics: A Systematic Literature Review of Bidirectional Large Language Model–Knowledge Graph Integration*. Journal, year. DOI.]

## License

[Data: CC BY 4.0. Code: MIT. Adapt to your choice.]

## Contact

Narimene Ayat, LRSD Laboratory, Farhat Abbas University of Setif 1, Algeria. [email]
