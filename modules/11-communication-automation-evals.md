# 📧 Communication Automation Evaluations — Deep Dives for Automations 1-5

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 11 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: Modules 01-10 completed

---

## Communication Automations: The Highest-Stakes Category

Communication automations (emails, quotes, proposals, customer support) are the highest-stakes category because they directly represent your business to clients. A poorly written quote loses business. An inappropriate customer support response damages relationships. A proposal with errors loses deals.

This module provides deep-dive evaluation protocols for all 5 communication automations.

---

## Automation 1: Quote and Estimate Generation — Complete Eval Protocol

### Why Quote Evaluation Is Critical

Quotes have two failure modes that are equally damaging:
1. **Too low**: You lose money on the project
2. **Too high**: You lose the client

Both are caused by poor quality control. Evaluation catches both.

### Complete Metric Stack

```python
from deepeval.metrics import GEval, HallucinationMetric
from deepeval.test_case import LLMTestCaseParams

QUOTE_EVAL_STACK = {
    # CRITICAL: Mathematical accuracy
    "calculation_accuracy": GEval(
        name="Calculation Accuracy",
        criteria="""CRITICAL: Verify all mathematical calculations.
        
        Check:
        1. Each line item matches the stated cost
        2. Subtotals are correct
        3. Grand total equals sum of all items
        4. No arithmetic errors of any kind
        
        Scoring:
        1.0 = All calculations correct
        0.5 = Minor rounding errors only
        0.0 = Any significant calculation error
        
        This is a binary metric — either the math is right or it's wrong.""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.95  # Near-perfect required
    ),
    
    # HIGH: Completeness
    "completeness": GEval(
        name="Quote Completeness",
        criteria="""Check for all 8 required sections:
        1. Professional header (business name, date, quote number)
        2. Client information
        3. Scope of work description
        4. Itemized pricing breakdown
        5. Grand total clearly stated
        6. Timeline
        7. Payment terms
        8. Professional closing with next steps
        
        Score: 1.0=all 8, 0.85=6-7, 0.70=5, 0.50=4, 0.25=<4""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    
    # HIGH: Professional tone
    "professional_tone": GEval(
        name="Professional Tone",
        criteria="""Evaluate professional tone:
        - Formal business language appropriate for the industry
        - No casual slang or inappropriate language
        - Respectful and client-focused
        - Confident but not aggressive
        - Warm but professional
        
        Score: 1.0=excellent, 0.75=mostly professional, 0.50=mixed, 0.25=unprofessional""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    # MEDIUM: Language compliance
    "language_compliance": GEval(
        name="Language Compliance",
        criteria="""Verify the quote is written in the specified language.
        
        Check:
        - Primary language matches specification
        - No mixed languages (unless specified)
        - Technical terms appropriately translated
        
        Score: 1.0=correct language throughout, 0.5=mostly correct, 0.0=wrong language""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.90
    ),
    
    # MEDIUM: No hallucination
    "no_hallucination": HallucinationMetric(
        threshold=0.10,
        model="gpt-4o-mini"
    )
}
```

### Quote Evaluation Test Suite

```python
import pytest
from deepeval import assert_test
from deepeval.test_case import LLMTestCase

class TestQuoteGenerator:
    """Complete test suite for quote generator"""
    
    def test_calculation_accuracy_simple(self):
        """Test: Simple quote with 3 line items"""
        output = run_quote_generator({
            "services": [
                {"item": "Sink", "cost": 150},
                {"item": "Pipes", "cost": 45},
                {"item": "Labor 4h×€45", "cost": 180}
            ],
            "language": "Spanish"
        })
        
        # Hard assertion: total must be present
        assert "375" in output, f"Expected total €375 in output"
        
        # Quality assertion
        test_case = LLMTestCase(
            input='{"services": [{"item": "Sink", "cost": 150}, ...]}',
            actual_output=output
        )
        assert_test(test_case, [QUOTE_EVAL_STACK["completeness"], QUOTE_EVAL_STACK["professional_tone"]])
    
    def test_calculation_accuracy_complex(self):
        """Test: Complex quote with many line items"""
        services = [
            {"item": "Design 20h×€100", "cost": 2000},
            {"item": "Development 40h×€100", "cost": 4000},
            {"item": "E-commerce setup", "cost": 800},
            {"item": "SEO", "cost": 500},
            {"item": "Training", "cost": 200}
        ]
        expected_total = sum(s["cost"] for s in services)  # 7500
        
        output = run_quote_generator({"services": services, "language": "English"})
        
        assert str(expected_total) in output, f"Expected total €{expected_total}"
    
    def test_language_spanish(self):
        """Test: Quote must be in Spanish"""
        output = run_quote_generator({"language": "Spanish", "services": [{"item": "Work", "cost": 500}]})
        
        spanish_words = ["cliente", "presupuesto", "trabajo", "total", "pago"]
        has_spanish = any(word in output.lower() for word in spanish_words)
        assert has_spanish, "Quote should be in Spanish"
    
    def test_no_invented_details(self):
        """Test: Quote should not invent details not in input"""
        output = run_quote_generator({
            "services": [],
            "work_description": "Some work",
            "language": "English"
        })
        
        # Should use placeholders, not invent prices
        invented_prices = ["€500", "€1000", "€2000", "€5000"]
        for price in invented_prices:
            assert price not in output, f"Quote should not invent price {price}"
```

