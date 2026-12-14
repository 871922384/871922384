# CLI and library index

The four flagship repositories — `jikeyan-research-mcp`, `jikeyan-scholar-workbench`, `jikeyan-agent-skills` and `jikeyan-scholar-extension` — are presented in the [profile README](https://github.com/871922384/871922384).

This page catalogues the other **58 public repositories** in the Jikeyan open research ecosystem: clinical biostatistics CLIs, literature and reporting tools, datasets, shift-work calendars, harness plugins and curated indexes. Each one is public on GitHub and none is archived. Each repository's own README carries install and usage detail, and each carries its own `LICENSE`, `CITATION.cff` and scope statement.

Counts checked 2026-12-14. The account also hosts public work outside this ecosystem (research data archives and unrelated tools); browse the [full repository list](https://github.com/871922384?tab=repositories).

---

## 1. Meta-analysis, network meta-analysis and evidence synthesis

| Repository | What it covers |
| --- | --- |
| [`meta-analysis-calculator-cli`](https://github.com/871922384/meta-analysis-calculator-cli) | Effect-size pooling for OR/RR/RD/MD/Hedges' g/HR with fixed-effect, Mantel-Haenszel and DerSimonian-Laird models, Q/I²/τ², Egger test, forest and funnel SVG |
| [`clinical-network-meta-analysis-cli`](https://github.com/871922384/clinical-network-meta-analysis-cli) | Rücker (2012) graph-theoretical network meta-analysis: multi-arm handling, league table, P-scores, Q decomposition and node-splitting |
| [`clinical-meta-regression-cli`](https://github.com/871922384/clinical-meta-regression-cli) | Study-level meta-regression with continuous or categorical moderators: fixed-effect, DerSimonian-Laird and REML fits, Knapp-Hartung tests, bubble plot |
| [`clinical-diagnostic-meta-cli`](https://github.com/871922384/clinical-diagnostic-meta-cli) | Diagnostic test accuracy meta-analysis: Reitsma bivariate model, pooled sensitivity and specificity, SROC with AUC, Deeks asymmetry test |
| [`clinical-bayesian-meta-cli`](https://github.com/871922384/clinical-bayesian-meta-cli) | Bayesian hierarchical random-effects meta-analysis: Normal-Normal study model, Turner/Half-Normal/Half-Cauchy priors, exact posterior intervals, Bayes factor, shrinkage estimates |
| [`clinical-trial-sequential-analysis-cli`](https://github.com/871922384/clinical-trial-sequential-analysis-cli) | Trial Sequential Analysis: required information size with D² diversity, Lan-DeMets alpha spending, futility boundaries, cumulative Z curve |
| [`clinical-evidence-grading-grade-cli`](https://github.com/871922384/clinical-evidence-grading-grade-cli) | GRADE certainty and Summary of Findings tables: absolute risk per 1,000, NNT, optimal information size, downgrade and upgrade domains, multi-format export |

## 2. Survival, diagnostic accuracy and prediction models

| Repository | What it covers |
| --- | --- |
| [`survival-analysis-km-logrank-cli`](https://github.com/871922384/survival-analysis-km-logrank-cli) | Kaplan-Meier with Greenwood log-log intervals, the log-rank family, Cox regression with Harrell's C-index, RMST |
| [`clinical-competing-risks-cif-cli`](https://github.com/871922384/clinical-competing-risks-cif-cli) | Aalen-Johansen cumulative incidence with influence-function SEs, Gray (1988) test, cause-specific Cox and Fine-Gray models |
| [`clinical-competing-risks-cli`](https://github.com/871922384/clinical-competing-risks-cli) | Competing risks for K >= 2 causes: cumulative incidence, Gray test, Fine-Gray regression and a naive 1-KM comparison |
| [`clinical-parametric-survival-aft-cli`](https://github.com/871922384/clinical-parametric-survival-aft-cli) | Weibull, exponential, log-normal, log-logistic and Gompertz MLE, AFT regression, model selection and RMST for HTA extrapolation |
| [`clinical-landmark-immortal-cli`](https://github.com/871922384/clinical-landmark-immortal-cli) | Landmark, Simon-Makuch and Mantel-Byar analysis, time-dependent Cox, immortal person-time ledger |
| [`clinical-ipd-reconstruction-cli`](https://github.com/871922384/clinical-ipd-reconstruction-cli) | Guyot individual-patient-data reconstruction from digitized Kaplan-Meier curves, with downstream KM, Cox, log-rank and RMST |
| [`clinical-roc-dca-auc-cli`](https://github.com/871922384/clinical-roc-dca-auc-cli) | ROC with exact DeLong intervals, paired and unpaired DeLong tests, cutoff selection, NRI/IDI and decision curve analysis |
| [`diagnostic-test-accuracy-cli`](https://github.com/871922384/diagnostic-test-accuracy-cli) | 2x2 accuracy with Clopper-Pearson and Wilson intervals, DeLong ROC, decision curve analysis, Brier calibration |
| [`clinical-prediction-model-calibration-cli`](https://github.com/871922384/clinical-prediction-model-calibration-cli) | Calibration-in-the-large and slope, O/E, Brier, ICI/E50/E90, Hosmer-Lemeshow, DeLong AUC, decision curves, NRI/IDI |
| [`clinical-calibration-nomogram-cli`](https://github.com/871922384/clinical-calibration-nomogram-cli) | Calibration and clinical utility: CITL, slope, Brier/IPA, weighted-LOESS ICI, Hosmer-Lemeshow, DeLong AUC, decision curve analysis |
| [`clinical-bland-altman-ccc-cli`](https://github.com/871922384/clinical-bland-altman-ccc-cli) | Bland-Altman bias with t-based limits of agreement, proportional bias, Lin's CCC, Passing-Bablok and Deming regression |
| [`clinical-agreement-reliability-cli`](https://github.com/871922384/clinical-agreement-reliability-cli) | Cohen, weighted and Fleiss kappa, Gwet AC1, six ICC forms, Lin's CCC, Bland-Altman, Cronbach alpha |

## 3. Trial design, randomization and multiplicity

| Repository | What it covers |
| --- | --- |
| [`medical-sample-size-calculator`](https://github.com/871922384/medical-sample-size-calculator) | 15 sample-size and power formulas: RCT, survival, non-inferiority, diagnostic accuracy, ROC AUC and cluster RCT, with attrition and design-effect adjustment |
| [`clinical-trial-randomization-cli`](https://github.com/871922384/clinical-trial-randomization-cli) | Simple, permuted-block, stratified and Pocock-Simon minimization allocation with SHA-256 audit manifests and balance checks |
| [`clinical-bayesian-trial-design-cli`](https://github.com/871922384/clinical-bayesian-trial-design-cli) | Beta-Binomial monitoring, predictive probability of success, Simon two-stage designs, BOIN escalation and Bayesian assurance |
| [`clinical-subgroup-interaction-forest-cli`](https://github.com/871922384/clinical-subgroup-interaction-forest-cli) | Stratum effects with inverse-variance, Mantel-Haenszel and DerSimonian-Laird pooling, Cochran Q, Breslow-Day and Gail-Simon tests, adjusted interaction p-values, forest SVG |
| [`clinical-longitudinal-lmm-cli`](https://github.com/871922384/clinical-longitudinal-lmm-cli) | Random-intercept mixed models, repeated-measures ANOVA with GG/HF epsilon, cluster-trial ICC and design effect, power, trajectory plot |
| [`clinical-multiple-testing-fdr-cli`](https://github.com/871922384/clinical-multiple-testing-fdr-cli) | Seven FWER/FDR methods, Storey q-values, Lan-DeMets O'Brien-Fleming, Pocock and HSD group-sequential boundaries |

## 4. Observational, causal and quasi-experimental methods

| Repository | What it covers |
| --- | --- |
| [`propensity-score-matching-cli`](https://github.com/871922384/propensity-score-matching-cli) | 1:1 and 1:k caliper matching, IPTW (ATE/ATT/stabilized/overlap), SMD and variance-ratio balance, Love plot and PS mirror plot |
| [`clinical-propensity-score-matching-cli`](https://github.com/871922384/clinical-propensity-score-matching-cli) | Cohort propensity-score matching with calipers and replacement, IPTW and overlap weights, balance diagnostics, matched-outcome estimates |
| [`clinical-causal-mediation-analysis-cli`](https://github.com/871922384/clinical-causal-mediation-analysis-cli) | Imai-Keele-Tingley ACME/ADE decomposition, Sobel/Aroian/Goodman tests, exposure-mediator interaction, sensitivity analysis |
| [`clinical-causal-mediation-cli`](https://github.com/871922384/clinical-causal-mediation-cli) | ACME/ADE with delta-method, Monte-Carlo or bootstrap intervals, Imai rho sensitivity curve, path-diagram SVG |
| [`clinical-mendelian-randomization-cli`](https://github.com/871922384/clinical-mendelian-randomization-cli) | Two-sample MR: allele harmonisation, IVW, MR-Egger, weighted median and mode, Cochran's Q, leave-one-out, Steiger, diagnostic plots |
| [`clinical-quasi-experimental-its-did-cli`](https://github.com/871922384/clinical-quasi-experimental-its-did-cli) | Segmented interrupted time series with Newey-West errors, AR(1) GLS, controlled ITS, two-way fixed-effects difference-in-differences, event study |
| [`clinical-epidemiology-calculators-cli`](https://github.com/871922384/clinical-epidemiology-calculators-cli) | Mantel-Haenszel OR/RR with RBG intervals, CMH and Breslow-Day, direct and indirect standardization, SMR, person-time incidence, PAF, McNemar, R0 |

## 5. Tables, regression, missing data and exact tests

| Repository | What it covers |
| --- | --- |
| [`clinical-table1-baseline-cli`](https://github.com/871922384/clinical-table1-baseline-cli) | Table 1 summaries, SMD, missingness and six export formats |
| [`clinical-regression-models-cli`](https://github.com/871922384/clinical-regression-models-cli) | Table 2 regression: OLS with VIF, logistic, Zou (2004) modified Poisson with HC0/HC1, crude and adjusted tables, forest plot |
| [`missing-data-rubins-rules-cli`](https://github.com/871922384/missing-data-rubins-rules-cli) | Missing-data audit, Rubin's Rules pooling with Barnard-Rubin degrees of freedom, FMI and tipping-point sensitivity heatmaps |
| [`clinical-missing-data-imputation-cli`](https://github.com/871922384/clinical-missing-data-imputation-cli) | MICE and PMM multiple imputation, convergence and missingness diagnostics, Rubin's Rules pooling |
| [`clinical-nonparametric-exact-tests-cli`](https://github.com/871922384/clinical-nonparametric-exact-tests-cli) | Mann-Whitney with Hodges-Lehmann shift, signed-rank, Kruskal-Wallis, Friedman, exact categorical tests and rank effect sizes |

## 6. Pharmacology and dose-response

| Repository | What it covers |
| --- | --- |
| [`clinical-pharmacokinetics-nca-cli`](https://github.com/871922384/clinical-pharmacokinetics-nca-cli) | Non-compartmental analysis with linear and linear-up/log-down trapezoids, bioequivalence TOST, one-compartment models, semi-log figure |
| [`clinical-dose-response-curves-cli`](https://github.com/871922384/clinical-dose-response-curves-cli) | 4PL and 5PL Hill curves, quantal probit/logit ED50 with Fieller intervals, Michaelis-Menten kinetics, Bliss/HSA/Loewe synergy |

## 7. Literature, reporting and protocol tooling

| Repository | What it covers |
| --- | --- |
| [`pubmed-doi-open-access-cli`](https://github.com/871922384/pubmed-doi-open-access-cli) | DOI, PMID and PMCID cross-lookup, BibTeX and RIS export, open-access search across Crossref, Europe PMC, OpenAlex and DOAJ |
| [`pubmed-mesh-clinical-queries-cli`](https://github.com/871922384/pubmed-mesh-clinical-queries-cli) | PubMed, Europe PMC and OpenAlex query builder for 10 study designs, broad and narrow presets, PICO composition, PRISMA-S record |
| [`medical-systematic-review-prisma-cli`](https://github.com/871922384/medical-systematic-review-prisma-cli) | PRISMA 2020 flow diagram with conservation checks, three-level de-duplication, RoB 2 traffic-light plots, bilingual checklist |
| [`clinical-study-protocol-generator-cli`](https://github.com/871922384/clinical-study-protocol-generator-cli) | Protocol scaffolds for 10 study designs, checklist maps, sample-size estimates and copy-ready search queries |
| [`clinical-biostatistics-and-reporting-checklists`](https://github.com/871922384/clinical-biostatistics-and-reporting-checklists) | Six reporting standards, 204 bilingual checklist items, 49 statistical rules, 120 glossary terms, 128 sentence patterns, 8 protocol blueprints |
| [`clinical-research-latex-templates`](https://github.com/871922384/clinical-research-latex-templates) | Eight journal-neutral LaTeX templates for RCT, observational study, systematic review, diagnostic study, prediction model, case report, protocol and cover letter |
| [`clinical-research-figure-templates`](https://github.com/871922384/clinical-research-figure-templates) | 12 figure types as a Python SVG CLI plus R ggplot2 and matplotlib scripts, rendered from synthetic demonstration data |
| [`jikeyan-open-api-sdk`](https://github.com/871922384/jikeyan-open-api-sdk) | Python and Node/TypeScript SDK plus CLI for the public REST API: `/api/v1/*` endpoints, MeSH links, journal checklists and shift links |
| [`clinical-biostatistics-r-templates`](https://github.com/871922384/clinical-biostatistics-r-templates) | 16 standalone R scripts with synthetic datasets, a base-R verification suite and Quarto/Markdown templates |

## 8. Datasets

| Repository | What it covers |
| --- | --- |
| [`open-biomedical-oa-journals`](https://github.com/871922384/open-biomedical-oa-journals) | 7,500 DOAJ and OpenAlex biomedical open-access journals across 41 subjects, with a no-APC filter and Python and R examples |

## 9. Shift work and `.ics` calendars

| Repository | What it covers |
| --- | --- |
| [`global-shift-calendars-2027-ics`](https://github.com/871922384/global-shift-calendars-2027-ics) | 273 RFC 5545 `.ics` calendars for 2027: 12 countries x 21 patterns plus 21 generic calendars, 24 career guides, Python CLI |
| [`shift-work-ics-mcp`](https://github.com/871922384/shift-work-ics-mcp) | MCP server with 10 shift-planning tools: patterns, day-by-day schedules, `.ics` export, holiday collisions, hour metrics, leave allocation, duty draws |

## 10. Plugins and harness integrations

| Repository | What it covers |
| --- | --- |
| [`dsh-jikeyan-scholar`](https://github.com/871922384/dsh-jikeyan-scholar) | DeepSeek Harness plugin: 12 zero-auth tools for literature search, full-text slicing, citation graph, verification, ClinicalTrials.gov and biostatistics |
| [`jikeyan-plugin-codex`](https://github.com/871922384/jikeyan-plugin-codex) | Multi-harness plugin for Codex, Claude Code, OpenClaw, Cursor, Windsurf and VS Code: 8 workflow skills over the MCP server |
| [`dify-plugin-jikeyan-scholar`](https://github.com/871922384/dify-plugin-jikeyan-scholar) | Dify, Coze and Custom GPT plugin packaged as a `.difypkg` with an OpenAPI 3.1 spec and 8 tools |
| [`jikeyan-ide-extensions`](https://github.com/871922384/jikeyan-ide-extensions) | Extension and installer pack for VS Code, Open VSX, Trae, WorkBuddy/CodeBuddy, Coder, Cursor, Windsurf, Cline, Roo, Kiro and Zed |

## 11. Curated indexes

| Repository | What it covers |
| --- | --- |
| [`awesome-free-clinical-research-tools`](https://github.com/871922384/awesome-free-clinical-research-tools) | Annotated directory of free clinical research tools, the open-access journal library, glossary, biostatistics guides, checklists and the MCP surface |
| [`awesome-shift-work-schedules-and-ics-templates`](https://github.com/871922384/awesome-shift-work-schedules-and-ics-templates) | Global shift CSV and `.ics` templates, the 2027 holiday-overlap matrix, country indexes, career guides and agent/MCP access |
| [`clinical-research-and-shift-templates`](https://github.com/871922384/clinical-research-and-shift-templates) | Downloadable clinical research project, submission and shift-rotation templates, cross-linked with both curated indexes |

---

## Totals

| Group | Repositories |
| --- | ---: |
| Meta-analysis and evidence synthesis | 7 |
| Survival, diagnostic accuracy and prediction models | 12 |
| Trial design, randomization and multiplicity | 6 |
| Observational, causal and quasi-experimental methods | 7 |
| Tables, regression, missing data and exact tests | 5 |
| Pharmacology and dose-response | 2 |
| Literature, reporting and protocol tooling | 9 |
| Datasets | 1 |
| Shift work and `.ics` calendars | 2 |
| Plugins and harness integrations | 4 |
| Curated indexes | 3 |
| **Total** | **58** |

Back to the [profile README](https://github.com/871922384/871922384).
