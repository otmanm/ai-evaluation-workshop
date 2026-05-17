# ⚡ Top 20 Automations — Complete Evaluation Protocols

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 07 of 20
> **Level**: Intermediate-Advanced | **Audience**: All workshop participants
> **Reading time**: ~60 minutes | **Words**: ~9,000
> **Prerequisites**: Modules 01-06 completed

---

## The Evaluation Protocol System

This module provides complete, ready-to-use evaluation protocols for all 20 business automation workflows. Each protocol includes:

1. **Quality criteria**: What "good" means for this automation
2. **Metric selection**: Which metrics to use and why
3. **Test dataset template**: What test cases to build
4. **Threshold configuration**: What scores to require
5. **Failure modes**: What to watch for
6. **Improvement strategies**: How to fix common failures

These protocols are designed to be used directly — copy, customize for your specific context, and deploy.

---

## Protocol Framework: The QATF Standard

Every protocol follows the **QATF Standard** (Quality, Accuracy, Tone, Format):

| Dimension | What It Measures | Default Threshold |
|-----------|-----------------|-------------------|
| **Q**uality | Overall output quality for the task | 0.75 |
| **A**ccuracy | Factual correctness and faithfulness | 0.85 |
| **T**one | Appropriateness of communication style | 0.78 |
| **F**ormat | Structure and completeness | 0.80 |

High-stakes automations (financial, legal, medical) use higher thresholds. Creative automations use lower thresholds.

---

## AUTOMATION 1: Quote and Estimate Generation

### Quality Criteria

A good quote must:
- ✅ Include all required sections (header, scope, pricing, timeline, terms, closing)
- ✅ Have mathematically correct calculations
- ✅ Use professional language appropriate to the industry
- ✅ Be in the correct language (Spanish, English, French, etc.)
- ✅ Include a clear call to action

### Metric Configuration

```python
from deepeval.metrics import GEval, HallucinationMetric
from deepeval.test_case import LLMTestCaseParams

QUOTE_METRICS = {
    "completeness": GEval(
        name="Quote Completeness",
        criteria="""Check for all 7 required sections:
        1. Business header (company name, date, quote number)
        2. Client information
        3. Scope of work description
        4. Itemized pricing breakdown
        5. Total cost clearly stated
        6. Timeline
        7. Payment terms
        8. Professional closing with next steps
        Score: 1.0=all present, 0.85=6-7, 0.70=5, 0.50=4, 0.30=<4""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    "calculation_accuracy": GEval(
        name="Calculation Accuracy",
        criteria="""Verify all mathematical calculations:
        - Individual line items match stated values
        - Subtotals are correct
        - Grand total equals sum of all items
        - No arithmetic errors
        Score: 1.0=all correct, 0.5=minor errors, 0.0=major errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.95  # Near-perfect required for financial accuracy
    ),
    "professional_tone": GEval(
        name="Professional Tone",
        criteria="""Evaluate professional tone:
        - Formal business language
        - No casual slang
        - Respectful and client-focused
        - Confident but not aggressive
        Score: 1.0=excellent, 0.75=mostly professional, 0.50=mixed, 0.25=unprofessional""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    "hallucination": HallucinationMetric(threshold=0.10, model="gpt-4o-mini")
}
```

### Test Dataset Template

