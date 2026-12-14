# Jikeyan Open Research Ecosystem

**Open, no-auth clinical research tools and datasets for people and AI agents.**
**面向人与 AI Agent 的开放、免鉴权临床科研工具与数据集。**

Four repositories carry the public surface of this ecosystem. The other 58 public ecosystem repositories are catalogued in **[CLI-INDEX.md](CLI-INDEX.md)**. No repository has been deleted or archived.

---

## Flagship repositories

| Repository | Version | What it provides | Entry point |
| --- | --- | --- | --- |
| [`jikeyan-research-mcp`](https://github.com/871922384/jikeyan-research-mcp) | `v2.3.0` | MCP server with 44 no-auth tools over stdio: literature and ClinicalTrials.gov search, lawful open-access full-text slicing, citation-graph work, R-checked clinical biostatistics, systematic-review and reporting helpers, and shift scheduling. Ships 8 CC-BY-4.0 datasets. MIT, Node.js >= 20, two runtime dependencies. | `npx -y github:871922384/jikeyan-research-mcp` installs from the GitHub repository. The package is not on the npm registry yet, so no npm-registry install is listed here. |
| [`jikeyan-scholar-workbench`](https://github.com/871922384/jikeyan-scholar-workbench) | `v1.0.0` | Local-first, zero-auth research desk: multi-source literature search, lawful open-access reading, citation-graph exploration, reference verification and a local SQLite project store behind a no-CDN web UI. Python 3.10+. | Wheel and sdist on [Releases](https://github.com/871922384/jikeyan-scholar-workbench/releases). |
| [`jikeyan-agent-skills`](https://github.com/871922384/jikeyan-agent-skills) | `v1.8.0` | 28 Agent Skills for clinical biostatistics, literature work, systematic-review screening, reporting checklists and shift scheduling. Each ships a `SKILL.md` and works in any runtime that reads that format. | `npx skills add 871922384/jikeyan-agent-skills`, the install command documented in the repository (skills CLI). |
| [`jikeyan-scholar-extension`](https://github.com/871922384/jikeyan-scholar-extension) | `v1.0.0` | Manifest V3 browser companion for Chrome, Edge and Firefox: captures DOI metadata from a scholarly page, looks up lawful open-access full text and copies a formatted citation. | Load `manifest.json` (Chromium) or `manifest.firefox.json` (Firefox) unpacked, or use the packaged zips on [Releases](https://github.com/871922384/jikeyan-scholar-extension/releases). |

### Notes on scope

- The npm registry does not serve `jikeyan-research-mcp` at the time of writing. Use the GitHub source install above; the repository README is the source of truth for client configuration.
- The workbench and the extension publish build artifacts on their GitHub Releases pages. No marketplace listing is claimed for either.
- Every repository states what it does not do. See [Compliance boundaries](#compliance-boundaries--合规边界).

---

## Live sites / 线上站点

| Site | Language | Focus |
| --- | --- | --- |
| [global.jikeyan.cn/en/](https://global.jikeyan.cn/en/) | English | Clinical research tools, open-access journal directory, MeSH search vocabulary, open-access papers, biostatistics guides and reporting checklists |
| [jikeyan.cn/](https://jikeyan.cn/) | 中文 | 临床科研工具、开放获取期刊库、MeSH 检索词库、开放获取文献库、生物统计指南与核对单 |
| [jipaiban.junshian.cn/](https://jipaiban.junshian.cn/) | 中文 | 倒班周期工具、动态 `.ics` 引擎、排班模板、2027 节假日重叠日历与班制对比 |
| [jipaiban.junshian.cn/en/calendars-2027/](https://jipaiban.junshian.cn/en/calendars-2027/) | English | 2027 shift calendars by country, pattern and month, plus the [dynamic `.ics` shift hub](https://jipaiban.junshian.cn/en/shift-hub/) |

Live entry points: [Global Research Workbench](https://global.jikeyan.cn/en/workbench/) · [browser tools hub](https://global.jikeyan.cn/en/tools/). No account is required.

---

## Machine-readable endpoints / 机器可读接口

No key, no login. These endpoints are intended for agents, crawlers and reproducible scripts.

| Surface | URL |
| --- | --- |
| Agent manifest | [`jikeyan.cn/.well-known/agent.json`](https://jikeyan.cn/.well-known/agent.json) |
| MCP descriptor | [`jikeyan.cn/.well-known/mcp.json`](https://jikeyan.cn/.well-known/mcp.json) |
| Public REST API (OpenAPI) | [`global.jikeyan.cn/api/v1/openapi.json`](https://global.jikeyan.cn/api/v1/openapi.json) |
| LLM full-text corpus | [`jikeyan.cn/llms-full.txt`](https://jikeyan.cn/llms-full.txt) |
| Catalog JSON | [`checklists.json`](https://jikeyan.cn/api/catalog/checklists.json) · [`biostatistics.json`](https://jikeyan.cn/api/catalog/biostatistics.json) · [`phrasebank.json`](https://jikeyan.cn/api/catalog/phrasebank.json) · [`oa-journals.json`](https://jikeyan.cn/api/catalog/oa-journals.json) |
| NLM MeSH vocabulary | [`jikeyan.cn/mesh/`](https://jikeyan.cn/mesh/) · [`global.jikeyan.cn/en/mesh/`](https://global.jikeyan.cn/en/mesh/) |
| Open-access journal directory | [`jikeyan.cn/oa-directory/`](https://jikeyan.cn/oa-directory/) · [`global.jikeyan.cn/en/oa-directory/`](https://global.jikeyan.cn/en/oa-directory/) |
| Open-access papers | [`jikeyan.cn/oa-papers/`](https://jikeyan.cn/oa-papers/) · [`global.jikeyan.cn/en/oa-papers/`](https://global.jikeyan.cn/en/oa-papers/) |
| Dynamic `.ics` shift engine | [`jipaiban.junshian.cn/en/shift-hub/`](https://jipaiban.junshian.cn/en/shift-hub/) |
| Shift template catalog | [`jipaiban.junshian.cn/catalog/shift-templates.json`](https://jipaiban.junshian.cn/catalog/shift-templates.json) |

---

## Install from PyPI / 从 PyPI 安装

Four packages are published on PyPI, no clone required:

```bash
pip install medical-sample-size-calculator   # 15 clinical sample-size and power formulas
pip install pubmed-doi-open-access-cli       # DOI / PMID / PMCID lookup and open-access search
pip install clinical-figures                 # 12 SVG clinical figure types
pip install meta-analysis-calculator-cli     # OR / RR / RD / MD / SMD / HR pooling
```

Package pages: [`medical-sample-size-calculator`](https://pypi.org/project/medical-sample-size-calculator/) · [`pubmed-doi-open-access-cli`](https://pypi.org/project/pubmed-doi-open-access-cli/) · [`clinical-figures`](https://pypi.org/project/clinical-figures/) · [`meta-analysis-calculator-cli`](https://pypi.org/project/meta-analysis-calculator-cli/).

四个官方 PyPI 包：`medical-sample-size-calculator`、`pubmed-doi-open-access-cli`、`clinical-figures`、`meta-analysis-calculator-cli`。

---

## Compliance boundaries / 合规边界

These boundaries are part of the product, not a footnote.

- **Public metadata or synthetic data only.** Datasets contain open bibliographic metadata or synthetic demonstration records. No patient records and no protected health information.
- **No citation metrics.** No journal ranking or citation-metric figure is published or implied.
- **No access-control circumvention.** Open-access discovery uses lawful sources only.
- **No payroll or staffing automation.** Shift tools support personal and team schedule planning; they do not calculate wages, overtime or allowances and are not departmental auto-rostering systems.
- **No institutional claim.** Nothing here implies backing by a hospital, university, journal or society.
- **Educational and planning aids.** Statistical and reporting tools are not a substitute for a statistician, ethics committee or institutional review, and they do not provide medical advice.

以上边界属于产品定义的一部分：仅含公开元数据或合成示例数据，不含患者记录或受保护健康信息；不发布引用指标或期刊排名数据；开放获取检索仅使用合法来源；排班工具只做日程规划，不算薪、不做科室自动排班；不代表任何机构的立场；统计与报告工具仅用于教学与分析规划，不构成医学建议。

---

## License

Code is MIT unless a repository states otherwise. Datasets are CC-BY-4.0 unless a repository states otherwise. Each repository carries its own `LICENSE`, `CITATION.cff` and scope statement.

代码默认 MIT，数据集默认 CC-BY-4.0；以各仓库的 `LICENSE`、`CITATION.cff` 与范围说明为准。