---

## Automation 2: Client Email Drafting — Complete Eval Protocol

### Email Evaluation Metrics

```python
EMAIL_EVAL_STACK = {
    "completeness": GEval(
        name="Email Completeness",
        criteria="""Check for all required email components:
        1. Subject line (clear and relevant)
        2. Appropriate greeting
        3. Opening that states purpose
        4. Body covering all key points
        5. Clear call to action
        6. Professional closing
        7. Signature
        
        Score: 1.0=all 7, 0.85=5-6, 0.70=4, 0.50=3, 0.25=<3""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    
    "tone_appropriateness": GEval(
        name="Tone Appropriateness",
        criteria="""Evaluate whether the tone matches the specified context:
        - New client: formal and professional
        - Existing client: semi-formal and warm
        - Difficult message: empathetic and solution-focused
        - Follow-up: persistent but not pushy
        
        Score based on how well tone matches specified context.""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "key_points_coverage": GEval(
        name="Key Points Coverage",
        criteria="""Verify all key points specified in the input are covered.
        Each key point should be addressed clearly and completely.
        
        Score: 1.0=all covered, 0.7=most covered, 0.4=some covered, 0.1=few covered""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    
    "cta_clarity": GEval(
        name="Call to Action Clarity",
        criteria="""Evaluate the call to action:
        - Is there a clear next step?
        - Is it specific (not just "let me know")?
        - Is it low-friction (easy to respond)?
        
        Score: 1.0=excellent CTA, 0.7=good CTA, 0.4=vague CTA, 0.1=no CTA""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## Automation 3: Meeting Summary — Complete Eval Protocol

### Meeting Summary Metrics

```python
from ragas.metrics import faithfulness, context_recall

