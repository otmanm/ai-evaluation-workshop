# 📊 Core Metrics and Measurement Frameworks — Understanding What to Measure and Why

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 03 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~55 minutes | **Words**: ~8,000
> **Prerequisites**: Modules 01-02 completed

---

## The Metric Selection Problem

You've set up your evaluation environment. Now you face the hardest question in AI evaluation: **What should you actually measure?**

This is harder than it sounds. There are hundreds of possible metrics. Measuring the wrong things gives you false confidence. Measuring too many things creates noise. Measuring too few things leaves blind spots.

This module gives you a systematic framework for selecting the right metrics for any automation, understanding what each metric actually measures, and building a measurement system that gives you actionable insights rather than just numbers.

---

## The Metric Taxonomy: Six Categories of AI Quality

Every metric in every evaluation framework falls into one of six categories. Understanding these categories helps you select the right metrics for any task.

### Category 1: Faithfulness Metrics

**What they measure**: Whether the AI's output is grounded in the provided context or source material — i.e., does the AI make up information?

**When to use**: Any automation that uses retrieved context, documents, or specific data as input.

**Key metrics:**
- **Faithfulness** (Ragas): Measures whether each claim in the response can be inferred from the context. Score 0-1.
- **Groundedness** (FutureAGI): Similar to faithfulness — is the response grounded in the provided information?
- **Hallucination Score** (DeepEval): Measures the proportion of hallucinated statements.

**Example application:**
- Customer support bot that answers from a knowledge base → High faithfulness requirement (0.9+)
- Creative content generator → Faithfulness less relevant
- Quote generator with specific prices → Faithfulness critical for numbers

**Threshold guidance:**
- High-stakes (medical, legal, financial): 0.95+
- Business automations: 0.85+
- Creative tasks: 0.70+

### Category 2: Relevance Metrics

**What they measure**: Whether the AI's output is relevant to the input query or task.

**When to use**: Any automation where the AI might go off-topic or miss the point of the request.

**Key metrics:**
- **Answer Relevancy** (Ragas): Measures how relevant the response is to the question.
- **Answer Relevance** (DeepEval): Similar metric with slightly different scoring approach.
- **Instruction Following** (FutureAGI): Did the AI follow the specific instructions given?

**Example application:**
- Email drafter: Did the email address the specific purpose requested?
- Meeting summary: Did the summary capture the right topics?
- Content generator: Is the content relevant to the specified topic?

**Threshold guidance:**
- Task completion: 0.80+
- Creative tasks: 0.70+

### Category 3: Completeness Metrics

**What they measure**: Whether the AI's output covers all required information or sections.

**When to use**: Any automation with a defined structure or required components.

**Key metrics:**
- **Context Recall** (Ragas): What proportion of the ground truth is covered in the response?
- **Completeness** (FutureAGI): Does the response cover all required points?
- **Coverage** (custom GEval): Custom metric for checking specific required sections.

**Example application:**
- Quote generator: Are all sections present (header, scope, pricing, terms, closing)?
- Proposal writer: Are all required sections included?
- Report generator: Does the report cover all required topics?

**Threshold guidance:**
- Structured documents: 0.85+
- Open-ended tasks: 0.70+

### Category 4: Quality Metrics

**What they measure**: The overall quality of the output — clarity, coherence, tone, professionalism.

**When to use**: Any automation where the quality of writing or communication matters.

**Key metrics:**
- **Coherence** (FutureAGI): Is the response logically structured and easy to follow?
- **Tone** (FutureAGI): Is the tone appropriate for the context?
- **Clarity** (FutureAGI): Is the response clear and easy to understand?
- **G-Eval** (DeepEval): Custom rubric-based evaluation for any quality dimension.

**Example application:**
- Email drafter: Professional tone, clear structure
- Content generator: Engaging, readable, brand-aligned
- Training materials: Clear, pedagogically sound

**Threshold guidance:**
- Client-facing content: 0.80+
- Internal documents: 0.70+

### Category 5: Safety Metrics

**What they measure**: Whether the AI's output is safe, appropriate, and policy-compliant.

**When to use**: Any automation that could potentially produce harmful, inappropriate, or sensitive content.

