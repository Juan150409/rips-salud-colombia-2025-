# Colombia Health Events 2025 (RIPS) — Analytics & Data Quality

Exploratory, statistical, and geospatial analytics project auditing **415,154 official RIPS health service records** in Colombia enriched with WHO **CIE-10** clinical metadata. Developed as the Module 1 capstone project for the **Machine Learning & Data Science Diploma — Universidad Nacional de Colombia (2026)**.

## Key Highlights & Findings
- **Data Quality & Auditing:**
  - Enriched `415,154` raw records (`44.3 MB`) with WHO CIE-10 reference metadata (contagiousness, chronicity, expected mortality tier).
  - Identified and removed **54,422 redundant exact duplicate rows (13.11%)**, verifying that critical clinical distributions remained intact.
  - Isolated **19 missing records (0.0046%)** concentrated in Buenaventura (Valle del Cauca) and removed **1 corrupt CIE-10 code**.
- **Epidemiological Insights:**
  - **73.35%** of recorded events correspond to **chronic conditions**; **96.43%** are non-contagious.
  - Top diagnoses: Essential Hypertension **`I10X` (11.92%)**, Type 2 Diabetes **`E119` (2.54%)**, and Prostate Hyperplasia **`N40X` (1.29%)**.
- **Statistical Validation:**
  - Chi-square & Cramér's V confirmed strong associations: `GRUPO` vs `CRONICA` (**V = 0.857**), `GRUPO` vs `CONTAGIOSA` (**V = 0.78**).
  - 95% CIs showed overall mortality mean **`1.874` (1.871–1.878)** and chronic vs non-chronic mortality gap of **`+0.566` (0.559–0.573)**.
  - Properly diagnosed **perfect separation** in logistic regression across 5 of 22 CIE-10 groups.
- **Geospatial & Interactive Visualization:** Static charts, interactive Plotly bubble plots, and GeoPandas choropleth maps highlighting urban concentration and territorial hotspots.

## Repository Contents
- `Proyecto_Consolidado_Eventos_Salud_2025.ipynb` — Consolidated notebook (Phases 1–4).
- `Visualización y Entrega Final — Eventos en Salud 2025 (RIPS Colombia).pptx` — Executive visualization deck.

## Tech Stack
`Python` · `Pandas` · `NumPy` · `SciPy` · `Statsmodels` · `GeoPandas` · `Plotly` · `Matplotlib` · `Seaborn`

## Data Source
Official Colombian Ministry of Health / Open Data portal (`datos.gov.co`) — *Eventos en Salud 2025 (RIPS)* (raw `.xlsx` omitted from repo due to size).

## Authors
Collaborative project (Universidad Nacional de Colombia — ML & DS Diploma, 2026):
- **Juan David Tulande Gutiérrez** — [LinkedIn](https://www.linkedin.com/in/juan-david-tulande-gutierrez-509495267)
- Diana Celia Zambrano Pinto
- Jesús David Escobar Dizz
