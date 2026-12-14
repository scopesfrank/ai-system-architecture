# ADR-0001: Prompt Caching & Model Routing for Long-Context AI Agents

**Status:** Accepted · **Date:** 2026-12-11 · **Context:** Production autonomous agent harness (~138K tokens/request)

## ADR: Prompt Caching & Model Routing for Long-Context AI Agents

### Context
Running autonomous, multi-step AI agents over large, persistent contexts (~138K tokens per request) quickly becomes cost-prohibitive under naive API usage. Without strict context architecture and empirical model evaluation, token volume scales linearly with spend - and higher-priced frontier models do not automatically guarantee better agentic execution.

### Architectural Decisions
1. **Cache-First Context Design:** Structured system prompts, tool definitions, and working memory to maximize prefix stability across agent loops, avoiding cache invalidation from dynamic injections.
2. **Empirical Model Benchmarking (22 Models):** 22 models were exercised on real workloads during the window instead of defaulting to frontier pricing (evidence: the account's model list, `View all (22)`; full evaluation logs are not part of this snapshot). Standardized on **DeepSeek V4.1 Flash** as the primary execution engine, using secondary models only for targeted sub-tasks.
3. **Rejecting Price-as-a-Proxy-for-Quality:** A controlled 2-day production test with **GPT-6.1 Terra** (Dec 6–7) produced the highest daily cost spike of the month (see the *Usage by model* chart) while showing weaker problem-solving in that test ("lazy agent" shortcuts) than the primary baseline; the harness was rolled back to the primary model (the internal evaluation notes are not part of this snapshot).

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
2. **Empirisches Modell-Benchmarking (22 Modelle):** Statt pauschal auf Frontier-Preise zu setzen, wurden 22 Modelle im Fenster an realen Workloads eingesetzt (Beleg: die Modellliste des Kontos, `View all (22)`; vollständige Evaluations-Logs sind nicht Teil dieses Snapshots). **DeepSeek V4.1 Flash** etablierte sich als Hauptmodell, ergänzt durch Nebenmodelle für gezielte Teilaufgaben.
3. **Preis ist kein Qualitätsgarant:** Ein kontrollierter 2-Tage-Test mit **GPT-6.1 Terra** (6.–7. Dez.) verursachte den höchsten Tageskosten-Ausreißer des Monats (siehe Chart *Usage by model*) bei im Test schwächerer Problemlösung („Lazy-Agent“-Verhalten) als das Hauptmodell; das Harness wurde auf das Hauptmodell zurückgerollt (die internen Evaluationsnotizen sind nicht Teil dieses Snapshots).

### Messbare Ergebnisse (30-Tage-Produktions-Dashboard)

![AI-FinOps-KPIs und Kosten nach Modell](../assets/ai-finops-overview.png)

| Metrik | 30-Tage-Wert | vs. Vorperiode |
| :--- | :--- | :--- |
| **Token-Volumen** | 4,34 Mrd. Tokens | +49,4 % |
| **Requests** | 31,4K (~138K Ø-Kontext) | +46,9 % |
| **Cache Hit Rate** | 95,6 % | +2,5 % |
| **Blended-Kosten / 1M Tokens** | $0,02 | -31,0 % |
| **Gesamtkosten** | $76,79 | +3,1 % |

#### Telemetrie-Details (Caching, Request-Volumen & Token-Zusammensetzung)
![Telemetrie-Details](../assets/ai-finops-telemetry-details.png)

<details>
<summary>Accountweite Modellverteilung & Aktivität (inkl. experimenteller Tests)</summary>

*Accountweite 30-Tage-Übersicht (4,76 Mrd. Tokens über 22 getestete Modelle, 8,27 Mrd. gesamt, 65 Tage Streak), inklusive einzelner Modell-Evaluierungen und experimenteller Testläufe außerhalb des produktiven Haupt-Dashboards.*

![Account Usage Summary](../assets/ai-finops-account-summary.png)

</details>

### Fazit
In der Architektur agentischer KI-Systeme zählen **Harness-Passung und Cache-Stabilität mehr als die reine Modellklasse**. Wer LLM-Inferenz als messbare FinOps-Disziplin behandelt, ermöglicht hochvolumige Agent-Workflows bei planbaren, nahezu konstanten Stückkosten.

</details>

## Methodology & Data Provenance

The figures in this ADR are **provider-reported telemetry, not estimates**:

- **Source:** the OpenRouter account *usage & spend* dashboard (provider-side metering of the agent harness). Window: **Last 30 days**, ending **2026-12-10**. The screenshots in [`../assets/`](../assets/) are the primary evidence.
- **Metrics** - token volume, request count, cache hit rate, blended $/1M tokens and total spend - are read directly from that dashboard; no figure is modelled or extrapolated.
- **Model evaluation (22 models):** every model that received traffic in the window appears in the account's model list (`View all (22)`). **DeepSeek V4.1 Flash** carried the production load (≈4.55B of the 4.76B account tokens); the rest are targeted sub-tasks and standalone evaluations.
- **Controlled test:** the two-day **GPT-6.1 Terra** run (Dec 6–7) is the single highest daily cost bar in the *Usage by model* chart - the spike that triggered the rollback.
- **Caching:** the *Prompt token caching* panel splits **cached** vs **uncached** prompt tokens; the 95.6% cache hit rate is the provider's own prefix-cache metric.

**Stated limits (honest):** these numbers come from the provider's dashboard and are **not independently audited**. The account-wide view (4.76B tokens across 22 models) also includes experimental runs outside the primary production harness. The raw usage export is not part of this public snapshot.

<details>
<summary>🇩🇪 Deutsche Version</summary>

## Methodik & Datenherkunft

Die Zahlen in diesem ADR sind **vom Anbieter gemeldete Telemetrie, keine Schätzungen**:

- **Quelle:** das OpenRouter-Konto-*Nutzungs-&-Kosten*-Dashboard (anbieterseitige Messung des Agent-Harness). Fenster: **letzte 30 Tage**, endend am **10.12.2026**. Die Screenshots in [`../assets/`](../assets/) sind der Primärbeleg.
- **Metriken** – Token-Volumen, Request-Anzahl, Cache Hit Rate, Blended $/1M Tokens und Gesamtkosten – werden direkt aus diesem Dashboard abgelesen; kein Wert ist modelliert oder hochgerechnet.
- **Modellevaluation (22 Modelle):** jedes Modell mit Traffic im Fenster erscheint in der Modellliste des Kontos (`View all (22)`). **DeepSeek V4.1 Flash** trug die Produktionslast (≈4,55 Mrd. der 4,76 Mrd. Konto-Tokens); der Rest sind gezielte Teilaufgaben und Einzelevaluierungen.
- **Kontrollierter Test:** der zweitägige **GPT-6.1-Terra**-Lauf (6.–7. Dez.) ist der höchste Tageskosten-Balken im Chart *Usage by model* – der Ausreißer, der den Rollback ausgelöst hat.
- **Caching:** das Panel *Prompt token caching* trennt **gecachte** von **ungecachten** Prompt-Tokens; die 95,6 % Cache Hit Rate ist die Prefix-Cache-Metrik des Anbieters selbst.

**Ehrlich benannte Grenzen:** Diese Zahlen stammen aus dem Anbieter-Dashboard und sind **nicht unabhängig geprüft**. Die accountweite Ansicht (4,76 Mrd. Tokens über 22 Modelle) enthält zudem Testläufe außerhalb des produktiven Haupt-Harness. Ein Roh-Export der Nutzung ist nicht Teil dieses öffentlichen Snapshots.

</details>
