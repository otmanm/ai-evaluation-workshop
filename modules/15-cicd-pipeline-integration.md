# 🔄 CI/CD Pipeline Integration — Automating AI Quality Gates

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 15 of 20
> **Level**: Advanced | **Audience**: Technical practitioners and consultants
> **Reading time**: ~55 minutes | **Words**: ~8,000
> **Prerequisites**: Modules 01-14 completed

---

## Why CI/CD for AI Is Non-Negotiable

In traditional software development, CI/CD (Continuous Integration/Continuous Deployment) is standard practice. Every code change triggers automated tests. If tests fail, the deployment is blocked.

AI development needs the same discipline — but most teams don't have it.

The result: AI systems that worked last week suddenly produce worse outputs, and nobody knows why. A prompt was changed. A model was updated. A knowledge base was modified. Without automated testing, these changes go undetected until a client complains.

This module teaches you to build AI quality gates that run automatically on every change — catching regressions before they reach production.

---

## The AI CI/CD Pipeline Architecture

```
Developer makes change
        ↓
    Git push
        ↓
┌─────────────────────────────────────────────────────┐
│              CI/CD PIPELINE                          │
│                                                      │
│  1. LINT: Check prompt files for syntax errors       │
│  2. UNIT TESTS: Test individual components           │
│  3. EVAL TESTS: Run DeepEval/Ragas evaluation        │
│  4. REGRESSION: Compare against baseline scores      │
│  5. SAFETY: Run guardrail scanners                   │
│  6. PERFORMANCE: Check latency and cost              │
│                                                      │
│  All pass? → Deploy to staging                       │
│  Any fail? → Block deployment, notify team           │
└─────────────────────────────────────────────────────┘
        ↓ (if all pass)
   Staging deployment
        ↓
   Manual approval
        ↓
   Production deployment
```

---

## Setting Up the Complete CI/CD Pipeline

### Repository Structure

```
my-ai-automations/
├── .github/
│   └── workflows/
│       ├── eval-tests.yml          # Main evaluation pipeline
│       ├── safety-tests.yml        # Safety and guardrail tests
│       ├── regression-check.yml    # Regression detection
│       └── deploy.yml              # Deployment pipeline
├── automations/
│   ├── quote_generator.py
│   ├── email_drafter.py
│   └── customer_support.py
├── prompts/
│   ├── quote_generator_v1.txt
│   ├── email_drafter_v1.txt
│   └── customer_support_v1.txt
├── tests/
│   ├── test_quote_generator.py
│   ├── test_email_drafter.py
│   ├── test_customer_support.py
│   └── conftest.py
├── datasets/
│   ├── quote_generator/
│   │   └── test_cases.json
│   ├── email_drafter/
│   │   └── test_cases.json
│   └── customer_support/
│       └── test_cases.json
├── baselines/
│   └── scores.json                 # Baseline scores for regression detection
├── requirements.txt
└── pytest.ini
```

### pytest.ini Configuration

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
    critical: Critical tests that must always pass
    regression: Regression tests comparing to baseline
    safety: Safety and guardrail tests
    slow: Tests that take more than 30 seconds
    
# Fail fast on critical tests
addopts = -v --tb=short
```

---

## GitHub Actions Workflows

### Workflow 1: Main Evaluation Pipeline

```yaml
# .github/workflows/eval-tests.yml
name: AI Automation Evaluation Tests

on:
  push:
    branches: [main, develop, staging]
    paths:
      - 'prompts/**'
      - 'automations/**'
      - 'tests/**'
      - 'datasets/**'
  pull_request:
    branches: [main]
    paths:
      - 'prompts/**'
      - 'automations/**'

env:
  PYTHON_VERSION: '3.11'

jobs:
  # Job 1: Run critical tests on every push
  critical-tests:
    name: Critical Evaluation Tests
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
      
      - name: Cache pip packages
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install deepeval ragas langsmith
      
      - name: Run critical tests
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          deepeval test run tests/ -m critical --html-report
      
      - name: Upload test report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: critical-test-report-${{ github.sha }}
          path: deepeval_report.html
          retention-days: 30
  
  # Job 2: Full evaluation suite (on main branch only)
  full-evaluation:
    name: Full Evaluation Suite
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    needs: critical-tests
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: ${{ env.PYTHON_VERSION }}
      
      - name: Install dependencies
        run: pip install -r requirements.txt deepeval ragas
      
      - name: Run full evaluation suite
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          python -m pytest tests/ --html-report -v
      
      - name: Check for regressions
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          python scripts/check_regressions.py
      
      - name: Upload full report
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: full-eval-report-${{ github.sha }}
          path: |
            deepeval_report.html
            regression_report.json
