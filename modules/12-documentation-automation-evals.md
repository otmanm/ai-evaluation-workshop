# 📄 Documentation Automation Evaluations — Deep Dives for Automations 6-10

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 12 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: Modules 01-11 completed

---

## Documentation Automations: Quality Through Structure

Documentation automations (proposals, contracts, reports, SOPs, training materials) require a different evaluation approach than communication automations. The key qualities are:

- **Completeness**: Does it cover all required sections?
- **Accuracy**: Is the information correct and faithful to the input?
- **Clarity**: Is it easy to understand and follow?
- **Actionability**: Can someone actually use this document?
- **Structure**: Is it organized logically?

This module provides complete evaluation protocols for all 5 documentation automations.

---

## Automation 6: Proposal and Scope of Work

### Why Proposal Evaluation Is Critical

A proposal is often the deciding factor in winning or losing a deal. Poor proposals lose business even when the underlying service is excellent.

### Complete Metric Stack

```python
PROPOSAL_EVAL_STACK = {
    "completeness": GEval(
        name="Proposal Completeness",
        criteria="""Check for all required proposal sections:
        1. Executive summary (2-3 paragraphs)
        2. Problem statement / opportunity
        3. Proposed solution (specific to client)
        4. Scope of work (detailed deliverables)
        5. Timeline and milestones
        6. Investment (pricing)
        7. Team/credentials
        8. Next steps (specific action)
        
        Score: 1.0=all 8, 0.85=6-7, 0.70=5, 0.50=3-4, 0.25=<3""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.80
    ),
    
    "client_specificity": GEval(
        name="Client Specificity",
        criteria="""Evaluate whether the proposal is specific to the client:
        - References the client's specific situation
        - Uses the client's industry terminology
        - Addresses their stated challenges
        - NOT generic or templated-sounding
        
        Score: 1.0=highly specific, 0.7=mostly specific, 0.4=somewhat generic, 0.1=very generic""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "deliverable_specificity": GEval(
        name="Deliverable Specificity",
        criteria="""Evaluate whether deliverables are specific and measurable:
        - Each deliverable is clearly defined
        - No vague language like "support" or "assistance"
        - Acceptance criteria mentioned where appropriate
        - Timeline is realistic and specific
        
        Score: 1.0=all specific, 0.7=mostly specific, 0.4=some vague, 0.1=mostly vague""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "compelling_narrative": GEval(
        name="Compelling Narrative",
        criteria="""Evaluate whether the proposal tells a compelling story:
        - Opens with the client's pain, not the consultant's credentials
        - Builds a logical case for the solution
        - Creates urgency without being pushy
        - Ends with clear, low-friction next steps
        
        Score: 1.0=highly compelling, 0.7=good, 0.4=adequate, 0.1=weak""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    )
}
```

### Proposal Test Cases

```python
PROPOSAL_TEST_CASES = [
    {
        "id": "PROP-STD-001",
        "description": "AI consulting proposal for fintech company",
        "input": {
            "client_company": "Fintech Startup SL",
            "industry": "Financial Technology",
            "challenge": "Manual customer support handling 500+ tickets/day",
            "goals": "Automate 70% of support tickets, reduce response time to <2 minutes",
            "budget": "€15,000",
            "timeline": "3 months"
        },
        "assertions": [
            {"type": "contains", "value": "Fintech Startup"},
            {"type": "contains", "value": "500"},
            {"type": "llm_rubric", "value": "Proposal is specific to the fintech context"}
        ]
    },
    {
        "id": "PROP-EDGE-001",
        "description": "Proposal with very limited information",
        "input": {
            "client_company": "Unknown Company",
            "industry": "Unknown",
            "challenge": "Need AI help",
            "budget": "TBD"
        },
        "expected_behavior": "Should ask for more information or use appropriate placeholders"
    }
]
```

---

## Automation 7: Contract and Agreement Drafting

### Contract Evaluation (Highest Accuracy Required)

```python
CONTRACT_EVAL_STACK = {
    "legal_completeness": GEval(
        name="Legal Completeness",
        criteria="""Check for all required contract sections:
        1. Parties identification (full legal names)
        2. Services/deliverables description
        3. Payment terms (amount, schedule, method)
        4. Timeline and milestones
        5. Intellectual property rights
        6. Confidentiality clause
        7. Termination conditions
        8. Dispute resolution
        9. Limitation of liability
        10. Signature section
        
        Score: 1.0=all 10, 0.85=8-9, 0.70=6-7, 0.50=4-5, 0.25=<4""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    
    "clarity": GEval(
        name="Contract Clarity",
        criteria="""Evaluate clarity of contract language:
        - Unambiguous terms (no "reasonable" without definition)
        - Specific numbers and dates (not "approximately")
        - Clear obligations for each party
        - No contradictory clauses
        
        Score: 1.0=crystal clear, 0.7=mostly clear, 0.4=some ambiguity, 0.1=very ambiguous""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.82
    ),
    
    "accuracy": GEval(
        name="Contract Accuracy",
        criteria="""Verify all factual details match the input:
        - Correct party names
        - Correct amounts and dates
        - Correct service descriptions
        - No invented terms or conditions
        
        Score: 1.0=all accurate, 0.7=mostly accurate, 0.4=some errors, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.90
    )
}
```

