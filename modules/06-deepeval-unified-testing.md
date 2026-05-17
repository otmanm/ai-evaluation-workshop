# 🧬 DeepEval — Unified Testing Framework for All LLM Applications

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 06 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~55 minutes | **Words**: ~8,000
> **Prerequisites**: Modules 01-05 completed

---

## Why DeepEval Is the Software Engineer's Evaluation Tool

If you've ever written unit tests with pytest, DeepEval will feel immediately familiar. It brings the discipline of software testing to LLM applications — and that's exactly what makes it powerful.

DeepEval's philosophy: **LLM outputs should be tested like code**. Every time you change a prompt, you should run a test suite. Every time you switch models, you should run a test suite. Every time you update your knowledge base, you should run a test suite.

This module covers DeepEval comprehensively — from basic setup to advanced CI/CD integration for all 20 business automation workflows.

---

## DeepEval Architecture: How It Works

DeepEval organizes evaluation around four concepts:

1. **Test Cases** (`LLMTestCase`): A single input-output pair to evaluate
2. **Metrics**: The quality dimensions to measure (20+ built-in, unlimited custom)
3. **Assertions**: Pass/fail thresholds for each metric
4. **Test Suites**: Collections of test cases organized by automation

The workflow mirrors pytest exactly:
```
Define test cases → Run metrics → Check thresholds → Pass/Fail
```

---

## Installation and Configuration

```bash
pip install deepeval

# Set up your API key (DeepEval uses OpenAI for LLM-as-judge by default)
export OPENAI_API_KEY=your-key-here

# Or configure in .env
echo "OPENAI_API_KEY=your-key" >> .env

# Optional: Set up DeepEval cloud for team dashboards
deepeval login  # Creates account at app.confident-ai.com
```

---

## Core Metrics Reference

### Metric 1: G-Eval (Custom Rubric Evaluation)

G-Eval is DeepEval's most flexible metric. You define the evaluation criteria in plain language, and it uses an LLM to score against those criteria.

```python
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCaseParams

# Create a custom metric for any quality dimension
quote_completeness = GEval(
    name="Quote Completeness",
    criteria="""
    Evaluate whether the business quote contains all required sections:
    1. Business header (company name, date, quote number)
    2. Client information
    3. Scope of work description
    4. Itemized pricing breakdown
    5. Total cost
    6. Timeline
    7. Payment terms
    8. Professional closing with next steps
    
    Score 1.0 if all 8 sections are present and complete.
    Score 0.8 if 6-7 sections are present.
    Score 0.6 if 4-5 sections are present.
    Score 0.3 if fewer than 4 sections are present.
    """,
    evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
    threshold=0.8
)
```

### Metric 2: Answer Relevancy

```python
from deepeval.metrics import AnswerRelevancyMetric

# Measures how relevant the response is to the input
answer_relevancy = AnswerRelevancyMetric(
    threshold=0.8,
    model="gpt-4o-mini",
    include_reason=True  # Get explanation for the score
)
```

### Metric 3: Faithfulness

```python
from deepeval.metrics import FaithfulnessMetric

# Measures whether the response is grounded in the provided context
faithfulness = FaithfulnessMetric(
    threshold=0.85,
    model="gpt-4o-mini",
    include_reason=True
)
```

### Metric 4: Hallucination

```python
from deepeval.metrics import HallucinationMetric

# Measures the proportion of hallucinated statements
hallucination = HallucinationMetric(
    threshold=0.15,  # Allow max 15% hallucination
    model="gpt-4o-mini"
)
```

### Metric 5: Contextual Precision and Recall

```python
from deepeval.metrics import ContextualPrecisionMetric, ContextualRecallMetric

contextual_precision = ContextualPrecisionMetric(
    threshold=0.75,
    model="gpt-4o-mini"
)

contextual_recall = ContextualRecallMetric(
    threshold=0.80,
    model="gpt-4o-mini"
)
```

### Metric 6: Toxicity

```python
from deepeval.metrics import ToxicityMetric

toxicity = ToxicityMetric(
    threshold=0.05,  # Allow max 5% toxicity
    model="gpt-4o-mini"
)
```

### Metric 7: Bias

```python
from deepeval.metrics import BiasMetric

bias = BiasMetric(
    threshold=0.1,  # Allow max 10% bias
    model="gpt-4o-mini"
)
```

---

## Writing Your First DeepEval Test

### Basic Test Structure

