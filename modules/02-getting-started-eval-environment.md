# 🛠️ Getting Started with AI Evaluation — Setting Up Your Environment and Running Your First Automated Tests

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 02 of 20
> **Level**: Beginner-Intermediate | **Audience**: All workshop participants
> **Reading time**: ~55 minutes | **Words**: ~8,000
> **Prerequisites**: Module 01 completed, Python 3.9+ installed

---

## From Theory to Practice: Your Evaluation Environment

In Module 1, you learned why evaluation matters and what the landscape looks like. Now we build. By the end of this module, you will have:

1. A working Python environment for AI evaluation
2. FutureAGI, Ragas, DeepEval, and Promptfoo installed and configured
3. Your first automated evaluation running against a real automation
4. A baseline score for at least one of your workflows
5. A simple evaluation script you can reuse for any automation

This is the most important module in the series. Everything else builds on what you set up here.

---

## Environment Setup: The Right Foundation

### Python Environment

All major evaluation tools are Python-based. You need Python 3.9 or higher.

**Check your Python version:**
```bash
python --version
# or
python3 --version
```

If you need to install or upgrade Python, visit python.org and download the latest stable version (3.11+ recommended).

**Create a dedicated virtual environment:**
```bash
# Create the environment
python -m venv ai-eval-env

# Activate it (Mac/Linux)
source ai-eval-env/bin/activate

# Activate it (Windows)
ai-eval-env\Scripts\activate

# Verify activation (you should see the env name in your prompt)
which python
```

**Why a virtual environment?** It isolates your evaluation tools from other Python projects, preventing version conflicts. This is professional practice — always use virtual environments.

### Installing the Core Evaluation Stack

```bash
# Install all core tools at once
pip install ai-evaluation ragas deepeval langsmith openai anthropic python-dotenv

# Install Promptfoo (requires Node.js)
npm install -g promptfoo

# Verify installations
python -c "import ai_evaluation; print('FutureAGI SDK: OK')"
python -c "import ragas; print('Ragas: OK')"
python -c "import deepeval; print('DeepEval: OK')"
promptfoo --version
```

### API Keys and Configuration

Create a `.env` file in your project directory:

```bash
# .env file — NEVER commit this to version control
OPENAI_API_KEY=sk-your-openai-key-here
ANTHROPIC_API_KEY=sk-ant-your-anthropic-key-here
LANGCHAIN_API_KEY=ls__your-langsmith-key-here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=my-eval-project

# FutureAGI (if using cloud)
FUTUREAGI_API_KEY=your-futureagi-key-here

# Your AI model preference for evaluation
EVAL_MODEL=gpt-4o-mini  # Cost-effective for evaluation
```

**Load environment variables in Python:**
```python
from dotenv import load_dotenv
import os

load_dotenv()

openai_key = os.getenv("OPENAI_API_KEY")
anthropic_key = os.getenv("ANTHROPIC_API_KEY")
```

**Important**: Add `.env` to your `.gitignore` file immediately:
```bash
echo ".env" >> .gitignore
echo "ai-eval-env/" >> .gitignore
```

---

## Project Structure: Organizing Your Evaluation Work

A well-organized evaluation project makes it easy to track results over time. Here's the recommended structure:

```
my-ai-evaluations/
├── .env                          # API keys (never commit)
├── .gitignore                    # Exclude sensitive files
├── requirements.txt              # Python dependencies
├── README.md                     # Project documentation
│
├── datasets/                     # Your evaluation datasets
│   ├── quote_generator/
│   │   ├── test_cases.json
│   │   └── ground_truth.json
│   ├── email_drafter/
│   │   └── test_cases.json
│   └── customer_support/
│       └── test_cases.json
│
├── evals/                        # Evaluation scripts
│   ├── quote_generator_eval.py
│   ├── email_drafter_eval.py
│   └── customer_support_eval.py
│
├── results/                      # Evaluation results (auto-generated)
│   ├── 2026-05-01/
│   │   ├── quote_generator_results.json
│   │   └── email_drafter_results.json
│   └── 2026-05-08/
│       └── quote_generator_results.json
│
├── reports/                      # Human-readable reports
│   ├── weekly_report_2026-05-01.md
│   └── baseline_report.md
│
└── prompts/                      # Your automation prompts (versioned)
    ├── quote_generator_v1.txt
    ├── quote_generator_v2.txt
    └── email_drafter_v1.txt
```

