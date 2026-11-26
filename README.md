# SRE Foundation: SLO Introduction for Service Owners

Materials for rolling out **Service-Level Objectives (SLOs)**. The method comes from the [Google SRE Workbook – Implementing SLOs](https://sre.google/workbook/implementing-slos/), and the SLOs are built in [Dynatrace Service-Level Objectives](https://docs.dynatrace.com/docs/analyze-explore-automate/service-level-objectives).

![Slide preview: the six-step journey](preview/slide-6.png)

## What's in this repo

| File | Audience | Purpose |
|---|---|---|
| [`index.html`](index.html) | Service owners | Kickoff slide deck (10 slides) for the buy-in session |
| [`SLO-Service-Owner-Introduction.pdf`](SLO-Service-Owner-Introduction.pdf) | Service owners | PDF of the deck, to send as a pre-read or leave behind after the session |
| [`docs/slo-service-owner-introduction.md`](docs/slo-service-owner-introduction.md) | Service owners | Plain-language introduction to the SLO journey (no technical detail) |
| [`docs/slo-rollout-playbook.md`](docs/slo-rollout-playbook.md) | SRE / Platform team | Technical playbook: phases, checklists, templates, sample DQL |
| [`preview/`](preview/) | Anyone | Slide screenshots |

## How the documents fit together

| Owner introduction (what they hear) | Playbook (what the SRE team does) |
|---|---|
| 1. Get to know each other | Phase 0 – Align |
| 2. Describe "good" | Phase 1 – Define SLIs |
| 3. Agree the goal | Phase 2 – Baseline and Target |
| 4. Agree the rules | Phase 3a – Policy sign-off |
| 5. Practice run | Phase 3b – Trial run |
| 6. Go live and improve | Phase 4 – Enforce, Phase 5 – Operate and Improve |

## Presenting the deck

Open `index.html` in a browser (Chrome recommended). Nothing needs installing.

| Key | Action |
|---|---|
| `←` `→` / Space | Previous / next slide |
| `N` | Toggle speaker notes |
| `F` | Fullscreen |
| `P` | Print / save as PDF |

## Suggested engagement flow

1. **Share** the PDF a few days before the session, as a pre-read.
2. **Present** the deck in a 30–45 minute session, leaving plenty of time for questions.
3. **Leave** the Service Owner Introduction with attendees as their reference.
4. Keep the **Playbook** for the SRE team; it's their working document.

> **Note:** Example figures (e.g. the 99.5% checkout goal and the time commitment) are only illustrations. Replace them with numbers from your own services.
