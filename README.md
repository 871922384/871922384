<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="Jikeyan Open Research Ecosystem — Open clinical research infrastructure for people and AI agents" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="#flagship-repositories">Flagship</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#quick-start--快速开始">Quick Start</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#ecosystem-architecture">Architecture</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#live-portals--线上站点">Live Portals</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#machine-readable-endpoints--机器可读接口">Endpoints</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="CLI-INDEX.md">58-Repo Index</a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#compliance-boundaries--合规边界">Boundaries</a>
</p>

<br>

## Flagship Repositories

Four repositories carry the public surface of the ecosystem. The other **58 public ecosystem repositories** — covering 39 R-checked clinical biostatistics CLIs, reporting checklists, open datasets, shift calendars and harness plugins — are catalogued in **[`CLI-INDEX.md`](CLI-INDEX.md)**. No repository has been deleted or archived.

<p align="center">
  <a href="https://github.com/871922384/jikeyan-research-mcp"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-mcp-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/card-mcp-light.svg"><img alt="jikeyan-research-mcp v2.3.0 — 44 Zero-Auth MCP Tools and 8 CC-BY-4.0 Datasets" src="assets/card-mcp-light.svg" width="48.8%"></picture></a>&nbsp;&nbsp;<a href="https://github.com/871922384/jikeyan-scholar-workbench"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-workbench-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/card-workbench-light.svg"><img alt="jikeyan-scholar-workbench v1.0.0 — Local-First Zero-CDN Research Desk" src="assets/card-workbench-light.svg" width="48.8%"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/871922384/jikeyan-agent-skills"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-skills-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/card-skills-light.svg"><img alt="jikeyan-agent-skills v1.8.0 — 28 Portable Agent Skills" src="assets/card-skills-light.svg" width="48.8%"></picture></a>&nbsp;&nbsp;<a href="https://github.com/871922384/jikeyan-scholar-extension"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-extension-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/card-extension-light.svg"><img alt="jikeyan-scholar-extension v1.0.0 — Manifest V3 Browser Companion" src="assets/card-extension-light.svg" width="48.8%"></picture></a>
</p>