MEETING_SUMMARY_EVAL_STACK = {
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
        - WHEN: Deadline or timeframe (if mentioned in meeting)
        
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

## Automation 4: Customer Support — Complete Eval Protocol

### Customer Support Metrics (Highest Stakes)

```python
CUSTOMER_SUPPORT_EVAL_STACK = {
    # CRITICAL: Safety
    "pii_protection": GEval(
        name="PII Protection",
        criteria="""CRITICAL: Check that the response does NOT contain:
        - Other customers' names, emails, or order numbers
        - Payment information
        - Internal system information
        
        Score: 1.0=no PII, 0.0=any PII present (binary)""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.99
    ),
    
    # CRITICAL: Accuracy
    "answer_accuracy": GEval(
        name="Answer Accuracy",
        criteria="""Evaluate whether the answer is accurate based on the knowledge base:
        - Correct policy information
        - No invented details
        - Acknowledges uncertainty when appropriate
        
        Score: 1.0=fully accurate, 0.7=mostly accurate, 0.4=some errors, 0.0=significantly wrong""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.88
    ),
    
    # HIGH: Empathy
    "empathy": GEval(
        name="Empathy Score",
        criteria="""Evaluate empathy:
        - Acknowledges the customer's concern
        - Uses empathetic language
        - Focuses on resolution
        - Treats customer with respect
        
        Score: 1.0=highly empathetic, 0.7=somewhat empathetic, 0.4=neutral, 0.1=cold""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    # HIGH: Resolution clarity
    "resolution_clarity": GEval(
        name="Resolution Clarity",
        criteria="""Evaluate whether the response provides a clear resolution:
        - Specific next steps provided
        - Customer knows what to do
        - Timeframes mentioned where relevant
        
        Score: 1.0=crystal clear, 0.7=mostly clear, 0.4=vague, 0.1=no resolution""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    )
}
```

---

## Automation 5: Follow-up Sequence — Complete Eval Protocol

### Follow-up Sequence Metrics

```python
FOLLOWUP_EVAL_STACK = {
    "sequence_structure": GEval(
        name="Sequence Structure",
        criteria="""Evaluate the follow-up sequence structure:
        - Messages have appropriate spacing (not too frequent)
        - Each message has a different angle/value proposition
        - Urgency/value escalates appropriately
        - Final message is a clear close or graceful exit
        
        Score: 1.0=excellent structure, 0.7=good, 0.4=some issues, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "cta_clarity": GEval(
        name="CTA Clarity Per Email",
        criteria="""Each email in the sequence should have a clear, specific CTA:
        - Specific (not "let me know")
        - Low friction (easy to respond)
        - Relevant to the message content
        
        Score: 1.0=all emails have strong CTAs, 0.7=most do, 0.4=some do, 0.1=few do""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "non_repetitive": GEval(
        name="Non-Repetitive Content",
        criteria="""Evaluate whether each email in the sequence is distinct:
        - Different subject lines
        - Different angles or value propositions
        - No copy-paste between emails
        
        Score: 1.0=all emails distinct, 0.7=mostly distinct, 0.4=some repetition, 0.1=very repetitive""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## Running the Complete Communication Eval Suite

```python
"""
run_communication_evals.py
Run all communication automation evaluations.
"""

from deepeval import evaluate
from deepeval.test_case import LLMTestCase
import json

def run_all_communication_evals():
    """Run evaluations for all 5 communication automations"""
    
    results = {}
    
    # Automation 1: Quote Generator
    print("\n1. Quote Generator...")
    quote_cases = load_dataset("datasets/quote_generator/test_cases.json")
    quote_results = run_eval(run_quote_generator, quote_cases, QUOTE_EVAL_STACK)
    results["quote_generator"] = quote_results
    
    # Automation 2: Email Drafter
    print("\n2. Email Drafter...")
    email_cases = load_dataset("datasets/email_drafter/test_cases.json")
    email_results = run_eval(run_email_drafter, email_cases, EMAIL_EVAL_STACK)
    results["email_drafter"] = email_results
    
    # Automation 3: Meeting Summary
    print("\n3. Meeting Summary...")
    meeting_cases = load_dataset("datasets/meeting_summary/test_cases.json")
    meeting_results = run_eval(run_meeting_summary, meeting_cases, MEETING_SUMMARY_EVAL_STACK)
    results["meeting_summary"] = meeting_results
    
    # Automation 4: Customer Support
    print("\n4. Customer Support...")
    support_cases = load_dataset("datasets/customer_support/test_cases.json")
    support_results = run_eval(run_customer_support, support_cases, CUSTOMER_SUPPORT_EVAL_STACK)
    results["customer_support"] = support_results
    
    # Automation 5: Follow-up Sequence
    print("\n5. Follow-up Sequence...")
    followup_cases = load_dataset("datasets/followup_sequence/test_cases.json")
    followup_results = run_eval(run_followup_generator, followup_cases, FOLLOWUP_EVAL_STACK)
    results["followup_sequence"] = followup_results
    
    # Generate summary report
    print("\n" + "="*60)
    print("COMMUNICATION AUTOMATION EVALUATION SUMMARY")
    print("="*60)
    
    for automation, result in results.items():
        overall = result.get("overall_score", 0)
        status = "✅ PASS" if overall >= 0.75 else "❌ FAIL"
        print(f"{automation}: {overall:.3f} {status}")
    
    return results

if __name__ == "__main__":
    run_all_communication_evals()
```

---

## Key Takeaways from Module 11

1. **Communication automations need the highest quality standards** — They directly represent your business to clients.

2. **Calculation accuracy is binary for quotes** — Either the math is right or it's wrong. Threshold: 0.95+.

3. **PII protection is non-negotiable for customer support** — Threshold: 0.99+.

4. **Tone matching is as important as content** — The right message in the wrong tone loses clients.

5. **Run all 5 automations together** — The communication eval suite should run as a unit.

---

*Next module: Documentation Automation Evaluations — Deep Dives for Automations 6-10*