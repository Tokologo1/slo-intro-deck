# SRE Foundation Playbook: SLOs with Google SRE + Dynatrace

> **Purpose:** A repeatable way to roll out Service-Level Objectives (SLOs) using the **Google SRE Workbook, "Implementing SLOs"** as the method and **Dynatrace Service-Level Objectives (Grail / DQL)** as the platform.
>
> **Audience:** SRE leads, platform/observability engineers, service owners, product owners, engineering managers.
>
> **Sources:** [Google SRE Workbook – Implementing SLOs](https://sre.google/workbook/implementing-slos/) · [Google SRE Workbook – Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) · [Dynatrace – Service-Level Objectives](https://docs.dynatrace.com/docs/analyze-explore-automate/service-level-objectives)
>
> **Version:** 1.1 – phases resequenced so each one depends only on what came before it. The policy is signed only after budgets are known, SLOs are created only after targets are agreed, and enforcement starts only after a trial run.

---

## 1. Principles (the "why")

1. **Measure what users experience, not what servers do.** An SLI is about a user-visible outcome (request succeeded, page loaded fast, data is fresh). CPU and memory are not SLIs.
2. **100% is the wrong target.** Every SLO has an **error budget** (`100% − target`). Use the budget for releases, experiments and planned maintenance.
3. **SLOs are a decision tool.** If running out of budget changes nothing, the SLO isn't doing its job. The **error budget policy** is what turns a number into a behaviour.
4. **Agree before you enforce.** Data first, then targets, then policy, then a trial run, and only then paging and blocking releases.
5. **Start simple, then iterate.** A good-enough SLO on day 1 beats a perfect SLO in 6 months. Review and refine every quarter.
6. **Few and meaningful.** 1–3 SLOs per service, ideally tied to a **critical user journey (CUJ)**.

---

## 2. Roles and responsibilities

| Activity | Phase | Product Owner | Service / Dev Owner | SRE / Platform | Eng. Manager / Leadership |
|---|---|---|---|---|---|
| Agree pilot scope and policy principles | 0 | C | C | R | **A** |
| Identify critical user journeys | 0 | **A** | R | C | I |
| Write SLI specification | 1 | C | **R** | A | I |
| Implement and validate SLI (DQL in Notebook) | 1 | I | C | **R/A** | I |
| Agree SLO target | 2 | **A** | R | C | C |
| Create SLOs and dashboards in Dynatrace | 2 | I | C | **R/A** | I |
| Formally approve error budget policy | 3 | C | C | R | **A** |
| Run trial and tune alerts / gates | 3 | I | R | **R/A** | I |
| Go/no-go for enforcement | 4 | C | R | R | **A** |
| Weekly SLO review | 5 | C | **R** | R | I |
| Quarterly SLO revision | 5 | **A** | R | R | C |

R = Responsible, A = Accountable, C = Consulted, I = Informed

---

## 3. Rollout at a glance

```mermaid
flowchart LR
    P0["0 Align<br/>pilots, owners, journeys,<br/>policy principles only"] --> P1["1 Define SLIs<br/>spec + DQL in Notebook,<br/>check data quality"]
    P1 --> P2["2 Baseline and Target<br/>use history, agree targets,<br/>create SLOs, dashboards"]
    P2 --> P3["3 Policy and Trial run<br/>sign policy with real budgets,<br/>ticket-only alerts, warn-only gates"]
    P3 --> P4["4 Enforce<br/>go/no-go, paging alerts,<br/>blocking release gates"]
    P4 --> P5["5 Operate and Improve<br/>weekly / quarterly reviews"]
    P5 -->|"quarterly"| P1
```

| Phase | Typical duration | Depends on | Main output |
|---|---|---|---|
| 0 – Align | ~1.5 weeks | – | Pilot services, owners, CUJs, **policy principles** agreed, prerequisites ready |
| 1 – Define SLIs | ~1.5 weeks | Phase 0 | SLI specs + **checked DQL queries in Notebooks** |
| 2 – Baseline and Target | ~2 weeks | Phase 1 | Targets agreed from history, **SLOs created in Dynatrace**, status dashboards |
| 3 – Policy and Trial run | ~4 weeks | Phase 2 | **Policy signed with real budget numbers**, burn-rate alerts (ticket only), Guardian (warn only), tuned thresholds |
| 4 – Enforce | ~1 week | Phase 3 + go/no-go | Paging alerts on, Guardian **blocking**, on-call runbooks |
| 5 – Operate and Improve | Ongoing | Phase 4 | Weekly reviews, quarterly revisions, expansion to more services |

> [!NOTE]
> **Why this order?** Each phase only uses things produced earlier:
> - Targets need checked SLIs (1 → 2).
> - Signing a policy needs known budget sizes (2 → 3).
> - Paging and blocking releases need tuned thresholds and a signed policy (3 → 4).

---

## 4. Phase 0 – Align

**Goal:** Get people, scope and prerequisites in place. **No targets and no tooling changes yet.**

**Activities**
- [ ] Pick **1–3 pilot services**: user-facing, business-critical, already monitored by Dynatrace OneAgent / OpenTelemetry.
- [ ] For each, name the **critical user journeys** (e.g. "log in", "search product", "check out").
- [ ] Name owners (Product, Dev, SRE) per service.
- [ ] Get leadership to agree the **policy principles**, *not* the detailed thresholds yet:
  - "When a service runs out of error budget, reliability work takes priority over features."
  - "Large incidents that use up budget get a postmortem."
  - "Decisions are based on SLO data, not opinion."
- [ ] Check Dynatrace prerequisites:
  - Service-Level Objectives app installed
  - Permissions (e.g. `slo:slos:read`, `slo:slos:write`, plus Grail storage read access, Notebooks access)
  - Service naming and **tagging convention** agreed and applied (e.g. `criticality:high`, `team:payments`, `journey:checkout`, `slo:pilot`)
  - Check how much **history** is available in Grail for the pilot services (this decides how fast Phase 2 can go)

**Exit criteria**
- Pilot list and owners approved
- CUJs written down
- Policy principles agreed in writing (email or meeting minutes are enough)
- Tags applied, history available, or a gap identified

---

## 5. Phase 1 – Define SLIs

**Goal:** Know *exactly* what you measure and prove the data can be trusted. **Do not create SLOs in the Dynatrace app yet.**

### 5.1 Pick SLI types (Google SLI menu)

| Service type | Recommended SLI types | Example SLI spec |
|---|---|---|
| Request/response (API, web) | **Availability**, **Latency** | "% of `POST /checkout` requests that return non-5xx" / "% of requests served in < 500 ms" |
| Data pipeline / batch | **Freshness**, **Correctness**, **Coverage** | "% of records processed within 15 min of arrival" |
| Storage | **Durability**, **Availability**, **Latency** | "% of reads that succeed" |
| Frontend / mobile | **Availability**, **Latency** (user-side) | "% of page loads with LCP < 2.5 s" (RUM) |
| Low-traffic / internal | **Synthetic availability** | "% of synthetic runs that pass" |

### 5.2 SLI specification vs. implementation

Write both down for every SLI. Keep the **spec** stable and swap out the **implementation** as your data gets better.

| | Example |
|---|---|
| **Spec** | Proportion of valid checkout requests that complete successfully |
| **Implementation** | Dynatrace DQL: `(request.count − failure_count) / request.count × 100` for services tagged `journey:checkout` |
| **Valid events** | Excludes health checks, synthetic traffic and 4xx caused by client errors |
| **Measurement point** | Server-side (service entry point). Future: RUM for user-side view |

### 5.3 Choose the Dynatrace SLO type

| Use when... | Dynatrace type | Google equivalent |
|---|---|---|
| You can count good and total events, and traffic is reasonably steady | **Request-based (event-based)** | Good events ÷ valid events |
| Low or bursty traffic, or the metric is a threshold (e.g. p95 latency) | **Time-slice-based (window-based)** | Good minutes ÷ total minutes |

### 5.4 Build and check the SLI in a Notebook
1. Write the SLI DQL in a **Dynatrace Notebook** (start from [§13](#13-sample-dql) or the built-in SLO templates).
2. Check the data:
   - [ ] The query returns values between 0 and 100 for every pilot entity
   - [ ] No unexpected gaps or null intervals
   - [ ] Health checks and synthetic traffic are excluded (or knowingly included)
   - [ ] **Past incidents show up as dips.** If a known outage doesn't appear, the SLI is measuring the wrong thing
3. Save the Notebook and link it from the draft SLO document ([§11](#11-template-slo-document), status = *Draft*).

**Exit criteria**
- Each pilot service has 1–3 SLI specs
- Each has a checked DQL query
- Past incidents show up as dips in the data

---

## 6. Phase 2 – Baseline and Target

**Goal:** Agree realistic targets from real data, *then* create the SLOs in Dynatrace.

### 6.1 Baseline from history
- Run the checked SLI queries over the **past 4–12 weeks** of Grail data (no need to wait if the history exists).
- If there's no history (new instrumentation), collect at least **2 weeks** first. That extends this phase.
- Note: typical level, worst week, weekday/weekend pattern, and whether known incidents line up with the dips.

### 6.2 Agree initial targets (Google guidance)
- Set the target **at or just below current performance**. Don't promise more than you deliver today.
- Think about what users *actually* notice. If no one complained at 99.5%, a 99.99% target is waste.
- Round to a simple value (99%, 99.5%, 99.9%).
- The **Product Owner approves** the target.

| Target | Error budget per 28 days | Per 30 days |
|---|---|---|
| 99% | 6 h 43 m | 7 h 12 m |
| 99.5% | 3 h 21 m | 3 h 36 m |
| 99.9% | 40 m 19 s | 43 m 12 s |
| 99.95% | 20 m 10 s | 21 m 36 s |
| 99.99% | 4 m 2 s | 4 m 19 s |

### 6.3 Create the SLOs in Dynatrace
1. **Service-Level Objectives → New SLO**: use the template or paste the checked custom DQL.
2. **Name:** `<service> – <SLI type> – <journey>` · **Description:** link to the SLO document · **Tags:** `team:*`, `journey:*`, `slo-tier:*`.
3. **Target:** the agreed value.
4. **Warning:** a value between target and 100% (e.g. target 99.5% → warning 99.75%, which means about 50% of the budget used).
5. **Evaluation period:** **rolling 28 days** recommended (always covers the same number of weekdays and weekends). Use calendar month only if you report against a contract (SLA).

### 6.4 Status dashboards
- From the SLO list, **Actions → Add to Dashboard**.
- Make one dashboard per service, showing **SLO status** and **remaining error budget**. Burn-rate tiles are added in Phase 3.
- Write down each SLO's **budget in real units** (minutes / failed requests per 28 days). Leadership needs these numbers in Phase 3.

**Exit criteria**
- Targets approved by the Product Owner
- SLOs created in Dynatrace
- Status dashboards live
- SLO document status = *Agreed*, with budget sizes recorded

---

## 7. Phase 3 – Policy and Trial run

**Goal:** Turn principles into a signed policy using **real budget numbers**, and run alerts and gates in **trial mode** (alerts only raise tickets, gates only warn) so they can be tuned before they affect anyone.

### 7.1 Finalise and sign the error budget policy
- Start from the template in [§12](#12-template-error-budget-policy) and the principles agreed in Phase 0.
- Show leadership the **actual budgets** from Phase 2 (e.g. "checkout has 3 h 21 m per 28 days"), and recent history of how much was used.
- Agree the thresholds (25% / 50% / exhausted) and the exceptions, then **sign off**.

### 7.2 Burn-rate alerting (Google multi-window approach), trial mode

**Burn rate** = how fast the budget is being used, compared with a steady pace.
Burn rate 1 = the budget runs out exactly at the end of the window. Burn rate 14.4 = a 28/30-day budget gone in about 2 days.

Dynatrace formula: `burnRate = (100 − sli) / (100 − target)`

| Alert | Long window | Short window | Burn rate threshold | Budget used before firing | **Phase 3 routing (trial)** | **Phase 4 routing (enforced)** |
|---|---|---|---|---|---|---|
| Fast burn | 1 h | 5 m | **14.4** | 2% | Ticket / team channel | **Page** |
| Medium burn | 6 h | 30 m | **6** | 5% | Ticket / team channel | **Page** |
| Slow burn | 3 d | 6 h | **1** | 10% | Ticket | Ticket |

**Set it up in Dynatrace**
1. Add the burn-rate line to your SLI DQL (see [§13.4](#134-burn-rate-for-anomaly-detection)).
2. In **Anomaly Detection**, create a custom alert using that DQL with a **static threshold** equal to the burn rate above. Set the query timeframe/sliding window to match the long window.
3. Route **all** alerts to a ticket queue or team channel through **Workflows** during the trial. **No paging yet.**
4. Keep alerts **per entity** where possible. Aggregating loses which service is burning the budget.
5. Add **burn-rate tiles** to the Phase 2 dashboards.

> [!TIP]
> The short window makes the alert **reset quickly** once the issue is fixed. Fire only when *both* windows are above the threshold.

> [!WARNING]
> Short windows on **low-traffic services** create noisy alerts. If the trial shows this, switch to time-slice SLOs, longer windows, or add synthetic traffic.

### 7.3 Site Reliability Guardian, warn-only mode
- Create a **Guardian** with objectives for: SLO status ≥ target, burn rate < 1 (or < 2), plus optional performance and security checks.
- Trigger it from CI/CD (via Workflows or a pipeline step) **before** and **after** deployment.
- In the trial, a **fail only warns**: the pipeline continues, but the result is posted to the team and logged.

### 7.4 Track the trial (weekly)

| Measure | How | Target to exit the trial |
|---|---|---|
| Alert precision | % of fired alerts that were real, actionable issues | **≥ 80%** |
| Missed incidents | Incidents users noticed that fired no alert | **0** for page-level incidents |
| Guardian accuracy | Releases Guardian would have blocked vs. releases that actually caused trouble | Owners agree with the decisions |
| SLI fit | Do dips match user complaints / support tickets? | Yes |

Adjust thresholds, windows, valid-event rules or targets as needed. Record every change in the SLO document's change log.

**Exit criteria**
- Policy signed
- 2–4 weeks of trial data
- Exit targets above met
- Runbooks written for each alert
- SLO document status = *Trial complete*

---

## 8. Phase 4 – Enforce

**Goal:** Switch on paging and blocking release gates after a clear go/no-go decision.

### 8.1 Go/no-go checklist

| Check | Go if... |
|---|---|
| Error budget policy | Signed and shared with all affected teams |
| Alert precision during the trial | ≥ 80%, no missed page-level incidents |
| Runbooks | Exist for each paging alert and are linked from the alert |
| On-call | Rotation in place and trained on SLO alerts |
| Guardian decisions in the trial | Service owners agree they would have been right |
| Communication | Dev teams know when blocking starts and how exceptions work |

### 8.2 Switch on
- Change fast-burn and medium-burn alert routing to **paging** (PagerDuty, Opsgenie, etc.).
- Switch the Guardian to **blocking**:
  - **Pass** → promote.
  - **Warning** (budget < 25% left) → promote only with service owner approval.
  - **Fail** (budget used up) → block feature releases. Only reliability fixes and security patches go through.
- Announce the go-live date and the exception process.
- Set SLO document status = *Enforced*.

**Exit criteria**
- Paging live
- Guardian blocking in at least one production pipeline
- First week completed without rollback of the enforcement

---

## 9. Phase 5 – Operate and Improve

### 9.1 Cadence

| Meeting | Frequency | Attendees | Agenda |
|---|---|---|---|
| **SLO review** | Weekly (15–30 min) | Service owner, SRE | Budget status, burn events, top budget consumers, alert precision, action items |
| **Ops review** | Monthly | Eng. managers, SREs, Product | Trends across services, policy triggers, reliability vs. feature priorities |
| **SLO revision** | Quarterly | Product, Dev, SRE | Is the SLO still matching user pain? Adjust target/SLI (loops back to Phase 1). Add or retire SLOs |

### 9.2 Is my SLO right? (Google decision matrix)

| SLO met? | Toil / ops load | User satisfaction | Action |
|---|---|---|---|
| Met | Low | High | Option: release faster or relax over-engineered reliability work |
| Met | High | High | Reduce toil. Consider a looser target |
| Met | Any | **Low** | **SLO is too loose or measures the wrong thing.** Tighten it or change the SLI |
| Missed | Low | High | **SLO may be too tight.** Consider relaxing it |
| Missed | High | Low | Apply the error budget policy. Focus on reliability work |
| Missed | Any | High | Check the SLI matches user experience |

> [!IMPORTANT]
> Any change to an SLI or target goes through Phase 1 → 2 (check, then agree). Large changes also get a short Phase 3 trial before enforcement.

### 9.3 Expanding
- After the pilot works: add services in waves, prioritised by business criticality. Each wave runs Phases 0–4 (usually faster, because conventions and templates already exist).
- Move from per-service SLOs to **per-journey SLOs** (a CUJ combining several services).
- Add **user-side SLIs** (RUM / synthetic) next to server-side ones.
- Consider **SLOs as code** (Dynatrace Monaco / Terraform provider) for version control and review.

---

## 10. Readiness checklist (per service, in phase order)

| Phase | Item |
|---|---|
| 0 | [ ] Critical user journey(s) named |
| 0 | [ ] Owners named (Product / Dev / SRE) |
| 0 | [ ] Tags applied per convention |
| 1 | [ ] SLI spec documented |
| 1 | [ ] SLI DQL checked in a Notebook; past incidents show up as dips |
| 2 | [ ] Target agreed by the Product Owner, based on baseline data |
| 2 | [ ] SLO created in Dynatrace (name, tags, target, warning, 28d window) |
| 2 | [ ] Status dashboard live; budget size recorded |
| 3 | [ ] Error budget policy signed and covers this service |
| 3 | [ ] Burn-rate alerts running in trial mode; precision ≥ 80% |
| 3 | [ ] Guardian running warn-only in the pipeline |
| 3 | [ ] Runbooks written |
| 4 | [ ] Go/no-go passed |
| 4 | [ ] Paging and blocking gates live |
| 5 | [ ] Added to the weekly review agenda; next quarterly review date set |

---

## 11. Template: SLO document

```markdown
# SLO: <Service name> – <Journey>

| Field | Value |
|---|---|
| Status | Draft (Ph1) / Agreed (Ph2) / Trial (Ph3) / Trial complete (Ph3) / Enforced (Ph4) / Retired |
| Owners | Product: <name> · Dev: <name> · SRE: <name> |
| Target approved by | <Product Owner>, <date> |
| Next review | <date, max 3 months> |
| Validation Notebook | <url> (Ph1) |
| Dynatrace SLO link | <url> (Ph2) |
| Dashboard link | <url> (Ph2) |

## Service overview (Ph0)
<What the service does, who its users are, which critical user journeys it supports.>

## SLIs (Ph1)

| # | SLI type | SLI specification | Implementation (DQL / Notebook) | SLO type | Valid-event exclusions |
|---|---|---|---|---|---|
| 1 | Availability | % of valid <X> requests that succeed (non-5xx) | <link> | Request-based | Health checks, synthetics, 4xx |
| 2 | Latency | % of valid <X> requests served < 500 ms | <link> | Time-slice (1m) | Health checks, synthetics |

**Check:** <which past incidents were confirmed to show up as dips>

## Baseline and targets (Ph2)

| # | Baseline (typical / worst week) | Target | Warning | Window | Budget per window |
|---|---|---|---|---|---|
| 1 | 99.8% / 99.4% | 99.5% | 99.75% | 28d rolling | 3 h 21 m |
| 2 | 99.3% / 98.7% | 99% | 99.5% | 28d rolling | 6 h 43 m |

**Reasoning:** <why these targets: baseline, user feedback, business needs>

## Alerting and gates (Ph3)
| Alert | Window (long/short) | Threshold | Trial routing | Enforced routing | Runbook |
|---|---|---|---|---|---|
| Fast burn | 1h / 5m | 14.4 | Ticket | Page | <link> |
| Medium burn | 6h / 30m | 6 | Ticket | Page | <link> |
| Slow burn | 3d / 6h | 1 | Ticket | Ticket | <link> |

**Guardian:** <name / link, objectives>
**Trial results:** <precision %, missed incidents, changes made>

## Enforcement (Ph4)
Go-live date: <date> · Go/no-go approved by: <name>

## Change log
| Date | Phase | Change | By |
|---|---|---|---|
```

---

## 12. Template: Error budget policy

> **Lifecycle:** principles agreed in **Phase 0** → thresholds filled in with real budgets and **signed in Phase 3** → enforced from **Phase 4**.

```markdown
# Error Budget Policy – <Org / Domain>

**Authors:** <names> · **Approved by:** <VP/Head of Engineering>, <Product Lead> · **Signed on:** <date> · **Review:** yearly

## Goals
- Protect users from repeated unreliability.
- Give teams freedom to ship quickly while reliability is healthy.
- Make reliability vs. feature trade-offs clear and data-driven.

## Non-goals
- This policy is not a punishment. Missing an SLO starts a conversation and a shift in priorities, not blame.

## Services and budgets covered

| Service / Journey | SLO | Target | Budget per 28d |
|---|---|---|---|
| Checkout | Availability | 99.5% | 3 h 21 m |
| <...> | | | |

## Policy

| Budget state (28d rolling) | Required behaviour |
|---|---|
| > 50% remaining | Normal operations. Releases proceed through standard gates. |
| 25–50% remaining | Service owner reviews top budget consumers in the weekly SLO review. |
| < 25% remaining | Releases need service owner approval. Risky changes are postponed. |
| Exhausted (≤ 0%) | **Feature freeze** for the service: only P0 fixes, security patches and reliability work until the SLO is back within target over the window. |
| Single incident uses > 20% of budget | **Postmortem required**, with at least one P0 action item. |
| Same type of outage uses > 20% in a quarter | P0 item on the next quarter's plan to remove the cause. |

## Exceptions
- Budget used up by a **dependency outside the team's control** (e.g. cloud provider): escalate. A freeze may be waived by the Eng. Manager. Record a reliability action against the dependency.
- Budget used up by **unreachable/misconfigured SLI**: fix the measurement. No freeze.
- **Business-critical launch** during a freeze: needs written approval from the VP Eng. and Product Lead.

## Escalation
Disagreements on budget calculation or policy application → SRE Lead → Head of Engineering.
```

---

## 13. Sample DQL

> [!IMPORTANT]
> These are **starting points**. Metric keys, tag names and units (Dynatrace service response time is usually in **microseconds**) can differ between tenants and Dynatrace versions. Check each query in a Notebook (Phase 1) before using it in an SLO. Where possible, start from the built-in **SLO templates** and adjust them.

### 13.1 Availability – request-based

```sql
timeseries {
    total    = sum(dt.service.request.count),
    failures = sum(dt.service.request.failure_count)
  },
  by: { dt.entity.service },
  filter: in(dt.entity.service, classicEntitySelector("type(SERVICE),tag(\"journey:checkout\")"))
| fieldsAdd sli = ((total[] - failures[]) / total[]) * 100
| fieldsRemove total, failures
```

### 13.2 Latency – time-slice-based (p95 < 500 ms per interval)

```sql
timeseries p95 = percentile(dt.service.request.response_time, 95),
  by: { dt.entity.service },
  filter: in(dt.entity.service, classicEntitySelector("type(SERVICE),tag(\"journey:checkout\")"))
// response_time in microseconds: 500 ms = 500000 µs
| fieldsAdd sli = if(p95[] <= 500000, 100, else: 0)
| fieldsRemove p95
```

### 13.3 Latency – request-based (good fast requests ÷ all requests, from spans)

```sql
fetch spans
| filter request.is_root_span == true
| filter in(dt.entity.service, classicEntitySelector("type(SERVICE),tag(\"journey:checkout\")"))
| makeTimeseries {
    total = count(),
    good  = countIf(duration <= 500ms)
  }, by: { dt.entity.service }
| fieldsAdd sli = (good[] / total[]) * 100
| fieldsRemove total, good
```

> [!NOTE]
> Span-based queries are closer to the Google "good events ÷ valid events" idea but read raw data, so they cost more to run. Metric-based queries run faster and are cheaper.

### 13.4 Burn rate (for Anomaly Detection)

Per entity (recommended, so you can see which service is burning the budget):

```sql
timeseries {
    total    = sum(dt.service.request.count),
    failures = sum(dt.service.request.failure_count)
  },
  by: { dt.entity.service },
  filter: in(dt.entity.service, classicEntitySelector("type(SERVICE),tag(\"journey:checkout\")"))
| fieldsAdd sli = ((total[] - failures[]) / total[]) * 100
| fieldsAdd target = 99.5
| fieldsAdd burnRate = (100 - sli[]) / (100 - target)
| fieldsRemove total, failures, sli, target
```

Aggregated (one value for the journey, but you lose which entity is responsible):

```sql
// ...same as above, then:
| summarize sloBurnRate = avg(burnRate[]),
            timeframe   = takeFirst(timeframe),
            interval    = takeFirst(interval)
```

**Anomaly Detection settings (example for target 99.5%)**

| Alert | Query timeframe / sliding window | Static threshold | Phase 3 | Phase 4 |
|---|---|---|---|---|
| Fast burn | 1 h | burnRate > 14.4 | Ticket | Page |
| Medium burn | 6 h | burnRate > 6 | Ticket | Page |
| Slow burn | 3 d | burnRate > 1 | Ticket | Ticket |

---

## 14. Anti-patterns to avoid

| Anti-pattern | Why it hurts | Do instead |
|---|---|---|
| SLOs on CPU / memory / host health | Doesn't reflect what users feel | Use request-, journey- or user-side SLIs |
| Creating SLOs before checking the SLI | Wrong numbers lose trust on day 1 | Check in a Notebook first (Phase 1) |
| Signing a policy before budgets are known | Leadership commits blind, then backs out | Principles in Ph0, signed with real budgets in Ph3 |
| Paging / blocking from day 1 | Noisy pages and false blocks kill adoption | Trial run first (Phase 3) |
| Dozens of SLOs per service | Nobody watches them; alert fatigue | 1–3 per service, tied to CUJs |
| Targets copied from aspiration ("five nines") | Endless freezes or ignored SLOs | Baseline first, then improve step by step |
| Alerting on SLO status | Too slow, or too noisy near the target | Multi-window burn-rate alerts |
| Aggregating everything | Can't see which service is responsible | Keep per-entity SLIs and burn rates |
| Set-and-forget | SLO drifts away from user reality | Quarterly revision with the decision matrix |

---

## 15. 90-day pilot timeline (example)

```mermaid
gantt
    dateFormat  YYYY-MM-DD
    title SLO Pilot - 90 days
    section Phase 0
    Align - pilots, owners, CUJs, policy principles  :p0, 2026-12-01, 10d
    section Phase 1
    SLI specs and checked DQL in Notebooks           :p1, after p0, 10d
    section Phase 2
    Baseline from history, targets, SLOs, dashboards :p2, after p1, 14d
    section Phase 3
    Policy sign-off                                  :p3a, after p2, 7d
    Trial run - ticket alerts, warn-only Guardian    :p3b, after p2, 28d
    section Phase 4
    Go/no-go and enforcement                         :p4, after p3b, 7d
    section Phase 5
    Operate, weekly reviews, first revision prep     :p5, after p4, 21d
```

**Pilot success criteria**
- 100% of pilot services meet the readiness checklist ([§10](#10-readiness-checklist-per-service-in-phase-order)).
- Enforcement went live after a passed go/no-go, without rollback.
- At least 1 release decision made using error budget data.
- Burn-rate alerts keep a ≥ 80% actionable rate after enforcement.
- Product owners can explain each SLO in one sentence.
