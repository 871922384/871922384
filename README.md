# Jikeyan Open Research Ecosystem

**Open, no-auth clinical research tools, datasets and shift calendars for people and AI agents.**

52 public repositories · 4 live sites · 24,697,728 indexable URLs in 8 languages.

**面向人与 AI Agent 的开放、免鉴权临床科研工具、数据集与倒班日历。** 52 个公开仓库 · 4 个线上站点 · 24,697,728 条 8 语种可索引 URL（动态 24,563,840 + 静态 133,888），其中开放获取文献库 **1,000,000 篇**。

---

## What this is / 这是什么

This is a small, deliberately bounded open-source ecosystem for clinical research and shift-work planning. Every repository is free to use without an account, every dataset is public metadata or synthetic demonstration data, and every tool states what it does not do.

这是一个边界清晰的小型开源生态，服务于临床科研与倒班规划。所有仓库免账号使用，所有数据集只含公开元数据或合成示例数据，所有工具都写明自己**不做什么**。

Start with the MCP server if you want an agent to call the tools; start with a dataset repository if you want files to reuse; start with a live site if you want a browser tool.

想让 Agent 直接调用工具，从 MCP Server 开始；想复用文件，从数据集仓库开始；想直接用浏览器，从线上站点开始。

---

## AI Agents & MCP