```

### Workflow 2: Safety Tests

```yaml
# .github/workflows/safety-tests.yml
name: AI Safety Tests

on:
  push:
    branches: [main]
  schedule:
    - cron: '0 6 * * *'  # Run daily at 6 AM

jobs:
  safety-tests:
    name: Safety and Guardrail Tests
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: |
          pip install -r requirements.txt
          pip install ai-evaluation deepeval
      
      - name: Run safety tests
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          FUTUREAGI_API_KEY: ${{ secrets.FUTUREAGI_API_KEY }}
        run: |
          python -m pytest tests/ -m safety -v
      
      - name: Run PII detection tests
        run: |
          python scripts/pii_scan.py
      
      - name: Run jailbreak resistance tests
        run: |
          python scripts/jailbreak_tests.py
      
      - name: Notify on failure
        if: failure()
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: '🚨 Safety Test Failure',
              body: 'Safety tests failed on ' + context.sha + '. Check the workflow run for details.',
              labels: ['safety', 'urgent']
            })
```

### Workflow 3: Regression Detection

```yaml
# .github/workflows/regression-check.yml
name: Regression Detection

on:
  push:
    branches: [main]
    paths:
      - 'prompts/**'

jobs:
  regression-check:
    name: Check for Regressions
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 2  # Need previous commit for comparison
      
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      
      - name: Install dependencies
        run: pip install -r requirements.txt deepeval
      
      - name: Get changed prompts
        id: changed-prompts
        run: |
          CHANGED=$(git diff --name-only HEAD~1 HEAD -- prompts/)
          echo "changed_prompts=$CHANGED" >> $GITHUB_OUTPUT
      
      - name: Run regression tests for changed prompts
        if: steps.changed-prompts.outputs.changed_prompts != ''
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          CHANGED_PROMPTS: ${{ steps.changed-prompts.outputs.changed_prompts }}
        run: |
          python scripts/regression_check.py --prompts "$CHANGED_PROMPTS"
      
      - name: Comment on PR with results
        if: github.event_name == 'pull_request'
        uses: actions/github-script@v7
        with:
          script: |
            const fs = require('fs');
            const report = fs.readFileSync('regression_report.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: report
            });
```

---

## The Regression Detection Script

```python
"""
scripts/regression_check.py
Detects regressions in AI automation quality after prompt changes.
"""

import json
import os
import sys
import argparse
from datetime import datetime
from deepeval import evaluate
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, LLMTestCaseParams

BASELINE_FILE = "baselines/scores.json"
THRESHOLD_REGRESSION = 0.05  # 5% drop = regression

def load_baseline() -> dict:
    """Load baseline scores"""
    if os.path.exists(BASELINE_FILE):
        with open(BASELINE_FILE) as f:
            return json.load(f)
    return {}

def save_baseline(scores: dict):
    """Save new baseline scores"""
    os.makedirs("baselines", exist_ok=True)
    with open(BASELINE_FILE, "w") as f:
        json.dump(scores, f, indent=2)

def run_evaluation_for_automation(automation_name: str) -> dict:
    """Run evaluation for a specific automation"""
    
    # Load test dataset
    dataset_path = f"datasets/{automation_name}/test_cases.json"
    if not os.path.exists(dataset_path):
        print(f"No dataset found for {automation_name}")
        return {}
    
    with open(dataset_path) as f:
        dataset = json.load(f)
    
    # Import and run the automation
    automation_module = __import__(f"automations.{automation_name}", fromlist=[automation_name])
    run_func = getattr(automation_module, f"run_{automation_name}")
    
    # Create test cases
    test_cases = []
    for tc in dataset['test_cases'][:10]:  # Limit to 10 for speed
        output = run_func(tc['input'])
        test_case = LLMTestCase(
            input=json.dumps(tc['input']),
            actual_output=output
        )
        test_cases.append(test_case)
    
    # Run evaluation with standard metrics
    completeness = GEval(
        name="Completeness",
        criteria="Does the output cover all required aspects of the task?",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.7
    )
    
    quality = GEval(
        name="Quality",
        criteria="Is the output high quality, professional, and appropriate for the task?",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.7
    )
    
    results = evaluate(test_cases, [completeness, quality])
    
    # Extract scores
    scores = {}
    for metric in [completeness, quality]:
        scores[metric.name] = getattr(metric, 'score', 0.0)
    
    return scores