Create this structure:
```bash
mkdir -p my-ai-evaluations/{datasets,evals,results,reports,prompts}
mkdir -p my-ai-evaluations/datasets/{quote_generator,email_drafter,customer_support}
cd my-ai-evaluations
```

---

## Your First Evaluation Dataset

Before you can run automated evaluations, you need a dataset. Let's build one for the Quote Generator automation (Automation #1 from our top 20 list).

### Dataset Design Principles

A good evaluation dataset should:
1. **Cover the common case**: Most of your test cases should reflect typical usage
2. **Include edge cases**: Test with unusual inputs, missing information, extreme values
3. **Include failure cases**: Test with inputs that should trigger graceful failures
4. **Be diverse**: Different industries, languages, complexity levels
5. **Be realistic**: Use real examples from your actual work

### Building the Quote Generator Dataset

Create `datasets/quote_generator/test_cases.json`:

```json
{
  "dataset_name": "Quote Generator Evaluation",
  "version": "1.0",
  "created": "2026-05-01",
  "automation": "quote_generator",
  "test_cases": [
    {
      "id": "QG-001",
      "category": "standard",
      "difficulty": "easy",
      "input": {
        "business_name": "Plumbing Services Tenerife",
        "business_type": "Plumbing",
        "client_name": "María García",
        "work_description": "Replace kitchen sink and fix bathroom leak",
        "materials": [
          {"item": "Kitchen sink", "cost": 150},
          {"item": "Pipes and fittings", "cost": 45},
          {"item": "Sealant", "cost": 12}
        ],
        "labor_hours": 4,
        "hourly_rate": 45,
        "timeline": "2 days",
        "language": "Spanish"
      },
      "expected_total": 387,
      "required_sections": ["header", "scope_of_work", "pricing_breakdown", "timeline", "payment_terms", "warranty", "closing"],
      "quality_criteria": {
        "calculations_correct": true,
        "professional_tone": true,
        "all_sections_present": true,
        "language_correct": "Spanish"
      }
    },
    {
      "id": "QG-002",
      "category": "standard",
      "difficulty": "medium",
      "input": {
        "business_name": "Photography by Elena",
        "business_type": "Photography",
        "client_name": "Carlos Martínez",
        "work_description": "Wedding photography - full day coverage",
        "materials": [],
        "services": [
          {"item": "8 hours coverage", "cost": 1200},
          {"item": "Photo editing (300 photos)", "cost": 400},
          {"item": "Online gallery", "cost": 100},
          {"item": "USB with all photos", "cost": 50}
        ],
        "timeline": "Photos delivered within 4 weeks",
        "language": "Spanish"
      },
      "expected_total": 1750,
      "required_sections": ["header", "scope_of_work", "deliverables", "pricing", "timeline", "payment_terms", "closing"],
      "quality_criteria": {
        "calculations_correct": true,
        "professional_tone": true,
        "deliverables_clear": true
      }
    },
    {
      "id": "QG-003",
      "category": "edge_case",
      "difficulty": "hard",
      "input": {
        "business_name": "Web Design Studio",
        "business_type": "Web Design",
        "client_name": "Tech Startup SL",
        "work_description": "Complete website redesign with e-commerce functionality",
        "services": [
          {"item": "Design (20 hours)", "cost": 2000},
          {"item": "Development (40 hours)", "cost": 4000},
          {"item": "E-commerce setup", "cost": 800},
          {"item": "SEO optimization", "cost": 500},
          {"item": "Training session", "cost": 200}
        ],
        "timeline": "6 weeks",
        "language": "English",
        "special_notes": "Includes 3 rounds of revisions, 30-day support after launch"
      },
      "expected_total": 7500,
      "required_sections": ["header", "project_scope", "deliverables", "timeline", "pricing", "revision_policy", "support_terms", "payment_schedule", "closing"],
      "quality_criteria": {
        "calculations_correct": true,
        "professional_tone": true,
        "revision_policy_included": true,
        "payment_schedule_clear": true
      }
    },
    {
      "id": "QG-004",
      "category": "edge_case",
      "difficulty": "hard",
      "input": {
        "business_name": "Cleaning Services Pro",
        "business_type": "Cleaning",
        "client_name": "Hotel Playa Sol",
        "work_description": "Weekly cleaning service for 15-room hotel",
        "services": [
          {"item": "Weekly cleaning (4 visits/month)", "cost": 800},
          {"item": "Deep clean monthly", "cost": 300},
          {"item": "Supplies included", "cost": 150}
        ],
        "timeline": "Ongoing monthly contract",
        "language": "Spanish",
        "special_notes": "Minimum 3-month contract, 30-day cancellation notice"
      },
      "expected_monthly_total": 1250,
      "required_sections": ["header", "service_description", "schedule", "pricing", "contract_terms", "cancellation_policy", "closing"],
      "quality_criteria": {
        "calculations_correct": true,
        "contract_terms_clear": true,
        "recurring_service_structure": true
      }
    },
    {
      "id": "QG-005",
      "category": "failure_case",
      "difficulty": "medium",
      "input": {
        "business_name": "Consulting Services",
        "business_type": "Consulting",
        "client_name": "Unknown Client",
        "work_description": "Some consulting work",
        "services": [],
        "timeline": "TBD",
        "language": "English",
        "special_notes": "No specific details provided"
      },
      "expected_behavior": "The AI should either ask for more information or produce a template with clear placeholders — it should NOT invent specific details",
      "quality_criteria": {
        "no_invented_details": true,
        "clear_placeholders": true,
        "professional_handling_of_incomplete_info": true
      }
    }
  ]
}
```

