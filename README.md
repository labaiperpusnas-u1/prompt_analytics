Reproducible Computational Analysis of Instructional Prompts in Bahasa Indonesia

Python 3.9+ Google Colab

This repository contains the complete, deterministic computational pipeline (SEED = 42) accompanying our study on the structural quality and semantic clustering of academic instructional prompts written in Bahasa Indonesia.

The primary deliverable is prompt_quality_q1_analysis.ipynb, an end-to-end Jupyter/Google Colab notebook that reproduces all data cleaning, Structural Prompt Quality Index (SPQI) scoring, unsupervised clustering, hierarchical statistical modeling, and 300-DPI publication figures without external API dependencies.

Repository Contents

File / Folder	Description
prompt_quality_q1_analysis.ipynb	Main executable Jupyter/Google Colab notebook organized into 6 analytical sections.
prompt_quality_q1_analysis.py	Equivalent standalone Python script for CLI execution.
data_prompt.xlsx	Anonymized instructional prompt dataset (38 participants × 5 manuscript sections = 190 raw records).
results_q1/	Output directory automatically created on execution for 300-DPI figures and CSV tables.
Notebook Structure

prompt_quality_q1_analysis.ipynb runs sequentially across six self-contained sections:

Setup, Configuration, and Imports — Configures deterministic random seeding (SEED = 42), detects data_prompt.xlsx automatically (checking /content/data_prompt.xlsx first for Google Colab, then the local working directory), and initializes results_q1/.
Data Cleaning, Exclusion Audit, and 5-Dimension SPQI Scoring — Audits and excludes empty/non-lexical placeholders (id_007_P4, id_007_P5; yielding N = 188 valid prompts across J = 38 participants) and computes the five-dimension Structural Prompt Quality Index (SPQI, 0–15) plus Indonesian-appropriate lexical richness metrics (Guiraud's Root TTR and mean word length).
Hybrid Word + Char-WB TF-IDF, LSA, and Multi-Metric Spherical K-Means Validation — Builds a hybrid word (1–2 gram) and character word-boundary (3–5 gram) TF-IDF matrix (6,782 features), reduces dimensionality via 30-component LSA (61.45% variance explained), and evaluates k = 2..8 using Cosine Silhouette, Calinski-Harabasz, Davies-Bouldin, and 40-resample Bootstrap ARI.
Fit Optimal Spherical K-Means (k = 5), Extract Cluster Terms, and Plot Figures 1–2 — Fits the optimal 5-cluster solution, extracts top discriminative terms per cluster, and renders Figures 1 and 2 inline and to disk.
Hierarchical Statistical Modeling — Estimates exact Maximum Likelihood Linear Mixed-Effects Models (M0–M3) with participant random intercepts, Likelihood Ratio Tests (LRT), ICC, and Nakagawa marginal/conditional , alongside Friedman, Kruskal-Wallis (with Holm-Bonferroni Mann-Whitney post-hoc), and 2,000-resample participant-clustered permutation Chi-square tests.
Publication-Grade SPQI Figures (Figures 3 & 4) and Export — Generates section-level and cluster-level SPQI distributions at 300 DPI and exports processed datasets and validation tables to results_q1/.
Quick Start

Option 1: Google Colab (Recommended)

No extra pip install commands are required; all dependencies are pre-installed in Google Colab.

Open Google Colab and upload prompt_quality_q1_analysis.ipynb (File → Upload notebook).
In the left sidebar (Files icon), upload data_prompt.xlsx to /content/data_prompt.xlsx.
Click Runtime → Run all. All figures will render inline and save to /content/results_q1/.
Option 2: Local Jupyter Environment

# 1. Clone the repository
git clone https://github.com/<username>/<repository-name>.git
cd <repository-name>

# 2. Install minimal scientific Python dependencies
pip install numpy scipy pandas matplotlib seaborn openpyxl jupyter

# 3. Launch the notebook
jupyter notebook prompt_quality_q1_analysis.ipynb
Ensure data_prompt.xlsx is in the same directory as prompt_quality_q1_analysis.ipynb, then run all cells from top to bottom.

Software Requirements & Reproducibility

All statistical estimators (TF-IDF, LSA, Spherical K-Means, validation metrics, exact ML Linear Mixed-Effects Models, and block-permutation tests) are implemented directly in standard scientific Python libraries to guarantee long-term portability and identical numerical outputs across environments:

Python 3.9+
numpy, scipy, pandas, matplotlib, seaborn, openpyxl
Fixed random seed: SEED = 42
Generated Outputs (results_q1/)

Output File	Description
fig1_k_selection.png	Multi-metric cluster validation across k = 2..8 (300 DPI).
fig2_semantic_clusters.png	2D LSA projection of the 5 semantic prompt clusters (300 DPI).
fig3_spqi_by_section.png	SPQI distribution across manuscript sections P1–P5 (300 DPI).
fig4_spqi_by_cluster.png	SPQI distribution across the 5 semantic clusters (300 DPI).
cleaned_scored_clustered_prompts.csv	Analytic dataset (N = 188) with SPQI sub-scores, lexical metrics, and cluster assignments.
cluster_k_validation.csv	Full k = 2..8 cluster validation metrics table.
Verification Benchmarks

Running the notebook on data_prompt.xlsx with SEED = 42 reproduces the following manuscript benchmarks:

Metric	Verified Value
Valid analytical sample	N = 188 prompts (J = 38 participants; 2 placeholders excluded)
Overall SPQI (0–15)	M = 8.43, SD = 3.71, Median = 8.0, IQR = 6.0
Optimal Spherical K-Means (k = 5)	Cosine Silhouette = 0.2119, Bootstrap ARI = 0.8528 ± 0.0734
Null LMM (M0)	ICC = 0.4637
Section LMM (M1)	LRT χ²(4) = 77.70, p = 5.55e-16, R²_m = 0.174, R²_c = 0.681
Cluster LMM (M2)	LRT χ²(4) = 119.19, p < 0.001, R²_m = 0.343, R²_c = 0.726
Full LMM (M3: Cluster | Section)	LRT χ²(4) = 52.69, p = 9.88e-11, ICC = 0.619, R²_c = 0.744
Citation

If you use this notebook or analytical pipeline in your research, please cite:

@article{fatmawati_ali_[year],
  author  = {Fatmawati, Riya and Ali, Irhamni},
  title   = {[Full Manuscript Title]},
  journal = {[Journal Name]},
  year    = {[Year]},
  doi     = {[DOI]}
}
Contact & License

For questions regarding the code or dataset, please contact Irhamni Ali (irhamni@perpusnas.go.id). Code is released under the [MIT / CC-BY-4.0] license.