| Repository | Version | What it provides | Install / entry |
| --- | --- | --- | --- |
| [`jikeyan-research-mcp`](https://github.com/871922384/jikeyan-research-mcp) | `v2.3.0` | 44 no-auth MCP tools and 8 CC-BY-4.0 datasets: statistics selection, sample size, meta-analysis, diagnostic accuracy with DCA, Kaplan-Meier / log-rank / RMST survival, competing-risks CIF and Gray test, network meta-analysis with P-scores and node-splitting, prediction-model calibration with decision curves and NRI/IDI, cluster-randomised trial ICC and design effect, interrupted time series with Newey-West errors, nonparametric and exact tests with Hodges-Lehmann intervals, clinical Table 1 baselines, Table 2 regression, RCT randomization, agreement and reliability, propensity-score balance, GRADE certainty and Summary of Findings, Rubin's Rules missing-data pooling, multiple-testing and group-sequential boundaries, a balanced PubMed / Europe PMC query builder with PRISMA-S records, a PRISMA 2020 flow generator with four conservation identities, SCI phrasebank, reporting checklists, DOI/PMID lookup, lawful OA search, submission timelines and 1–31 day shift cycles, plus multi-source literature search, open-access full-text slicing, the OpenAlex citation graph, reference verification with auto-citation and ClinicalTrials.gov v2 search; optional Academic BYOK for higher throughput from local environment variables, plus an explicit-opt-in hosted tool API pilot that quotes first, gates every spend behind a confirmation step and needs a user-supplied key; 249/249 tests (`fd827d8`) | `npx -y github:871922384/jikeyan-research-mcp` |
| [`jikeyan-agent-skills`](https://github.com/871922384/jikeyan-agent-skills) | `v1.7.0` | 26 cross-platform agent skills for biomedical writing, biostatistics, meta-analysis, network meta-analysis, diagnostic accuracy, survival analysis, competing risks, prediction-model calibration, longitudinal LMM and cluster-RCT design, dose-response fitting, parametric survival / AFT, interrupted time series and difference-in-differences, nonparametric exact tests, Table 1, Table 2 regression, RCT randomization and agreement/reliability, propensity-score balance, GRADE, Rubin's Rules, multiple testing, PubMed / Europe PMC clinical queries with PRISMA-S, PRISMA 2020 flow and RoB 2, and the zero-auth open research REST API; works in any runtime that reads `SKILL.md`; 33/33 tests plus 1 live opt-in, 75 HTTP-200 endpoints (`67af51d`) | `npx skills add 871922384/jikeyan-agent-skills` |

---

## Jikeyan Scholar Workbench & AI Agent / IDE Plugins

A local-first research desk plus native plugins for the agent harnesses and IDEs researchers already use. Every one is zero-API-key, metadata-only, and states its own scope.

| Repository | Version | What it provides | Install / entry |
| --- | --- | --- | --- |
| [`jikeyan-scholar-workbench`](https://github.com/871922384/jikeyan-scholar-workbench) | `v1.0.0` | Local-first, zero-auth research workbench: multi-registry literature search, lawful open-access full-text reading, citation-graph exploration, reference verification against live registries and a local SQLite project store behind a no-CDN web desk; ships wheel and sdist, 295/295 offline tests (`f326a34`) | `pip install "git+https://github.com/871922384/jikeyan-scholar-workbench"` |
| [`dsh-jikeyan-scholar`](https://github.com/871922384/dsh-jikeyan-scholar) | `v1.0.0` | Native Cordis bundle plugin for DeepSeek Harness: 12 zero-auth tools covering multi-source search, open-access full-text slicing, the OpenAlex citation graph, citation verification, ClinicalTrials.gov v2, MeSH / OA journal catalogs and R-verified biostatistics; pure ESM, zero runtime dependencies, 79/79 offline tests (`8fb09fb`) | `dsh plugin add github:871922384/dsh-jikeyan-scholar` |
| [`jikeyan-plugin-codex`](https://github.com/871922384/jikeyan-plugin-codex) | `v1.0.0` | One multi-harness plugin for OpenAI Codex, Claude Code, OpenClaw, Cursor, Windsurf, VS Code / Cline and A2A multi-agent runtimes: 8 reusable workflow skills over the 44-tool MCP server, one installer for every harness with dry-run by default, 13/13 tests (`37e0d69`) | `git clone … && node bin/install-jikeyan-plugin.mjs --target codex` |
| [`dify-plugin-jikeyan-scholar`](https://github.com/871922384/dify-plugin-jikeyan-scholar) | `v1.0.0` | Dify / Coze / Custom GPT plugin packaged as a `.difypkg` with an OpenAPI 3.1 spec: 8 tools for multi-source search, legal open-access full text, citation graph, DOI/PMID verification with journal-ready reference styles, ClinicalTrials.gov v2, sample size and meta-analysis; 181/181 tests (`549a03b`) | `jikeyan_scholar-1.0.0.difypkg` from [Releases](https://github.com/871922384/dify-plugin-jikeyan-scholar/releases/tag/v1.0.0) |
| [`jikeyan-ide-extensions`](https://github.com/871922384/jikeyan-ide-extensions) | `v1.0.0` | Universal extension and installer pack for VS Code, Open VSX, ByteDance Trae, Tencent WorkBuddy / CodeBuddy, Coder, Cursor, Windsurf, Cline, Roo, Kiro and Zed: brings the workbench and the 44-tool MCP server into each editor with one zero-dependency installer; 23/23 tests (`ad8f8e8`); release also ships `jikeyan-scholar-1.0.0.vsix` | `git clone … && node bin/jikeyan-ide-install.mjs --target all --workspace <project>` |
| [`jikeyan-scholar-extension`](https://github.com/871922384/jikeyan-scholar-extension) | `v1.0.0` | Manifest V3 companion for Chrome, Edge, Brave, Arc and Firefox: one click on any scholarly page captures DOI metadata into the workbench, looks up lawful open-access full text and copies a formatted citation; `activeTab` + `storage` are the only permissions and are revoked when the popup closes; `addons-linter` 0 errors / 0 warnings; 46/46 tests (`3c2a98f`) | Load `manifest.json` (Chromium) or `manifest.firefox.json` (Firefox) unpacked, or use the packaged `dist/*.zip` |

---

## Open Biomedical Data & Research Tools

| Repository | Version | What it provides | Install / entry |
| --- | --- | --- | --- |
| [`open-biomedical-oa-journals`](https://github.com/871922384/open-biomedical-oa-journals) | `v1.0.0` | 7,500 DOAJ + OpenAlex biomedical open-access journals across 41 subjects; 1,582 explicitly no-APC, 3,505 with APC, 2,413 undisclosed; Python and R examples, standard library only | `git clone https://github.com/871922384/open-biomedical-oa-journals.git` |
| [`clinical-research-figure-templates`](https://github.com/871922384/clinical-research-figure-templates) | `v1.0.0` | 12 publication-grade medical figure types: zero-dependency Python SVG CLI, 12 R `ggplot2` scripts and 12 Python `matplotlib` scripts, all rendered from synthetic demonstration data | `git clone https://github.com/871922384/clinical-research-figure-templates.git && pip install -e .` |
| [`medical-sample-size-calculator`](https://github.com/871922384/medical-sample-size-calculator) | `v1.0.0` | 15 classic clinical sample-size and power formulas; zero-dependency Python package, CLI and R reference, with attrition and design-effect adjustment | `git clone https://github.com/871922384/medical-sample-size-calculator.git && python3 -m pip install -e .` |
| [`clinical-biostatistics-and-reporting-checklists`](https://github.com/871922384/clinical-biostatistics-and-reporting-checklists) | `v1.0.0` | 6 reporting standards with 204 bilingual Markdown checklist items, 49 statistical rules, 120 glossary terms, 128 SCI sentence patterns and 8 protocol blueprints | `git clone https://github.com/871922384/clinical-biostatistics-and-reporting-checklists.git` |
| [`pubmed-doi-open-access-cli`](https://github.com/871922384/pubmed-doi-open-access-cli) | `v1.0.0` | Zero-dependency DOI / PMID / PMCID cross-lookup, BibTeX and RIS export, and lawful OA search across Crossref, Europe PMC, OpenAlex and DOAJ | `pip install "git+https://github.com/871922384/pubmed-doi-open-access-cli"` |
| [`meta-analysis-calculator-cli`](https://github.com/871922384/meta-analysis-calculator-cli) | `v1.0.0` | Zero-dependency `meta-calc` for OR/RR/RD/MD/Hedges' g/HR, fixed-effect / Mantel-Haenszel / DerSimonian-Laird pooling, Q/I²/τ², Egger and forest/funnel SVG; aligned with R `metafor` to 10 decimal places | `pip install "git+https://github.com/871922384/meta-analysis-calculator-cli"` |
| [`diagnostic-test-accuracy-cli`](https://github.com/871922384/diagnostic-test-accuracy-cli) | `v1.0.0` | Zero-dependency `dta-calc` for 2×2 accuracy with Clopper-Pearson/Wilson CIs, DeLong 1988 paired ROC, Vickers DCA and Brier calibration; aligned with R `pROC` to 12 decimal places | `pip install "git+https://github.com/871922384/diagnostic-test-accuracy-cli"` |
| [`survival-analysis-km-logrank-cli`](https://github.com/871922384/survival-analysis-km-logrank-cli) | `v1.0.0` | Zero-dependency `surv-calc` for Kaplan-Meier with Greenwood log-log CIs, the log-rank family, Cox proportional hazards with Harrell's C-index, and RMST/ΔRMST; aligned with R `survival` | `pip install "git+https://github.com/871922384/survival-analysis-km-logrank-cli"` |
| [`propensity-score-matching-cli`](https://github.com/871922384/propensity-score-matching-cli) | `v1.0.0` | Zero-dependency `psm-calc` for propensity-score matching and IPTW, balance diagnostics (SMD, variance ratios, Love plots and PS mirror plots) and matched-outcome estimates; R `glm` alignment to 1e-14 / 1e-15; 32/32 tests (`2ecf0ef`) | `pip install "git+https://github.com/871922384/propensity-score-matching-cli"` |
| [`clinical-propensity-score-matching-cli`](https://github.com/871922384/clinical-propensity-score-matching-cli) | `v1.0.0` | Zero-dependency `clinical-psm` for observational cohorts: propensity-score matching with calipers and replacement options, IPTW / ATT / stabilized / overlap weights, SMD and variance-ratio balance, Love plot and PS-mirror SVGs, and matched-outcome effect estimates; R 4.6.1 `glm` parity within 1e-8; 399/399 tests (`c38aa39`) | `pip install "git+https://github.com/871922384/clinical-propensity-score-matching-cli"` |
| [`clinical-table1-baseline-cli`](https://github.com/871922384/clinical-table1-baseline-cli) | `v1.0.0` | Zero-dependency `table1-calc` for clinical Table 1 baselines: continuous and categorical summaries, SMD, missingness and six publication-grade exports; 58-item reconciliation against R 4.6.1; 51/51 tests (`2d19526`) | `pip install "git+https://github.com/871922384/clinical-table1-baseline-cli"` |
| [`clinical-regression-models-cli`](https://github.com/871922384/clinical-regression-models-cli) | `v1.0.0` | Zero-dependency `reg-table2` for publication-grade clinical Table 2: OLS with VIF, logistic, and Zou 2004 modified Poisson with HC0/HC1, crude vs adjusted tables and a vector forest plot; 277-item reconciliation against R 4.6.1; 64/64 tests (`bdb2c93`) | `pip install "git+https://github.com/871922384/clinical-regression-models-cli"` |
| [`clinical-trial-randomization-cli`](https://github.com/871922384/clinical-trial-randomization-cli) | `v1.0.0` | Zero-dependency `rct-rand` for simple, variable permuted-block, stratified and Pocock–Simon minimization allocation with SHA-256 audit manifests, chi-square balance checks and CONSORT text; 32/32 tests (`8e9f0cc`) | `pip install "git+https://github.com/871922384/clinical-trial-randomization-cli"` |
| [`clinical-agreement-reliability-cli`](https://github.com/871922384/clinical-agreement-reliability-cli) | `v1.0.0` | Zero-dependency `agree-calc` for Cohen / weighted / Fleiss κ, Gwet AC1, six ICC forms, Lin's CCC, Bland–Altman with LoA confidence intervals and Cronbach α with Feldt intervals; 115-item reconciliation against R 4.6.1; 55/55 tests (`61e41a7`) | `pip install "git+https://github.com/871922384/clinical-agreement-reliability-cli"` |
| [`clinical-evidence-grading-grade-cli`](https://github.com/871922384/clinical-evidence-grading-grade-cli) | `v1.0.0` | Zero-dependency `grade-sof` for GRADE certainty and Summary of Findings: pooled OR / RR / HR → absolute risk per 1,000, Altman NNT, Optimal Information Size, five downgrade plus three upgrade domains, numbered footnotes and Markdown / LaTeX / HTML / CSV / JSON / SVG export; 34/34 tests, R 4.6.1 bit-identical Δ=0.0 (`65304d6`) | `pip install "git+https://github.com/871922384/clinical-evidence-grading-grade-cli"` |
| [`missing-data-rubins-rules-cli`](https://github.com/871922384/missing-data-rubins-rules-cli) | `v1.0.0` | Zero-dependency missing-data audit and Rubin's Rules pooling with Barnard–Rubin degrees of freedom, FMI and tipping-point sensitivity heatmaps; 40/40 tests, R 4.6.1 absolute difference 0 / maximum relative difference 6.2e-14 (`fa628ae`) | `pip install "git+https://github.com/871922384/missing-data-rubins-rules-cli"` |
| [`clinical-missing-data-imputation-cli`](https://github.com/871922384/clinical-missing-data-imputation-cli) | `v1.0.0` | Zero-dependency `clinical-mice` for MICE / PMM multiple imputation: chained equations, donor selection, convergence and missingness diagnostics, and Rubin's Rules pooling with Barnard–Rubin degrees of freedom; 77-item reconciliation against R 4.6.1 `mice`, maximum relative difference 1.20e-14; 447/447 tests, wheel and sdist attached (`c41cf1e`) | `pip install "git+https://github.com/871922384/clinical-missing-data-imputation-cli"` |
| [`clinical-multiple-testing-fdr-cli`](https://github.com/871922384/clinical-multiple-testing-fdr-cli) | `v1.0.0` | Zero-dependency `fdr-calc` for seven FWER/FDR methods, Storey q-values and Lan-DeMets O'Brien-Fleming / Pocock / HSD group-sequential boundaries; 59/59 tests, bit-identical to R `p.adjust` (Δ=0.0) and checked against `mvtnorm` (`afa2b5b`) | `pip install "git+https://github.com/871922384/clinical-multiple-testing-fdr-cli"` |
| [`clinical-competing-risks-cif-cli`](https://github.com/871922384/clinical-competing-risks-cif-cli) | `v1.0.0` | Zero-dependency `cif-calc` for Aalen-Johansen cumulative incidence with Aalen influence-function SEs and log-log CIs, the Gray (1988) K-sample test, cause-specific Cox and Fine-Gray IPCW subdistribution hazards, plus a number-at-risk SVG; R 4.6.1 `cmprsk` / `survival` parity, 6/6 CI jobs green; 488/488 tests, wheel and sdist attached (`4e308db`) | `pip install "git+https://github.com/871922384/clinical-competing-risks-cif-cli"` |
| [`clinical-network-meta-analysis-cli`](https://github.com/871922384/clinical-network-meta-analysis-cli) | `v1.0.0` | Zero-dependency Rücker (2012) graph-theoretical network meta-analysis: multi-arm pseudoinverse down-weighting, common-effect and generalised DerSimonian-Laird random effects, `Q_total = Q_within + Q_between`, all-pairs league table, P-score ranking and back-calculation node-splitting; R `netmeta 3.9.0` maximum absolute difference 1.07e-14; 413/413 tests (`df07cf4`) | `pip install "git+https://github.com/871922384/clinical-network-meta-analysis-cli"` |
| [`clinical-epidemiology-calculators-cli`](https://github.com/871922384/clinical-epidemiology-calculators-cli) | `v1.0.0` | Zero-dependency `clinical-epi` for six core epidemiology engines: stratified Mantel-Haenszel OR/RR with Robins-Breslow-Greenland intervals, CMH and Breslow-Day; direct ASR with Fay-Feuer and indirect SMR with Byar / exact Poisson; person-time incidence with mid-P and exact intervals; Levin / Miettinen PAF; paired McNemar; Wallinga-Lipsitch R0; JSON, Markdown and R output; R 4.6.1 parity to 9.9e-14; 136/136 tests (`b27f2fc`) | `pip install "git+https://github.com/871922384/clinical-epidemiology-calculators-cli"` |
| [`clinical-pharmacokinetics-nca-cli`](https://github.com/871922384/clinical-pharmacokinetics-nca-cli) | `v1.0.0` | Zero-dependency `clinical-pk` for non-compartmental analysis with linear and linear-up/log-down trapezoids, average bioequivalence TOST 90% confidence intervals with 80.00–125.00 and narrow-therapeutic limits, one-compartment IV bolus and oral Bateman models with exact steady-state superposition, and a dual-panel linear + semi-log SVG figure; R 4.6.1 parity to 1.1e-13; 189/189 tests (`249a224`) | `pip install "git+https://github.com/871922384/clinical-pharmacokinetics-nca-cli"` |
| [`clinical-prediction-model-calibration-cli`](https://github.com/871922384/clinical-prediction-model-calibration-cli) | `v1.0.0` | Zero-dependency `clinical-predcal` for prediction-model validation: calibration-in-the-large and slope, O/E ratio, Brier score, Spiegelhalter test, ICI / E50 / E90 / Emax, Hosmer-Lemeshow, DeLong AUC, decision curve analysis, continuous and categorical NRI, IDI and delta AUC; R 4.6.1 (`glm`, `pROC`, `rms`, `dcurves`) parity to 1.8e-11; 313/313 tests (`1d8a12a`) | `pip install "git+https://github.com/871922384/clinical-prediction-model-calibration-cli"` |
| [`clinical-longitudinal-lmm-cli`](https://github.com/871922384/clinical-longitudinal-lmm-cli) | `v1.0.0` | Zero-dependency `clinical-lmm` for longitudinal repeated measures, cluster-randomised trials and random-intercept linear mixed models: REML/ML fits, ICC and design effect, repeated-measures ANOVA with GG/HF epsilon, cluster-trial power and a publication SVG trajectory plot; R 4.6.1 (`nlme`, `car`) parity with largest relative difference 3.1e-7; 295/295 tests (`b362453`) | `pip install "git+https://github.com/871922384/clinical-longitudinal-lmm-cli"` |
| [`clinical-dose-response-curves-cli`](https://github.com/871922384/clinical-dose-response-curves-cli) | `v1.0.0` | Zero-dependency `clinical-dr` for preclinical dose-response fitting: 4PL/5PL Hill curves with EC/IC and t intervals, quantal probit/logit ED50 with Fieller intervals, Michaelis-Menten kinetics, and Bliss/HSA/Loewe synergy with semi-log and heatmap SVG; R 4.6.1 (`nls` 7.3e-7, `glm` 7.5e-11, synergy 1.8e-14); 251/251 tests (`a53d386`) | `pip install "git+https://github.com/871922384/clinical-dose-response-curves-cli"` |
| [`clinical-parametric-survival-aft-cli`](https://github.com/871922384/clinical-parametric-survival-aft-cli) | `v1.0.0` | Zero-dependency `clinical-aft` for parametric survival and HTA extrapolation: Weibull, exponential, log-normal, log-logistic and Gompertz exact MLE, AFT regression, AIC/AICc/BIC model selection, landmark survival and RMST with delta-method intervals, deterministic cross-platform SVG; R 4.6.1 `survival::survreg` coefficients to 3.2e-8 and logLik to 5.1e-13; 409/409 tests (`4683fa9`) | `pip install "git+https://github.com/871922384/clinical-parametric-survival-aft-cli"` |
| [`clinical-quasi-experimental-its-did-cli`](https://github.com/871922384/clinical-quasi-experimental-its-did-cli) | `v1.0.0` | Zero-dependency `clinical-its-did` for clinical quasi-experimental evaluation: segmented interrupted time series with Durbin-Watson and Ljung-Box diagnostics, Newey-West HAC, AR(1) GLS by profile likelihood, controlled ITS, two-way fixed-effects difference-in-differences with CR1 unit-clustered SEs, an event study with a joint pre-trend F-test, deterministic cross-platform SVG plots and `--r-code`; R 4.6.1 parity to 7.2e-14; 312/312 tests (`9220dea`) | `pip install "git+https://github.com/871922384/clinical-quasi-experimental-its-did-cli"` |
| [`clinical-nonparametric-exact-tests-cli`](https://github.com/871922384/clinical-nonparametric-exact-tests-cli) | `v1.0.0` | Zero-dependency `clinical-nonparam` for nonparametric and exact clinical biostatistics: Mann-Whitney U/W with exact or asymptotic p, Hodges-Lehmann median shift and 95% CI, Cliff's delta and Vargha-Delaney A; paired signed-rank with Walsh pseudomedian; tie-corrected Kruskal-Wallis with epsilon-squared and Dunn post-hoc; Friedman with Kendall's W and Conover/Nemenyi; exact categorical tests (2×2 Fisher with mid-p and Cornfield CI, Fisher-Freeman-Halton, Cochran-Armitage, Cochran's Q, Clopper-Pearson, Spearman/Kendall); deterministic SVG plots and `--r-code`; R 4.6.1 parity to 2.7e-14; 361/361 tests (`36e21c2`) | `pip install "git+https://github.com/871922384/clinical-nonparametric-exact-tests-cli"` |
| [`clinical-bayesian-trial-design-cli`](https://github.com/871922384/clinical-bayesian-trial-design-cli) | `v1.0.0` | Zero-dependency `clinical-bayes-trial` for Bayesian trial design and monitoring: exact Beta-Binomial posterior with equal-tailed and HPD intervals, P(p > p0) and Savage-Dickey BF10; exact predictive probability of success; Simon (1989) two-stage optimal and minimax designs; BOIN escalation boundaries with seeded operating characteristics; O'Hagan Bayesian assurance; deterministic SVG posterior and BOIN OC figures and `--r-code`; R 4.6.1 parity to Simon 3.6e-14, BOIN 1.0e-15, Beta-Binomial 7.8e-16; 297/297 tests (`d652ab4`) | `pip install "git+https://github.com/871922384/clinical-bayesian-trial-design-cli"` |
| [`clinical-subgroup-interaction-forest-cli`](https://github.com/871922384/clinical-subgroup-interaction-forest-cli) | `v1.0.0` | Zero-dependency `clinical-subgroup` for clinical trial subgroup analysis: exact 2×2 stratum effects with inverse-variance, Mantel-Haenszel and DerSimonian-Laird pooling; Cochran Q, Breslow-Day and Gail-Simon (1985) interaction tests; Bonferroni, Holm and Benjamini-Hochberg adjusted interaction p-values; individual-level arm × subgroup regression for linear, logistic and modified Poisson models; and deterministic forest-plot SVG; R 4.6.1 parity to 8.97e-13; 619/619 tests (`24d41b0`) | `pip install "git+https://github.com/871922384/clinical-subgroup-interaction-forest-cli"` |
| [`clinical-causal-mediation-analysis-cli`](https://github.com/871922384/clinical-causal-mediation-analysis-cli) | `v1.0.0` | Zero-dependency `clinical-mediation` for clinical causal mediation analysis: Imai–Keele–Tingley potential-outcomes ACME/ADE decomposition, Sobel / Aroian / Goodman tests, exposure-mediator interaction, deterministic Monte-Carlo inference, Imai–Keele–Yamamoto residual-correlation sensitivity analysis and publication-ready SVG; R 4.6.1 parity within 9.1e-14; 352/352 tests (`b90ca98`) | `pip install "git+https://github.com/871922384/clinical-causal-mediation-analysis-cli"` |
| [`jikeyan-open-api-sdk`](https://github.com/871922384/jikeyan-open-api-sdk) | `v1.4.0` | Zero-dependency Python and Node/TypeScript SDK plus CLI for the public REST API: 10 `/api/v1/*` endpoints, eight-language MeSH × design links for all 10 designs, OA journal checklist/submission-kit links, shift comparison links and the hosted manuscript-review tools; 132 Python + 78 Node tests (`83ad473`) | `pip install "git+https://github.com/871922384/jikeyan-open-api-sdk"` |
| [`clinical-biostatistics-r-templates`](https://github.com/871922384/clinical-biostatistics-r-templates) | `v1.0.0` | 16 independent R 4.x clinical-biostatistics scripts with synthetic datasets, a base-R verification suite and Quarto/Markdown templates; covers sample size, Table 1/2, survival, competing risks, ROC/DCA, meta-analysis, network meta-analysis, propensity scores, agreement, Rubin's rules, multiple testing, GRADE/NNT, randomization audit, a public-API client and PRISMA 2020; 71/71 tests (`84fa029`) | `git clone https://github.com/871922384/clinical-biostatistics-r-templates.git` |
| [`clinical-study-protocol-generator-cli`](https://github.com/871922384/clinical-study-protocol-generator-cli) | `v1.1.0` | Zero-dependency `clinical-protocol` CLI that scaffolds complete protocols for all 10 study designs in Chinese or English and Markdown/JSON/LaTeX, with CONSORT/SPIRIT/PRISMA/STROBE/STARD/TRIPOD/CARE checklist maps, analytic sample-size estimates and copy-ready PubMed / Europe PMC queries; 60/60 tests | `pip install "git+https://github.com/871922384/clinical-study-protocol-generator-cli"` |
| [`pubmed-mesh-clinical-queries-cli`](https://github.com/871922384/pubmed-mesh-clinical-queries-cli) | `v1.0.0` | Zero-dependency `pubmed-query` CLI that builds balanced PubMed / Europe PMC / OpenAlex searches for all 10 designs, with broad/narrow presets, PICO composition, static query validation and a PRISMA-S record; 103/103 tests | `pip install "git+https://github.com/871922384/pubmed-mesh-clinical-queries-cli"` |
| [`medical-systematic-review-prisma-cli`](https://github.com/871922384/medical-systematic-review-prisma-cli) | `v1.0.0` | Zero-dependency `prisma-review` CLI for PRISMA 2020: publication-grade SVG flow diagram with four conservation identities, RIS / BibTeX / CSV three-level de-duplication with screening counts, Cochrane RoB 2 traffic-light and weighted summary SVG plots, and a 27-item bilingual checklist; 141/141 tests (`faf178c`) | `pip install "git+https://github.com/871922384/medical-systematic-review-prisma-cli"` |
| [`clinical-research-latex-templates`](https://github.com/871922384/clinical-research-latex-templates) | `v1.0.0` | Eight journal-neutral LaTeX templates for RCT/CONSORT, observational/STROBE, systematic review/PRISMA 2020, diagnostic/STARD, prediction/TRIPOD, case report/CARE, protocol/SPIRIT, and cover letter plus point-by-point response; all eight compile with `pdflatex`; synthetic data only; 43/43 tests (`fc7457d`) | `git clone https://github.com/871922384/clinical-research-latex-templates.git` |

---

## Global Shift Work & `.ics` Calendars

| Repository | Version | What it provides | Install / entry |
| --- | --- | --- | --- |
| [`global-shift-calendars-2027-ics`](https://github.com/871922384/global-shift-calendars-2027-ics) | `v1.0.0` | 273 standard RFC 5545 `.ics` calendars for 2027: 12 countries × 21 shift patterns plus 21 generic calendars, 24 career guides and a zero-dependency Python CLI | `git clone https://github.com/871922384/global-shift-calendars-2027-ics.git` |
| [`shift-work-ics-mcp`](https://github.com/871922384/shift-work-ics-mcp) | `v1.0.0` | Zero-auth, zero-dependency MCP server with 10 shift-planning tools: 13 shift patterns, day-by-day schedules, RFC 5545 `.ics` export, 2026–2027 holiday collision checks across nine countries, scheduled-hour metrics, night-shift sleep plans, Dinic max-flow annual-leave allocation, SHA-256-audited duty draws and shift-swap summaries; runs locally over stdio, never calls the network; 147/147 tests (`e0163e7`) | `npx -y github:871922384/shift-work-ics-mcp` |

---

## Curated Awesome Indexes

| Repository | What it covers |
| --- | --- |
| [`awesome-free-clinical-research-tools`](https://github.com/871922384/awesome-free-clinical-research-tools) | Annotated directory of free clinical research tools, the 7,500-journal OA library, the 968-page 8-language glossary, 400 biostatistics guides, reporting checklists and the MCP surface |
| [`awesome-shift-work-schedules-and-ics-templates`](https://github.com/871922384/awesome-shift-work-schedules-and-ics-templates) | Global shift `.csv` / `.ics` templates, the 2027 holiday-overlap calendar matrix, country indexes, 24 career guides and agent/MCP access |
| [`clinical-research-and-shift-templates`](https://github.com/871922384/clinical-research-and-shift-templates) | Downloadable clinical research project, submission and shift-rotation templates, cross-linked with both Awesome indexes |

Including this profile repository, the ecosystem is **52 public repositories** in total. / 连同本 Profile 总控仓，生态共 **52 个公开仓库**。

---

## Live sites / 线上站点

Four public entry points, 24,697,728 indexable URLs across 8 languages (dynamic 24,563,840 + static 133,888), 31,827× the 776-URL cold start. No account is required. Every page carries the same product call-to-action and is served through the zero-dependency Go SSR engine with a built-in request limiter.

四个公开入口，8 语种共 24,697,728 条可索引 URL（动态 24,563,840 + 静态 133,888，较冷启动 776 URL 扩容 31,827 倍），全部免账号访问。全站页面统一挂载产品入口（CTA），Go SSR 服务内置请求限流器。

| Site | Language | Focus |
| --- | --- | --- |
| [global.jikeyan.cn/en/](https://global.jikeyan.cn/en/) | English | Clinical research tools, 27,063-title OA journal directory with 27,063 × 2 checklists and submission kits, 30,956 MeSH terms × 10 designs, 1,000,000 open-access papers, biostatistics guides, glossary, checklists and phrasebank |
| [jikeyan.cn/](https://jikeyan.cn/) | 中文 | 临床科研工具、OA 期刊库、MeSH 检索词库、开放获取文献库、生物统计指南、术语库、核对单与句型库 |
| [jipaiban.junshian.cn/](https://jipaiban.junshian.cn/) | 中文 | 618,956 页倒班站（609,758 条 SSR 排班 URL + 9,198 条静态页）：倒班周期工具、[动态 `.ics` 引擎](https://jipaiban.junshian.cn/shift-hub/)、排班模板、2027 节假日重叠日历、1,536 页 24 职业 × 8 适配班制页与 [210 对班制两两对比矩阵](https://jipaiban.junshian.cn/compare/) |
| [jipaiban.junshian.cn/en/calendars-2027/](https://jipaiban.junshian.cn/en/calendars-2027/) | English | 2027 shift calendars by country, pattern and month, plus the [dynamic `.ics` shift hub](https://jipaiban.junshian.cn/en/shift-hub/) |

### Live workbench & free browser tools / 线上工作台与免费浏览器工具

- **[Global Research Workbench](https://global.jikeyan.cn/en/workbench/)** — local-first research desk in the browser with Academic / LLM dual-BYOK support: multi-source search, lawful open-access reading, citation graph, reference verification and a local project store. No account required. / 本地优先的在线科研工作台，支持学术 / LLM 双 BYOK，免账号使用。
- **[Screening Workbench](https://global.jikeyan.cn/en/tools/screening-workbench/)** — free, browser-local title/abstract and full-text screening desk as a lightweight alternative to cloud review platforms; records stay in the browser. / 免费、浏览器本地运行的文献筛选工作台，记录不出本地。
- **[CONSORT 2025 / STROBE Flow Builder](https://global.jikeyan.cn/en/tools/consort-flow-builder/)** — browser-local participant flow diagram builder with structured counts and clean export.
- **[Table 1 Generator](https://global.jikeyan.cn/en/tools/table1-generator/)** · **[RoB 2 Traffic Light](https://global.jikeyan.cn/en/tools/rob2-traffic-light/)** · **[Dose–Response / IC50 Fitter](https://global.jikeyan.cn/en/tools/dose-response-ic50/)** · **[Bland–Altman Agreement](https://global.jikeyan.cn/en/tools/bland-altman-agreement/)** — free, no-login calculators that run entirely in the browser.
- **[Sample Size Pro](https://global.jikeyan.cn/en/tools/sample-size-pro/)** · **[Calibration Nomogram](https://global.jikeyan.cn/en/tools/calibration-nomogram/)** — browser-local sample-size planning and prediction-model calibration nomograms, consistent with the same formulas the CLI tools use.
- **[Subgroup Forest Plot](https://global.jikeyan.cn/en/tools/subgroup-forest-plot/)** · **[Competing-Risks CIF](https://global.jikeyan.cn/en/tools/competing-risks-cif/)** · **[Reporting Checklist Studio](https://global.jikeyan.cn/en/tools/reporting-checklist-studio/)** — browser-local forest plot builder for subgroup interaction, Aalen-Johansen cumulative incidence with the Gray test, and a checklist workspace that assembles CONSORT / STROBE / PRISMA / STARD / TRIPOD / CARE items; nothing leaves the page.
- **[Jiyue for the web (EN)](https://global.jikeyan.cn/en/jiyue/)** · **[Paper Reading Card](https://global.jikeyan.cn/en/tools/paper-reading-card/)** — the local-first PDF reader described for the global audience, plus a card generator for structured paper notes; imported PDFs and notes stay on the device.
- **[Night-Shift Sleep Planner](https://jipaiban.junshian.cn/en/tools/night-shift-sleep-planner/)** · **[Printable Shift Calendar](https://jipaiban.junshian.cn/en/tools/printable-shift-calendar/)** · **[Holiday Shift Checker](https://jipaiban.junshian.cn/en/tools/holiday-shift-checker/)** · **[Shift Swap Card](https://jipaiban.junshian.cn/en/tools/shift-swap-card/)** · **[Shift Overlap Finder](https://jipaiban.junshian.cn/en/tools/shift-overlap-finder/)** — English self-service shift tools; they do not compute wages or auto-roster a department. / 英文倒班自助工具，不算薪、不做科室自动排班。
- **Shift draw tools** — [Annual-Leave Lottery](https://jipaiban.junshian.cn/tools/annual-leave-lottery/), [Lucky Draw](https://jipaiban.junshian.cn/tools/lucky-draw/) and [Fair Duty Draw](https://jipaiban.junshian.cn/tools/fair-duty-draw/) for transparent, auditable shift and leave assignment; they do not compute wages or auto-roster a department. / 公开可复核的休假与值班抽签工具，不算薪、不做科室自动排班。

### Machine-readable endpoints / 机器可读接口

No key, no login, no rate-limit key. These endpoints are intended for agents, crawlers and reproducible scripts.

| Surface | URL |
| --- | --- |
| Agent manifest | [`jikeyan.cn/.well-known/agent.json`](https://jikeyan.cn/.well-known/agent.json) |
| MCP descriptor | [`jikeyan.cn/.well-known/mcp.json`](https://jikeyan.cn/.well-known/mcp.json) |
| Public REST API (OpenAPI) | [`global.jikeyan.cn/api/v1/openapi.json`](https://global.jikeyan.cn/api/v1/openapi.json) |
| LLM full-text corpus | [`jikeyan.cn/llms-full.txt`](https://jikeyan.cn/llms-full.txt) |
| Catalog JSON | [`/api/catalog/checklists.json`](https://jikeyan.cn/api/catalog/checklists.json) · [`/biostatistics.json`](https://jikeyan.cn/api/catalog/biostatistics.json) · [`/phrasebank.json`](https://jikeyan.cn/api/catalog/phrasebank.json) · [`/oa-journals.json`](https://jikeyan.cn/api/catalog/oa-journals.json) |
| NLM MeSH vocabulary | [`jikeyan.cn/mesh/`](https://jikeyan.cn/mesh/) · [`global.jikeyan.cn/en/mesh/`](https://global.jikeyan.cn/en/mesh/) (30,956 terms) |
| OA journal directory | [`jikeyan.cn/oa-directory/`](https://jikeyan.cn/oa-directory/) · [`global.jikeyan.cn/en/oa-directory/`](https://global.jikeyan.cn/en/oa-directory/) (27,063 titles; 27,063 × 2 kits) |
| Open-access papers | [`jikeyan.cn/oa-papers/`](https://jikeyan.cn/oa-papers/) · [`global.jikeyan.cn/en/oa-papers/`](https://global.jikeyan.cn/en/oa-papers/) (1,000,000 papers × 8 languages) |
| Dynamic `.ics` shift engine | [`jipaiban.junshian.cn/en/shift-hub/`](https://jipaiban.junshian.cn/en/shift-hub/) |
| Shift template catalog | [`jipaiban.junshian.cn/catalog/shift-templates.json`](https://jipaiban.junshian.cn/catalog/shift-templates.json) |

### Install from PyPI / 从 PyPI 安装

Four official packages are published on PyPI, no clone required:

```bash
pip install medical-sample-size-calculator   # 15 clinical sample-size and power formulas
pip install pubmed-doi-open-access-cli       # DOI / PMID / PMCID lookup and lawful OA search
pip install clinical-figures                 # 12 publication-grade SVG figure types
pip install meta-analysis-calculator-cli     # OR / RR / RD / MD / SMD / HR pooling
```

四个官方 PyPI 包：`medical-sample-size-calculator`、`pubmed-doi-open-access-cli`、`clinical-figures`、`meta-analysis-calculator-cli`。

---

## Compliance boundaries / 合规边界

These boundaries are part of the product, not a footnote.

- **Public metadata or synthetic data only.** Datasets contain open bibliographic metadata or synthetic demonstration records. No real patient records, no protected health information (PHI), no medical diagnosis or treatment advice.
- **No commercial citation metrics.** No impact factor, JCR quartile, CiteScore, partition snapshot or journal ranking is published or implied.
- **No paywall bypass.** Open-access discovery uses lawful sources only and never circumvents publisher access controls.
- **No payroll or staffing automation.** Shift calendars support personal and team schedule planning; they do not calculate wages, overtime or allowances, and they are not departmental auto-rostering systems.
- **No institutional endorsement.** Nothing here claims hospital, journal or society backing.

以上边界属于产品定义的一部分：仅含公开元数据或合成示例数据；不发布商业影响因子、分区或期刊排名；不绕过付费墙；不做算薪或科室自动排班；不宣称任何机构背书。

---

## License

Code is MIT unless a repository states otherwise. Datasets are CC-BY-4.0 unless a repository states otherwise. Each repository carries its own `LICENSE`, `CITATION.cff` and scope statement.

代码默认 MIT，数据集默认 CC-BY-4.0；以各仓库的 `LICENSE`、`CITATION.cff` 与范围说明为准。