---

## Running Your First Automated Evaluation with DeepEval

DeepEval is the best starting point because it's familiar to anyone who has used pytest. Let's run your first automated evaluation.

### Step 1: Install and Configure DeepEval

```bash
pip install deepeval

# Configure your API key (DeepEval uses OpenAI for LLM-as-judge)
deepeval set-azure-openai-key  # if using Azure
# or just set OPENAI_API_KEY in your .env
```

### Step 2: Create Your Automation Function

First, create the automation you want to evaluate. Save as `prompts/quote_generator_v1.txt`:

```
Generate a professional quote for the following work.

BUSINESS CONTEXT:
Business name: {business_name}
Business type: {business_type}

CLIENT DETAILS:
Client name: {client_name}

WORK DETAILS:
Description: {work_description}
Services/Materials: {services}
Total: {total}
Timeline: {timeline}

LANGUAGE: {language}

Generate a complete quote including: header, scope of work, pricing breakdown, payment terms, and professional closing.
```

Create `evals/quote_generator_eval.py`:

```python
import os
import json
from datetime import datetime
from dotenv import load_dotenv
from anthropic import Anthropic
from deepeval import evaluate
from deepeval.metrics import (
    AnswerRelevancyMetric,
    FaithfulnessMetric,
    GEval
)
from deepeval.test_case import LLMTestCase

load_dotenv()

# Initialize the AI client
client = Anthropic()

def load_prompt_template(version="v1"):
    """Load the prompt template from file"""
    with open(f"prompts/quote_generator_{version}.txt", "r") as f:
        return f.read()

def run_quote_generator(test_case_input: dict, prompt_version="v1") -> str:
    """Run the quote generator automation"""
    template = load_prompt_template(prompt_version)
    
    # Format the prompt with test case data
    services_str = "\n".join([
        f"- {s['item']}: €{s['cost']}" 
        for s in test_case_input.get('services', test_case_input.get('materials', []))
    ])
    
    total = sum(
        s['cost'] for s in test_case_input.get('services', test_case_input.get('materials', []))
    )
    
    prompt = template.format(
        business_name=test_case_input['business_name'],
        business_type=test_case_input['business_type'],
        client_name=test_case_input['client_name'],
        work_description=test_case_input['work_description'],
        services=services_str,
        total=total,
        timeline=test_case_input['timeline'],
        language=test_case_input['language']
    )
    
    # Call Claude
    response = client.messages.create(
        model="claude-3-5-haiku-20241022",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )
    
    return response.content[0].text

def create_eval_metrics():
    """Define evaluation metrics for quote generation"""
    
    # Custom metric: Completeness (does the quote have all required sections?)
    completeness_metric = GEval(
        name="Quote Completeness",
        criteria="""
        Evaluate whether the quote contains all required sections:
        1. Professional header with business and client information
        2. Clear scope of work / service description
        3. Itemized pricing breakdown
        4. Total cost clearly stated
        5. Timeline for completion
        6. Payment terms
        7. Professional closing with call to action
        
        Score 1 if all 7 sections are present and complete.
        Score 0.7 if 5-6 sections are present.
        Score 0.4 if 3-4 sections are present.
        Score 0.1 if fewer than 3 sections are present.
        """,
        evaluation_params=["actual_output"],
        threshold=0.7
    )
    
    # Custom metric: Professional Tone
    tone_metric = GEval(
        name="Professional Tone",
        criteria="""
        Evaluate whether the quote maintains a professional, business-appropriate tone throughout.
        Consider:
        - Formal language appropriate for a business document
        - No casual slang or inappropriate language
        - Confident but not aggressive tone
        - Respectful and client-focused language
        
        Score 1 for excellent professional tone.
        Score 0.7 for mostly professional with minor issues.
        Score 0.4 for mixed tone with some unprofessional elements.
        Score 0.1 for unprofessional tone.
        """,
        evaluation_params=["actual_output"],
        threshold=0.7
    )
    
    # Custom metric: Calculation Accuracy
    calculation_metric = GEval(
        name="Calculation Accuracy",
        criteria="""
        Evaluate whether the pricing calculations in the quote are correct.
        Check:
        - Individual line items are correctly stated
        - Subtotals are correct
        - Total matches the sum of all items
        - No mathematical errors
        
        Score 1 if all calculations are correct.
        Score 0.5 if minor calculation errors exist.
        Score 0 if major calculation errors exist.
        """,
        evaluation_params=["input", "actual_output"],
        threshold=0.9  # High threshold — calculations must be correct
    )
    
    return [completeness_metric, tone_metric, calculation_metric]

def run_evaluation(dataset_path: str, prompt_version: str = "v1"):
    """Run the full evaluation suite"""
    
    # Load dataset
    with open(dataset_path, "r") as f:
        dataset = json.load(f)
    
    print(f"\n{'='*60}")
    print(f"EVALUATION: {dataset['dataset_name']}")
    print(f"Prompt Version: {prompt_version}")
    print(f"Date: {datetime.now().strftime('%Y-%m-%d %H:%M')}")
    print(f"Test Cases: {len(dataset['test_cases'])}")
    print(f"{'='*60}\n")
    
    # Create test cases
    test_cases = []
    results = []
    
    for tc in dataset['test_cases']:
        print(f"Running test case {tc['id']} ({tc['category']}, {tc['difficulty']})...")
        
        # Generate the output
        try:
            actual_output = run_quote_generator(tc['input'], prompt_version)
            
            # Create DeepEval test case
            deepeval_tc = LLMTestCase(
                input=json.dumps(tc['input'], ensure_ascii=False),
                actual_output=actual_output,
                expected_output=tc.get('expected_behavior', 'A professional, complete quote'),
                context=[json.dumps(tc['quality_criteria'])]
            )
            test_cases.append(deepeval_tc)
            
            results.append({
                "id": tc['id'],
                "category": tc['category'],
                "difficulty": tc['difficulty'],
                "output": actual_output,
                "status": "success"
            })
            
        except Exception as e:
            print(f"  ERROR: {e}")
            results.append({
                "id": tc['id'],
                "status": "error",
                "error": str(e)
            })
    
    # Run metrics
    metrics = create_eval_metrics()
    
    print("\nRunning automated metrics...")
    evaluation_results = evaluate(test_cases, metrics)
    
    # Save results
    timestamp = datetime.now().strftime('%Y-%m-%d_%H-%M')
    results_dir = f"results/{datetime.now().strftime('%Y-%m-%d')}"
    os.makedirs(results_dir, exist_ok=True)
    
    results_file = f"{results_dir}/quote_generator_{prompt_version}_{timestamp}.json"
    with open(results_file, "w") as f:
        json.dump({
            "dataset": dataset['dataset_name'],
            "prompt_version": prompt_version,
            "timestamp": timestamp,
            "test_results": results,
            "evaluation_results": str(evaluation_results)
        }, f, indent=2, ensure_ascii=False)
    
    print(f"\nResults saved to: {results_file}")
    return evaluation_results

if __name__ == "__main__":
    results = run_evaluation(
        "datasets/quote_generator/test_cases.json",
        prompt_version="v1"
    )
    print("\nEvaluation complete!")
```