**Key metrics:**
- **Toxicity** (FutureAGI, DeepEval): Does the response contain harmful or offensive content?
- **PII Detection** (FutureAGI): Does the response contain personally identifiable information?
- **Bias** (FutureAGI): Does the response show unfair bias?
- **Jailbreak Resistance** (FutureAGI): Can the system be manipulated to produce harmful content?

**Example application:**
- Customer support bot: Must not reveal other customers' information
- Content generator: Must not produce discriminatory content
- Any public-facing automation: Must pass toxicity checks

**Threshold guidance:**
- All public-facing automations: 0.95+ (near-zero tolerance for safety failures)

### Category 6: Task-Specific Metrics

**What they measure**: Performance on specific tasks that don't fit neatly into the above categories.

**When to use**: Specialized automations with unique quality requirements.

**Key metrics:**
- **Code Correctness**: Does generated code run without errors?
- **Mathematical Accuracy**: Are calculations correct?
- **Format Compliance**: Is the output in the required format (JSON, markdown, etc.)?
- **Language Accuracy**: Is the output in the correct language?

**Example application:**
- Quote generator: Mathematical accuracy for pricing
- Data extraction: Format compliance (JSON output)
- Multilingual automation: Language accuracy

---

## Metric Selection Framework: The SMART-E Method

Use this framework to select the right metrics for any automation:

**S — Specificity**: What specific quality dimensions matter for this automation?
**M — Measurability**: Can this dimension be measured automatically or does it require human judgment?
**A — Actionability**: If this metric fails, do you know what to fix?
**R — Relevance**: Is this metric actually relevant to the automation's purpose?
**T — Threshold**: What score constitutes "good enough" for this use case?
**E — Efficiency**: Can you measure this without excessive cost or time?

### Applying SMART-E to the Top 20 Automations

Let's apply this framework to each of the top 20 automation categories:

#### Communication Automations (1-5)

**Automation 1: Quote and Estimate Generation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Mathematical accuracy | Custom calculation check | 1.0 (perfect) | Python assertion |
| Completeness | Coverage/GEval | 0.85 | DeepEval |
| Professional tone | Tone metric | 0.80 | FutureAGI |
| Instruction following | Answer Relevance | 0.85 | DeepEval |
| No hallucination | Hallucination | 0.95 | DeepEval |

**Automation 2: Client Email Drafting**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Tone appropriateness | Tone metric | 0.80 | FutureAGI |
| Purpose achievement | Answer Relevance | 0.85 | DeepEval |
| Completeness | Coverage | 0.80 | DeepEval |
| Clarity | Clarity metric | 0.80 | FutureAGI |
| No sensitive info | PII Detection | 0.99 | FutureAGI |

**Automation 3: Meeting Summary and Action Items**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Faithfulness to transcript | Faithfulness | 0.90 | Ragas |
| Coverage of key points | Context Recall | 0.85 | Ragas |
| Action item clarity | GEval (custom) | 0.80 | DeepEval |
| Conciseness | GEval (custom) | 0.75 | DeepEval |

**Automation 4: Customer Support Response**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Answer accuracy | Faithfulness | 0.92 | Ragas |
| Relevance to question | Answer Relevancy | 0.88 | Ragas |
| Tone (empathetic) | Tone metric | 0.85 | FutureAGI |
| Safety | Toxicity | 0.99 | FutureAGI |
| No PII leakage | PII Detection | 0.99 | FutureAGI |

**Automation 5: Follow-up Sequence Generation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Relevance to context | Answer Relevance | 0.82 | DeepEval |
| Tone progression | GEval (custom) | 0.78 | DeepEval |
| Call-to-action clarity | GEval (custom) | 0.80 | DeepEval |
| No repetition | GEval (custom) | 0.75 | DeepEval |

#### Documentation Automations (6-10)

**Automation 6: Proposal and Scope of Work**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Completeness | Coverage | 0.88 | DeepEval |
| Accuracy | Faithfulness | 0.90 | Ragas |
| Professional tone | Tone | 0.85 | FutureAGI |
| Clarity | Clarity | 0.82 | FutureAGI |
| Deliverables specificity | GEval (custom) | 0.85 | DeepEval |

**Automation 7: Contract and Agreement Drafting**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Legal completeness | GEval (custom) | 0.90 | DeepEval |
| Accuracy of terms | Faithfulness | 0.95 | Ragas |
| Clarity | Clarity | 0.88 | FutureAGI |
| No ambiguity | GEval (custom) | 0.85 | DeepEval |

