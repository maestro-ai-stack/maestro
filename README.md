<p align="center"><img src=".github/maestro-logo.png" alt="Maestro" width="120" /></p>
<h1 align="center">maestro-hero</h1>
<p align="center"><strong>Complex engineering should compound, not restart.</strong></p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT" /></a>
  <a href="https://www.python.org/downloads/"><img src="https://img.shields.io/badge/python-3.11%2B-blue.svg" alt="Python 3.11+" /></a>
  <a href="https://maestro.onl"><img src="https://img.shields.io/badge/maestro.onl-website-black" alt="maestro.onl" /></a>
</p>
<p align="center">
  <a href="https://maestro.onl">Website</a> · <a href="https://ra.maestro.onl">RA Data (Live Product)</a> · <a href="mailto:hello@maestro.onl">Get in Touch</a>
</p>

---

## The Problem

A county-level spatial join in climate research uses the same logic as a zip-code mapping in insurance analytics. An invoice extraction pipeline for a law firm follows the same pattern as a medical record parser. The domains differ. The engineering does not.

**$1.8 trillion** will be spent on enterprise automation by 2030. Most of that money will build pipelines that look almost identical to pipelines built last month, in a different department, for a different client. The operations repeat. The implementations never compound.

Agent frameworks tried to fix this by abstracting the orchestration layer — prompt chains, node graphs, workflow builders. They got the abstraction wrong. The bottleneck was never orchestration. It was **data acquisition, memory, and domain-specific analysis** — the unglamorous infrastructure that every real agent needs but no framework provides.

## The Thesis

We build AI infrastructure where **every project deposits a reusable module**.

```
CLIENT REQUEST ──→ PROJECT DELIVERY ──→ SKILL EXTRACTED
                                              │
                                              ▼
                                        SKILL LIBRARY
                                              │
                              ┌───────────────┤
                              ▼               ▼
                    Next project           Next project
                    is faster              is cheaper
```

This is not a framework. It is a stack of production-grade tools — each solving one hard infrastructure problem — that compound across projects and domains. Academic data engineering was the first domain. Document intelligence, compliance, and workflow automation are next.

## The Stack

