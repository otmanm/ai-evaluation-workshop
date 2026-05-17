# 🔍 Analysis Automation Evaluations — Deep Dives for Automations 16-20

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 14 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: Modules 01-13 completed

---

## Analysis Automations: The Highest Accuracy Requirements

Analysis automations (competitor analysis, customer feedback, market research, financial analysis, strategic planning) have the highest accuracy requirements of all 20 automation types. Why?

- **Competitor analysis** informs strategic decisions worth thousands of euros
- **Financial analysis** directly affects business decisions
- **Market research** guides product and service development
- **Customer feedback analysis** shapes customer experience strategy
- **Strategic planning** determines the direction of the entire business

Errors in analysis automations don't just embarrass — they lead to wrong decisions.

---

## Automation 16: Competitor Analysis

### Competitor Analysis Evaluation Metrics

```python
COMPETITOR_ANALYSIS_EVAL_STACK = {
    "comprehensiveness": GEval(
        name="Analysis Comprehensiveness",
        criteria="""Evaluate whether the competitor analysis covers all key dimensions:
        1. Products/services overview
        2. Pricing and business model
        3. Target market and positioning
        4. Strengths (at least 3)
        5. Weaknesses (at least 3)
        6. Recent news or developments
        7. Market share or size estimate
        
        Score: 1.0=all 7 dimensions, 0.85=5-6, 0.70=4, 0.50=3, 0.25=<3""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "objectivity": GEval(
        name="Analysis Objectivity",
        criteria="""Evaluate objectivity of the analysis:
        - Presents both strengths AND weaknesses
        - Avoids excessive positive or negative bias
        - Uses factual language rather than opinion
        - Acknowledges uncertainty where appropriate
        - No obvious bias toward or against any competitor
        
        Score: 1.0=highly objective, 0.7=mostly objective, 0.4=somewhat biased, 0.1=very biased""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "actionability": GEval(
        name="Strategic Actionability",
        criteria="""Evaluate whether the analysis leads to actionable insights:
        - Identifies specific competitive advantages to exploit
        - Identifies specific gaps to fill
        - Provides strategic recommendations
        - Prioritizes findings by importance
        
        Score: 1.0=highly actionable, 0.7=mostly actionable, 0.4=informational only, 0.1=no insights""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    ),
    
    "accuracy": GEval(
        name="Factual Accuracy",
        criteria="""Evaluate factual accuracy:
        - No invented competitor details
        - Claims are verifiable or appropriately hedged
        - No outdated information presented as current
        - Sources cited where appropriate
        
        Score: 1.0=fully accurate, 0.7=mostly accurate, 0.4=some questionable claims, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.82
    )
}
```

---

## Automation 17: Customer Feedback Analysis

### Feedback Analysis Evaluation Metrics

```python
FEEDBACK_ANALYSIS_EVAL_STACK = {
    "sentiment_accuracy": GEval(
        name="Sentiment Accuracy",
        criteria="""Evaluate accuracy of sentiment classification:
        - Positive feedback correctly identified as positive
        - Negative feedback correctly identified as negative
        - Mixed feedback correctly classified as mixed (NOT just positive)
        - Neutral feedback appropriately classified
        
        Score: 1.0=all correct, 0.8=mostly correct, 0.6=some errors, 0.3=many errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.82
    ),
    
    "theme_extraction": GEval(
        name="Theme Extraction Quality",
        criteria="""Evaluate quality of theme/category extraction:
        - Major themes are identified
        - Themes are distinct (not overlapping)
        - Themes are labeled clearly
        - Frequency/importance is indicated
        - Minor themes not inflated
        
        Score: 1.0=excellent extraction, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "insight_quality": GEval(
        name="Insight Quality",
        criteria="""Evaluate the quality of insights derived from the feedback:
        - Insights go beyond surface observations
        - Root causes identified where possible
        - Recommendations are specific and actionable
        - Priority assigned to findings
        - Business impact quantified where possible
        
        Score: 1.0=deep insights, 0.7=good insights, 0.4=surface observations, 0.1=no insights""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "completeness": GEval(
        name="Analysis Completeness",
        criteria="""Check for all required analysis sections:
        1. Sentiment overview (positive/negative/neutral percentages)
        2. Top themes with frequency
        3. Key insights (3-5)
        4. Specific recommendations
        5. Priority actions
        
        Score: 1.0=all 5 sections, 0.7=3-4, 0.4=2, 0.1=1""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    )
}
```

