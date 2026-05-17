# 🎓 Workshop Curriculum Design — Teaching AI Evaluation in Multi-Session Format

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 18 of 20
> **Level**: All levels | **Audience**: Workshop facilitators and L&D professionals
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: All previous modules completed

---

## Why AI Evaluation Workshops Are a Competitive Differentiator

Most AI workshops teach people to USE AI. Almost none teach people to MEASURE AI quality. This gap is your opportunity.

When you offer an AI Evaluation workshop, you're offering something competitors don't have:
- A systematic approach to AI quality
- Tools and frameworks that most practitioners don't know
- A methodology that justifies premium pricing
- A way to differentiate AI implementations from competitors

This module gives you everything you need to design and deliver effective AI Evaluation workshops.

---

## Audience Segmentation

### Audience Type 1: AI Practitioners
**Background**: People already building AI automations
**Goal**: Learn to measure and improve the quality of their AI systems
**Starting point**: Building automations but not measuring quality
**Recommended track**: Full 20-module series, 5 sessions
**Key message**: "Your automations are only as good as your ability to measure them"

### Audience Type 2: Technical Consultants
**Background**: Consultants delivering AI implementations
**Goal**: Add evaluation as a service offering
**Starting point**: Delivering automations without quality measurement
**Recommended track**: Modules 1-7, 15, 19-20 (10 modules, 3 sessions)
**Key message**: "Evaluation is the differentiator that justifies premium pricing"

### Audience Type 3: L&D and Quality Professionals
**Background**: Quality assurance, L&D, or operations professionals
**Goal**: Apply quality management principles to AI
**Starting point**: Strong quality background, limited AI knowledge
**Recommended track**: Modules 1-4, 7, 15, 18-20 (8 modules, 2 sessions)
**Key message**: "AI quality management is the next frontier of your expertise"

---

## Complete 5-Session Curriculum

### Session 1: Foundation (3 hours)

**Modules**: 1-3
**Learning objectives**:
- Understand why evaluation is non-negotiable
- Set up the evaluation environment
- Select the right metrics for any automation

**Agenda:**

| Time | Activity | Duration |
|------|----------|----------|
| 0:00-0:15 | Welcome, the case for evaluation | 15 min |
| 0:15-0:35 | The evaluation landscape: FutureAGI, Ragas, DeepEval | 20 min |
| 0:35-1:05 | Environment setup: Install all tools | 30 min |
| 1:05-1:20 | Break | 15 min |
| 1:20-1:50 | Core metrics: The SMART-E framework | 30 min |
| 1:50-2:20 | Hands-on: Run your first automated evaluation | 30 min |
| 2:20-2:45 | Metric selection for the top 20 automations | 25 min |
| 2:45-3:00 | Homework assignment, Q&A | 15 min |

**Hands-on Exercise 1: Your First Automated Evaluation**

```
Task: Run an automated evaluation on one of your existing automations.

Steps:
1. Choose one automation (quote generator recommended)
2. Create 5 test cases (3 standard, 1 edge case, 1 failure case)
3. Run DeepEval with 3 custom GEval metrics
4. Record the baseline scores
5. Identify the lowest-scoring metric

Deliverable: Baseline evaluation report with scores for 3 metrics
```

---

### Session 2: Tools Mastery (3 hours)

**Modules**: 4-6
**Learning objectives**:
- Master FutureAGI's 6 pillars
- Use Ragas for RAG evaluation
- Use DeepEval for pytest-style testing

**Agenda:**

| Time | Activity | Duration |
|------|----------|----------|
| 0:00-0:15 | Homework review, Q&A | 15 min |
| 0:15-0:45 | FutureAGI deep dive: Simulate + Evaluate + Protect | 30 min |
| 0:45-1:15 | Ragas for RAG applications | 30 min |
| 1:15-1:30 | Break | 15 min |
| 1:30-2:00 | DeepEval: pytest-style testing | 30 min |
| 2:00-2:30 | Hands-on: Evaluate 3 automations with different tools | 30 min |
| 2:30-2:45 | Tool selection guide: When to use which | 15 min |
| 2:45-3:00 | Homework assignment, Q&A | 15 min |

**Hands-on Exercise 2: Multi-Tool Evaluation**

```
Task: Evaluate 3 different automations using 3 different tools.

Automation 1: Quote Generator → Use DeepEval (calculation accuracy)
Automation 2: Customer Support Bot → Use Ragas (faithfulness, relevancy)
Automation 3: Any automation → Use FutureAGI (50+ metrics)

Deliverable: Comparison report showing which tool works best for each automation type
```

---

### Session 3: Automation Protocols (3 hours)

**Modules**: 7-10
**Learning objectives**:
- Apply complete eval protocols to all 20 automations
- Build evaluation datasets
- Implement the QATF standard

**Agenda:**

