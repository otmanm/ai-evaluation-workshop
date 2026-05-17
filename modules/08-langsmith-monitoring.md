# 📊 LangSmith — Integrated Monitoring and Evaluation for LangChain Applications

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 08 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: Modules 01-07 completed

---

## What Is LangSmith and Why Does It Matter?

LangSmith is Anthropic's (via LangChain) integrated platform for monitoring, evaluating, and debugging LLM applications. If you're using LangChain, LangGraph, or LangFlow, LangSmith is the most natural monitoring solution.

**What makes LangSmith unique:**
- **Zero-config tracing**: Add 2 environment variables and every LLM call is traced
- **Production monitoring**: Real-time dashboards for latency, cost, and quality
- **Dataset management**: Store and version your evaluation datasets
- **Human feedback**: Collect and track human ratings on outputs
- **Experiment tracking**: Compare different prompt versions systematically

**When to use LangSmith vs FutureAGI:**
- Use LangSmith for: LangChain/LangGraph applications, development debugging, team collaboration
- Use FutureAGI for: Complete lifecycle (simulate → evaluate → protect → monitor → optimize), non-LangChain apps, simulation

They complement each other — many teams use both.

---

## Setting Up LangSmith

### Step 1: Create an Account

1. Go to smith.langchain.com
2. Sign up for free (generous free tier)
3. Create a project: "my-business-automations"
4. Get your API key from Settings → API Keys

### Step 2: Configure Environment

```bash
# Add to your .env file
LANGCHAIN_API_KEY=ls__your-api-key-here
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=my-business-automations
LANGCHAIN_ENDPOINT=https://api.smith.langchain.com
```

```python
# Load in Python
from dotenv import load_dotenv
load_dotenv()

# Verify configuration
import os
print("LangSmith configured:", bool(os.getenv("LANGCHAIN_API_KEY")))
```

### Step 3: Instrument Your Automations

```python
# That's it! With the environment variables set,
# all LangChain/LangGraph calls are automatically traced.

from langchain_anthropic import ChatAnthropic
from langchain_core.messages import HumanMessage

llm = ChatAnthropic(model="claude-3-5-haiku-20241022")

# This call is now automatically traced in LangSmith
response = llm.invoke([HumanMessage(content="Generate a quote for bathroom renovation")])

# Go to smith.langchain.com to see the trace!
```

---

## Understanding LangSmith Traces

Every traced call creates a "run" in LangSmith with:

**Inputs**: What was sent to the LLM
**Outputs**: What the LLM returned
**Latency**: How long it took
**Token usage**: Input tokens, output tokens, total
**Cost**: Estimated cost in USD
**Errors**: Any exceptions that occurred

### Viewing Traces

1. Go to smith.langchain.com
2. Select your project
3. Click "Traces" in the left sidebar
4. You'll see all your LLM calls listed

For each trace, you can see:
- The full prompt that was sent
- The complete response
- Token counts and cost
- Latency breakdown
- Any child runs (for multi-step workflows)

### LangGraph Traces

LangGraph traces are especially powerful because they show the entire graph execution:

```
Run: quote_generator_workflow
├── Node: scope_analyzer (0.8s, 450 tokens)
│   ├── Input: {task: "bathroom renovation..."}
│   └── Output: {scope_analysis: "Work includes..."}
├── Node: pricing_calculator (0.6s, 380 tokens)
│   ├── Input: {scope_analysis: "Work includes..."}
│   └── Output: {pricing: "Materials: €207, Labor: €180..."}
├── Node: quote_formatter (1.2s, 620 tokens)
│   ├── Input: {pricing: "Materials: €207..."}
│   └── Output: {draft_quote: "QUOTE #001..."}
└── Node: quality_reviewer (0.5s, 290 tokens)
    ├── Input: {draft_quote: "QUOTE #001..."}
    └── Output: {approved: true}
```

This makes debugging trivial — you can see exactly where a workflow went wrong.

---

## Dataset Management

LangSmith's dataset management lets you build and version evaluation datasets directly from production traces.

### Creating a Dataset from Scratch

