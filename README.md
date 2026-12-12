# Network Analysis Project

> Social Network Analysis & Machine Learning on the ENGB Twitch friendship graph — a **"Before vs. After SNA"** study of whether network structure improves node classification.

<p align="center">
  <a href="https://github.com/Youssef-amr-TheSoloDev/Network-Analysis-Project"><img src="https://img.shields.io/github/last-commit/Youssef-amr-TheSoloDev/Network-Analysis-Project?style=flat-square&color=4a90e2" alt="Last commit"/></a>
  <a href="https://github.com/Youssef-amr-TheSoloDev/Network-Analysis-Project/issues"><img src="https://img.shields.io/github/issues/Youssef-amr-TheSoloDev/Network-Analysis-Project?style=flat-square&color=ff6b6b" alt="Issues"/></a>
  <a href="https://github.com/Youssef-amr-TheSoloDev/Network-Analysis-Project/forks"><img src="https://img.shields.io/github/forks/Youssef-amr-TheSoloDev/Network-Analysis-Project?style=flat-square&color=51cf66" alt="Forks"/></a>
  <a href="https://github.com/Youssef-amr-TheSoloDev/Network-Analysis-Project/stargazers"><img src="https://img.shields.io/github/stars/Youssef-amr-TheSoloDev/Network-Analysis-Project?style=flat-square&color=fcc419" alt="Stars"/></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"/></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/R-igraph-226666?style=for-the-badge&logo=r&logoColor=white" alt="R igraph"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/NetworkX-226666?style=for-the-badge&logo=python&logoColor=white" alt="NetworkX"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="scikit-learn"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter"/>
</p>

---

## Table of Contents
<details>
  <summary>Click to expand</summary>

