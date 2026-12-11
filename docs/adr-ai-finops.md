# ADR-0001: Prompt Caching & Model Routing for Long-Context AI Agents

**Status:** Accepted · **Date:** 2026-12-11 · **Context:** Production autonomous agent harness (~138K tokens/request)

## ADR: Prompt Caching & Model Routing for Long-Context AI Agents

### Context
Running autonomous, multi-step AI agents over large, persistent contexts (~138K tokens per request) quickly becomes cost-prohibitive under naive API usage. Without strict context architecture and empirical model evaluation, token volume scales linearly with spend—and higher-priced frontier models do not automatically guarantee better agentic execution.

### Architectural Decisions
1. **Cache-First Context Design:** Structured system prompts, tool definitions, and working memory to maximize prefix stability across agent loops, avoiding cache invalidation from dynamic injections.
2. **Empirical Model Benchmarking (22 Models):** Continuously tested 22 models across real workloads instead of defaulting to frontier pricing. Standardized on **DeepSeek V4.1 Flash** as the primary execution engine, using secondary models only for targeted sub-tasks.
3. **Rejecting Price-as-a-Proxy-for-Quality:** A controlled 2-day production test with **GPT-6.1 Terra** (Dec 6–7) caused the highest daily cost spike of the month while delivering weaker problem-solving behavior ("lazy agent" shortcuts) than the primary baseline—leading to an immediate rollback.

### Measured Outcomes (30-Day Production Dashboard)

![AI FinOps KPIs and Cost by Model](../assets/ai-finops-overview.png)

| Metric | 30-Day Value | vs. Previous Period |
| :--- | :--- | :--- |
| **Token Volume** | 4.34B tokens | +49.4% |
| **Requests** | 31.4K (~138K avg. context) | +46.9% |
| **Cache Hit Rate** | 95.6% | +2.5% |
| **Blended Cost / 1M Tokens** | $0.02 | -31.0% |
| **Total Spend** | $76.79 | +3.1% |

#### Telemetry Breakdown (Caching, Request Volume & Token Composition)
![Telemetry Details](../assets/ai-finops-telemetry-details.png)

<details>
<summary>Account-wide Model Distribution & Activity (incl. Experimental Tests)</summary>

*Account-level 30-day overview (4.76B tokens across 22 evaluated models, 8.27B all-time total, 65-day continuous streak), including standalone model evaluations and experimental test runs outside the primary production dashboard.*

![Account Usage Summary](../assets/ai-finops-account-summary.png)

</details>

### Key Takeaway
In agentic AI architecture, **harness fit and cache stability matter more than raw model tier**. Treating LLM inference as a measurable FinOps discipline enables high-throughput autonomous workflows at predictable, near-flat unit economics.

<details>
<summary>🇩🇪 Deutsche Version</summary>

### Kontext
Der Betrieb autonomer, mehrstufiger KI-Agenten über große, persistente Kontexte (~138K Tokens pro Request) wird bei naiver API-Nutzung schnell unwirtschaftlich. Ohne saubere Kontext-Architektur und empirische Modellevaluation skalieren die Kosten linear mit dem Volumen – und teurere Frontier-Modelle liefern im Agent-Betrieb nicht automatisch bessere Ergebnisse.

### Architekturentscheidungen
1. **Cache-First-Kontextdesign:** System-Prompts, Tool-Definitionen und Arbeitskontext wurden auf maximale Präfix-Stabilität ausgelegt, um Cache-Misses durch dynamische Änderungen innerhalb von Agent-Loops zu vermeiden.
2. **Empirisches Modell-Benchmarking (22 Modelle):** Statt pauschal auf Frontier-Preise zu setzen, wurden 22 Modelle an realen Workloads gemessen. **DeepSeek V4.1 Flash** etablierte sich als Hauptmodell, ergänzt durch Nebenmodelle für gezielte Teilaufgaben.
3. **Preis ist kein Qualitätsgarant:** Ein kontrollierter 2-Tage-Test mit **GPT-6.1 Terra** (6.–7. Dez.) verursachte den höchsten Tageskosten-Ausreißer des Monats bei gleichzeitig schwächerer Problemlösung („Lazy-Agent“-Verhalten) – Konsequenz war ein sofortiger Rollback.

### Messbare Ergebnisse (30-Tage-Produktions-Dashboard)

| Metrik | 30-Tage-Wert | vs. Vorperiode |
| :--- | :--- | :--- |
| **Token-Volumen** | 4,34 Mrd. Tokens | +49,4 % |
| **Requests** | 31,4K (~138K Ø-Kontext) | +46,9 % |
| **Cache Hit Rate** | 95,6 % | +2,5 % |
| **Blended-Kosten / 1M Tokens** | $0,02 | -31,0 % |
| **Gesamtkosten** | $76,79 | +3,1 % |

*Hinweis zur Account-Übersicht im Toggle oben: Die accountweite 30-Tage-Ansicht (4,76 Mrd. Tokens über 22 getestete Modelle, 8,27 Mrd. gesamt, 65 Tage Streak) enthält zusätzlich einzelne Modell-Evaluierungen und Testläufe außerhalb des produktiven Haupt-Dashboards.*

### Fazit
In der Architektur agentischer KI-Systeme zählen **Harness-Passung und Cache-Stabilität mehr als die reine Modellklasse**. Wer LLM-Inferenz als messbare FinOps-Disziplin behandelt, ermöglicht hochvolumige Agent-Workflows bei planbaren, nahezu konstanten Stückkosten.

</details>