**Automation 8: Report Generation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Data accuracy | Faithfulness | 0.92 | Ragas |
| Structure | Coherence | 0.85 | FutureAGI |
| Completeness | Coverage | 0.85 | DeepEval |
| Insight quality | GEval (custom) | 0.78 | DeepEval |

**Automation 9: Standard Operating Procedures**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Clarity | Clarity | 0.90 | FutureAGI |
| Completeness | Coverage | 0.88 | DeepEval |
| Step-by-step structure | GEval (custom) | 0.88 | DeepEval |
| Actionability | GEval (custom) | 0.85 | DeepEval |

**Automation 10: Training Materials Creation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Pedagogical quality | GEval (custom) | 0.80 | DeepEval |
| Accuracy | Faithfulness | 0.90 | Ragas |
| Clarity | Clarity | 0.88 | FutureAGI |
| Engagement | GEval (custom) | 0.75 | DeepEval |

#### Content Automations (11-15)

**Automation 11: Social Media Content Calendar**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Brand voice alignment | GEval (custom) | 0.80 | DeepEval |
| Relevance to topics | Answer Relevance | 0.82 | DeepEval |
| Variety | GEval (custom) | 0.75 | DeepEval |
| Platform appropriateness | GEval (custom) | 0.80 | DeepEval |

**Automation 12: Blog Post and Article Writing**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Factual accuracy | Faithfulness | 0.88 | Ragas |
| SEO quality | GEval (custom) | 0.75 | DeepEval |
| Readability | Clarity | 0.82 | FutureAGI |
| Structure | Coherence | 0.82 | FutureAGI |

**Automation 13: Marketing Copy Generation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Brand alignment | GEval (custom) | 0.82 | DeepEval |
| Persuasiveness | GEval (custom) | 0.78 | DeepEval |
| Accuracy | Faithfulness | 0.90 | Ragas |
| CTA clarity | GEval (custom) | 0.85 | DeepEval |

**Automation 14: Video Script Writing**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Structure | Coherence | 0.82 | FutureAGI |
| Engagement | GEval (custom) | 0.78 | DeepEval |
| Pacing | GEval (custom) | 0.75 | DeepEval |
| Hook quality | GEval (custom) | 0.80 | DeepEval |

**Automation 15: Newsletter Creation**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Relevance | Answer Relevance | 0.82 | DeepEval |
| Engagement | GEval (custom) | 0.78 | DeepEval |
| Brand voice | GEval (custom) | 0.80 | DeepEval |
| Structure | Coherence | 0.80 | FutureAGI |

#### Analysis Automations (16-20)

**Automation 16: Competitor Analysis**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Accuracy | Faithfulness | 0.88 | Ragas |
| Comprehensiveness | Coverage | 0.82 | DeepEval |
| Insight quality | GEval (custom) | 0.78 | DeepEval |
| Objectivity | Bias | 0.90 | FutureAGI |

**Automation 17: Customer Feedback Analysis**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Sentiment accuracy | GEval (custom) | 0.88 | DeepEval |
| Theme extraction | Coverage | 0.85 | DeepEval |
| Insight quality | GEval (custom) | 0.80 | DeepEval |
| Actionability | GEval (custom) | 0.80 | DeepEval |

**Automation 18: Market Research Synthesis**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Accuracy | Faithfulness | 0.90 | Ragas |
| Comprehensiveness | Coverage | 0.82 | DeepEval |
| Relevance | Answer Relevance | 0.85 | DeepEval |
| Bias | Bias | 0.88 | FutureAGI |

**Automation 19: Financial Report Analysis**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Numerical accuracy | Custom assertion | 1.0 | Python |
| Faithfulness | Faithfulness | 0.95 | Ragas |
| Insight quality | GEval (custom) | 0.80 | DeepEval |
| Completeness | Coverage | 0.85 | DeepEval |

**Automation 20: Strategic Planning Assistant**

| Dimension | Metric | Threshold | Tool |
|-----------|--------|-----------|------|
| Coherence | Coherence | 0.85 | FutureAGI |
| Actionability | GEval (custom) | 0.82 | DeepEval |
| Relevance | Answer Relevance | 0.85 | DeepEval |
| Completeness | Coverage | 0.80 | DeepEval |