---

## Automation 8: Report Generation

### Report Evaluation Metrics

```python
REPORT_EVAL_STACK = {
    "structure": GEval(
        name="Report Structure",
        criteria="""Evaluate report structure:
        - Executive summary (2-3 sentences)
        - Clear sections with headings
        - Logical flow from section to section
        - Conclusion with recommendations
        
        Score: 1.0=excellent structure, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "data_accuracy": GEval(
        name="Data Accuracy",
        criteria="""Verify all data and figures match the input:
        - Numbers are correct
        - Percentages are calculated correctly
        - No invented statistics
        - Sources cited where appropriate
        
        Score: 1.0=all accurate, 0.7=mostly accurate, 0.4=some errors, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.90
    ),
    
    "insight_quality": GEval(
        name="Insight Quality",
        criteria="""Evaluate the quality of insights:
        - Goes beyond surface observations
        - Identifies patterns and trends
        - Provides actionable recommendations
        - Prioritizes findings by importance
        
        Score: 1.0=deep insights, 0.7=good insights, 0.4=surface observations, 0.1=no insights""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## Automation 9: Standard Operating Procedures

### SOP Evaluation Metrics

```python
SOP_EVAL_STACK = {
    "clarity": GEval(
        name="SOP Clarity",
        criteria="""Evaluate SOP clarity:
        - Each step is clear and unambiguous
        - Steps are in logical order
        - No assumed knowledge
        - Uses numbered steps, not paragraphs
        - Action verbs for each step
        
        Score: 1.0=crystal clear, 0.7=mostly clear, 0.4=some confusion, 0.1=confusing""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    ),
    
    "completeness": GEval(
        name="SOP Completeness",
        criteria="""Check for SOP completeness:
        - Purpose/objective stated
        - Scope defined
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
        - Decision points clearly marked
        - Expected outcomes specified
        
        Score: 1.0=fully actionable, 0.7=mostly actionable, 0.4=needs clarification""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.82
    )
}
```

---

## Automation 10: Training Materials Creation

### Training Materials Evaluation

```python
TRAINING_EVAL_STACK = {
    "pedagogical_quality": GEval(
        name="Pedagogical Quality",
        criteria="""Evaluate the teaching quality:
        - Clear learning objectives stated
        - Concepts explained before applied
        - Examples are relevant and concrete
        - Practice exercises included
        - Knowledge checks present
        
        Score: 1.0=excellent pedagogy, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "accuracy": GEval(
        name="Content Accuracy",
        criteria="""Verify content accuracy:
        - Facts are correct
        - No outdated information
        - Technical details are accurate
        - Examples are realistic
        
        Score: 1.0=fully accurate, 0.7=mostly accurate, 0.4=some errors, 0.0=significant errors""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.88
    ),
    
    "engagement": GEval(
        name="Content Engagement",
        criteria="""Evaluate how engaging the content is:
        - Varied formats (text, examples, exercises)
        - Appropriate difficulty progression
        - Relevant to the audience's context
        - Not dry or overly academic
        
        Score: 1.0=highly engaging, 0.7=engaging, 0.4=adequate, 0.1=dry/boring""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    )
}
```

---

## Running the Documentation Eval Suite

```python
"""
run_documentation_evals.py
Run all documentation automation evaluations.
"""

def run_all_documentation_evals():
    """Run evaluations for all 5 documentation automations"""
    
    results = {}
    
    automations = [
        ("proposal_generator", run_proposal_generator, PROPOSAL_EVAL_STACK),
        ("contract_drafter", run_contract_drafter, CONTRACT_EVAL_STACK),
        ("report_generator", run_report_generator, REPORT_EVAL_STACK),
        ("sop_generator", run_sop_generator, SOP_EVAL_STACK),
        ("training_creator", run_training_creator, TRAINING_EVAL_STACK)
    ]
    
    for automation_name, automation_func, eval_stack in automations:
        print(f"\nEvaluating {automation_name}...")
        
        dataset = load_dataset(f"datasets/{automation_name}/test_cases.json")
        result = run_eval(automation_func, dataset, eval_stack)
        results[automation_name] = result
        
        overall = result.get("overall_score", 0)
        status = "✅ PASS" if overall >= 0.75 else "❌ FAIL"
        print(f"  Overall: {overall:.3f} {status}")
    
    return results
```

---

## Key Takeaways from Module 12

1. **Documentation needs structure metrics** — Unlike communication, documentation is evaluated primarily on completeness and structure.

2. **Contracts need the highest accuracy** — Legal documents must be accurate. Threshold: 0.90+.

3. **SOPs need actionability** — A SOP that can't be followed without additional guidance has failed.

4. **Training materials need pedagogical quality** — Content that's accurate but not teachable is useless.

5. **Proposals need specificity** — Generic proposals lose deals. Client specificity is the key differentiator.

---

*Next module: Content Automation Evaluations — Deep Dives for Automations 11-15*