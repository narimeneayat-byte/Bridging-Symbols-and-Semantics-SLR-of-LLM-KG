# Geographic & Collaboration Network Visualization Pipeline

This document outlines the step-by-step methodology used to generate the geographic distribution map and the international collaboration network from our bibliographic dataset.

## 1. Geographic Map Visualization (Datawrapper)

To visualize the geographic distribution and publication volume per country, we used **Datawrapper**:

1. **Data Preparation:**

   * From our primary dataset (`country_collaboration_counts_excel.csv`), we extracted the list of countries along with their total collaboration/publication counts.

   * Country names were standardized (e.g., uniform capitalization and consistent naming conventions) to ensure accurate geocoding.

2. **Map Creation:**

   * Opened the **Datawrapper** web application and selected **New Map** $\rightarrow$ **Choropleth map** (World map).

   * Copied and pasted only the two relevant columns (**Country** and **Count**) into the Datawrapper data table.

   * Configured the color palette, legend, and tooltips to reflect the document count per country, then exported the final visualization.

## 2. Collaboration Network Visualization (VOSviewer)

To analyze and visualize co-authorship relationships between countries, we used **VOSviewer**:

1. **Data Structuring & Cleaning:**

   * Compiled the master spreadsheet (`datamap.xlsx`) mapping each paper reference ID (`paperid`, corresponding to the citation number in our paper) to its corresponding countries and co-authorship list (`Type of Collaboration`).

   * Standardized country names (e.g., merging case variants such as `china` and `China`) and unified all delimiters into semicolons (`;`).

2. **Generating VOSviewer Input Files:**

   * From `datamap.xlsx`, we extracted two tab-delimited text files required by VOSviewer:

     * **`map.txt` (Nodes file):** Contains the unique identifier (`id`), the country name (`label`), and the total number of documents (`weight<Documents>`), which determines the size of each node.

     * **`network.txt` (Edges file):** Contains pairs of collaborating country IDs (`id_1`, `id_2`) and their co-occurrence frequency (`link strength`), which determines the thickness of the connecting lines.

3. **Network Generation in VOSviewer:**

   * Launched **VOSviewer** and clicked **Create...** in the left panel.

   * Selected **Create a map based on network data** $\rightarrow$ **Next**.

   * Under the **VOSviewer** tab, loaded `map.txt` into the **Map file** field and `network.txt` into the **Network file** field.

   * Clicked **Next** through the configuration steps (ensuring all clusters/disconnected components were retained) and clicked **Finish** to generate the interactive collaboration network.