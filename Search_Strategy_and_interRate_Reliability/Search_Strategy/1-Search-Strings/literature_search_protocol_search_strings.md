# Literature Search Protocol and Query Strings

This document outlines the Boolean search strategy and the exact query strings executed across each scientific database for the **2023–2025** publication period.

## 1. Conceptual Structure and Term Groups

The Boolean queries were constructed by combining distinct concept groups using the logical operator `AND`, while synonyms and related terms within each group were linked using the `OR` operator.

* **Group 1 — Large Language Models (LLM):**
  `"large language model"`, `"LLM"`, `"large language models"`, `"LLMs"`, `"foundation model"`, `"generative AI"`, `"GPT"`, `"LLaMA"`, `"BERT"`

* **Group 2 — Knowledge Graphs (KG):**
  `"knowledge graph"`, `"KG"`, `"knowledge graphs"`, `"KGs"`, `"knowledge base"`, `"ontology"`, `"semantic network"`, `"linked data"`, `"graph database"`

* **Group 3 — Sub-tasks and Application Domains:**
  `"knowledge graph"`, `"KG"`, `"knowledge base"`, `"ontology"`, `"entity extraction"`, `"ontology creation"`, `"event detection"`, `"multi-hop reasoning"`, `"knowledge maintenance"`, `"fact-checking"`, `"human-in-the-loop"`

## 2. Summary of Retrieved Records by Database (Table A)

| Database | Search Date | Fields Searched | Filters Applied | Records Retrieved | 
| ----- | ----- | ----- | ----- | ----- | 
| **Springer Digital Library** | Nov 15, 2026 | Title, Abstract | Publication years: 2023–2025 | **162** | 
| **ScienceDirect** | Nov 15, 2026 | Title, Abstract | Publication years: 2023–2025 | **119** | 
| **IEEE Xplore** | Nov 15, 2026 | Title, Abstract, Keywords | Publication years: 2023–2025 | **43** | 
| **ACL Anthology** *(via Google Scholar)* | Nov 16, 2026 | Title, Abstract, Keywords | Publication years: 2023–2025 | **29** | 
| **Google Scholar** | Nov 16, 2026 | Full Text / Metadata | Publication years: 2023–2025 | **165** | 
| **Total Raw Records** | — | — | — | **518** | 

## 3. Per-Database Query Strings

### 3.1. Springer Digital Library

* **Search date:** November 15, 2026

* **Fields searched:** Title, Abstract

* **Filters applied:** Publication years 2023–2025

* **Records retrieved:** 162

* **Exact query string:**

```
("LLM reasoning" OR "prompt engineering" OR "prompting" OR "multi-hop reasoning" OR "chain-of-thought" OR "CoT" OR "retrieval-augmented generation" OR "integration" OR "knowledge-augmented" OR "KG-enhanced")
AND
("knowledge graph" OR "KG" OR "knowledge graphs" OR "KGs" OR "knowledge base" OR "ontology")
AND
("large language model" OR "LLM" OR "large language models" OR "LLMs" OR "generative AI" OR "GPT" OR "LLaMA" OR "BERT")
```

### 3.2. ScienceDirect

* **Search date:** November 15, 2026

* **Fields searched:** Title, Abstract

* **Filters applied:** Publication years 2023–2025 

* **Records retrieved:** 119

* **Methodological note:** ScienceDirect enforces a strict limit of 8 Boolean connectors (`AND`, `OR`, `NOT`) per search field, does not support wildcards (`*`), and automatically handles plural forms. The syntax was adapted and corrected accordingly to comply with these constraints.

* **Exact query string (corrected syntax):**

```
("Human-in-the-Loop" OR "Fact-checking" OR "Expert validation" OR "Trustworthy AI")
AND ("Knowledge Graph")
AND ("LLM")
```

### 3.3. IEEE Xplore

* **Search date:** November 15, 2026

* **Fields searched:** Title, Abstract, Keywords

* **Filters applied:** Publication years 2023–2025

* **Records retrieved:** 43

* **Exact query string:**

```
("large language model" OR "LLM" OR "large language models" OR "LLMs" OR "generative AI" OR "GPT" OR "LLaMA" OR "BERT")
AND
("knowledge graph" OR "KG" OR "knowledge graphs" OR "KGs" OR "knowledge base" OR "ontology" OR "knowledge maintenance" OR "web-based updating" OR "knowledge updating" OR "knowledge editing" OR "dynamic knowledge graph" OR "scalability")
```

### 3.4. ACL Anthology (via Google Scholar)

* **Search date:** November 16, 2026

* **Fields searched:** Title, Abstract, Keywords

* **Filters applied:** Publication years 2023–2025

* **Records retrieved:** 29

* **Methodological note:** Because the native ACL Anthology interface does not support complex Boolean searches, the domain-restriction operator `site:aclanthology.org` was combined with an external search engine (Google Scholar) by executing three distinct sub-queries:

* **Exact query strings:**

```
site:aclanthology.org "Knowledge maintenance" "Knowledge Graph" "LLM"
site:aclanthology.org "Web-based updating" "Knowledge Graph" "LLM"
site:aclanthology.org "Scalability" "Knowledge Graph" "LLM"
```

### 3.5. Google Scholar

* **Search date:** November 16, 2026

* **Filters applied:** Publication years 2023–2025

* **Records retrieved:** 165

* **Methodological note:** Since Google Scholar silently truncates queries exceeding 256 characters or containing excessive nested `OR` operators, the search was split into three simple sub-queries using quotation marks for exact phrases:

* **Exact query strings:**

```
"Entity extraction" "Knowledge Graph" ("LLM" OR "Large Language Model")
"Ontology creation" "Knowledge Graph" ("LLM" OR "Large Language Model")
"Event detection" "Knowledge Graph" ("LLM" OR "Large Language Model")
```