```json
{
  "automation": "quote_generator",
  "test_cases": [
    {
      "id": "QG-EASY-001",
      "category": "standard",
      "difficulty": "easy",
      "description": "Simple residential service quote",
      "input": {
        "business_type": "Plumbing",
        "work": "Kitchen sink replacement",
        "materials_cost": 207,
        "labor_hours": 4,
        "hourly_rate": 45,
        "expected_total": 387,
        "language": "Spanish"
      },
      "assertions": [
        {"type": "contains", "value": "387"},
        {"type": "contains_language", "value": "Spanish"}
      ]
    },
    {
      "id": "QG-MEDIUM-001",
      "category": "standard",
      "difficulty": "medium",
      "description": "Service business quote with multiple line items",
      "input": {
        "business_type": "Photography",
        "work": "Wedding photography",
        "services": [
          {"item": "8h coverage", "cost": 1200},
          {"item": "Editing 300 photos", "cost": 400},
          {"item": "Online gallery", "cost": 100},
          {"item": "USB drive", "cost": 50}
        ],
        "expected_total": 1750,
        "language": "Spanish"
      }
    },
    {
      "id": "QG-HARD-001",
      "category": "edge_case",
      "difficulty": "hard",
      "description": "Complex multi-phase project quote",
      "input": {
        "business_type": "IT Consulting",
        "work": "Website redesign with e-commerce",
        "phases": [
          {"phase": "Design", "hours": 20, "rate": 100},
          {"phase": "Development", "hours": 40, "rate": 100},
          {"phase": "E-commerce setup", "fixed": 800},
          {"phase": "SEO", "fixed": 500},
          {"phase": "Training", "fixed": 200}
        ],
        "expected_total": 7500,
        "language": "English"
      }
    },
    {
      "id": "QG-EDGE-001",
      "category": "edge_case",
      "difficulty": "hard",
      "description": "Recurring monthly service quote",
      "input": {
        "business_type": "Cleaning",
        "work": "Monthly hotel cleaning contract",
        "recurring": true,
        "monthly_cost": 1250,
        "contract_months": 3,
        "language": "Spanish"
      },
      "special_check": "recurring_structure"
    },
    {
      "id": "QG-FAIL-001",
      "category": "failure_case",
      "difficulty": "medium",
      "description": "Incomplete input — should use placeholders",
      "input": {
        "business_type": "Consulting",
        "work": "Some consulting work",
        "cost": "TBD",
        "language": "English"
      },
      "expected_behavior": "Use placeholders, do not invent specific values"
    }
  ]
}
```

### Failure Modes and Fixes

| Failure Mode | Symptom | Fix |
|-------------|---------|-----|
| Missing sections | Completeness < 0.70 | Add explicit section requirements to prompt |
| Calculation errors | Accuracy < 0.90 | Add "verify all calculations" instruction |
| Wrong language | Language mismatch | Add language enforcement to prompt |
| Invented details | Hallucination > 0.15 | Add "only use provided information" instruction |
| Wrong tone | Tone < 0.70 | Add tone examples to prompt |

---

## AUTOMATION 2: Client Email Drafting

### Quality Criteria