| Component | What it solves | Install | Repo |
|---|---|---|---|
| **[maestro-fetch](https://github.com/maestro-ai-stack/maestro-fetch)** | Universal data acquisition — give it any URL (web, PDF, Excel, cloud, video, geospatial) and get back clean markdown or structured data. 7 adapters, 3 browser backends, community source plugins. | `pip install maestro-fetch` | [![GitHub](https://img.shields.io/github/stars/maestro-ai-stack/maestro-fetch?style=social)](https://github.com/maestro-ai-stack/maestro-fetch) |
| **[maestro-memory](https://github.com/maestro-ai-stack/maestro-memory)** | Cognitive-inspired agent memory — BM25 + embeddings + knowledge graph + ACT-R temporal decay. Single SQLite file, zero config, zero API keys. | `pip install maestro-memory` | [![GitHub](https://img.shields.io/github/stars/maestro-ai-stack/maestro-memory?style=social)](https://github.com/maestro-ai-stack/maestro-memory) |
| **[maestro-analyze](https://github.com/maestro-ai-stack/maestro-analyze)** | Plugin-based data analysis — 26+ chart types, DuckDB backend, automatic visualization routing. Describe what you want, get the chart. | `pip install maestro-analyze` | [![GitHub](https://img.shields.io/github/stars/maestro-ai-stack/maestro-analyze?style=social)](https://github.com/maestro-ai-stack/maestro-analyze) |
| **[maestro-fetch-sources](https://github.com/maestro-ai-stack/maestro-fetch-sources)** | Community data adapters — World Bank, FRED, arXiv, NOAA, and growing. Each adapter is a single Python file. | contributor repo | [![GitHub](https://img.shields.io/github/stars/maestro-ai-stack/maestro-fetch-sources?style=social)](https://github.com/maestro-ai-stack/maestro-fetch-sources) |
| **[maestro-creative](https://github.com/maestro-ai-stack/maestro-creative)** | Programmatic content generation — presentations, posters, handbooks, landing pages, generative art, motion graphics. 10+ output formats. | coming soon | [![GitHub](https://img.shields.io/github/stars/maestro-ai-stack/maestro-creative?style=social)](https://github.com/maestro-ai-stack/maestro-creative) |

Every component works standalone. Together, they form the infrastructure layer that AI agents need but frameworks don't provide.

## Proven in Production

These are not prototypes. They run daily, serve real clients, and process real data.

| Metric | Value |
|---|---|
| Rows delivered | **70,000,000+** |
| OCR accuracy | **94.9%** on degraded historical documents |
| GPU acceleration | **100x** vs CPU baselines |
| Skills in production | **40+** tested, versioned, reusable modules |
| Clients served | NUS, CUHK-Shenzhen, Stanford researchers |
| First product | [RA Data](https://ra.maestro.onl) — research-grade panel datasets for economists |

The first vertical proved the model: academic data engineering for social scientists who need county-level climate panels, historical boundary crosswalks, satellite-derived indicators, and other datasets that require serious infrastructure to build. Every delivery left behind a Skill. The library grew. Delivery got faster.

## Quickstart

```bash
# Fetch anything
pip install maestro-fetch
mfetch "https://arxiv.org/pdf/2301.07041"           # PDF → clean markdown
mfetch "https://api.worldbank.org/v2/country/CN/indicator/NY.GDP.MKTP.CD?format=json"

# Remember everything
pip install maestro-memory
mmem add "ERA5 hourly data has gaps before 1979"     # store a fact
mmem search "climate data quality"                   # hybrid retrieval

# Analyze anything
pip install maestro-analyze
manalyze viz data.csv --var gdp_per_capita           # auto-route to best chart
manalyze query data.csv "SELECT year, avg(value) FROM data GROUP BY year"
```

Each tool works with any AI agent that speaks CLI or MCP: **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **OpenCode**, **Trae**.

## Architecture

```
                          ┌─────────────────────────────────────────┐
                          │            AI Agent (any)               │
                          │   Claude Code · Codex · Gemini · ...    │
                          └──────────┬──────────┬──────────┬────────┘
                                     │          │          │
                    ┌────────────────┘          │          └────────────────┐
                    ▼                           ▼                          ▼
           ┌───────────────┐          ┌────────────────┐          ┌───────────────┐
           │ maestro-fetch │          │ maestro-memory │          │maestro-analyze│
           │               │          │                │          │               │
           │ URL → Router  │          │ Add → Ingest   │          │ Data → Router │
           │   → Adapter   │          │   → Chunk      │          │   → Plugin    │
           │   → Parse     │          │   → Embed      │          │   → DuckDB    │
           │   → Markdown  │          │   → Store      │          │   → Chart     │
           │               │          │                │          │               │
           │ 7 adapters    │          │ BM25+embed     │          │ 26+ charts    │
           │ 3 browsers    │          │ +graph+ACT-R   │          │ SQL engine    │
           │ community src │          │ single SQLite  │          │ auto-routing  │
           └───────────────┘          └────────────────┘          └───────────────┘
                    │                          │                          │
                    └──────────────────────────┼──────────────────────────┘
                                               ▼
                                     ┌────────────────┐
                                     │  Skill Library  │
                                     │  40+ modules    │
                                     │  tested+versioned│
                                     └────────────────┘
```

## Why Not LangChain / CrewAI / AutoGen?

Those are orchestration frameworks. They give you abstractions for chaining LLM calls, routing between "agents," and managing prompt flows.

We don't compete with them. We sit underneath.

| Layer | What it does | Who builds it |
|---|---|---|
| **Orchestration** | Prompt routing, agent coordination, tool dispatch | LangChain, CrewAI, AutoGen, or just a while loop |
| **Infrastructure** ← | Data acquisition, memory, analysis, domain modules | **Maestro AI Stack** |
| **Model** | Intelligence, reasoning, tool use | Anthropic, OpenAI, Google, open-source |

Orchestration frameworks assume your agent already has access to data, already remembers context, already knows how to analyze results. We provide the infrastructure that makes those assumptions true.

## Roadmap

**Now** — Research data engineering. Individual professors, PhD students, research assistants. Revenue-generating, skill-building, proof that the flywheel works.

**H2 2026** — SMB and institutional. Research institutions, think tanks, policy departments. Standardized products, first expansion beyond data into document intelligence.

**2027** — Enterprise. SLA-backed, integration-ready. Multiple engineering verticals served from a single module library.

**Open-source direction:**
- [ ] MCP server for each component (in progress)
- [ ] `maestro-extract` — structured document intelligence
- [ ] `maestro-pipeline` — declarative multi-step workflows
- [ ] Plugin marketplace for community Skills
- [ ] Self-hosted platform with web UI

## Contributing

Every component has its own repo. Pick the one that matches your interest:

- **maestro-fetch** — new source adapters, browser backend improvements, parsing quality
- **maestro-memory** — retrieval algorithms, embedding providers, consolidation strategies
- **maestro-analyze** — chart plugins, DuckDB optimizations, new visualization types
- **maestro-fetch-sources** — community data adapters (economics, finance, climate, health, ...)

Or open an issue here to discuss architecture, propose a new component, or ask a question.

## Company

**Maestro AI** — Singapore. AI-native. Every project compounds.

Founded by [Li Ding](https://x.com/kleon_ai) — engineer, former ByteDance tech lead, economics research background. Built from the conviction that complex engineering should compound, not restart.

[maestro.onl](https://maestro.onl) · [hello@maestro.onl](mailto:hello@maestro.onl) · [@kleon_ai](https://x.com/kleon_ai)

---

<p align="center">Built by <a href="https://maestro.onl">Maestro</a> — Singapore AI product studio.</p>