- [Network Analysis Project](#network-analysis-project)
  - [Table of Contents](#table-of-contents)
  - [About the Project](#about-the-project)
  - [The Core Question: Before vs. After SNA](#the-core-question-before-vs-after-sna)
  - [Dataset](#dataset)
  - [Tech Stack](#tech-stack)
  - [Repository Structure](#repository-structure)
  - [Part A: Social Network Analysis](#part-a-social-network-analysis)
  - [Part B: Machine Learning](#part-b-machine-learning)
  - [Results \& Key Insights](#results--key-insights)
    - [Model performance (held-out test set)](#model-performance-held-out-test-set)
    - [Key insights](#key-insights)
  - [Visualizations](#visualizations)
  - [Getting Started](#getting-started)
    - [Prerequisites](#prerequisites)
    - [Run the analysis](#run-the-analysis)
    - [Reproducing the ML results](#reproducing-the-ml-results)
  - [Report Sections](#report-sections)
  - [Team](#team)
  - [Contributing](#contributing)
  - [License](#license)
  - [Author](#author)
</details>

---

## About the Project

This repository contains the code, analysis, and final report for the **Introduction to Social Networks Final Project**. The goal is to apply **Social Network Analysis (SNA)** to a real-world Twitch friendship dataset and measure how much network structure helps explain user relationships using **Machine Learning (ML)**.

The project is built around a **"Before vs. After SNA"** comparison:

* **Before SNA:** models trained on raw node attributes only.
* **After SNA:** the same models augmented with network-derived features (centrality, community membership, clustering, and more).

The honest headline? **Network structure did not produce a measurable gain** — a null result we document transparently with paired statistical tests. See [Results & Key Insights](#results--key-insights).

## The Core Question: Before vs. After SNA

Does adding network-derived features improve our ability to predict whether a Twitch streamer uses explicit language (`mature`)?

| Phase | Focus | Tools |
|-------|-------|-------|
| **Part A — SNA** | Explore and quantify the social structure: centrality, clustering, community detection | R (`igraph`) |
| **Part B — ML** | Binary node classification, before vs. after network features | Python (`scikit-learn`, `NetworkX`) |

## Dataset

**ENGB Twitch Social Network** — a mutual-friendship graph of Twitch streamers.

| Metric | Value |
|--------|-------|
| Nodes (users) | 7,126 |
| Edges (mutual friendships) | 35,324 |
| Average degree | ≈ 9.9 |
| Degree range | 1 – 720 |
| Components | 1 (fully connected) |
| Target classes | `mature` ∈ {False, True} |
| Node attributes | 3,170 binary features + `days`, `views`, `partner` |

The network is **undirected**, **unweighted**, and **not bipartite**, with small-world properties. Additional language subgraphs (PTBR, FR, RU, DE, ES) are available under `data/twitch/`.

## Tech Stack

| Layer | Tools |
|-------|-------|
| **Part A — SNA** | R, `igraph` (no Python for Part A) |
| **Part B — ML** | Python, `scikit-learn`, `NetworkX` |
| **Data wrangling** | `pandas`, `numpy`, base R / `tidyverse` |
| **Visualization** | R plotting libraries, `matplotlib`, `seaborn` |
| **Experiment tracking** | Jupyter notebooks, R scripts |

## Repository Structure

```text
Network-Analysis-Project/
├── data/
│   └── twitch/              # ENGB, PTBR, FR, RU, DE, ES graphs + processed features
├── notebooks/               # Analysis notebooks & scripts
│   ├── 01_data_profiling.R
│   ├── 02_network_analysis.R
│   ├── 03_community_detection.R
│   ├── 04_advanced_centrality_metrics.R
│   ├── run_cleaning_pipeline.R
│   └── PartB_ML.ipynb       # ML before/after SNA
├── src/                     # Modular scripts
│   ├── twitch_preprocessing_pipeline.R
│   ├── centrality_metrics.R
│   └── after_sna_feature_engineering.py
├── images/                  # Generated plots & figures
├── reports/                 # Section reports + final PDF report
├── requirements.txt         # Python dependencies
├── renv.lock                # R package lockfile
├── Network-Analysis-Project.Rproj
└── README.md
```

## Part A: Social Network Analysis

Exploration and quantification of the social structure using network metrics.

* **Graph representation** — adjacency matrix, edge lists, adjacency lists
* **Basic metrics** — node degree, average degree, connectivity, graph properties
* **Advanced metrics** — Degree, Betweenness, Closeness centrality, PageRank, clustering coefficients
* **Community detection** — modularity-based community algorithms
* **Visualizations** — network overview and centrality distribution plots

All of Part A is implemented in **R with `igraph`**.

## Part B: Machine Learning

**Task:** binary node classification — predict whether a Twitch streamer uses explicit language (`mature=True` is the positive class).

**Feature sets:**

| Condition | Inputs |
|---------|--------|
| **Before SNA** | 3,170 binary node attributes + `days`, `views`, `partner` |
| **After SNA** | Before-SNA inputs + `degree`, `degree_centrality`, `betweenness_centrality`, `closeness_centrality`, `pagerank`, `clustering_coefficient`, `community_id` |

**Experimental setup:**

* One stratified **80/20 train/test split** (`random_state=42`): 5,700 train / 1,426 test nodes
* **5-fold stratified cross-validation** on training data only
* Candidate models: **Logistic Regression** vs **Random Forest**
* Selection criterion: mean cross-validated positive-class F1
* **Selected model:** Logistic Regression (`C=0.1`, no class weighting) — CV F1 **0.6482 ± 0.0124**
* Random Forest kept as comparison (0.6311 ± 0.0159)
* Leakage controls: fixed shared split, preprocessing inside pipelines, test set held out

## Results & Key Insights

### Model performance (held-out test set)

| Model | Feature Set | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Logistic Regression | Before SNA | 0.5968 | 0.6201 | 0.6735 | 0.6457 | 0.6325 |
| Logistic Regression | After SNA | **0.6038** | 0.6279 | 0.6722 | **0.6493** | 0.6379 |
| Random Forest | Before SNA | 0.5996 | 0.6332 | 0.6324 | 0.6328 | 0.6473 |
| Random Forest | After SNA | 0.6066 | **0.6456** | 0.6183 | 0.6316 | **0.6489** |
| Majority baseline | — | *0.5456* | *0.5456* | *1.0000* | *0.7060* | — |

### Key insights

1. **No measurable gain from network structure.** Adding the seven SNA features changes accuracy by +0.70 points for both models; F1 moves +0.36 (LR) and −0.11 (RF). Paired McNemar tests find no significant difference (p = 0.363, p = 0.563), and every change is smaller than the ±2.5-point 95% CI of a single split. The honest conclusion is a **null result**, not a small improvement.
2. **Both models beat the baseline modestly** — +5.4 to 6.1 accuracy points over the majority class, ROC-AUC 0.63–0.65. The baseline's high F1 is an artefact of predicting only the majority class.
3. **Model choice depends on the criterion:** Logistic Regression wins on accuracy and positive-class F1; Random Forest on ROC-AUC. On the held-out set they are statistically indistinguishable (McNemar p = 0.859).

Full evaluation: [`reports/Section_Eight_Evaluation.md`](reports/Section_Eight_Evaluation.md) · code: [`notebooks/PartB_ML.ipynb`](notebooks/PartB_ML.ipynb)

## Visualizations

<table>
  <tr>
    <td><b>Network overview</b></td>
    <td><b>Degree distribution</b></td>
    <td><b>Communities</b></td>
  </tr>
  <tr>
    <td><img src="images/ENGB_network_overview.png" width="100%"/></td>
    <td><img src="images/ENGB_degree_distribution.png" width="100%"/></td>
    <td><img src="images/ENGB_communities.png" width="100%"/></td>
  </tr>
  <tr>
    <td><b>Centrality: Degree</b></td>
    <td><b>Centrality: Betweenness</b></td>
    <td><b>Centrality: Closeness</b></td>
  </tr>
  <tr>
    <td><img src="images/ENGB_degree_centrality_distribution.png" width="100%"/></td>
    <td><img src="images/ENGB_betweenness_distribution.png" width="100%"/></td>
    <td><img src="images/ENGB_closeness_distribution.png" width="100%"/></td>
  </tr>
  <tr>
    <td><b>PageRank</b></td>
    <td><b>Clustering coefficient</b></td>
    <td><b>ROC curves</b></td>
  </tr>
  <tr>
    <td><img src="images/ENGB_pagerank_distribution.png" width="100%"/></td>
    <td><img src="images/ENGB_clustering_coefficient_distribution.png" width="100%"/></td>
    <td><img src="images/section8_roc_curves.png" width="100%"/></td>
  </tr>
</table>

## Getting Started

### Prerequisites

**For Part B (Python):**

```bash
# Clone the repository
git clone https://github.com/Youssef-amr-TheSoloDev/Network-Analysis-Project.git
cd Network-Analysis-Project

# Install Python dependencies
pip install -r requirements.txt
```

**For Part A (R):**

```r
# Restore the R environment from the lockfile
renv::restore()
```

### Run the analysis

* **Part A:** Run the R notebooks in `notebooks/` in order: `01` → `04`, plus `run_cleaning_pipeline.R`.
* **Part B:** Open and run `notebooks/PartB_ML.ipynb`.

### Reproducing the ML results

1. Ensure `data/twitch/ENGB/processed/` contains the cleaned baseline and After-SNA tables.
2. Run `notebooks/PartB_ML.ipynb` — it reuses the saved stratified split and reports final held-out metrics.

## Report Sections

| Section | Title |
|---------|-------|
| Section 1 | Problem Statement |
| Section 2 | Data & Preprocessing |
| Section 3 | Network Foundations |
| Section 4 | Advanced Centrality |
| Section 5 | Report |
| Section 6 | After-SNA Features |
| Section 7 | ML Model Selection & Setup |
| Section 8 | Evaluation |
| Section 9 | Analytical Narrative |

Full report: [`reports/Project.Report.+.Twitch.Social.Networks.pdf`](reports/Project.Report.+.Twitch.Social.Networks.pdf)

## Team

**Group members:** Fadynaaim15, Abdulluh11235, fadymelad-12, ZeeeeCS, Abdallah-M-Rashad, mandoghazal, ezz-eldin-emad, Adel-Maher, TLMostafa1650

## Contributing

Contributions are welcome! Please open an issue or submit a pull request. For major changes, open an issue first to discuss what you'd like to change.

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a pull request

## License

Distributed under the **MIT License**. See [`LICENSE`](LICENSE) for more information.

## Author

**Youssef Amr | TheSoloDev**  
[GitHub](https://github.com/Youssef-amr-TheSoloDev)

---

<p align="center">
  Made with ♥ for the Introduction to Social Networks course project.
</p>