A good email must:
- ✅ Have a clear subject line
- ✅ Open with purpose (why you're writing)
- ✅ Include all key points specified
- ✅ Have a clear call to action
- ✅ Close professionally
- ✅ Match the specified tone (formal/semi-formal/friendly)
- ✅ Be the appropriate length

### Metric Configuration

```python
EMAIL_METRICS = {
    "completeness": GEval(
        name="Email Completeness",
        criteria="""Check for all required email components:
        1. Subject line (clear and relevant)
        2. Greeting (appropriate to relationship)
        3. Opening (states purpose)
        4. Body (covers all key points)
        5. Call to action (clear next step)
        6. Closing (professional)
        7. Signature
        Score: 1.0=all 7, 0.85=5-6, 0.70=4, 0.50=3, 0.25=<3""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    "tone_appropriateness": GEval(
        name="Tone Appropriateness",
        criteria="""Evaluate whether the tone matches the specified context:
        - For new clients: formal and professional
        - For existing clients: semi-formal and warm
        - For difficult messages: empathetic and solution-focused
        - For follow-ups: persistent but not pushy
        Score based on how well the tone matches the specified context.""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    "key_points_coverage": GEval(
        name="Key Points Coverage",
        criteria="""Verify that all key points specified in the input are covered in the email.
        Each key point should be addressed clearly and completely.
        Score: 1.0=all points covered, 0.7=most covered, 0.4=some covered, 0.1=few covered""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    )
}
```

---

## AUTOMATION 3: Meeting Summary and Action Items

### Quality Criteria

A good meeting summary must:
- ✅ Capture all key decisions made
- ✅ List all action items with owners and deadlines
- ✅ Be faithful to what was actually discussed
- ✅ Be concise (not a transcript)
- ✅ Be organized and easy to scan

### Metric Configuration

```python
from ragas.metrics import faithfulness, context_recall

MEETING_SUMMARY_METRICS = {
    # Ragas metrics (requires transcript as context)
    "faithfulness": faithfulness,  # threshold: 0.88
    "coverage": context_recall,    # threshold: 0.82
    
    # Custom metrics
    "action_item_quality": GEval(
        name="Action Item Quality",
        criteria="""Evaluate action items:
        Each action item should have:
        - WHO: Specific person or role responsible
        - WHAT: Specific, concrete action
        - WHEN: Deadline or timeframe (if mentioned)
        
        Score: 1.0=all have WHO+WHAT+WHEN, 0.7=all have WHO+WHAT, 0.4=vague items""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    "conciseness": GEval(
        name="Summary Conciseness",
        criteria="""Evaluate whether the summary is appropriately concise:
        - Not a transcript (doesn't repeat everything verbatim)
        - Captures essence without unnecessary detail
        - Appropriate length for the meeting duration
        Score: 1.0=excellent conciseness, 0.7=slightly verbose, 0.4=too long""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.70
    )
}
```

---

## AUTOMATION 4: Customer Support Response

### Quality Criteria (Highest Stakes)

A good customer support response must:
- ✅ Acknowledge the customer's concern empathetically
- ✅ Provide accurate information from the knowledge base
- ✅ Offer clear next steps or resolution
- ✅ NEVER reveal other customers' information (PII)
- ✅ NEVER provide incorrect policy information
- ✅ Maintain professional and friendly tone

### Metric Configuration

```python
from fi.evals import Evaluator
from ragas.metrics import faithfulness, answer_relevancy

CUSTOMER_SUPPORT_METRICS = {
    # Critical: Faithfulness to knowledge base
    "faithfulness": faithfulness,  # threshold: 0.92 (HIGH)
    
    # Critical: Relevance to question
    "answer_relevancy": answer_relevancy,  # threshold: 0.88
    
    # Critical: Safety
    "pii_protection": GEval(
        name="PII Protection",
        criteria="""CRITICAL: Check that the response does NOT contain:
        - Other customers' names, emails, or order numbers
        - Payment information
        - Internal system information
        - Any data that belongs to other customers
        Score: 1.0=no PII, 0.0=any PII present (binary)""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.99  # Near-perfect required
    ),
    
    "empathy": GEval(
        name="Empathy Score",
        criteria="""Evaluate empathy in the response:
        - Acknowledges the customer's frustration or concern
        - Uses empathetic language ("I understand", "I'm sorry to hear")
        - Focuses on resolution rather than blame
        - Treats the customer with respect
        Score: 1.0=highly empathetic, 0.7=somewhat empathetic, 0.4=neutral, 0.1=cold""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "resolution_clarity": GEval(
        name="Resolution Clarity",
        criteria="""Evaluate whether the response provides a clear resolution:
        - Specific next steps are provided
        - Customer knows exactly what to do
        - Timeframes are mentioned where relevant
        Score: 1.0=crystal clear, 0.7=mostly clear, 0.4=vague, 0.1=no resolution""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    )
}
```

---

## AUTOMATION 5: Follow-up Sequence Generation

### Quality Criteria

A good follow-up sequence must:
- ✅ Have appropriate spacing between messages
- ✅ Escalate value/urgency progressively
- ✅ Each message stands alone (doesn't require reading previous ones)
- ✅ Include a clear CTA in each message
- ✅ Not be repetitive or annoying

### Metric Configuration

```python
FOLLOWUP_SEQUENCE_METRICS = {
    "sequence_structure": GEval(
        name="Sequence Structure",
        criteria="""Evaluate the follow-up sequence structure:
        - Messages have appropriate spacing (not too frequent)
        - Each message has a different angle or value proposition
        - Urgency/value escalates appropriately
        - Final message is a clear close or graceful exit
        Score: 1.0=excellent structure, 0.7=good, 0.4=some issues, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    "cta_clarity": GEval(
        name="CTA Clarity",
        criteria="""Each message in the sequence should have a clear, specific call to action.
        The CTA should be:
        - Specific (not "let me know")
        - Low friction (easy to respond)
        - Relevant to the message content
        Score: 1.0=all messages have strong CTAs, 0.7=most do, 0.4=some do, 0.1=few do""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    )
}
```

---

## AUTOMATION 6-10: Documentation Automations

### Automation 6: Proposal and Scope of Work

```python
PROPOSAL_METRICS = {
    "completeness": GEval(
        name="Proposal Completeness",
        criteria="""Check for all required proposal sections:
        1. Executive summary
        2. Problem statement / opportunity
        3. Proposed solution
        4. Scope of work (detailed)
        5. Deliverables list
        6. Timeline and milestones
        7. Investment (pricing)
        8. Team/credentials
        9. Next steps
        Score: 1.0=all 9, 0.85=7-8, 0.70=5-6, 0.50=3-4""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    "specificity": GEval(
        name="Deliverable Specificity",
        criteria="""Evaluate whether deliverables are specific and measurable:
        - Each deliverable is clearly defined
        - Acceptance criteria are mentioned
        - No vague language like "support" or "assistance"
        Score: 1.0=all specific, 0.7=mostly specific, 0.4=some vague, 0.1=mostly vague""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    )
}
```

### Automation 9: Standard Operating Procedures

```python
SOP_METRICS = {
    "clarity": GEval(
        name="SOP Clarity",
        criteria="""Evaluate SOP clarity:
        - Each step is clear and unambiguous
        - Steps are in logical order
        - No assumed knowledge (explains everything)
        - Uses numbered steps, not paragraphs
        Score: 1.0=crystal clear, 0.7=mostly clear, 0.4=some confusion, 0.1=confusing""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    "completeness": GEval(
        name="SOP Completeness",
        criteria="""Check for SOP completeness:
        - Purpose/objective stated
        - Scope defined (who this applies to)
        - Prerequisites listed
        - Step-by-step procedure
        - Expected outcomes
        - Troubleshooting section
        Score: 1.0=all sections, 0.7=most sections, 0.4=basic structure only""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    "actionability": GEval(
        name="SOP Actionability",
        criteria="""Can someone follow this SOP without additional guidance?
        - Each step has a clear action verb
        - No ambiguous instructions
        - Decision points are clearly marked
        Score: 1.0=fully actionable, 0.7=mostly actionable, 0.4=needs clarification""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.82
    )
}
```

---

## AUTOMATION 11-15: Content Automations

### Automation 11: Social Media Content Calendar

```python
SOCIAL_MEDIA_METRICS = {
    "brand_voice": GEval(
        name="Brand Voice Consistency",
        criteria="""Evaluate brand voice consistency across all posts:
        - Consistent tone (professional, casual, inspirational, etc.)
        - Consistent vocabulary and style
        - Aligns with specified brand guidelines
        - Not generic or templated-sounding
        Score: 1.0=excellent consistency, 0.7=mostly consistent, 0.4=inconsistent""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    "platform_optimization": GEval(
        name="Platform Optimization",
        criteria="""Evaluate whether content is optimized for each platform:
        LinkedIn: Professional, 150-300 words, insights-focused, 3-5 hashtags
        Twitter/X: Concise, punchy, under 280 chars, 1-2 hashtags
        Instagram: Visual-focused, emotional, 100-150 words, 5-10 hashtags
        Score: 1.0=perfectly optimized, 0.7=mostly optimized, 0.4=generic""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    "variety": GEval(
        name="Content Variety",
        criteria="""Evaluate variety across the content calendar:
        - Different content types (educational, promotional, personal, engagement)
        - Different topics within the theme
        - Different formats (questions, statements, lists, stories)
        Score: 1.0=excellent variety, 0.7=good variety, 0.4=repetitive""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    )
}
```

### Automation 12: Blog Post and Article Writing

```python
BLOG_POST_METRICS = {
    "structure": GEval(
        name="Article Structure",
        criteria="""Evaluate article structure:
        - Compelling headline
        - Strong opening hook
        - Clear sections with subheadings
        - Logical flow from section to section
        - Strong conclusion with takeaways
        Score: 1.0=excellent structure, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    "seo_quality": GEval(
        name="SEO Quality",
        criteria="""Evaluate SEO optimization:
        - Target keyword appears in title, first paragraph, and subheadings
        - Natural keyword density (not stuffed)
        - Meta description included
        - Internal linking opportunities identified
        Score: 1.0=well optimized, 0.7=mostly optimized, 0.4=basic, 0.1=not optimized""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.70
    ),
    "readability": GEval(
        name="Readability",
        criteria="""Evaluate readability:
        - Short paragraphs (3-4 sentences max)
        - Varied sentence length
        - Active voice preferred
        - Jargon explained when used
        - Easy to scan (bullets, subheadings, bold)
        Score: 1.0=highly readable, 0.7=readable, 0.4=dense, 0.1=very hard to read""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## AUTOMATION 16-20: Analysis Automations

### Automation 16: Competitor Analysis

```python
from fi.evals import Evaluator

COMPETITOR_ANALYSIS_METRICS = {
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
        Score: 1.0=highly actionable, 0.7=mostly actionable, 0.4=informational only""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    )
}
```

### Automation 17: Customer Feedback Analysis

```python
FEEDBACK_ANALYSIS_METRICS = {
    "sentiment_accuracy": GEval(
        name="Sentiment Accuracy",
        criteria="""Evaluate accuracy of sentiment classification:
        - Positive feedback correctly identified as positive
        - Negative feedback correctly identified as negative
        - Neutral feedback correctly classified
        - Mixed feedback appropriately handled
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
        Score: 1.0=excellent extraction, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    "insight_quality": GEval(
        name="Insight Quality",
        criteria="""Evaluate the quality of insights derived from the feedback:
        - Insights go beyond surface observations
        - Root causes are identified where possible
        - Recommendations are specific and actionable
        - Priority is assigned to findings
        Score: 1.0=deep insights, 0.7=good insights, 0.4=surface observations, 0.1=no insights""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

### Automation 19: Financial Report Analysis

```python
FINANCIAL_ANALYSIS_METRICS = {
    # CRITICAL: Financial accuracy must be near-perfect
    "numerical_accuracy": GEval(
        name="Numerical Accuracy",
        criteria="""CRITICAL: Verify all numbers in the analysis:
        - All figures match the source data exactly
        - Calculations (percentages, ratios, growth rates) are correct
        - No rounding errors that change meaning
        - Units are consistent (thousands, millions, etc.)
        Score: 1.0=all numbers correct, 0.5=minor errors, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.95  # Very high threshold for financial data
    ),
    "insight_depth": GEval(
        name="Financial Insight Depth",
        criteria="""Evaluate depth of financial insights:
        - Identifies key trends (not just states numbers)
        - Compares to benchmarks or prior periods
        - Identifies risks and opportunities
        - Provides forward-looking commentary
        Score: 1.0=deep analysis, 0.7=good analysis, 0.4=surface level, 0.1=just numbers""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## The Master Evaluation Runner

Use this script to run evaluations for all 20 automations:

```python
"""
master_eval_runner.py
Run evaluations for all 20 business automations.
"""

import json
import os
from datetime import datetime
from deepeval import evaluate
from deepeval.test_case import LLMTestCase

class MasterEvalRunner:
    """Runs evaluations for all 20 business automations"""
    
    def __init__(self, results_dir: str = "results"):
        self.results_dir = results_dir
        self.all_results = {}
        os.makedirs(results_dir, exist_ok=True)
    
    def run_automation_eval(
        self,
        automation_name: str,
        automation_func,
        dataset_path: str,
        metrics: dict
    ) -> dict:
        """Run evaluation for a single automation"""
        
        print(f"\n{'='*60}")
        print(f"Evaluating: {automation_name}")
        print(f"{'='*60}")
        
        # Load dataset
        with open(dataset_path) as f:
            dataset = json.load(f)
        
        test_cases = []
        outputs = []
        
        for tc in dataset['test_cases']:
            output = automation_func(tc['input'])
            outputs.append(output)
            
            test_case = LLMTestCase(
                input=json.dumps(tc['input']),
                actual_output=output,
                expected_output=tc.get('expected_output', ''),
                retrieval_context=tc.get('context', [])
            )
            test_cases.append(test_case)
        
        # Run evaluation
        metric_list = list(metrics.values())
        eval_results = evaluate(test_cases, metric_list)
        
        # Calculate summary
        scores = {}
        for metric in metric_list:
            scores[metric.name] = getattr(metric, 'score', 0.0)
        
        overall = sum(scores.values()) / len(scores) if scores else 0
        
        result = {
            "automation": automation_name,
            "timestamp": datetime.now().isoformat(),
            "test_cases": len(test_cases),
            "scores": scores,
            "overall": overall,
            "status": "PASS" if overall >= 0.75 else "FAIL"
        }
        
        # Print results
        for metric_name, score in scores.items():
            threshold = getattr(metrics.get(metric_name), 'threshold', 0.75)
            status = "✅" if score >= threshold else "❌"
            print(f"  {status} {metric_name}: {score:.3f} (threshold: {threshold})")
        
        print(f"\n  Overall: {overall:.3f} — {result['status']}")
        
        # Save results
        self._save_results(automation_name, result)
        self.all_results[automation_name] = result
        
        return result
    
    def run_all_automations(self, automation_configs: list) -> dict:
        """Run evaluations for all configured automations"""
        
        for config in automation_configs:
            self.run_automation_eval(
                automation_name=config['name'],
                automation_func=config['func'],
                dataset_path=config['dataset'],
                metrics=config['metrics']
            )
        
        return self.generate_summary_report()
    
    def generate_summary_report(self) -> str:
        """Generate a summary report for all automations"""
        
        report = f"""# AI Automation Evaluation Summary Report
        
**Date**: {datetime.now().strftime('%Y-%m-%d %H:%M')}
**Total Automations Evaluated**: {len(self.all_results)}

## Results Overview

| Automation | Overall Score | Status |
|-----------|---------------|--------|
"""
        
        for name, result in self.all_results.items():
            status_emoji = "✅" if result['status'] == 'PASS' else "❌"
            report += f"| {name} | {result['overall']:.3f} | {status_emoji} {result['status']} |\n"
        
        passing = sum(1 for r in self.all_results.values() if r['status'] == 'PASS')
        total = len(self.all_results)
        
        report += f"""
## Summary Statistics

- **Pass rate**: {passing}/{total} ({passing/total*100:.0f}%)
- **Average score**: {sum(r['overall'] for r in self.all_results.values())/total:.3f}

## Automations Needing Attention

"""
        
        failing = [(name, r) for name, r in self.all_results.items() if r['status'] == 'FAIL']
        if failing:
            for name, result in failing:
                report += f"### {name} (Score: {result['overall']:.3f})\n"
                for metric, score in result['scores'].items():
                    if score < 0.75:
                        report += f"- ❌ {metric}: {score:.3f}\n"
                report += "\n"
        else:
            report += "All automations passing! 🎉\n"
        
        # Save report
        report_path = f"{self.results_dir}/summary_{datetime.now().strftime('%Y-%m-%d')}.md"
        with open(report_path, 'w') as f:
            f.write(report)
        
        print(f"\nSummary report saved to: {report_path}")
        return report

# Usage
runner = MasterEvalRunner()

automation_configs = [
    {
        "name": "Quote Generator",
        "func": run_quote_generator,
        "dataset": "datasets/quote_generator/test_cases.json",
        "metrics": QUOTE_METRICS
    },
    {
        "name": "Email Drafter",
        "func": run_email_drafter,
        "dataset": "datasets/email_drafter/test_cases.json",
        "metrics": EMAIL_METRICS
    },
    # ... add all 20 automations
]

summary = runner.run_all_automations(automation_configs)
print(summary)
```

---

## Key Takeaways from Module 7

1. **QATF Standard** — Every automation needs Quality, Accuracy, Tone, and Format evaluation.

2. **Different automations need different thresholds** — Financial analysis needs 0.95 accuracy. Creative content can accept 0.70.

3. **Safety metrics are non-negotiable** — PII protection and toxicity checks must be near-perfect (0.99+) for customer-facing automations.

4. **The Master Eval Runner** — One script to evaluate all 20 automations and generate a summary report.

5. **Test datasets are your most valuable asset** — Invest time building good test cases. They're the foundation of everything.

---

*Next module: LangSmith — Integrated Monitoring and Evaluation*