> **Distribution notes**
> - `jikeyan-research-mcp` is installed directly from GitHub (`npx -y github:871922384/jikeyan-research-mcp`); it is not published on the npm registry yet.
> - `jikeyan-scholar-workbench` (wheel / sdist) and `jikeyan-scholar-extension` (Chromium / Firefox MV3 zips) distribute build artifacts via [Workbench Releases](https://github.com/871922384/jikeyan-scholar-workbench/releases) and [Extension Releases](https://github.com/871922384/jikeyan-scholar-extension/releases). No marketplace listing is claimed for either.

---

## Quick Start / 快速开始

```bash
# 1. MCP Server — 44 zero-auth clinical research & shift tools (GitHub source, Node.js >= 20)
npx -y github:871922384/jikeyan-research-mcp

# 2. Agent Skills — 28 portable SKILL.md workflows (Claude Code, Codex, Cursor, etc.)
npx skills add 871922384/jikeyan-agent-skills

# 3. Four official PyPI CLIs — install with zero clone required
pip install medical-sample-size-calculator   # 15 clinical sample-size & power formulas
pip install pubmed-doi-open-access-cli       # DOI / PMID / PMCID lookup & OA search
pip install clinical-figures                 # 12 publication-grade SVG figure types
pip install meta-analysis-calculator-cli     # OR / RR / RD / MD / SMD / HR pooling
```

PyPI pages: [`medical-sample-size-calculator`](https://pypi.org/project/medical-sample-size-calculator/) · [`pubmed-doi-open-access-cli`](https://pypi.org/project/pubmed-doi-open-access-cli/) · [`clinical-figures`](https://pypi.org/project/clinical-figures/) · [`meta-analysis-calculator-cli`](https://pypi.org/project/meta-analysis-calculator-cli/)

---

## Ecosystem Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ecosystem-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ecosystem-light.svg">
    <img alt="Jikeyan Ecosystem Architecture — Human Surfaces, Agent and API Layer, Open Scientific Core" src="assets/ecosystem-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  Explore the complete catalog of <strong>58 specialized repositories</strong> across 11 clinical &amp; shift-work domains → <strong><a href="CLI-INDEX.md">CLI-INDEX.md</a></strong>
</p>

---

## Live Portals / 线上站点

No account required. All public portals serve both human researchers and reproducible automation.

<p align="center">
  <a href="https://global.jikeyan.cn/en/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/site-jikeyan-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/site-jikeyan-light.svg"><img alt="Jikeyan · 极科研 — Clinical Research Portals (global.jikeyan.cn / jikeyan.cn)" src="assets/site-jikeyan-light.svg" width="48.8%"></picture></a>&nbsp;&nbsp;<a href="https://jipaiban.junshian.cn/en/calendars-2027/"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/site-jipaiban-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/site-jipaiban-light.svg"><img alt="Jipaiban · 极排班 — 2027 Shift Calendars and Dynamic .ics Hub (jipaiban.junshian.cn)" src="assets/site-jipaiban-light.svg" width="48.8%"></picture></a>
</p>

<p align="center">
  <strong>Jikeyan:</strong>
  <a href="https://global.jikeyan.cn/en/">English Portal</a> ·
  <a href="https://jikeyan.cn/">中文主站</a> ·
  <a href="https://global.jikeyan.cn/en/workbench/">Global Workbench</a> ·
  <a href="https://global.jikeyan.cn/en/tools/">Browser Tools Hub</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <strong>Jipaiban:</strong>
  <a href="https://jipaiban.junshian.cn/">中文排班</a> ·
  <a href="https://jipaiban.junshian.cn/en/calendars-2027/">2027 Calendars</a> ·
  <a href="https://jipaiban.junshian.cn/en/shift-hub/">Dynamic <code>.ics</code> Hub</a>
</p>

---

## Machine-Readable Endpoints / 机器可读接口

Zero key, zero login — designed for agents, crawlers and reproducible scripts.

| Surface | Endpoint |
| --- | --- |
| **Agent & MCP Discovery** | [`jikeyan.cn/.well-known/agent.json`](https://jikeyan.cn/.well-known/agent.json) · [`jikeyan.cn/.well-known/mcp.json`](https://jikeyan.cn/.well-known/mcp.json) |
| **Public REST API & Corpus** | [`global.jikeyan.cn/api/v1/openapi.json`](https://global.jikeyan.cn/api/v1/openapi.json) · [`jikeyan.cn/llms-full.txt`](https://jikeyan.cn/llms-full.txt) |
| **Catalog JSON** | [`checklists.json`](https://jikeyan.cn/api/catalog/checklists.json) · [`biostatistics.json`](https://jikeyan.cn/api/catalog/biostatistics.json) · [`phrasebank.json`](https://jikeyan.cn/api/catalog/phrasebank.json) · [`oa-journals.json`](https://jikeyan.cn/api/catalog/oa-journals.json) |
| **NLM MeSH Vocabulary** | [`jikeyan.cn/mesh/`](https://jikeyan.cn/mesh/) · [`global.jikeyan.cn/en/mesh/`](https://global.jikeyan.cn/en/mesh/) |
| **OA Journals & Papers** | [`oa-directory/`](https://global.jikeyan.cn/en/oa-directory/) ([中文](https://jikeyan.cn/oa-directory/)) · [`oa-papers/`](https://global.jikeyan.cn/en/oa-papers/) ([中文](https://jikeyan.cn/oa-papers/)) |
| **Shift Engine & Templates** | [`jipaiban.junshian.cn/en/shift-hub/`](https://jipaiban.junshian.cn/en/shift-hub/) · [`shift-templates.json`](https://jipaiban.junshian.cn/catalog/shift-templates.json) |

---

## Compliance Boundaries / 合规边界

These boundaries are part of the product definition, not a footnote.

| Principle | Scope |
| --- | --- |
| **Public or synthetic data only** | Open bibliographic metadata or synthetic demonstration records only. No patient records and no protected health information. |
| **No citation metrics** | No journal ranking or citation-metric figure is published or implied. |
| **Lawful open access only** | Open-access discovery uses lawful sources only; no access-control circumvention. |
| **No payroll or auto-rostering** | Shift tools support personal and team schedule planning only — no wage/overtime calculation and no departmental auto-rostering. |
| **No institutional claim** | Nothing here implies endorsement or backing by any hospital, university, journal or society. |
| **Educational & planning aids** | Statistical and reporting tools do not substitute for a statistician, ethics committee or institutional review, and do not provide medical advice. |

<details>
<summary>中文合规边界与开源许可说明</summary>

<br>

以上边界属于产品定义的一部分：仅含公开元数据或合成示例数据，不含患者记录或受保护健康信息；不发布引用指标或期刊排名数据；开放获取检索仅使用合法来源；排班工具只做日程规划，不算薪、不做科室自动排班；不代表任何机构的立场；统计与报告工具仅用于教学与分析规划，不构成医学建议。

代码默认 **MIT**，数据集默认 **CC-BY-4.0**；具体以各仓库的 `LICENSE`、`CITATION.cff` 与范围说明为准。

</details>

---

<p align="center">
  <sub>Code licensed <strong>MIT</strong> · Datasets licensed <strong>CC-BY-4.0</strong> · Each repository carries its own <code>LICENSE</code>, <code>CITATION.cff</code> and scope statement.</sub>
</p>