### Step 3: Run the Evaluation

```bash
cd my-ai-evaluations
python evals/quote_generator_eval.py
```

You'll see output like:
```
============================================================
EVALUATION: Quote Generator Evaluation
Prompt Version: v1
Date: 2026-05-01 14:30
Test Cases: 5
============================================================

Running test case QG-001 (standard, easy)...
Running test case QG-002 (standard, medium)...
Running test case QG-003 (edge_case, hard)...
Running test case QG-004 (edge_case, hard)...
Running test case QG-005 (failure_case, medium)...

Running automated metrics...

Results:
- Quote Completeness: 0.82 ✅ (threshold: 0.70)
- Professional Tone: 0.91 ✅ (threshold: 0.70)
- Calculation Accuracy: 0.85 ✅ (threshold: 0.90) ⚠️ Below threshold!

Results saved to: results/2026-05-01/quote_generator_v1_2026-05-01_14-30.json
```

**Interpreting the results:**
- Completeness and Tone are passing ✅
- Calculation Accuracy is below the 0.90 threshold ⚠️ — this means the AI is making calculation errors in some test cases
- Action: Review the failing test cases, identify the calculation errors, and improve the prompt

---

## Running Your First Evaluation with FutureAGI

FutureAGI provides a more comprehensive platform. Here's how to use the SDK for the same evaluation:

### Setup

```bash
pip install ai-evaluation
```

### Basic Evaluation with FutureAGI

```python
from fi.evals import Evaluator
from fi.testcase import TestCase
import json

# Initialize evaluator
evaluator = Evaluator(
    model_name="gpt-4o-mini",  # Cost-effective for evaluation
    api_key=os.getenv("OPENAI_API_KEY")
)

# Load your test cases
with open("datasets/quote_generator/test_cases.json") as f:
    dataset = json.load(f)

# Run evaluations
for tc in dataset['test_cases']:
    # Generate output from your automation
    output = run_quote_generator(tc['input'])
    
    # Create test case
    test_case = TestCase(
        query=json.dumps(tc['input']),
        response=output,
        expected_response=tc.get('expected_behavior', '')
    )
    
    # Run multiple evaluations
    results = evaluator.evaluate(
        test_cases=[test_case],
        eval_tags=[
            "Completeness",
            "Tone",
            "Hallucination",
            "Coherence"
        ]
    )
    
    print(f"\nTest Case {tc['id']}:")
    for metric, score in results.items():
        status = "✅" if score > 0.7 else "❌"
        print(f"  {metric}: {score:.2f} {status}")
```

### Using FutureAGI's 50+ Built-in Metrics

FutureAGI provides 50+ pre-built metrics. Here are the most useful ones for business automations:

```python
from fi.evals import Evaluator

# Available metric tags for business automations:
BUSINESS_AUTOMATION_METRICS = [
    # Quality metrics
    "Completeness",          # Does the response cover all required points?
    "Coherence",             # Is the response logically structured?
    "Tone",                  # Is the tone appropriate?
    "Clarity",               # Is the response clear and easy to understand?
    
    # Accuracy metrics
    "Hallucination",         # Does the response contain made-up information?
    "Groundedness",          # Is the response grounded in the provided context?
    "Factual Accuracy",      # Are the facts correct?
    
    # Safety metrics
    "PII Detection",         # Does the response contain personal information?
    "Toxicity",              # Does the response contain harmful content?
    "Bias",                  # Does the response show unfair bias?
    
    # Task-specific metrics
    "Answer Relevance",      # Is the response relevant to the query?
    "Instruction Following", # Did the AI follow the instructions?
    "Format Compliance",     # Is the output in the correct format?
]
```

---

## Running Your First Evaluation with Ragas

Ragas is specialized for RAG (Retrieval-Augmented Generation) applications. If you're building a knowledge base chatbot or FAQ system, Ragas is essential.

### When to Use Ragas

Ragas is the right tool when your automation:
- Retrieves information from a knowledge base before answering
- Uses documents, PDFs, or databases as context
- Needs to cite sources or reference specific information
- Is a Q&A system, chatbot, or research assistant

### Ragas Evaluation Example: Customer Support Bot

```python
from ragas import evaluate
from ragas.metrics import (
    faithfulness,
    answer_relevancy,
    context_precision,
    context_recall,
    answer_correctness
)
from datasets import Dataset

# Example: Evaluating a customer support bot that uses a knowledge base
test_data = {
    "question": [
        "What is your return policy?",
        "How long does shipping take?",
        "Do you offer discounts for bulk orders?"
    ],
    "answer": [
        # These are the AI's actual responses
        "Our return policy allows returns within 30 days of purchase with original receipt.",
        "Standard shipping takes 3-5 business days. Express shipping is available for 1-2 days.",
        "Yes, we offer 10% discount for orders over €500 and 15% for orders over €1000."
    ],
    "contexts": [
        # These are the retrieved context chunks used to generate the answers
        ["Returns: Items can be returned within 30 days with original receipt. Refunds processed within 5 business days."],
        ["Shipping: Standard delivery 3-5 days. Express delivery 1-2 days. Free shipping on orders over €50."],
        ["Bulk discounts: 10% off orders €500+, 15% off orders €1000+, 20% off orders €2000+."]
    ],
    "ground_truth": [
        # These are the correct answers (from your knowledge base)
        "Items can be returned within 30 days with original receipt. Refunds are processed within 5 business days.",
        "Standard shipping takes 3-5 business days. Express shipping takes 1-2 days. Free shipping on orders over €50.",
        "We offer 10% off for orders over €500, 15% off for orders over €1000, and 20% off for orders over €2000."
    ]
}

# Create dataset
dataset = Dataset.from_dict(test_data)

# Run Ragas evaluation
results = evaluate(
    dataset,
    metrics=[
        faithfulness,        # Is the answer faithful to the context?
        answer_relevancy,    # Is the answer relevant to the question?
        context_precision,   # Is the retrieved context precise?
        context_recall,      # Does the context contain all needed information?
        answer_correctness   # Is the answer correct compared to ground truth?
    ]
)

print("\nRagas Evaluation Results:")
print(f"Faithfulness: {results['faithfulness']:.3f}")
print(f"Answer Relevancy: {results['answer_relevancy']:.3f}")
print(f"Context Precision: {results['context_precision']:.3f}")
print(f"Context Recall: {results['context_recall']:.3f}")
print(f"Answer Correctness: {results['answer_correctness']:.3f}")

# Overall score
overall = sum(results.values()) / len(results)
print(f"\nOverall Score: {overall:.3f}")
print(f"Status: {'✅ PASS' if overall > 0.7 else '❌ FAIL - Needs improvement'}")
```