```python
from langsmith import Client

client = Client()

# Create a dataset
dataset = client.create_dataset(
    dataset_name="Quote Generator Evaluation",
    description="Test cases for the quote generator automation"
)

# Add examples
examples = [
    {
        "inputs": {
            "business_name": "Plumbing Services Tenerife",
            "client_name": "María García",
            "work_description": "Kitchen sink replacement",
            "services": "Sink €150, Pipes €45, Sealant €12, Labor 4h×€45",
            "total": "387",
            "language": "Spanish"
        },
        "outputs": {
            "expected_total": "387",
            "expected_language": "Spanish",
            "expected_sections": ["header", "scope", "pricing", "terms", "closing"]
        }
    },
    # Add more examples...
]

client.create_examples(
    inputs=[e["inputs"] for e in examples],
    outputs=[e["outputs"] for e in examples],
    dataset_id=dataset.id
)

print(f"Dataset created: {dataset.id}")
```

### Creating a Dataset from Production Traces

```python
# Filter production traces to find good examples
runs = client.list_runs(
    project_name="my-business-automations",
    run_type="chain",
    filter='eq(name, "quote_generator")',
    limit=100
)

# Add high-quality runs to the dataset
for run in runs:
    if run.feedback_stats and run.feedback_stats.get("score", 0) >= 4:
        client.create_example(
            inputs=run.inputs,
            outputs=run.outputs,
            dataset_id=dataset.id
        )

print("Dataset populated from production traces")
```

---

## Running Evaluations with LangSmith

### Basic Evaluation

```python
from langsmith import Client
from langsmith.evaluation import evaluate, LangChainStringEvaluator

client = Client()

# Define the function to evaluate
def run_quote_generator(inputs: dict) -> dict:
    """Run the quote generator and return the output"""
    output = quote_generator_app.invoke(inputs)
    return {"output": output.get("final_quote", "")}

# Define evaluators
evaluators = [
    LangChainStringEvaluator(
        "criteria",
        config={
            "criteria": {
                "completeness": "Does the quote include all required sections: header, scope, pricing, timeline, payment terms, closing?",
                "professional_tone": "Is the tone professional and appropriate for a business document?",
                "calculation_accuracy": "Are all pricing calculations correct?"
            }
        }
    )
]

# Run evaluation
results = evaluate(
    run_quote_generator,
    data="Quote Generator Evaluation",  # Dataset name
    evaluators=evaluators,
    experiment_prefix="quote-generator-v1"
)

print(f"Evaluation complete: {results.experiment_name}")
```

### Custom Evaluator

```python
from langsmith.evaluation import run_evaluator

@run_evaluator
def check_total_accuracy(run, example) -> dict:
    """Custom evaluator: Check if the total in the quote matches expected"""
    import re
    
    output = run.outputs.get("output", "")
    expected_total = example.outputs.get("expected_total", "")
    
    # Find all currency amounts in the output
    amounts = re.findall(r'€(\d+(?:\.\d{2})?)', output)
    
    if expected_total in amounts:
        return {"key": "total_accuracy", "score": 1.0, "comment": "Total matches expected"}
    else:
        return {
            "key": "total_accuracy",
            "score": 0.0,
            "comment": f"Expected €{expected_total}, found {amounts}"
        }

# Use in evaluation
results = evaluate(
    run_quote_generator,
    data="Quote Generator Evaluation",
    evaluators=[check_total_accuracy],
    experiment_prefix="quote-generator-v1"
)
```

---

## Human Feedback Collection

LangSmith makes it easy to collect human ratings on your automations.

### Adding Feedback via API