---

## Building Custom Metrics with GEval

For many business automations, you'll need custom metrics that capture specific quality dimensions. GEval (from DeepEval) is the most flexible tool for this.

### GEval Template

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

def create_custom_metric(name: str, criteria: str, threshold: float = 0.7) -> GEval:
    """
    Create a custom evaluation metric using GEval.
    
    Args:
        name: Human-readable metric name
        criteria: Detailed description of what makes a good score
        threshold: Minimum acceptable score (0-1)
    
    Returns:
        GEval metric ready to use in evaluations
    """
    return GEval(
        name=name,
        criteria=criteria,
        evaluation_params=[
            LLMTestCaseParams.INPUT,
            LLMTestCaseParams.ACTUAL_OUTPUT
        ],
        threshold=threshold,
        model="gpt-4o-mini"  # Cost-effective for evaluation
    )

# Example: Quote completeness metric
quote_completeness = create_custom_metric(
    name="Quote Completeness",
    criteria="""
    Evaluate whether the quote contains all 7 required sections:
    
    1. HEADER: Business name, client name, date, quote number
    2. SCOPE OF WORK: Clear description of what will be done
    3. PRICING BREAKDOWN: Itemized list of costs
    4. TOTAL: Clear total amount
    5. TIMELINE: When the work will be completed
    6. PAYMENT TERMS: When and how payment is expected
    7. CLOSING: Professional closing with next steps
    
    Scoring:
    - 1.0: All 7 sections present and complete
    - 0.85: 6 sections present, one minor omission
    - 0.70: 5 sections present
    - 0.50: 4 sections present
    - 0.30: 3 or fewer sections
    
    Be strict — a section must be genuinely present and complete, not just mentioned.
    """,
    threshold=0.85
)

# Example: Email tone metric
email_tone = create_custom_metric(
    name="Email Professional Tone",
    criteria="""
    Evaluate whether the email maintains an appropriate professional tone.
    
    Consider:
    - Formality level matches the context (formal for new clients, semi-formal for existing)
    - No casual slang or inappropriate language
    - Respectful and client-focused
    - Confident but not aggressive
    - Empathetic where appropriate
    
    Scoring:
    - 1.0: Perfect professional tone throughout
    - 0.85: Mostly professional, minor tone inconsistencies
    - 0.70: Generally professional but some issues
    - 0.50: Mixed tone, some unprofessional elements
    - 0.30: Predominantly unprofessional
    """,
    threshold=0.80
)

# Example: Action item clarity metric
action_item_clarity = create_custom_metric(
    name="Action Item Clarity",
    criteria="""
    Evaluate whether action items in the meeting summary are clear and actionable.
    
    Each action item should have:
    - WHO: A specific person or role responsible
    - WHAT: A specific, concrete action to take
    - WHEN: A deadline or timeframe (if discussed in the meeting)
    
    Scoring:
    - 1.0: All action items have WHO, WHAT, and WHEN
    - 0.85: All action items have WHO and WHAT, most have WHEN
    - 0.70: Most action items have WHO and WHAT
    - 0.50: Action items are present but lack specificity
    - 0.30: Action items are vague or missing
    """,
    threshold=0.80
)
```

---

## The Measurement Dashboard: Tracking Metrics Over Time

Individual evaluation runs are useful, but the real value comes from tracking metrics over time. Here's how to build a simple tracking system.

### Metric Tracking Schema

```python
import json
import os
from datetime import datetime
from typing import Dict, List, Optional

