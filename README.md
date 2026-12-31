# Abbas Ghasemzadeh

**Bioinformatics Researcher | Feature Selection & Scientific Machine Learning | Computational Biology**

I develop reproducible analytical workflows for complex biological datasets, integrating bulk transcriptomics, single-cell analysis, molecular networks, optimization-based feature selection and statistical validation using R, Python and MATLAB.

**Open to freelance scientific computing projects and research collaborations.**

[Professional website & services](https://abbasghasemzadeh7-tech.github.io/) · [ORCID](https://orcid.org/0009-0009-5941-5765) · [Research portfolio](#research--engineering-portfolio) · [Feature selection benchmark](https://abbasghasemzadeh7-tech.github.io/feature-selection.html) · [Project inquiries](#working-together)

## At a glance

| 18 comparative analyses | Integrated multi-omics | R & Python |
| --- | --- | --- |
| Cancer and metabolic disease research | Systems biology and molecular networks | Reproducible scientific computing |

## Research & engineering portfolio

### Comparative cancer and metabolic disease genomics
A research portfolio comprising 18 comparative bioinformatics analyses investigating molecular relationships between cancer and metabolic diseases. Research is unpublished; findings remain confidential.

The analytical workflow spans:

| Domain | Technical capabilities |
| --- | --- |
| Multi-cohort transcriptomics | Expression QC, PCA, sample correlation, differential expression, cohort-aware sensitivity analysis |
| Systems biology | Signed WGCNA, TOM-based networks, module-trait relationships, module overlap and preservation |
| Functional genomics | GSEA, pathway enrichment and comparative pathway activity |
| Network medicine | STRING PPI networks, six-metric hub prioritization, dense-subnetwork analysis, Cytoscape exports |
| Regulatory genomics | TF–miRNA–mRNA–lncRNA networks, TRRUST and miRTarBase evidence integration |
| Tumor microenvironment | Immune marker-signature scoring, case-only correlation, multiple-testing correction and confounding audits |
| Biomarker evaluation | ROC/AUC, DeLong confidence intervals, per-cohort evaluation and leave-one-cohort-out validation workflows |
| Single-cell transcriptomics | Harmony integration audits, cell-type annotation, donor-level signature scoring, pseudobulk differential expression, ligand–receptor analysis |
| Translational informatics | Drug–gene interaction screening and transcriptomic perturbation analysis using DGIdb, DSigDB and LINCS resources |
| Reproducibility | Structured reports, analysis manifests, environment tracking and publication-oriented visualization |

### Automated bioinformatics workflows
Development of modular R and Python pipelines for dataset discovery, preprocessing, gene identifier mapping, statistical analysis, biological interpretation and reproducible reporting.

## Feature selection, optimization & scientific machine learning

I work with high-dimensional scientific data and the problem of selecting compact, interpretable feature subsets while assessing predictive generalization, optimization behavior and stability. Applications include molecular biomarker prioritization, expression data and classification problems.

### Methods and algorithms

| Family | Methods | Evaluation and purpose |
| --- | --- | --- |
| Filter | ANOVA F-statistic, mutual information | Feature ranking on training data |
| Embedded | L1-regularized logistic coefficient ranking | Regularization-based selection on standardized training data |
| Wrapper | Recursive Feature Elimination (RFE) | Iterative model-based subset reduction |
| Evolutionary | Genetic Algorithm (GA) | Tournament selection, crossover, mutation, elitism |
| Swarm | Particle Swarm Optimization (PSO) | Population search, velocity updates, personal/global best; random-key subset encoding in public demo |
| Swarm | Ant Colony Optimization (ACO) | Pheromone-weighted subset construction, reinforcement and evaporation |
| Baseline | All features | Quantifies the trade-off between predictive performance and subset size |

### Extended project methods

Available according to study design and agreed scope (not all included in the public benchmark):

| Family | Methods |
| --- | --- |
| Statistical filters | ANOVA, Welch, Spearman, mutual information, variance screening, mRMR-MI and correlation-based mRMR proxy. |
| Regularized & latent-variable selection | LASSO, Elastic Net, Ridge and PLS-VIP. |
| Tree-based importance | Random Forest, Extra Trees and Gradient Boosting. |
| SVM-based selection | Linear SVM ranking and SVM-RFE. |
| Evolutionary & swarm search | GA, PSO, ACO, ICA and CUK. |
| Additional heuristic search | WCC, LCA, LA, HTS, FOA and DSOS. |

Heuristic variants are documented per project; exact equivalence to published optimizers is not implied. Candidate prioritization from DEG or WGCNA, repeated nested cross-validation, consensus signatures, subject/cohort-aware splits and independent-cohort validation are available where appropriate.

### Scientific evaluation & deliverables

- Repeated optimization runs and objective convergence (accuracy / error where appropriate), feature counts and run-time diagnostics.
- Performance comparison: ROC-AUC, precision–recall, accuracy, sensitivity, specificity, balanced accuracy and confusion matrices.
- Stability assessment: feature frequency, subset overlap (Jaccard index), independent-seed repetitions when scoped.
- Leakage prevention: preprocessing, feature selection and model fitting confined to training folds; inner validation for stochastic wrapper search.
- Reproducible outputs: selected-feature table, method settings, validation results, convergence and stability diagnostics, figures, scripts and methodological limitations.
- MATLAB-based optimization result analysis, as well as reproducible Python and R workflows.

### Reproducible benchmark — public data

A new controlled educational comparison runs seven selectors (each targeting 7 features) and an all-feature baseline on the public Wisconsin Diagnostic Breast Cancer dataset (569 observations, 30 image-derived variables). All selectors are fitted within five outer training folds; GA, PSO and ACO use a three-fold inner ROC-AUC objective. The results are held-out predictions, not external clinical validation; the small stochastic search budget does not establish algorithm superiority.

[Interactive feature selection benchmark](https://abbasghasemzadeh7-tech.github.io/feature-selection.html) · [Python reproduction code](https://github.com/abbasghasemzadeh7-tech/abbasghasemzadeh7-tech.github.io/blob/main/repro/feature_selection_benchmark.py) · [Benchmark data and settings](https://abbasghasemzadeh7-tech.github.io/assets/feature_benchmark.json)

Previous unpublished feature-selection results and selected molecular candidates remain confidential.

## Meta-analysis

Multi-cohort transcriptomic integration, effect-size synthesis, heterogeneity assessment, batch-effect correction and cross-cohort validation, as appropriate to study design.

## Services for clients

- End-to-end bulk RNA-seq and microarray analysis
- GEO and TCGA data analysis and multi-cohort integration
- Single-cell RNA-seq analysis and analytical workflow development
- Biomarker discovery and network-based candidate prioritization
- Transcriptomic meta-analysis and cross-cohort validation
- Scientific machine learning and feature selection (27 methods across statistical, model-based and heuristic families), consensus panels, convergence, stability and held-out evaluation
- Statistical validation and predictive model evaluation
- Custom scientific software, workflow automation and troubleshooting
- Scientific figures, structured reports and reproducible deliverables

## Public-data demonstration

Public Wisconsin Diagnostic Breast Cancer dataset (569 observations, 30 image-derived features). Standardization, ANOVA top-10 feature selection and logistic regression fitted inside each of five stratified cross-validation folds (seed 42). Pooled out-of-fold ROC-AUC: 0.9868. Educational benchmark; not genomic data, external validation, or clinical evidence.

[View ROC demonstration and methodology](https://abbasghasemzadeh7-tech.github.io/#case-benchmark) · [Dataset documentation](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_breast_cancer.html)

## Research methods gallery & CV

Methods include effect-size synthesis, leave-one-out sensitivity and optimization diagnostics. The public gallery contains eight independently reproduced WDBC benchmark analyses and fourteen clearly labeled synthetic demonstrations. Original research findings remain confidential.

[Interactive methods gallery — 22 charts](https://abbasghasemzadeh7-tech.github.io/#gallery) · [CV (PDF)](https://abbasghasemzadeh7-tech.github.io/assets/Abbas_Ghasemzadeh_CV.pdf) · [Online CV](https://abbasghasemzadeh7-tech.github.io/cv.html)

## Project deliverables

| Engagement | Typical outputs |
| --- | --- |
| Transcriptomics | QC report, differential expression tables, PCA, volcano plots and heatmaps |
| Meta-analysis | Study-level effect estimates, forest plots, heterogeneity and sensitivity analysis |
| Feature selection | Selected-feature tables, algorithm comparisons, convergence diagnostics, stability, held-out metrics and documented code |
| Workflow engineering | Documented scripts, environment specifications and reproducible execution instructions |

Outputs depend on data quality and agreed scope. These are deliverable examples, not published findings.

## Technical toolkit

**Programming:** R, Python, MATLAB

**Bioinformatics:** limma, edgeR, DESeq2, WGCNA, GEOquery, GSEA, STRING, Cytoscape, Harmony

**Scientific computing:** NumPy, SciPy, pandas, NetworkX, Matplotlib

**Research background:** Computational biology and experimental molecular biology

## Working together

I welcome inquiries from biotechnology teams, research laboratories and clients seeking rigorous, documented analytical solutions. Project scope, validation requirements and deliverables are agreed before work begins.

For professional inquiries, [email me directly](mailto:abbas.ghasemzadeh.work@gmail.com).

To help scope a project, include your research question, dataset type and size, expected deliverables, timeline and budget range. Please do not share confidential data publicly.

Typical deliverables include documented analysis workflows, quality-control summaries, publication-oriented figures, structured results tables and interpretation of limitations, as agreed for each project.

---

**Research confidentiality:** This public portfolio describes capabilities and project scope only. No unpublished findings, candidate genes, confidential datasets or original research figures are included. Described workflows are research experience, not claims of peer-reviewed or clinical validation.