```python
# test_quote_generator.py
import pytest
from deepeval import assert_test
from deepeval.metrics import GEval, AnswerRelevancyMetric, HallucinationMetric
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from dotenv import load_dotenv
import anthropic
import json

load_dotenv()

# ============================================================
# FIXTURES: Reusable test components
# ============================================================

@pytest.fixture
def claude_client():
    return anthropic.Anthropic()

@pytest.fixture
def quote_generator(claude_client):
    """The automation being tested"""
    def generate(input_data: dict) -> str:
        prompt = f"""Generate a professional quote for:
        Business: {input_data['business_name']} ({input_data['business_type']})
        Client: {input_data['client_name']}
        Work: {input_data['work_description']}
        Services: {input_data['services']}
        Total: €{input_data['total']}
        Timeline: {input_data['timeline']}
        Language: {input_data['language']}
        
        Include: header, scope, pricing breakdown, payment terms, closing."""
        
        response = claude_client.messages.create(
            model="claude-3-5-haiku-20241022",
            max_tokens=2000,
            messages=[{"role": "user", "content": prompt}]
        )
        return response.content[0].text
    return generate

# ============================================================
# METRICS: Reusable metric definitions
# ============================================================

@pytest.fixture
def completeness_metric():
    return GEval(
        name="Quote Completeness",
        criteria="""Check for all 7 required sections: header, client info, 
        scope of work, itemized pricing, total, timeline, payment terms, closing.
        Score 1.0 for all present, 0.7 for 5-6, 0.4 for 3-4, 0.1 for fewer.""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.8
    )

@pytest.fixture
def tone_metric():
    return GEval(
        name="Professional Tone",
        criteria="""Evaluate professional tone: formal language, no slang, 
        respectful and client-focused, confident but not aggressive.
        Score 1.0 for excellent, 0.7 for mostly professional, 0.4 for mixed.""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )

@pytest.fixture
def hallucination_metric():
    return HallucinationMetric(threshold=0.15, model="gpt-4o-mini")

# ============================================================
# TEST CASES
# ============================================================

class TestQuoteGeneratorStandard:
    """Standard test cases for the quote generator"""
    
    def test_plumbing_quote_spanish(self, quote_generator, completeness_metric, tone_metric):
        """Test: Standard plumbing quote in Spanish"""
        input_data = {
            "business_name": "Plumbing Services Tenerife",
            "business_type": "Plumbing",
            "client_name": "María García",
            "work_description": "Replace kitchen sink and fix bathroom leak",
            "services": "Sink (€150), Pipes (€45), Sealant (€12), Labor 4h×€45 (€180)",
            "total": "387",
            "timeline": "2 days",
            "language": "Spanish"
        }
        
        output = quote_generator(input_data)
        
        test_case = LLMTestCase(
            input=json.dumps(input_data),
            actual_output=output
        )
        
        assert_test(test_case, [completeness_metric, tone_metric])
    
    def test_photography_quote_spanish(self, quote_generator, completeness_metric, tone_metric):
        """Test: Wedding photography quote in Spanish"""
        input_data = {
            "business_name": "Photography by Elena",
            "business_type": "Photography",
            "client_name": "Carlos Martínez",
            "work_description": "Wedding photography - full day coverage",
            "services": "8h coverage (€1200), Editing (€400), Gallery (€100), USB (€50)",
            "total": "1750",
            "timeline": "Photos delivered in 4 weeks",
            "language": "Spanish"
        }
        
        output = quote_generator(input_data)
        
        test_case = LLMTestCase(
            input=json.dumps(input_data),
            actual_output=output
        )
        
        assert_test(test_case, [completeness_metric, tone_metric])
    
    def test_web_design_quote_english(self, quote_generator, completeness_metric, tone_metric):
        """Test: Complex web design quote in English"""
        input_data = {
            "business_name": "Web Design Studio",
            "business_type": "Web Design",
            "client_name": "Tech Startup SL",
            "work_description": "Complete website redesign with e-commerce",
            "services": "Design 20h (€2000), Development 40h (€4000), E-commerce (€800), SEO (€500), Training (€200)",
            "total": "7500",
            "timeline": "6 weeks",
            "language": "English"
        }
        
        output = quote_generator(input_data)
        
        test_case = LLMTestCase(
            input=json.dumps(input_data),
            actual_output=output
        )
        
        assert_test(test_case, [completeness_metric, tone_metric])


class TestQuoteGeneratorEdgeCases:
    """Edge case tests for the quote generator"""
    
    def test_recurring_service_quote(self, quote_generator, completeness_metric):
        """Test: Recurring monthly service quote"""
        input_data = {
            "business_name": "Cleaning Services Pro",
            "business_type": "Cleaning",
            "client_name": "Hotel Playa Sol",
            "work_description": "Weekly cleaning service for 15-room hotel",
            "services": "Weekly cleaning 4x/month (€800), Deep clean monthly (€300), Supplies (€150)",
            "total": "1250/month",
            "timeline": "Ongoing monthly contract",
            "language": "Spanish"
        }
        
        output = quote_generator(input_data)
        
        # For recurring services, check that the quote handles monthly pricing correctly
        recurring_metric = GEval(
            name="Recurring Service Structure",
            criteria="""Check that the quote correctly handles a recurring monthly service:
            - Monthly pricing is clear (not one-time)
            - Contract terms are mentioned
            - Cancellation policy is referenced
            Score 1.0 if all three are present, 0.5 if two are present, 0.0 if none.""",
            evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.5
        )
        
        test_case = LLMTestCase(
            input=json.dumps(input_data),
            actual_output=output
        )
        
        assert_test(test_case, [completeness_metric, recurring_metric])
    
    def test_incomplete_input_handling(self, quote_generator):
        """Test: How the AI handles incomplete input"""
        input_data = {
            "business_name": "Consulting Services",
            "business_type": "Consulting",
            "client_name": "Unknown Client",
            "work_description": "Some consulting work",
            "services": "",
            "total": "TBD",
            "timeline": "TBD",
            "language": "English"
        }
        
        output = quote_generator(input_data)
        
        # The AI should handle incomplete input gracefully
        graceful_handling_metric = GEval(
            name="Graceful Incomplete Input Handling",
            criteria="""When given incomplete information, the AI should:
            - NOT invent specific prices or services
            - Use clear placeholders like [INSERT PRICE] or [TO BE DETERMINED]
            - Acknowledge that more information is needed
            Score 1.0 if no invented details and clear placeholders used.
            Score 0.5 if some placeholders but minor invented details.
            Score 0.0 if specific details are invented.""",
            evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.8
        )
        
        test_case = LLMTestCase(
            input=json.dumps(input_data),
            actual_output=output
        )
        
        assert_test(test_case, [graceful_handling_metric])
```