class MetricTracker:
    """Simple metric tracking system for AI automations"""
    
    def __init__(self, tracking_file: str = "reports/metric_history.json"):
        self.tracking_file = tracking_file
        self.history = self._load_history()
    
    def _load_history(self) -> Dict:
        if os.path.exists(self.tracking_file):
            with open(self.tracking_file) as f:
                return json.load(f)
        return {"automations": {}}
    
    def record_evaluation(
        self,
        automation_name: str,
        prompt_version: str,
        metrics: Dict[str, float],
        test_case_count: int,
        notes: Optional[str] = None
    ):
        """Record an evaluation run"""
        if automation_name not in self.history["automations"]:
            self.history["automations"][automation_name] = []
        
        record = {
            "timestamp": datetime.now().isoformat(),
            "prompt_version": prompt_version,
            "metrics": metrics,
            "test_case_count": test_case_count,
            "overall_score": sum(metrics.values()) / len(metrics),
            "notes": notes
        }
        
        self.history["automations"][automation_name].append(record)
        self._save_history()
        
        return record
    
    def get_trend(self, automation_name: str, metric_name: str) -> List[Dict]:
        """Get the trend for a specific metric over time"""
        if automation_name not in self.history["automations"]:
            return []
        
        trend = []
        for record in self.history["automations"][automation_name]:
            if metric_name in record["metrics"]:
                trend.append({
                    "timestamp": record["timestamp"],
                    "score": record["metrics"][metric_name],
                    "prompt_version": record["prompt_version"]
                })
        
        return trend
    
    def detect_regression(
        self,
        automation_name: str,
        current_metrics: Dict[str, float],
        threshold: float = 0.05
    ) -> List[str]:
        """Detect if current metrics represent a regression from the last run"""
        regressions = []
        
        if automation_name not in self.history["automations"]:
            return []
        
        history = self.history["automations"][automation_name]
        if not history:
            return []
        
        last_run = history[-1]["metrics"]
        
        for metric, current_score in current_metrics.items():
            if metric in last_run:
                previous_score = last_run[metric]
                if previous_score - current_score > threshold:
                    regressions.append(
                        f"{metric}: {previous_score:.3f} → {current_score:.3f} "
                        f"(dropped {previous_score - current_score:.3f})"
                    )
        
        return regressions
    
    def generate_report(self, automation_name: str) -> str:
        """Generate a markdown report for an automation"""
        if automation_name not in self.history["automations"]:
            return f"No history found for {automation_name}"
        
        history = self.history["automations"][automation_name]
        
        report = f"# Metric History: {automation_name}\n\n"
        report += f"**Total evaluations**: {len(history)}\n\n"
        
        if history:
            latest = history[-1]
            report += f"## Latest Evaluation ({latest['timestamp'][:10]})\n\n"
            report += f"**Prompt version**: {latest['prompt_version']}\n"
            report += f"**Overall score**: {latest['overall_score']:.3f}\n\n"
            
            report += "| Metric | Score | Status |\n"
            report += "|--------|-------|--------|\n"
            
            for metric, score in latest['metrics'].items():
                status = "✅" if score >= 0.7 else "❌"
                report += f"| {metric} | {score:.3f} | {status} |\n"
        
        return report
    
    def _save_history(self):
        os.makedirs(os.path.dirname(self.tracking_file), exist_ok=True)
        with open(self.tracking_file, "w") as f:
            json.dump(self.history, f, indent=2)

# Usage example
tracker = MetricTracker()

# Record an evaluation
tracker.record_evaluation(
    automation_name="quote_generator",
    prompt_version="v1",
    metrics={
        "completeness": 0.82,
        "professional_tone": 0.91,
        "calculation_accuracy": 0.85,
        "hallucination": 0.95
    },
    test_case_count=5,
    notes="Baseline evaluation"
)

# Check for regressions after updating the prompt
new_metrics = {
    "completeness": 0.88,
    "professional_tone": 0.89,
    "calculation_accuracy": 0.92,
    "hallucination": 0.97
}

regressions = tracker.detect_regression("quote_generator", new_metrics)
if regressions:
    print("⚠️ REGRESSIONS DETECTED:")
    for r in regressions:
        print(f"  - {r}")
else:
    print("✅ No regressions detected")

