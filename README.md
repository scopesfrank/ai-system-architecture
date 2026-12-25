🌐 [English](README.md) · [Deutsch](README.de.md)

# AI System Architecture (AI Focus)

[![docs-ci](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml/badge.svg)](https://github.com/scopesfrank/ai-system-architecture/actions/workflows/docs-ci.yml)

**Production case study & Architecture Decision Records for long-context autonomous AI agents** -
with real, measured FinOps telemetry instead of estimates.

> **Status: sanitized case study.** The dashboards are **real 30-day telemetry** from a live agent
> system; this repository documents the decisions and the method - **not the full production code**,
> credentials or private identifiers. A secret scan (gitleaks) runs on pushes to main in CI
> (`.github/workflows/docs-ci.yml`).

Running an autonomous, multi-step agent over large persistent contexts (~138K tokens per
request) is only economical with strict context architecture and empirical model evaluation.
This repository documents the decisions that made high-throughput agent workflows run at
predictable, near-flat unit cost.

---

## Measured outcomes (30-day production dashboard)

![AI FinOps KPIs and cost by model](./assets/ai-finops-overview.png)

| Metric | 30-Day Value | vs. Previous Period |
| :--- | :--- | :--- |
| **Token Volume** | 4.34B tokens | +49.4% |
| **Requests** | 31.4K (~138K avg. context) | +46.9% |
| **Cache Hit Rate** | 95.6% | +2.5% |
| **Blended Cost / 1M Tokens** | $0.02 | -31.0% |
| **Total Spend** | $76.79 | +3.1% |

➡️ **Full ADR & trade-offs:** [`docs/adr-ai-finops.md`](docs/adr-ai-finops.md)

All figures are **provider-reported telemetry** (OpenRouter usage dashboard, last 30 days ending 2026-12-10), not estimates - methodology and stated limits: see the ADR.

## Architecture Decision Records

| ADR | Topic |
| :--- | :--- |
| [ADR-0001](docs/adr-ai-finops.md) | Prompt Caching & Model Routing for Long-Context AI Agents |
| [ADR-0002](docs/adr-0002-fleet-governance.md) | Fleet Governance for Multi-Agent Operation: Dispatch Contract, Write Boundaries & Tool Guards |
| [ADR-0003](docs/adr-0003-worktree-delivery-contract.md) | Worktree Delivery Contract for Agent Development Orders: Git-Based Evidence and Compare-and-Swap Landing |

🇩🇪 Deutsche Fassung: [README.de.md](README.de.md)
