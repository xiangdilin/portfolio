# DL's Portfolio

Welcome! I'm Dakota Lin, an M.S. student at **Stanford University Institute for Computational and Mathematical Engineering (ICME)** graduating in 2028, with a background in applied mathematics, machine learning, and computational research.

My work combines mathematical methods with practical computational tools to extract patterns from complex datasets and build interpretable solutions. This repository showcases selected projects spanning machine learning, natural language processing, network analysis, image processing, remote sensing, and data-driven modeling.

It also includes interactive web applications I built out of personal interest and for my own use.

## Projects

> **Research & coursework.** Each project includes a full writeup (PDF), and some include code.

| # | Project | Area | Key Methods |
|---|---------|------|-------------|
| 1 | [Mapping Global Aquaculture Ponds](#1-mapping-aquaculture-ponds-with-satellite-imagery-and-machine-learning) | Remote Sensing · Geospatial ML | Sentinel-1/2, AlphaEarth, Random Forest, LightGBM, Spatial Cross-Validation |
| 2 | [AI for Justice: Analyzing Wrongful Convictions with LLMs and Matrix Factorization](#2-ai-for-justice-analyzing-wrongful-convictions-with-llms-and-matrix-factorization) | NLP · Applied Machine Learning | Kernel SSNMF, LLM Embeddings, Dimensionality Reduction, SVM |
| 3 | [Machine Learning Analysis of Lyme Disease Data](#3-machine-learning-analysis-of-lyme-disease-data) | Health ML · Network Analysis | NMF, Anomaly Detection, Community Detection |
| 4 | [Predicting Health Insurance Premiums](#4-predicting-health-insurance-premiums--regression-modeling--feature-selection) | Regression · Feature Selection | Lasso, RFE, SVR, Neural Networks, Clustered Linear Regression |
| 5 | [Temporal Avian Contact Networks](#5-temporal-avian-contact-networks--community-detection--epidemic-simulation) | Network Science | Louvain, Leiden, WSSNMTF, Epidemic Simulation |
| 6 | [Artificial Painting Toolbox](#6-artificial-painting-toolbox--image-processing-in-matlab) | Image Processing | Histogram Analysis, Filtering, Edge Detection |

---

### 1. Mapping Aquaculture Ponds with Satellite Imagery and Machine Learning

**Focus:** Geospatial Machine Learning · Remote Sensing · Earth Foundation Models · Model Evaluation

Aquaculture ponds are expanding into cropland, mangroves and coastal wetlands, but existing pond maps disagree and rarely cover regions outside Asia. At Stanford, I worked as Implementation Lead in a three-person team, advised by researchers in Stanford's Department of Earth System Science, to map individual ponds at 10 m resolution.

We harmonized **four published pond datasets** onto a common 10 m grid as training labels and compared engineered Sentinel-1/2 features with **Google AlphaEarth embeddings** for pixel-level classification. To test transfer to new regions, we evaluated on **hand-labeled 1 km tiles across six continents**, kept out of training by a 10 km buffer.

Against the harmonized labels, LightGBM reached an **F1 of 0.934 in spatial cross-validation and 0.953 on the development set**. On the hand-labeled tiles, performance dropped sharply, with frequent false positives on natural water bodies: in-distribution scores overstated how well the models transfer, and pixel-level features alone struggle to separate ponds from other water.

**My contributions**

- Implemented **LightGBM** on 64-dimensional AlphaEarth embeddings and benchmarked it against random forests under the same training and evaluation setup
- Ran **5-fold spatial cross-validation** and **leave-one-region-out (LORO)** evaluation to measure performance under geographic distribution shift
- Tested targeted negative sampling to reduce false positives on rivers and reservoirs in a held-out region, and quantified the trade-off with pond recall
- Annotated evaluation tiles in Europe and South America in **QGIS** and reconciled the team's labeling guide with its annotation SOP
- Analyzed regional errors and identified where pixel-level classification fails to distinguish ponds from other water bodies

**Now:** first-author paper in preparation for IGARSS 2027, comparing the classifiers with a simple water-frequency baseline on the hand-labeled tiles, with paired per-tile statistics, pond-area bias and failure diagnosis. **Code repository is currently private.**

**Tech:** Python · LightGBM · scikit-learn · Google Earth Engine · AlphaEarth · Sentinel-1/2 · QGIS · Spatial Cross-Validation

---

### 2. AI for Justice: Analyzing Wrongful Convictions with LLMs and Matrix Factorization

**Focus:** Applied Machine Learning · NLP · LLM Embeddings · Matrix Factorization · Kernel Methods

As part of the **2024 UCLA Computational and Applied Mathematics REU**, I worked with The Innocence Center and the University of Pennsylvania’s Quattrone Center to investigate patterns associated with wrongful convictions and exonerations.

Our team compiled **140 murder cases across 39 U.S. states** and generated 1,536-dimensional embeddings from LLM-generated summaries of court opinions. We investigated how different summarization prompts affected classification performance, observing a **25-percentage-point difference in median accuracy** between outcome-focused and eyewitness testimony summaries using Convex NMF.

To accommodate mixed-sign embeddings and incorporate partial label information, we developed **Convex Kernel Semi-Supervised Nonnegative Matrix Factorization (Kernel SSNMF)**. The proposed method outperformed conventional Convex NMF and SSNMF in our classification experiments, particularly with polynomial kernels.

**My contributions**

* Co-developed Kernel SSNMF, derived multiplicative update rules, and contributed to the mathematical convergence analysis.
* Implemented and benchmarked Semi-NMF, Convex NMF, SSNMF, and Kernel SSNMF on legal embeddings and gene expression datasets.
* Developed a reconstruction-based approach for projecting unseen samples into learned latent spaces for SVM classification.
* Evaluated classification performance across kernel functions, latent dimensions, and train-test splits.

Following the REU, my teammate Anshuman Singh extended our research through additional classification and clustering experiments and an investigation of demographic bias in legal embeddings. Both reports are available below.

**Tech:** Python · NumPy · Scikit-learn · OpenAI Embeddings · NMF · SVM · Kernel Methods

**[Project Repo](https://github.com/xiangdilin/ai-for-justice)** · **[2024 REU Report](https://github.com/xiangdilin/ai-for-justice/blob/main/reports/reu_2024.pdf)** · **[Extended Report](https://github.com/xiangdilin/ai-for-justice/blob/main/reports/analyzing_exonerations.pdf)** · **[kernel-ssnmf Package](./projects/ai-for-justice/kernel_ssnmf)** (algorithms only, synthetic data)

---

### 3. Machine Learning Analysis of Lyme Disease Data

**Focus:** Machine Learning · NMF · Classification · Anomaly Detection · Network Analysis

Explored a large survey dataset of individuals affected by Lyme disease using a combination of **matrix factorization, supervised learning, anomaly detection, and network analysis**.

NMF was used to uncover latent patterns in symptoms and identify factors associated with neurological manifestations. Classification models including **Logistic Regression and SVM** were used to distinguish between chronic and early Lyme disease cases and predict diagnosis timing.

**My contributions**

* Developed helper functions based on feature similarity to improve the method
* Constructed and analyzed a **patient similarity network**
* Implemented a **multiplex community detection algorithm** (WSSNMTF) to identify interpretable patient communities, and later packaged it as a standalone Python library, [`wssnmtf`](./projects/ai-for-health/wssnmtf)

**Tech:** Python · NMF · Neural NMF · Anomaly Detection · Logistic Regression · Classification · Network Analysis

**[Project Folder](https://github.com/xiangdilin/portfolio/tree/main/projects/ai-for-health)** · **[Full Report](./projects/ai-for-health/REU_2023_AI_for_Health.pdf)** · **[wssnmtf Package](./projects/ai-for-health/wssnmtf)** (community detection only, synthetic data) · **Analysis code is not public due to data sensitivity.**

---

### 4. Predicting Health Insurance Premiums — Regression Modeling & Feature Selection

**Focus:** Machine Learning · Regression · Feature Selection · Data Visualization · Network Analysis

Analyzed a Kaggle dataset of US health insurance records to understand which factors drive premium charges and to compare models for predicting them. Working with a **10,000-record sample** of the original one-million-row dataset, we combined exploratory visualization, feature selection, and a range of regression models.

We compared **k-NN, Linear Regression, Support Vector Regression, Neural Networks, and Clustered Linear Regression**, with Clustered Linear Regression performing best (**R² ≈ 0.995**) and revealing a two-cluster structure in the data. To test how realistic the synthetic dataset was, we also analyzed real **CMS Medicare spending data**, which showed regional cost differences that the primary dataset failed to capture.

**My contributions**

* Created visualizations of charges against BMI, smoking status, gender, and medical history
* Performed supplementary analysis of **CMS National Health Expenditure data** with interactive choropleth maps
* Prepared the data for modeling, including feature encoding, standardization, and train/test splitting
* Applied **Lasso and Recursive Feature Elimination (RFE)** to select the top 21 of 30 features and studied the effect of feature count on accuracy
* Implemented the **WSSNMTF** multilayer community detection algorithm from the literature to explore clustering structure

**Tech:** Python · scikit-learn · TensorFlow/Keras · Lasso · RFE · PCA · SVR · k-NN · Clustered Linear Regression · Community Detection

**[Project Folder](https://github.com/xiangdilin/portfolio/tree/main/projects/insurance-premiums-prediction)** · **[Full Report](./projects/insurance-premiums-prediction/Project_Report.pdf)** · **[Code](./projects/insurance-premiums-prediction/predicting_premiums.ipynb)**

---

### 5. Temporal Avian Contact Networks — Community Detection & Epidemic Simulation

**Focus:** Network Science · Community Detection · Temporal Networks · Epidemic Simulation

Analyzed temporal contact networks of wild birds to investigate how network structure and node importance influence disease transmission. Using the **Aves Wildbird Network (AWN)** dataset, we studied both single-layer and multilayer community structures and evaluated their relationship with simulated disease outbreaks.

The project combined **Louvain and Leiden community detection**, multilayer **WSSNMTF**, temporal centrality measures, and infection simulations. We also developed **Time-Weighted Degree Centrality (TWDC)** and a recursive version with temporal decay to better capture the importance of nodes in dynamic networks.

**My contributions**

* Led the **community detection** component of the project
* Implemented and evaluated **Louvain and Leiden** algorithms
* Investigated single-layer vs. multilayer community structures
* Applied **WSSNMTF** to identify communities across temporal network layers
* Analyzed the relationship between community structure, modularity, and epidemic spread
* Contributed to methodology and data analysis

**Tech:** Python · NetworkX · Community Detection · Louvain · Leiden · NMTF · Centrality Measures · Epidemic Simulation

**[Project Folder](https://github.com/xiangdilin/portfolio/tree/main/projects/network-analysis)** · **[Full Report](./projects/network-analysis/Temporal_Avian_Contact_Networks_for_Epidemic_Simulation_and_Prediction.pdf)** · **[Code](./projects/network-analysis/code_files)**

---

### 6. Artificial Painting Toolbox — Image Processing in MATLAB

**Focus:** Image Processing · Computer Vision · Mathematical Modeling

Developed an image-processing toolbox that transforms photographs into different artistic styles, including **pencil sketch, comic, oil painting, Van Gogh-inspired strokes, and Cubism-like effects**.

The project explored how classical image-processing techniques can reproduce visual characteristics of traditional artistic media without relying on deep learning or neural style transfer.

**My contributions**

* Implemented and analyzed the **oil painting effect**
* Used local RGB histograms to identify dominant colors and generate brush-like regions
* Investigated improvements to reduce artifacts around sharp edges and uniform regions
* Contributed to the initial development and evaluation of the **Van Gogh-inspired stroke effect**
* Applied image-processing techniques including filtering, color manipulation, and local neighborhood analysis

**Tech:** MATLAB · Image Processing · Histogram Analysis · Filtering · Edge Detection · Color Manipulation

**[Project Folder](https://github.com/xiangdilin/portfolio/tree/main/projects/mathematical-imaging)** · **[Full Report](./projects/mathematical-imaging/Artificial_Painting_Toolbox.pdf)** · **[Code](./projects/mathematical-imaging/code_files)**

---

## Live Sites

> **Personal web apps.** Unlike the research projects above, these are interactive tools I designed and built for my own use. Click a site name to open it.

| Site | What it does | Built with |
|------|--------------|------------|
| **[California · Stanford Move-in Trip](https://california-trip-2026.xiangdi-lin.workers.dev)** | A bilingual, mobile-first travel dashboard for my relocation to Stanford. It brings flights, hotels, rental cars, and move-in logistics into one place, with a live time-zone-aware countdown, interactive route maps with satellite view, one-click Google Maps navigation, and a Chinese / English switch. The public version excludes all sensitive details. | HTML · CSS · JavaScript · SVG · Leaflet · Cloudflare Workers |
| **[Cocktail Field Guide](https://my-cocktails.xiangdi-lin.workers.dev/)** | A bilingual interactive guide to 70+ classic and modern cocktails, filterable by base spirit, flavor, and occasion, with search, a random-pick button, and custom SVG illustrations in a vintage pinned-note layout. Fully static, with no backend or database. | HTML · CSS · JavaScript · SVG · Cloudflare Workers |

---

## Technical Interests

* **Machine Learning:** Supervised Learning · Semi-Supervised Learning · Matrix Factorization · Classification · Regression · Anomaly Detection
* **Data Science:** Exploratory Data Analysis · Statistical Modeling · Feature Engineering · Feature Selection · Data Visualization
* **Natural Language Processing:** LLM Embeddings · Topic Modeling · Representation Learning
* **Network Science:** Community Detection · Centrality · Temporal Networks · Network Epidemiology
* **Computational Methods:** Numerical Methods · Optimization · Mathematical Modeling
* **Programming:** Python · MATLAB · SQL · R

## Tools & Libraries

**Python:** NumPy · Pandas · scikit-learn · NetworkX · PyTorch · TensorFlow/Keras · Gensim · Plotly

**Other:** MATLAB · R · SQL · Mathematica · HTML

## About

I'm particularly interested in applying **mathematical and computational methods to real-world data problems**, with current interests spanning machine learning, data science, and quantitative modeling.

More projects and updates will be added as I continue developing my portfolio.