```python
from langsmith import Client

client = Client()

# After running an automation, collect feedback
def run_and_collect_feedback(task: str, user_id: str) -> str:
    """Run automation and collect user feedback"""
    
    # Run the automation with tracing
    with client.trace(
        name="quote_generator",
        project_name="my-business-automations",
        inputs={"task": task}
    ) as run:
        output = run_quote_generator({"task": task})
        run.end(outputs={"output": output})
    
    # Collect feedback (in production, this comes from UI)
    user_rating = get_user_rating()  # 1-5 stars
    user_comment = get_user_comment()  # Optional text
    
    # Log feedback to LangSmith
    client.create_feedback(
        run_id=run.id,
        key="user_rating",
        score=user_rating / 5.0,  # Normalize to 0-1
        comment=user_comment
    )
    
    return output

# Batch feedback for evaluation
def rate_evaluation_results(experiment_name: str):
    """Rate evaluation results for a specific experiment"""
    
    runs = client.list_runs(
        project_name="my-business-automations",
        filter=f'eq(extra.metadata.experiment, "{experiment_name}")'
    )
    
    for run in runs:
        # In production, show to human reviewer
        print(f"\nRun: {run.id}")
        print(f"Input: {run.inputs}")
        print(f"Output: {run.outputs}")
        
        rating = float(input("Rate 0-1: "))
        comment = input("Comment: ")
        
        client.create_feedback(
            run_id=run.id,
            key="human_rating",
            score=rating,
            comment=comment
        )
```

---

## LangSmith Dashboards and Monitoring

### Setting Up Monitoring Dashboards

1. Go to smith.langchain.com
2. Select your project
3. Click "Dashboards" in the left sidebar
4. Create a new dashboard

**Recommended dashboards for business automations:**

**Dashboard 1: Quality Overview**
- Average score by automation type
- Score trend over time
- Failing runs percentage

**Dashboard 2: Performance**
- Average latency by automation
- P95 latency trend
- Token usage by automation

**Dashboard 3: Cost**
- Daily cost by automation
- Cost per run trend
- Cost by model

### Setting Up Alerts

```python
# Configure alerts via API
from langsmith import Client

client = Client()

# Alert when error rate exceeds 5%
client.create_alert(
    project_name="my-business-automations",
    name="High Error Rate",
    condition={
        "metric": "error_rate",
        "threshold": 0.05,
        "window": "1h"
    },
    notification_channels=["email"]
)

# Alert when latency exceeds 10 seconds
client.create_alert(
    project_name="my-business-automations",
    name="High Latency",
    condition={
        "metric": "p95_latency",
        "threshold": 10000,  # milliseconds
        "window": "1h"
    },
    notification_channels=["slack"]
)
```

---

## LangSmith for the Top 20 Automations

### Tracing Configuration Per Automation

```python
import os
from contextlib import contextmanager
from langsmith import Client

client = Client()

@contextmanager
def trace_automation(automation_name: str, inputs: dict):
    """Context manager for tracing any automation"""
    with client.trace(
        name=automation_name,
        project_name="business-automations",
        inputs=inputs,
        tags=[automation_name, "production"]
    ) as run:
        yield run

# Usage
with trace_automation("quote_generator", {"task": "bathroom renovation quote"}) as run:
    output = run_quote_generator({"task": "bathroom renovation quote"})
    run.end(outputs={"output": output})
```

### Experiment Tracking for Prompt Versions

```python
# Compare v1 vs v2 of your quote generator prompt
results_v1 = evaluate(
    lambda x: run_quote_generator_v1(x),
    data="Quote Generator Evaluation",
    evaluators=evaluators,
    experiment_prefix="quote-generator-v1"
)

results_v2 = evaluate(
    lambda x: run_quote_generator_v2(x),
    data="Quote Generator Evaluation",
    evaluators=evaluators,
    experiment_prefix="quote-generator-v2"
)

# Compare in LangSmith UI:
# Experiments → Select both → Compare
```

---

## Key Takeaways from Module 8

1. **Zero-config tracing** — Two environment variables and every LangChain call is traced.

2. **Production monitoring** — LangSmith shows you what's happening in production in real-time.

3. **Dataset management** — Build evaluation datasets from production traces. Real examples are better than synthetic ones.

4. **Human feedback loop** — Collect ratings from users and reviewers to improve evaluation quality.

5. **Experiment tracking** — Compare prompt versions systematically. Know if v2 is actually better than v1.

---

*Next module: Promptfoo — Rapid Prompt Testing and A/B Comparison*