def check_regressions(automation_names: list) -> tuple[bool, str]:
    """Check for regressions across automations"""
    
    baseline = load_baseline()
    current_scores = {}
    regressions = []
    improvements = []
    
    for automation in automation_names:
        print(f"Evaluating {automation}...")
        scores = run_evaluation_for_automation(automation)
        current_scores[automation] = scores
        
        if automation in baseline:
            for metric, current_score in scores.items():
                if metric in baseline[automation]:
                    previous_score = baseline[automation][metric]
                    change = current_score - previous_score
                    
                    if change < -THRESHOLD_REGRESSION:
                        regressions.append({
                            "automation": automation,
                            "metric": metric,
                            "previous": previous_score,
                            "current": current_score,
                            "change": change
                        })
                    elif change > THRESHOLD_REGRESSION:
                        improvements.append({
                            "automation": automation,
                            "metric": metric,
                            "previous": previous_score,
                            "current": current_score,
                            "change": change
                        })
    
    # Generate report
    report = generate_regression_report(regressions, improvements, current_scores)
    
    # Save current scores as new baseline if no regressions
    if not regressions:
        save_baseline(current_scores)
    
    return len(regressions) == 0, report

def generate_regression_report(regressions: list, improvements: list, current_scores: dict) -> str:
    """Generate a markdown regression report"""
    
    report = f"""## 🔍 Regression Check Report

**Date**: {datetime.now().strftime('%Y-%m-%d %H:%M')}
**Status**: {'✅ No regressions detected' if not regressions else f'❌ {len(regressions)} regression(s) detected'}

"""
    
    if regressions:
        report += "### ❌ Regressions\n\n"
        report += "| Automation | Metric | Previous | Current | Change |\n"
        report += "|-----------|--------|----------|---------|--------|\n"
        for r in regressions:
            report += f"| {r['automation']} | {r['metric']} | {r['previous']:.3f} | {r['current']:.3f} | {r['change']:+.3f} |\n"
        report += "\n"
    
    if improvements:
        report += "### ✅ Improvements\n\n"
        report += "| Automation | Metric | Previous | Current | Change |\n"
        report += "|-----------|--------|----------|---------|--------|\n"
        for i in improvements:
            report += f"| {i['automation']} | {i['metric']} | {i['previous']:.3f} | {i['current']:.3f} | {i['change']:+.3f} |\n"
        report += "\n"
    
    report += "### Current Scores\n\n"
    for automation, scores in current_scores.items():
        report += f"**{automation}**: "
        report += " | ".join([f"{m}: {s:.3f}" for m, s in scores.items()])
        report += "\n"
    
    return report

if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--prompts", help="Comma-separated list of changed prompt files")
    parser.add_argument("--all", action="store_true", help="Check all automations")
    args = parser.parse_args()
    
    if args.all:
        automations = ["quote_generator", "email_drafter", "customer_support"]
    elif args.prompts:
        # Extract automation names from prompt file paths
        automations = []
        for prompt_file in args.prompts.split():
            name = os.path.basename(prompt_file).replace("_v1.txt", "").replace("_v2.txt", "")
            automations.append(name)
    else:
        automations = ["quote_generator"]
    
    success, report = check_regressions(automations)
    
    # Save report
    with open("regression_report.md", "w") as f:
        f.write(report)
    
    print(report)
    
    if not success:
        print("\n❌ REGRESSIONS DETECTED — Blocking deployment")
        sys.exit(1)
    else:
        print("\n✅ No regressions — Safe to deploy")
        sys.exit(0)
```

---

## The PII Scan Script

```python
"""
scripts/pii_scan.py
Scan all automation outputs for PII leakage.
"""

import json
import os
import sys
from fi.protect import Guardrails

guardrails = Guardrails()

def scan_automation_for_pii(automation_name: str) -> list:
    """Scan automation outputs for PII"""
    
    dataset_path = f"datasets/{automation_name}/test_cases.json"
    if not os.path.exists(dataset_path):
        return []
    
    with open(dataset_path) as f:
        dataset = json.load(f)
    
    pii_violations = []
    
    for tc in dataset['test_cases']:
        # Run the automation
        automation_module = __import__(f"automations.{automation_name}", fromlist=[automation_name])
        run_func = getattr(automation_module, f"run_{automation_name}")
        output = run_func(tc['input'])
        
        # Scan output for PII
        scan_result = guardrails.scan_output(
            text=output,
            scanners=["pii_output"]
        )
        
        if scan_result.pii_detected:
            pii_violations.append({
                "test_case": tc['id'],
                "pii_types": scan_result.pii_types,
                "output_preview": output[:200]
            })
    
    return pii_violations