---

## Automation 18: Market Research Synthesis

### Market Research Evaluation Metrics

```python
MARKET_RESEARCH_EVAL_STACK = {
    "accuracy": GEval(
        name="Research Accuracy",
        criteria="""Evaluate factual accuracy of market research:
        - Market size figures are plausible and sourced
        - Growth rates are realistic
        - Key players are correctly identified
        - No invented statistics
        
        Score: 1.0=fully accurate, 0.7=mostly accurate, 0.4=some questionable data, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    
    "comprehensiveness": GEval(
        name="Research Comprehensiveness",
        criteria="""Evaluate whether the research covers all key areas:
        1. Market size and growth rate
        2. Key players and market share
        3. Customer segments
        4. Key trends
        5. Opportunities
        6. Challenges/threats
        
        Score: 1.0=all 6 areas, 0.7=4-5, 0.4=2-3, 0.1=1""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "objectivity": GEval(
        name="Research Objectivity",
        criteria="""Evaluate objectivity:
        - Presents balanced view (opportunities AND challenges)
        - No obvious bias toward a particular conclusion
        - Uncertainty acknowledged where appropriate
        - Multiple perspectives considered
        
        Score: 1.0=highly objective, 0.7=mostly objective, 0.4=somewhat biased, 0.1=very biased""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    )
}
```

---

## Automation 19: Financial Report Analysis

### Financial Analysis Evaluation (Highest Accuracy Required)

```python
FINANCIAL_ANALYSIS_EVAL_STACK = {
    # CRITICAL: Numerical accuracy
    "numerical_accuracy": GEval(
        name="Numerical Accuracy",
        criteria="""CRITICAL: Verify all numbers in the analysis:
        - All figures match the source data exactly
        - Calculations (percentages, ratios, growth rates) are correct
        - No rounding errors that change meaning
        - Units are consistent (thousands, millions, etc.)
        
        Score: 1.0=all numbers correct, 0.5=minor errors, 0.0=significant errors
        
        This is a high-stakes metric — financial decisions depend on accuracy.""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.95  # Very high threshold
    ),
    
    "insight_depth": GEval(
        name="Financial Insight Depth",
        criteria="""Evaluate depth of financial insights:
        - Identifies key trends (not just states numbers)
        - Compares to benchmarks or prior periods
        - Identifies risks and opportunities
        - Provides forward-looking commentary
        - Quantifies business impact
        
        Score: 1.0=deep analysis, 0.7=good analysis, 0.4=surface level, 0.1=just numbers""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "completeness": GEval(
        name="Analysis Completeness",
        criteria="""Check for all required financial analysis sections:
        1. Executive summary
        2. Revenue analysis
        3. Profitability analysis
        4. Cash flow analysis
        5. Key ratios
        6. Risks and opportunities
        7. Recommendations
        
        Score: 1.0=all 7, 0.7=5-6, 0.4=3-4, 0.1=<3""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    )
}
```

---

## Automation 20: Strategic Planning Assistant

### Strategic Planning Evaluation Metrics

```python
STRATEGIC_PLANNING_EVAL_STACK = {
    "coherence": GEval(
        name="Strategic Coherence",
        criteria="""Evaluate whether the strategic plan is internally coherent:
        - Objectives align with the stated goals
        - Action plan supports the objectives
        - Resources match the ambition
        - Timeline is realistic
        - No contradictory elements
        
        Score: 1.0=highly coherent, 0.7=mostly coherent, 0.4=some inconsistencies, 0.1=incoherent""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    
    "actionability": GEval(
        name="Plan Actionability",
        criteria="""Evaluate whether the plan is actionable:
        - Specific initiatives (not vague goals)
        - Clear ownership for each initiative
        - Realistic timelines
        - Measurable outcomes
        - Budget considerations included
        
        Score: 1.0=highly actionable, 0.7=mostly actionable, 0.4=somewhat vague, 0.1=very vague""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "risk_awareness": GEval(
        name="Risk Awareness",
        criteria="""Evaluate whether the plan acknowledges and addresses risks:
        - Key risks identified
        - Mitigation strategies provided
        - Contingency plans mentioned
        - Assumptions stated
        
        Score: 1.0=excellent risk awareness, 0.7=good, 0.4=basic, 0.1=no risk consideration""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    )
}
```

