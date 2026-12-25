🌐 [English](README.md) · [Deutsch](README.de.md)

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
| [ADR-0002](docs/adr-0002-fleet-governance.md) | Flotten-Governance für den Multi-Agenten-Betrieb: Dispatch-Vertrag, Schreibgrenzen & Werkzeug-Guards |
| [ADR-0003](docs/adr-0003-worktree-delivery-contract.md) | Worktree-Liefervertrag für Entwicklungsaufträge: Git-Nachweis und Compare-and-Swap-Landung |