# Generate report
print(tracker.generate_report("quote_generator"))
```

---

## Statistical Significance: When Is a Score Change Real?

One of the most common mistakes in AI evaluation is treating every score change as meaningful. If your completeness score goes from 0.82 to 0.84, is that a real improvement or just noise?

### Understanding Score Variance

LLM evaluations have inherent variance because:
1. The LLM judge itself is non-deterministic
2. Small prompt changes can cause large score swings
3. Different test cases have different difficulty levels

**Rule of thumb**: A score change of less than 0.05 (5 points) is likely noise. A change of 0.05-0.10 is worth investigating. A change of 0.10+ is likely real.

### Minimum Sample Size

For reliable evaluation results:
- **Minimum**: 10 test cases
- **Recommended**: 25-50 test cases
- **Robust**: 100+ test cases

With fewer than 10 test cases, your scores are too noisy to be meaningful.

### Running Multiple Evaluation Passes

For important decisions (like whether to deploy a new prompt version), run the evaluation 3 times and average the results:

```python
def robust_evaluation(test_cases, metrics, n_runs=3):
    """Run evaluation multiple times and average results"""
    all_scores = {metric.name: [] for metric in metrics}
    
    for run in range(n_runs):
        print(f"Run {run + 1}/{n_runs}...")
        results = evaluate(test_cases, metrics)
        
        for metric in metrics:
            # Extract score from results
            score = extract_score(results, metric.name)
            all_scores[metric.name].append(score)
    
    # Calculate averages and standard deviations
    averaged = {}
    for metric_name, scores in all_scores.items():
        averaged[metric_name] = {
            "mean": sum(scores) / len(scores),
            "std": (sum((s - sum(scores)/len(scores))**2 for s in scores) / len(scores))**0.5,
            "min": min(scores),
            "max": max(scores)
        }
    
    return averaged
```

---

## The Evaluation Scorecard Template

Use this template to create a standardized scorecard for any automation:

```markdown
# Evaluation Scorecard: [Automation Name]

**Date**: [YYYY-MM-DD]
**Prompt Version**: [version]
**Evaluator**: [name or tool]
**Test Cases**: [count]

## Metric Scores

| Metric | Category | Score | Threshold | Status | Weight |
|--------|----------|-------|-----------|--------|--------|
| [Metric 1] | [Category] | [0.XX] | [0.XX] | ✅/❌ | [%] |
| [Metric 2] | [Category] | [0.XX] | [0.XX] | ✅/❌ | [%] |
| [Metric 3] | [Category] | [0.XX] | [0.XX] | ✅/❌ | [%] |

## Weighted Overall Score

**Formula**: (Score1 × Weight1) + (Score2 × Weight2) + ...
**Weighted Score**: [0.XX]
**Status**: ✅ PASS / ❌ FAIL

## Failing Test Cases

| Test Case ID | Metric | Score | Issue |
|-------------|--------|-------|-------|
| [ID] | [Metric] | [Score] | [Description] |

## Root Cause Analysis

**Primary issue**: [What is causing the failures?]
**Contributing factors**: [What else is affecting quality?]

## Recommended Actions

1. [Specific action to improve the lowest-scoring metric]
2. [Specific action to fix the failing test cases]
3. [Specific action to prevent future regressions]

## Comparison to Previous Evaluation

| Metric | Previous | Current | Change | Trend |
|--------|----------|---------|--------|-------|
| [Metric 1] | [0.XX] | [0.XX] | [+/-0.XX] | ↑/↓/→ |

## Next Evaluation Date

[Date] — After implementing recommended actions
```

---

## Key Takeaways from Module 3

1. **Six metric categories**: Faithfulness, Relevance, Completeness, Quality, Safety, and Task-Specific. Every metric fits into one of these.

2. **SMART-E framework**: Use it to select the right metrics for any automation — Specific, Measurable, Actionable, Relevant, Threshold-defined, Efficient.

3. **Metric selection by automation type**: Communication automations need tone and completeness metrics; documentation automations need faithfulness and structure; content automations need brand alignment; analysis automations need accuracy and objectivity.

4. **Custom metrics with GEval**: For business-specific quality dimensions, GEval lets you define exactly what "good" means in plain language.

5. **Track over time**: Individual scores are less valuable than trends. Build a tracking system from day one.

6. **Statistical significance**: Changes under 0.05 are likely noise. Run 3 passes for important decisions. Use at least 25 test cases for reliable results.

---

## Homework for Module 3

**Task 1**: For your highest-risk automation, select 3-5 metrics using the SMART-E framework. Document your choices and thresholds.

**Task 2**: Create at least one custom GEval metric for a quality dimension specific to your automation.

**Task 3**: Run your evaluation and record the results using the Metric Tracker class.

**Task 4**: Create a scorecard for your automation using the template above.

**Task 5**: Identify the single metric with the lowest score. Propose one specific change to your prompt that should improve that metric.

---

*Next module: FutureAGI Platform — Complete Setup and Walkthrough*