| Time | Activity | Duration |
|------|----------|----------|
| 0:00-0:15 | Homework review, Q&A | 15 min |
| 0:15-0:45 | Top 20 automations: Eval protocols overview | 30 min |
| 0:45-1:15 | Building evaluation datasets: Best practices | 30 min |
| 1:15-1:30 | Break | 15 min |
| 1:30-2:00 | Hands-on: Build complete eval pipeline for 3 automations | 30 min |
| 2:00-2:30 | The Master Eval Runner: Evaluating all 20 at once | 30 min |
| 2:30-2:45 | Presenting evaluation results to clients | 15 min |
| 2:45-3:00 | Homework assignment, Q&A | 15 min |

**Hands-on Exercise 3: Complete Eval Pipeline**

```
Task: Build a complete evaluation pipeline for your 3 most important automations.

For each automation:
1. Select 3-5 metrics using SMART-E framework
2. Build a 10-case evaluation dataset
3. Write DeepEval test cases
4. Run evaluation and record baseline scores
5. Create a client-facing scorecard

Deliverable: 3 evaluation pipelines + 3 client scorecards
```

---

### Session 4: Advanced Evaluation (3 hours)

**Modules**: 11-17
**Learning objectives**:
- Implement CI/CD for AI quality
- Run simulations and red-team tests
- Implement guardrails and safety testing

**Agenda:**

| Time | Activity | Duration |
|------|----------|----------|
| 0:00-0:15 | Homework review, Q&A | 15 min |
| 0:15-0:45 | CI/CD integration: GitHub Actions for AI quality | 30 min |
| 0:45-1:15 | Simulation with FutureAGI: Finding failure modes | 30 min |
| 1:15-1:30 | Break | 15 min |
| 1:30-2:00 | Red-teaming: Adversarial testing | 30 min |
| 2:00-2:30 | Guardrails: 18 safety scanners | 30 min |
| 2:30-2:45 | Hands-on: Red-team one automation | 15 min |
| 2:45-3:00 | Homework assignment, Q&A | 15 min |

---

### Session 5: Certification (2 hours)

**Modules**: 18-20
**Learning objectives**:
- Complete the certification assessment
- Present portfolio work
- Plan next steps

**Agenda:**

| Time | Activity | Duration |
|------|----------|----------|
| 0:00-0:20 | Series review: Key concepts | 20 min |
| 0:20-0:50 | Practical assessment | 30 min |
| 0:50-1:20 | Portfolio presentations | 30 min |
| 1:20-1:40 | Peer feedback | 20 min |
| 1:40-2:00 | Certification, next steps | 20 min |

---

## Facilitator Guide

### The "Why Should I Care?" Challenge

Many participants initially resist evaluation because it seems like extra work. Address this head-on:

**Opening exercise**: Ask participants to raise their hand if they've ever had an AI automation fail in front of a client. Then ask: "How much did that cost you — in time, money, or reputation?"

This immediately establishes the business case for evaluation.

**The ROI argument**: Present the case study from Module 19 (PII disaster prevented). €150 in evaluation prevented a potential €20M GDPR fine. This is the most powerful argument for evaluation.

### Making Evaluation Accessible

Evaluation can feel technical and intimidating. Make it accessible:

1. **Start with manual evaluation** — Before introducing tools, have participants evaluate outputs manually using a rubric. This builds intuition.

2. **Use the QATF framework** — Quality, Accuracy, Tone, Format. Simple enough for non-technical participants to understand.

3. **Show the business impact** — Every metric should be connected to a business outcome. "Faithfulness" = "No hallucinations" = "No embarrassing mistakes in front of clients."

4. **Celebrate failures caught** — When evaluation finds a problem, celebrate it. "This is exactly what evaluation is for!"

---

## Pricing for Workshop Delivery

| Format | Audience | Duration | Price Range |
|--------|----------|----------|-------------|
| AI practitioners | 8-15 participants | 5 sessions | €3,000-€6,000 |
| Technical consultants | 8-12 participants | 3 sessions | €2,500-€5,000 |
| Corporate QA teams | 10-20 participants | Custom | €5,000-€12,000 |
| Online cohort | 15-30 participants | 6 weeks | €4,000-€8,000 |

### The Evaluation Workshop as a Service Upsell

Every AI implementation client is a potential evaluation workshop client:

1. **Build the automation** (€2,000-€5,000)
2. **Add evaluation protocol** (+€1,000-€2,000)
3. **Teach the client to evaluate** (€2,000-€4,000 workshop)
4. **Ongoing monitoring** (€300-€500/month)

**Total client value**: €5,300-€11,500 vs €2,000-€5,000 without evaluation

---

## Key Takeaways from Module 18

1. **Evaluation workshops fill a gap** — Almost no one teaches this. You're differentiated.

2. **The business case is compelling** — €150 preventing a €20M fine is the most powerful ROI argument in AI.

3. **Make it accessible** — Start with manual evaluation, then introduce tools. Build intuition before complexity.

4. **Connect every metric to business outcomes** — Participants need to understand WHY each metric matters.

5. **The workshop is a service upsell** — Every evaluation workshop leads to ongoing monitoring contracts.

---

*Next module: Case Studies — Real AI Evaluation Implementations That Prevented Disasters*