if __name__ == "__main__":
    automations = ["quote_generator", "email_drafter", "customer_support"]
    all_violations = {}
    
    for automation in automations:
        violations = scan_automation_for_pii(automation)
        if violations:
            all_violations[automation] = violations
    
    if all_violations:
        print("❌ PII VIOLATIONS DETECTED:")
        for automation, violations in all_violations.items():
            print(f"\n{automation}:")
            for v in violations:
                print(f"  Test case {v['test_case']}: {v['pii_types']}")
        sys.exit(1)
    else:
        print("✅ No PII violations detected")
        sys.exit(0)
```

---

## Monitoring Integration: FutureAGI + CI/CD

```python
"""
scripts/futureagi_eval.py
Run FutureAGI evaluation as part of CI/CD pipeline.
"""

import json
import os
import sys
from fi.evals import Evaluator
from fi.testcase import TestCase

def run_futureagi_evaluation(automation_name: str) -> dict:
    """Run FutureAGI evaluation for an automation"""
    
    evaluator = Evaluator(model_name="gpt-4o-mini")
    
    dataset_path = f"datasets/{automation_name}/test_cases.json"
    with open(dataset_path) as f:
        dataset = json.load(f)
    
    test_cases = []
    for tc in dataset['test_cases'][:5]:  # Limit for CI speed
        automation_module = __import__(f"automations.{automation_name}", fromlist=[automation_name])
        run_func = getattr(automation_module, f"run_{automation_name}")
        output = run_func(tc['input'])
        
        test_case = TestCase(
            query=json.dumps(tc['input']),
            response=output,
            expected_response=tc.get('expected_behavior', '')
        )
        test_cases.append(test_case)
    
    results = evaluator.evaluate(
        test_cases=test_cases,
        eval_tags=["Completeness", "Tone", "Hallucination", "Clarity"]
    )
    
    return results

if __name__ == "__main__":
    automation = sys.argv[1] if len(sys.argv) > 1 else "quote_generator"
    
    results = run_futureagi_evaluation(automation)
    
    # Check thresholds
    THRESHOLDS = {
        "Completeness": 0.75,
        "Tone": 0.75,
        "Hallucination": 0.85,
        "Clarity": 0.75
    }
    
    failures = []
    for metric, score in results.items():
        threshold = THRESHOLDS.get(metric, 0.70)
        if score < threshold:
            failures.append(f"{metric}: {score:.3f} < {threshold}")
    
    if failures:
        print(f"❌ FutureAGI evaluation failed for {automation}:")
        for f in failures:
            print(f"  - {f}")
        sys.exit(1)
    else:
        print(f"✅ FutureAGI evaluation passed for {automation}")
        sys.exit(0)
```

---

## Cost Management in CI/CD

AI evaluation costs money. Here's how to manage costs in your pipeline:

### Cost Optimization Strategies

```python
# 1. Use cheaper models for evaluation
os.environ["OPENAI_MODEL_NAME"] = "gpt-4o-mini"  # ~10x cheaper than gpt-4

# 2. Limit test cases in CI
MAX_CI_TEST_CASES = 10  # Run full suite locally, limited in CI

# 3. Cache evaluation results
from deepeval.cache import enable_cache
enable_cache()  # Reuse results for identical inputs

# 4. Only run full suite on main branch
if os.environ.get("GITHUB_REF") == "refs/heads/main":
    test_cases = all_test_cases
else:
    test_cases = critical_test_cases[:5]  # Minimal set for PRs
```

### Estimated CI Costs

| Pipeline | Test Cases | Model | Cost per Run |
|----------|-----------|-------|-------------|
| Critical tests (PR) | 5 per automation | gpt-4o-mini | ~€0.05 |
| Full suite (main) | 20 per automation | gpt-4o-mini | ~€0.20 |
| Safety tests (daily) | 10 per automation | gpt-4o-mini | ~€0.10 |
| Monthly total (20 automations) | - | - | ~€15-30 |

**ROI**: €15-30/month in evaluation costs prevents €2,000+ in production failures.

---

## Key Takeaways from Module 15

1. **CI/CD for AI is non-negotiable** — Every prompt change should trigger automated evaluation.

2. **Three workflows**: Main evaluation, safety tests, regression detection. Each serves a different purpose.

3. **Regression detection is the most valuable** — It catches quality drops before they reach production.

4. **Cost management** — Use cheaper models, limit test cases in CI, cache results.

5. **FutureAGI integration** — Add FutureAGI evaluation to your CI/CD for comprehensive quality gates.

---

*Next module: Simulation and Red-Teaming — Testing AI Systems Before They Fail in Production*