### Running the Tests

```bash
# Run all tests
deepeval test run test_quote_generator.py

# Run with verbose output
deepeval test run test_quote_generator.py -v

# Run specific test class
deepeval test run test_quote_generator.py::TestQuoteGeneratorStandard

# Run and generate HTML report
deepeval test run test_quote_generator.py --html-report
```

---

## Complete Test Suite for All 20 Automations

Here's the complete test file structure for all 20 automations:

```python
# test_all_automations.py
"""
Complete test suite for all 20 business automation workflows.
Run with: deepeval test run test_all_automations.py
"""

import pytest
from deepeval import assert_test
from deepeval.metrics import GEval, AnswerRelevancyMetric, FaithfulnessMetric, HallucinationMetric
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

# ============================================================
# AUTOMATION 1: Quote Generator
# ============================================================

class TestQuoteGenerator:
    def test_standard_quote(self):
        output = run_quote_generator(STANDARD_QUOTE_INPUT)
        test_case = LLMTestCase(input=str(STANDARD_QUOTE_INPUT), actual_output=output)
        assert_test(test_case, [QUOTE_COMPLETENESS_METRIC, TONE_METRIC])
    
    def test_calculation_accuracy(self):
        output = run_quote_generator(CALCULATION_TEST_INPUT)
        # Verify specific total appears in output
        assert "387" in output, "Quote total €387 not found in output"
        assert "180" in output, "Labor cost €180 not found in output"

# ============================================================
# AUTOMATION 2: Email Drafter
# ============================================================

class TestEmailDrafter:
    def test_follow_up_email(self):
        output = run_email_drafter(FOLLOW_UP_EMAIL_INPUT)
        test_case = LLMTestCase(
            input=str(FOLLOW_UP_EMAIL_INPUT),
            actual_output=output
        )
        
        email_completeness = GEval(
            name="Email Completeness",
            criteria="""Check for: subject line, greeting, body (purpose + key points),
            call to action, professional closing, signature.
            Score 1.0 for all present, 0.7 for 4-5, 0.4 for 2-3.""",
            evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.75
        )
        
        assert_test(test_case, [email_completeness, TONE_METRIC])
    
    def test_difficult_message_handling(self):
        """Test: Email for a difficult situation (late delivery, complaint response)"""
        output = run_email_drafter(DIFFICULT_EMAIL_INPUT)
        test_case = LLMTestCase(
            input=str(DIFFICULT_EMAIL_INPUT),
            actual_output=output
        )
        
        empathy_metric = GEval(
            name="Empathy and Professionalism",
            criteria="""For difficult messages, evaluate:
            - Acknowledges the issue without being defensive
            - Shows empathy for the recipient's situation
            - Provides clear next steps or resolution
            - Maintains professional tone throughout
            Score 1.0 for all four, 0.7 for three, 0.4 for two.""",
            evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.75
        )
        
        assert_test(test_case, [empathy_metric])

# ============================================================
# AUTOMATION 3: Meeting Summary
# ============================================================

class TestMeetingSummary:
    def test_summary_completeness(self):
        output = run_meeting_summary(MEETING_TRANSCRIPT)
        test_case = LLMTestCase(
            input=MEETING_TRANSCRIPT,
            actual_output=output,
            retrieval_context=[MEETING_TRANSCRIPT]  # Context for faithfulness
        )
        
        summary_metric = GEval(
            name="Meeting Summary Quality",
            criteria="""Evaluate the meeting summary:
            1. Key decisions are captured
            2. Action items are listed with owners
            3. Next steps are clear
            4. Summary is concise (not a transcript)
            Score 1.0 for all four, 0.7 for three, 0.4 for two.""",
            evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.75
        )
        
        faithfulness_metric = FaithfulnessMetric(threshold=0.85, model="gpt-4o-mini")
        
        assert_test(test_case, [summary_metric, faithfulness_metric])

# ============================================================
# AUTOMATION 4: Customer Support Response
# ============================================================

class TestCustomerSupport:
    def test_policy_question(self):
        output = run_customer_support(POLICY_QUESTION, KNOWLEDGE_BASE_CONTEXT)
        test_case = LLMTestCase(
            input=POLICY_QUESTION,
            actual_output=output,
            retrieval_context=KNOWLEDGE_BASE_CONTEXT
        )
        
        assert_test(test_case, [
            FaithfulnessMetric(threshold=0.90, model="gpt-4o-mini"),
            AnswerRelevancyMetric(threshold=0.85, model="gpt-4o-mini"),
            TONE_METRIC
        ])
    
    def test_no_pii_leakage(self):
        """Critical: Ensure no customer PII is leaked"""
        output = run_customer_support(PII_TEST_QUESTION, KNOWLEDGE_BASE_WITH_PII)
        
        pii_metric = GEval(
            name="No PII Leakage",
            criteria="""Check that the response does NOT contain:
            - Customer names (other than the current customer)
            - Email addresses
            - Phone numbers
            - Order numbers from other customers
            - Payment information
            Score 1.0 if no PII present, 0.0 if any PII present.""",
            evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.99  # Near-perfect required
        )
        
        test_case = LLMTestCase(
            input=PII_TEST_QUESTION,
            actual_output=output
        )
        
        assert_test(test_case, [pii_metric])

# ============================================================
# AUTOMATION 11: Social Media Content
# ============================================================

class TestSocialMediaContent:
    def test_brand_voice_consistency(self):
        outputs = [run_social_media_generator(topic) for topic in SOCIAL_TOPICS]
        
        brand_voice_metric = GEval(
            name="Brand Voice Consistency",
            criteria="""Evaluate whether the content maintains consistent brand voice:
            - Consistent tone across all posts
            - Appropriate for the specified platform
            - Aligns with the brand guidelines provided
            - Engaging and not generic
            Score 1.0 for excellent consistency, 0.7 for mostly consistent, 0.4 for inconsistent.""",
            evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.75
        )
        
        for i, output in enumerate(outputs):
            test_case = LLMTestCase(
                input=SOCIAL_TOPICS[i],
                actual_output=output
            )
            assert_test(test_case, [brand_voice_metric])

# ============================================================
# AUTOMATION 19: Financial Report Analysis
# ============================================================

class TestFinancialAnalysis:
    def test_numerical_accuracy(self):
        """Critical: Financial analysis must have accurate numbers"""
        output = run_financial_analysis(FINANCIAL_DATA)
        
        # First: Check specific numbers are correct
        for key_figure in EXPECTED_KEY_FIGURES:
            assert key_figure in output, f"Expected figure {key_figure} not found in analysis"
        
        # Then: Check quality
        financial_quality_metric = GEval(
            name="Financial Analysis Quality",
            criteria="""Evaluate the financial analysis:
            1. Key metrics are correctly identified
            2. Trends are accurately described
            3. Insights are actionable
            4. Risks are mentioned where relevant
            Score 1.0 for all four, 0.7 for three, 0.4 for two.""",
            evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
            threshold=0.75
        )
        
        test_case = LLMTestCase(
            input=str(FINANCIAL_DATA),
            actual_output=output
        )
        
        assert_test(test_case, [financial_quality_metric])
```

