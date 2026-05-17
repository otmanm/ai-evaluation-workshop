# Workshop Delivery Agendas

This file maps the 20 modules to three common delivery formats. Pick the one that matches the budget and audience.

---

## Format 1 — 2-Hour Introduction

**Audience:** practitioners curious about AI evaluation, no prior eval experience.
**Outcome:** they leave knowing what to measure, what tool to start with, and one protocol to copy on Monday.

| Time | Module | Activity |
|------|--------|----------|
| 0:00 – 0:20 | [01](modules/01-introduction-to-ai-evaluation.md) | Group diagnosis: why "looks good to me" fails. |
| 0:20 – 0:50 | [03](modules/03-core-metrics-and-frameworks.md) | What each metric actually measures + live demo. |
| 0:50 – 1:30 | [05](modules/05-ragas-rag-evaluation.md) **or** [06](modules/06-deepeval-unified-testing.md) | Hands-on: run one evaluation framework end-to-end. |
| 1:30 – 1:55 | [07](modules/07-top20-automations-eval-protocols.md) | Pick your automation, copy its eval protocol. |
| 1:55 – 2:00 | Wrap | Action: one eval on one automation by next Friday. |

---

## Format 2 — One-Day Intensive (7 hours)

**Audience:** technical practitioners or consultants going from prototype to production.
**Outcome:** a working CI-gated evaluation pipeline for their flagship automation.

| Time | Module | Activity |
|------|--------|----------|
| 0:00 – 0:45 | [01](modules/01-introduction-to-ai-evaluation.md) | Why testing is non-optional in 2026. |
| 0:45 – 1:45 | [02](modules/02-getting-started-eval-environment.md) | Environment setup + first eval. |
| 1:45 – 2:45 | [03](modules/03-core-metrics-and-frameworks.md) | Metric selection methodology. |
| Break (15 min) | | |
| 3:00 – 4:00 | [04](modules/04-futureagi-platform-deep-dive.md) | Full-lifecycle platform deep dive. |
| 4:00 – 5:00 | [07](modules/07-top20-automations-eval-protocols.md) | Copy + adapt one protocol. |
| Lunch (60 min) | | |
| 6:00 – 7:00 | [10](modules/10-building-eval-datasets.md) | Build a real eval dataset. |
| 7:00 – 8:00 | [15](modules/15-cicd-pipeline-integration.md) | Wire it into CI/CD. |

---

## Format 3 — Multi-Week Program (20 weeks, 1 module per week)

**Audience:** an internal AI enablement program or a paid cohort.
**Outcome:** participants leave with a portfolio of evaluation work and the option to certify (Module 20).

- **Weeks 1–4** — Foundations (Modules 01–04)
- **Weeks 5–9** — Framework deep dives (Modules 05–09)
- **Weeks 10–14** — Applied evaluation (Modules 10–14)
- **Weeks 15–17** — Production & safety (Modules 15–17)
- **Weeks 18–20** — Teaching, case studies, and certification (Modules 18–20)

Suggested rhythm per week: 1 hour async reading + 1 hour live discussion + 2 hours implementation work + peer review.

---

## Facilitation Notes

- **Bring a real automation.** Every exercise gets sharper when the participant has a stake. The "Top 20" in Module 07 is a fallback when they don't.
- **Don't skip dataset-building (Module 10).** It's the boring module that determines whether anything else matters.
- **Module 18 is meta.** If you're training trainers, read it first.
