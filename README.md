# AI Evaluation & Testing Mastery Workshop

**A 20-module curriculum for building, measuring, and shipping production-grade AI systems — not demos.**

Covers the full evaluation lifecycle: metrics, frameworks (FutureAGI, Ragas, DeepEval, LangSmith, Promptfoo), dataset building, CI/CD quality gates, red-teaming, guardrails, and certification.

---

## Who This Is For

- **AI consultants** delivering automation systems to clients who ask "but does it actually work?"
- **Technical practitioners** moving from prototype to production and tired of regressions slipping through
- **Workshop facilitators** building a curriculum for AI evaluation literacy in their organization
- **Founders and engineering leaders** who need defensible quality metrics for AI products

Prerequisites: basic familiarity with LLMs (Claude, GPT-4, or similar) and either Python comfort or willingness to read code.

---

## What This Replaces

The standard story for "evaluating AI" is one of two failures:

1. **The vibe check** — "looks good to me, ship it" — which breaks in production the moment users do something unexpected.
2. **Vendor demos** — "FutureAGI scored 0.87 on our test" — without understanding what was measured, against what dataset, or whether 0.87 means anything.

This curriculum gives you the actual practice: choose the right metric, build the right dataset, automate the right tests in CI, and red-team the system before users do.

---

## The 20-Module Curriculum

**Total: ~17.5 hours of content. Designed for self-paced study or a multi-session live program.**

### Part 1 — Foundations (Modules 1–4)

| # | Module | Level | Time |
|---|--------|-------|------|
| 01 | [Introduction to AI Evaluation — Why Your AI Needs Testing](modules/01-introduction-to-ai-evaluation.md) | Beginner | ~55 min |
| 02 | [Getting Started — Setting Up Your Eval Environment](modules/02-getting-started-eval-environment.md) | Beginner-Intermediate | ~55 min |
| 03 | [Core Metrics and Measurement Frameworks](modules/03-core-metrics-and-frameworks.md) | Intermediate | ~55 min |
| 04 | [FutureAGI Platform — Complete Setup and Mastery](modules/04-futureagi-platform-deep-dive.md) | Intermediate | ~55 min |

### Part 2 — Framework Deep Dives (Modules 5–9)

| # | Module | Level | Time |
|---|--------|-------|------|
| 05 | [Ragas — RAG Evaluation Framework Deep Dive](modules/05-ragas-rag-evaluation.md) | Intermediate | ~55 min |
| 06 | [DeepEval — Unified Testing for All LLM Apps](modules/06-deepeval-unified-testing.md) | Intermediate | ~55 min |
| 07 | [Top 20 Automations — Complete Evaluation Protocols](modules/07-top20-automations-eval-protocols.md) | Intermediate-Advanced | ~60 min |
| 08 | [LangSmith — Integrated Monitoring for LangChain Apps](modules/08-langsmith-monitoring.md) | Intermediate | ~50 min |
| 09 | [Promptfoo — Rapid Prompt Testing and A/B Comparison](modules/09-promptfoo-rapid-testing.md) | Intermediate | ~45 min |

### Part 3 — Applied Evaluation (Modules 10–14)

| # | Module | Level | Time |
|---|--------|-------|------|
| 10 | [Building Evaluation Datasets — Test Cases That Test What Matters](modules/10-building-eval-datasets.md) | Intermediate | ~50 min |
| 11 | [Communication Automation Evals — Deep Dives for Automations 1–5](modules/11-communication-automation-evals.md) | Intermediate | ~50 min |
| 12 | [Documentation Automation Evals — Automations 6–10](modules/12-documentation-automation-evals.md) | Intermediate | ~50 min |
| 13 | [Content Automation Evals — Automations 11–15](modules/13-content-automation-evals.md) | Intermediate | ~50 min |
| 14 | [Analysis Automation Evals — Automations 16–20](modules/14-analysis-automation-evals.md) | Intermediate | ~50 min |

### Part 4 — Production & Safety (Modules 15–17)

| # | Module | Level | Time |
|---|--------|-------|------|
| 15 | [CI/CD Pipeline Integration — Automated AI Quality Gates](modules/15-cicd-pipeline-integration.md) | Advanced | ~55 min |
| 16 | [Simulation and Red-Teaming — Testing Before They Fail in Production](modules/16-simulation-red-teaming.md) | Advanced | ~55 min |
| 17 | [Guardrails and Safety Testing — Production Protection](modules/17-guardrails-safety-testing.md) | Advanced | ~50 min |

### Part 5 — Teaching & Certification (Modules 18–20)

| # | Module | Level | Time |
|---|--------|-------|------|
| 18 | [Workshop Curriculum Design — Teaching AI Evaluation](modules/18-workshop-curriculum-design.md) | All levels | ~50 min |
| 19 | [Case Studies — Real Implementations That Prevented Disasters](modules/19-case-studies.md) | All levels | ~50 min |
| 20 | [Assessment and Certification](modules/20-assessment-and-certification.md) | All levels | ~45 min |

---

## Quick Start

### Self-paced learner

1. Read Module 01 to reset your mental model of what "evaluation" means.
2. Set up your environment with Module 02 (1 hour).
3. Pick one framework from Modules 04–09 based on your stack:
   - Using LangChain/LangGraph? → LangSmith (08)
   - Building a RAG system? → Ragas (05)
   - Comfortable with pytest? → DeepEval (06)
   - Need rapid prompt A/B testing? → Promptfoo (09)
   - Want a unified lifecycle platform? → FutureAGI (04)
4. Apply Module 07's protocols to your top automation.
5. Wire it into CI with Module 15.

### Workshop facilitator

1. Read Module 18 (Workshop Curriculum Design) first — it's the meta-module.
2. For a 2-hour intro session: use Modules 01 + 03 + a hands-on from 05/06/09.
3. For a 1-day intensive: Modules 01–04 + 07 + 15.
4. For a multi-week program: follow the full 20-module sequence.

### Consultant evaluating a deployment

1. Module 19 (Case Studies) — see what good looks like, see what failure looks like.
2. Module 16 (Simulation & Red-Teaming) — the gap most deployments miss.
3. Module 07 (Top 20 Automations) — find your automation, copy the protocol.

---

## What Makes This Different

Most AI evaluation content is **framework documentation** ("here's the API"). This curriculum is **practice-first**:

- Every framework module includes when *not* to use it.
- Every metric is paired with a failure mode it doesn't catch.
- Modules 11–14 give you complete eval protocols for 20 specific business automations — copy, adapt, ship.
- Modules 15–17 cover the production realities (CI gates, red-teaming, guardrails) that vendor demos skip.

---

## Companion Material

- **Workshop methodology and non-technical framing**: [ai-systems-thinking-workshop](https://github.com/otmanm/ai-systems-thinking-workshop) — the 2-hour upstream workshop on context vs. prompts and AI readiness for non-technical operators.

---

## License

[MIT](LICENSE) — use it, fork it, run your own workshop with it. Attribution appreciated, not required.