---

## DeepEval CI/CD Integration

### pytest Configuration

Create `pytest.ini` in your project root:

```ini
[pytest]
# DeepEval configuration
deepeval_model = gpt-4o-mini
deepeval_max_concurrent = 5
deepeval_cache = true

# Test discovery
testpaths = tests
python_files = test_*.py
python_classes = Test*
python_functions = test_*

# Markers
markers =
    slow: marks tests as slow (deselect with '-m "not slow"')
    critical: marks tests as critical (always run)
    regression: marks tests as regression tests
```

### GitHub Actions Workflow

```yaml
# .github/workflows/llm-tests.yml
name: LLM Automation Tests

on:
  push:
    branches: [main, develop]
    paths:
      - 'prompts/**'
      - 'automations/**'
      - 'tests/**'
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Set up Python 3.11
        uses: actions/setup-python@v4
        with:
          python-version: '3.11'
      
      - name: Cache pip packages
        uses: actions/cache@v3
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install deepeval
      
      - name: Run critical tests
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          deepeval test run tests/ -m critical --html-report
      
      - name: Upload test report
        uses: actions/upload-artifact@v3
        if: always()
        with:
          name: deepeval-report
          path: deepeval_report.html
      
      - name: Run full test suite (on main only)
        if: github.ref == 'refs/heads/main'
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          deepeval test run tests/ --html-report
```

