🌐 [English](README.md) · [Deutsch](#-deutsche-version)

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

<details>
<summary>🇩🇪 Deutsche Version</summary>

# KI-Systemarchitektur (AI-Fokus)

**Produktiv-Case-Study & Architecture Decision Records für Long-Context-KI-Agenten** -
mit realer, gemessener FinOps-Telemetrie statt Schätzungen.

> **Status: sanitisierte Fallstudie.** Die Dashboards sind **echte 30-Tage-Telemetrie** aus dem
> Betrieb eines Live-Agent-Systems; dieses Repository dokumentiert die Entscheidungen und die
> Methode - **nicht der komplette Produktionscode**, keine Zugangsdaten oder privaten Identifikatoren.
> Ein Secret-Scan (gitleaks) läuft bei jedem Push in der CI (`.github/workflows/docs-ci.yml`).

Der Betrieb eines autonomen, mehrstufigen Agenten über große, persistente Kontexte
(~138K Tokens pro Request) ist nur mit strikter Kontext-Architektur und empirischer
Modellevaluation wirtschaftlich. Dieses Repository dokumentiert die Entscheidungen, die
hochvolumige Agent-Workflows zu planbaren, nahezu konstanten Stückkosten ermöglicht haben.

## Messbare Ergebnisse (30-Tage-Produktions-Dashboard)

![AI-FinOps-KPIs und Kosten nach Modell](./assets/ai-finops-overview.png)

| Metrik | 30-Tage-Wert | vs. Vorperiode |
| :--- | :--- | :--- |
| **Token-Volumen** | 4,34 Mrd. Tokens | +49,4 % |
| **Requests** | 31,4K (~138K Ø-Kontext) | +46,9 % |
| **Cache Hit Rate** | 95,6 % | +2,5 % |
| **Blended-Kosten / 1M Tokens** | $0,02 | -31,0 % |
| **Gesamtkosten** | $76,79 | +3,1 % |

➡️ **Vollständiges ADR & Trade-offs:** [`docs/adr-ai-finops.md`](docs/adr-ai-finops.md)

Alle Zahlen sind **vom Anbieter gemeldete Telemetrie** (OpenRouter-Nutzungs-Dashboard, letzte 30 Tage bis 10.12.2026), keine Schätzungen - Methodik und benannte Grenzen: siehe ADR.

## Architecture Decision Records

| ADR | Thema |
| :--- | :--- |
| [ADR-0001](docs/adr-ai-finops.md) | Prompt Caching & Model Routing für Long-Context-KI-Agenten |

</details>