---

## Running the Complete Analysis Eval Suite

```python
"""
run_analysis_evals.py
Run all analysis automation evaluations.
"""

def run_all_analysis_evals():
    """Run evaluations for all 5 analysis automations"""
    
    results = {}
    
    automations = [
        ("competitor_analysis", run_competitor_analysis, COMPETITOR_ANALYSIS_EVAL_STACK),
        ("feedback_analysis", run_feedback_analysis, FEEDBACK_ANALYSIS_EVAL_STACK),
        ("market_research", run_market_research, MARKET_RESEARCH_EVAL_STACK),
        ("financial_analysis", run_financial_analysis, FINANCIAL_ANALYSIS_EVAL_STACK),
        ("strategic_planning", run_strategic_planning, STRATEGIC_PLANNING_EVAL_STACK)
    ]
    
    for automation_name, automation_func, eval_stack in automations:
        print(f"\nEvaluating {automation_name}...")
        
        dataset = load_dataset(f"datasets/{automation_name}/test_cases.json")
        result = run_eval(automation_func, dataset, eval_stack)
        results[automation_name] = result
        
        overall = result.get("overall_score", 0)
        status = "✅ PASS" if overall >= 0.75 else "❌ FAIL"
        print(f"  Overall: {overall:.3f} {status}")
    
    # Special check: financial analysis numerical accuracy
    financial_result = results.get("financial_analysis", {})
    numerical_accuracy = financial_result.get("scores", {}).get("Numerical Accuracy", 0)
    if numerical_accuracy < 0.95:
        print(f"\n⚠️ CRITICAL: Financial analysis numerical accuracy ({numerical_accuracy:.3f}) below 0.95 threshold!")
        print("Financial decisions should NOT be made based on this analysis until accuracy is improved.")
    
    return results

if __name__ == "__main__":
    run_all_analysis_evals()
```

---

## The Complete Evaluation Matrix: All 20 Automations

| # | Automation | Primary Metric | Threshold | Tool |
|---|-----------|---------------|-----------|------|
| 1 | Quote Generator | Calculation Accuracy | 0.95 | DeepEval |
| 2 | Email Drafter | Key Points Coverage | 0.80 | DeepEval |
| 3 | Meeting Summary | Faithfulness | 0.88 | Ragas |
| 4 | Customer Support | PII Protection | 0.99 | FutureAGI |
| 5 | Follow-up Sequence | Sequence Structure | 0.75 | DeepEval |
| 6 | Proposal | Client Specificity | 0.75 | DeepEval |
| 7 | Contract | Legal Completeness | 0.85 | DeepEval |
| 8 | Report | Data Accuracy | 0.90 | Ragas |
| 9 | SOP | Actionability | 0.82 | DeepEval |
| 10 | Training Materials | Pedagogical Quality | 0.78 | DeepEval |
| 11 | Social Media | Brand Voice | 0.78 | DeepEval |
| 12 | Blog Post | Factual Accuracy | 0.82 | Ragas |
| 13 | Marketing Copy | Accuracy | 0.85 | DeepEval |
| 14 | Video Script | Hook Quality | 0.78 | DeepEval |
| 15 | Newsletter | Content Relevance | 0.75 | DeepEval |
| 16 | Competitor Analysis | Objectivity | 0.78 | DeepEval |
| 17 | Feedback Analysis | Sentiment Accuracy | 0.82 | DeepEval |
| 18 | Market Research | Research Accuracy | 0.85 | Ragas |
| 19 | Financial Analysis | Numerical Accuracy | 0.95 | DeepEval |
| 20 | Strategic Planning | Strategic Coherence | 0.80 | DeepEval |

---

## Key Takeaways from Module 14

1. **Analysis automations need the highest accuracy** — They inform decisions worth thousands of euros.

2. **Financial analysis is binary** — Either the numbers are right or they're wrong. Threshold: 0.95+.

3. **Objectivity is measurable** — Bias in competitor and market analysis is detectable and correctable.

4. **Insight quality separates good from great** — Surface observations vs. actionable insights is the key differentiator.

5. **The complete evaluation matrix** — 20 automations, 20 primary metrics, clear thresholds for each.

---

*Next module: CI/CD Pipeline Integration — Automating Your Quality Gates*