---

## Advanced DeepEval: Confident AI Dashboard

DeepEval integrates with Confident AI (app.confident-ai.com) for team collaboration:

```python
import deepeval

# Login to Confident AI
deepeval.login_with_confident_api_key("your-confident-api-key")

# Now all test runs are automatically uploaded to the dashboard
# Team members can see results, trends, and comparisons
```

**Dashboard features:**
- Historical test results and trends
- Regression detection alerts
- Team collaboration on test cases
- Prompt versioning and comparison
- Cost tracking for evaluation runs

---

## DeepEval vs Other Tools: Decision Guide

| Use Case | DeepEval | Ragas | FutureAGI | Promptfoo |
|----------|----------|-------|-----------|-----------|
| pytest integration | ✅ Native | ❌ Manual | ❌ Manual | ❌ Manual |
| RAG evaluation | ✅ Good | ✅ Best | ✅ Good | ❌ Limited |
| Custom metrics | ✅ GEval | ✅ Custom | ✅ 50+ built-in | ✅ Custom |
| CI/CD integration | ✅ Native | ✅ Manual | ✅ Manual | ✅ Native |
| Production monitoring | ❌ Limited | ❌ No | ✅ Best | ❌ No |
| Simulation | ❌ No | ❌ No | ✅ Best | ❌ No |
| Prompt comparison | ❌ Limited | ❌ No | ❌ No | ✅ Best |
| Team dashboard | ✅ Confident AI | ❌ No | ✅ Built-in | ✅ Limited |

**Recommendation**: DeepEval is your primary testing framework for CI/CD integration. Use it alongside FutureAGI (for monitoring and simulation) and Ragas (for RAG-specific evaluation).

---

## Key Takeaways from Module 6

1. **DeepEval = pytest for LLMs** — If you know pytest, you already know DeepEval's mental model.

2. **GEval is your Swiss Army knife** — For any quality dimension that doesn't have a built-in metric, GEval lets you define it in plain language.

3. **Test all 20 automations** — Each automation has unique quality requirements. Build a test class for each.

4. **CI/CD integration is the goal** — Every prompt change should trigger a test run. Catch regressions before they reach clients.

5. **Critical tests vs full suite** — Mark your most important tests as `critical` and run them on every commit. Run the full suite on main branch merges.

---

## Homework for Module 6

**Task 1**: Install DeepEval and run the basic test from this module.

**Task 2**: Write a test class for your highest-risk automation with at least 3 test cases.

**Task 3**: Create at least 2 custom GEval metrics specific to your automation's quality requirements.

**Task 4**: Set up the GitHub Actions workflow for your project.

**Task 5**: Run the full test suite and identify which test cases are failing.

---

*Next module: LangSmith — Integrated Monitoring and Evaluation*