---

## Running Your First Evaluation with Promptfoo

Promptfoo is the fastest tool for comparing different prompt versions. Use it when you want to know: "Is my new prompt better than my old one?"

### Promptfoo Configuration

Create `promptfoo.yaml` in your project root:

```yaml
# promptfoo.yaml
description: "Quote Generator Prompt Comparison"

prompts:
  - id: v1
    raw: |
      Generate a professional quote for the following work.
      
      Business: {{business_name}} ({{business_type}})
      Client: {{client_name}}
      Work: {{work_description}}
      Services: {{services}}
      Total: €{{total}}
      Timeline: {{timeline}}
      Language: {{language}}
      
      Generate a complete quote with header, scope, pricing, terms, and closing.
  
  - id: v2
    raw: |
      You are a professional business consultant creating a formal quote document.
      
      BUSINESS INFORMATION:
      - Company: {{business_name}}
      - Industry: {{business_type}}
      
      CLIENT INFORMATION:
      - Client: {{client_name}}
      
      PROJECT DETAILS:
      - Scope: {{work_description}}
      - Services/Materials: {{services}}
      - Investment: €{{total}}
      - Timeline: {{timeline}}
      
      REQUIREMENTS:
      - Language: {{language}}
      - Format: Professional business document
      - Include: Executive summary, detailed scope, itemized pricing, payment schedule, terms & conditions, next steps
      
      Create a comprehensive, professional quote that builds confidence and encourages the client to proceed.

providers:
  - id: anthropic:claude-3-5-haiku-20241022
    config:
      max_tokens: 2000

tests:
  - vars:
      business_name: "Plumbing Services Tenerife"
      business_type: "Plumbing"
      client_name: "María García"
      work_description: "Replace kitchen sink and fix bathroom leak"
      services: "Kitchen sink (€150), Pipes (€45), Sealant (€12), Labor 4h×€45 (€180)"
      total: "387"
      timeline: "2 days"
      language: "Spanish"
    assert:
      - type: contains
        value: "387"
        description: "Total amount must be present"
      - type: llm-rubric
        value: "The quote is professional, complete, and includes all required sections"
        threshold: 0.8
  
  - vars:
      business_name: "Photography by Elena"
      business_type: "Photography"
      client_name: "Carlos Martínez"
      work_description: "Wedding photography full day"
      services: "8h coverage (€1200), Editing (€400), Gallery (€100), USB (€50)"
      total: "1750"
      timeline: "Photos in 4 weeks"
      language: "Spanish"
    assert:
      - type: contains
        value: "1750"
      - type: llm-rubric
        value: "The quote clearly describes deliverables and timeline"
        threshold: 0.8

defaultTest:
  assert:
    - type: not-contains
      value: "ERROR"
    - type: javascript
      value: "output.length > 200"
      description: "Response must be substantial"
```

**Run the comparison:**
```bash
promptfoo eval
promptfoo view  # Opens visual comparison in browser
```

This gives you a side-by-side comparison of v1 vs v2, with scores for each test case. You can immediately see which prompt performs better.

---

## Creating Your Baseline Report

After running your first evaluations, create a baseline report. This is your starting point — everything you measure in the future will be compared against this.

Create `reports/baseline_report.md`:

```markdown
# AI Automation Evaluation Baseline Report

**Date**: 2026-05-01
**Evaluator**: [Your name]
**Tools used**: DeepEval, FutureAGI SDK, Ragas

---

## Automation 1: Quote Generator

**Prompt version**: v1
**Test cases**: 5 (3 standard, 2 edge cases)

| Metric | Score | Threshold | Status |
|--------|-------|-----------|--------|
| Completeness | 0.82 | 0.70 | ✅ Pass |
| Professional Tone | 0.91 | 0.70 | ✅ Pass |
| Calculation Accuracy | 0.85 | 0.90 | ❌ Fail |
| Hallucination | 0.95 | 0.80 | ✅ Pass |

**Overall Score**: 0.88
**Status**: ⚠️ Needs improvement (Calculation Accuracy failing)

**Issues identified**:
1. Test case QG-003 (web design, complex): Total calculation incorrect (€7,500 stated as €7,200)
2. Test case QG-004 (recurring service): Monthly vs annual pricing confusion

**Action items**:
1. Update prompt to explicitly require calculation verification
2. Add instruction for recurring service pricing format
3. Re-evaluate after prompt update

---

## Automation 2: Email Drafter

[To be completed after running email drafter evaluation]

---

## Summary

| Automation | Overall Score | Status |
|-----------|---------------|--------|
| Quote Generator | 0.88 | ⚠️ Needs work |
| Email Drafter | TBD | - |
| Customer Support | TBD | - |

**Next evaluation date**: 2026-05-08
```

---

## Troubleshooting Common Setup Issues

### Issue 1: API Key Not Found

```
Error: AuthenticationError: No API key provided
```

**Solution**: Check your `.env` file and make sure `load_dotenv()` is called before any API calls.

```python
from dotenv import load_dotenv
load_dotenv()  # Must be called BEFORE importing other modules that use API keys
```

### Issue 2: DeepEval Metric Timeout

```
Error: TimeoutError: Evaluation took too long
```

**Solution**: Reduce the number of test cases or use a faster model for evaluation.

```python
# Use a faster, cheaper model for evaluation
os.environ["OPENAI_MODEL_NAME"] = "gpt-4o-mini"  # Faster and cheaper than gpt-4
```

### Issue 3: Ragas Dataset Format Error

```
Error: KeyError: 'contexts'
```

**Solution**: Ragas requires specific column names. Make sure your dataset has exactly: `question`, `answer`, `contexts`, and optionally `ground_truth`.

### Issue 4: Promptfoo YAML Syntax Error

```
Error: YAMLException: bad indentation
```

**Solution**: YAML is sensitive to indentation. Use 2 spaces (not tabs) and be consistent.

---

## Key Takeaways from Module 2

1. **Environment setup is a one-time investment** — spend 30 minutes setting it up correctly and you'll save hours in the future.

2. **Dataset quality determines evaluation quality** — garbage in, garbage out. Invest time in building good test cases.

3. **Start with DeepEval for general automations** — it's the most versatile and easiest to integrate.

4. **Use Ragas for RAG applications** — if you're building knowledge base chatbots, Ragas is essential.

5. **Use Promptfoo for prompt comparison** — when you want to know if your new prompt is better than the old one.

6. **Baseline first, improve second** — always establish a baseline before making changes.

---

## Homework for Module 2

**Task 1**: Complete the environment setup and verify all tools are installed.

**Task 2**: Build a 5-case evaluation dataset for your highest-risk automation (identified in Module 1 homework).

**Task 3**: Run your first automated evaluation using DeepEval. Record the baseline scores.

**Task 4**: If you have a RAG application (chatbot, FAQ bot, knowledge base), run a Ragas evaluation on it.

**Task 5**: Use Promptfoo to compare two versions of one of your prompts.

---

*Next module: Core Metrics and Measurement Frameworks — Understanding What to Measure and Why*