<div align="center">

# Kos

**Founder & Systems Engineer at [Fizland](https://fizland.com)**

Building institutional US equity & SEC regulatory data pipelines, deterministic market intelligence, and public MCP infrastructure for AI agents.

[![Fizland](https://img.shields.io/badge/Fizland-fizland.com-FF573F?style=flat-square)](https://fizland.com)
[![Fizland MCP](https://img.shields.io/badge/MCP_Server-20_Tools-18181B?style=flat-square)](https://github.com/fizland-com/fizland-mcp)
[![Python SDK](https://img.shields.io/badge/PyPI-pip_install_fizland-0EA5E9?style=flat-square)](https://github.com/fizland-com/fizland-mcp#python-sdk-zero-dependencies)
[![Org](https://img.shields.io/badge/Org-@fizland--com-18181B?style=flat-square)](https://github.com/fizland-com)
[![X](https://img.shields.io/badge/X-@dant1kk-18181B?style=flat-square)](https://x.com/dant1kk)

</div>

---

### Currently Building — [Fizland](https://fizland.com)

An institutional-grade US stock market research terminal built directly on primary regulatory filings: **11,400+ US stocks & ETFs**, **9,500+ SEC Form 13F institutional portfolios**, **SEC Form 4 corporate insider trades** (with Rule 10b5-1 filtering), **US Congressional STOCK Act disclosures**, Federal Reserve rate odds, and **25 live auto-updating digests** across **6 languages**.

- **Data & Regulatory Pipelines:** Automated ingestion and verification of SEC EDGAR filings, institutional ownership changes, earnings calendars, and zero look-ahead post-disclosure track records (`+30d / +90d / +180d`).
- **AI & Agent Infrastructure:** Public, zero-auth Streamable HTTP **MCP server** (`20` read-only tools), **OpenAPI 3.1** schema, markdown content negotiation, and zero-dependency Python SDK (`pip install fizland`) — published in the Official MCP Registry (`io.github.fizland-com`).
- **Systems & Edge Delivery:** Multi-worker Next.js / TypeScript web stack + Python analytics & editorial pipelines behind Nginx & Cloudflare edge caching (sub-100ms cached APIs, deterministic `ETag` revalidation, systemd observability).

```bash
# Connect Fizland MCP directly in Claude Code (no API key required)
claude mcp add --transport http fizland https://fizland.com/api/mcp
```

---

### Selected Public Work

| Project | Focus | Stack |
| --- | --- | --- |
| [**fizland-com/fizland-mcp**](https://github.com/fizland-com/fizland-mcp) | Public read-only MCP server (20 tools), OpenAPI 3.1 spec & Python SDK for US equities, SEC 13F, Form 4 & Congress trades | `Python` · `MCP` · `OpenAPI 3.1` |
| [**shadowflow**](https://github.com/dant1k/shadowflow) | Real-time anomaly & coordinated trading detection for prediction markets with AI analysis | `Python` · `AI` · `Analytics` |
| [**zora-intelligence-dashboard**](https://github.com/dant1k/zora-intelligence-dashboard) | Real-time token & market activity analytics dashboard | `TypeScript` · `Next.js` · `FastAPI` |
| [**tg-summary-bot**](https://github.com/dant1k/tg-summary-bot) | LLM-powered Telegram intelligence bot for chat summaries, `$ticker` extraction & daily digests | `Python` · `Aiogram` · `OpenAI` |

---

### Core Stack

- **Languages:** `TypeScript` · `Python` · `SQL` · `Bash`
- **Web & APIs:** `Next.js` · `FastAPI` · `Node.js` · `MCP (JSON-RPC 2.0)` · `OpenAPI 3.1`
- **Data & AI:** `PostgreSQL` · `SQLite` · `SEC EDGAR Pipelines` · `LLM Agents & Evals`
- **Infrastructure:** `Linux (systemd)` · `Nginx` · `Cloudflare` · `GitHub Actions`

---

<div align="center">

[fizland.com](https://fizland.com) · [AI & MCP Docs](https://fizland.com/docs/ai) · [Methodology](https://fizland.com/methodology) · [GitHub Org](https://github.com/fizland-com) · [X (@dant1kk)](https://x.com/dant1kk)

</div>
