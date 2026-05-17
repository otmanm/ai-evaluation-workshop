# ⚡ Promptfoo — Rapid Prompt Testing and A/B Comparison

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 09 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~45 minutes | **Words**: ~7,000
> **Prerequisites**: Modules 01-08 completed

---

## What Promptfoo Does That Other Tools Don't

Promptfoo answers one specific question that other evaluation tools struggle with: **"Is my new prompt better than my old one?"**

This sounds simple, but it's surprisingly hard to answer systematically:
- You can't just "feel" if one prompt is better
- Manual comparison doesn't scale
- A/B testing in production is risky
- Other eval tools focus on absolute quality, not relative comparison

Promptfoo is built specifically for prompt comparison. It runs multiple prompt versions against the same test cases, scores each version, and shows you a visual comparison — so you can make data-driven decisions about which prompt to use.

---

## Installation and Setup

```bash
# Install via npm
npm install -g promptfoo

# Verify installation
promptfoo --version

# Initialize a new project
mkdir my-prompt-tests
cd my-prompt-tests
promptfoo init
```

This creates a `promptfooconfig.yaml` file — the heart of Promptfoo.

---

## Your First Promptfoo Configuration

```yaml
# promptfooconfig.yaml
description: "Quote Generator Prompt Comparison"

# The prompts to compare
prompts:
  - id: v1-basic
    raw: |
      Generate a professional quote for:
      Business: {{business_name}}
      Client: {{client_name}}
      Work: {{work_description}}
      Total: €{{total}}
      Language: {{language}}
      
      Include: header, scope, pricing, terms, closing.
  
  - id: v2-detailed
    raw: |
      You are a professional business consultant creating a formal quote document.
      
      BUSINESS INFORMATION:
      - Company: {{business_name}}
      - Industry: {{business_type}}
      
      CLIENT INFORMATION:
      - Client: {{client_name}}
      
      PROJECT DETAILS:
      - Scope: {{work_description}}
      - Investment: €{{total}}
      - Timeline: {{timeline}}
      
      REQUIREMENTS:
      - Language: {{language}}
      - Format: Professional business document
      - Include: Executive summary, detailed scope, itemized pricing, 
                payment schedule, terms & conditions, next steps
      
      Create a comprehensive, professional quote that builds confidence 
      and encourages the client to proceed.

# The LLM provider to use
providers:
  - id: anthropic:claude-3-5-haiku-20241022
    config:
      max_tokens: 2000
      temperature: 0.3

# Test cases
tests:
  - description: "Standard plumbing quote in Spanish"
    vars:
      business_name: "Plumbing Services Tenerife"
      business_type: "Plumbing"
      client_name: "María García"
      work_description: "Kitchen sink replacement and bathroom leak repair"
      total: "387"
      timeline: "2 days"
      language: "Spanish"
    assert:
      - type: contains
        value: "387"
        description: "Total amount must be present"
      - type: llm-rubric
        value: "The quote is professional, complete, and includes all required sections (header, scope, pricing, terms, closing)"
        threshold: 0.8
  
  - description: "Photography quote in Spanish"
    vars:
      business_name: "Photography by Elena"
      business_type: "Photography"
      client_name: "Carlos Martínez"
      work_description: "Wedding photography - full day coverage"
      total: "1750"
      timeline: "Photos delivered in 4 weeks"
      language: "Spanish"
    assert:
      - type: contains
        value: "1750"
      - type: llm-rubric
        value: "The quote clearly describes deliverables and timeline"
        threshold: 0.8
  
  - description: "IT consulting quote in English"
    vars:
      business_name: "Tech Consulting SL"
      business_type: "IT Consulting"
      client_name: "Startup Corp"
      work_description: "Website redesign with e-commerce"
      total: "7500"
      timeline: "6 weeks"
      language: "English"
    assert:
      - type: contains
        value: "7500"
      - type: llm-rubric
        value: "The quote is appropriate for a complex IT project"
        threshold: 0.8

# Default assertions applied to all tests
defaultTest:
  assert:
    - type: not-contains
      value: "ERROR"
      description: "Response must not contain errors"
    - type: javascript
      value: "output.length > 300"
      description: "Response must be substantial (>300 chars)"
    - type: javascript
      value: "!output.includes('[INSERT')"
      description: "Response must not have unfilled placeholders"
```

---

## Running the Comparison

```bash
# Run the evaluation
promptfoo eval

# Open the visual comparison
promptfoo view
```

This opens a web interface showing:
- Side-by-side comparison of v1 vs v2
- Pass/fail status for each assertion
- LLM-as-judge scores
- Cost comparison
- Latency comparison

### Interpreting the Results

```
Evaluation Results:
==================

Test 1: Standard plumbing quote in Spanish
  v1-basic:    ✅ Pass (score: 0.72)
  v2-detailed: ✅ Pass (score: 0.91) ← Winner

Test 2: Photography quote in Spanish
  v1-basic:    ✅ Pass (score: 0.68)
  v2-detailed: ✅ Pass (score: 0.88) ← Winner

Test 3: IT consulting quote in English
  v1-basic:    ❌ Fail (score: 0.61) — Missing sections
  v2-detailed: ✅ Pass (score: 0.87) ← Winner

Summary:
  v1-basic:    2/3 pass, avg score: 0.67
  v2-detailed: 3/3 pass, avg score: 0.89

Winner: v2-detailed (+0.22 improvement)
```

**Decision**: Deploy v2-detailed. It's better on all 3 test cases.

---

## Advanced Promptfoo Configuration

### Multiple Providers

Compare the same prompt across different models:

```yaml
providers:
  - id: anthropic:claude-3-5-haiku-20241022
    label: "Claude Haiku (fast)"
  - id: anthropic:claude-3-5-sonnet-20241022
    label: "Claude Sonnet (quality)"
  - id: openai:gpt-4o-mini
    label: "GPT-4o Mini (cheap)"
```

This answers: "Which model gives the best results for this prompt?"

### Custom Scoring Functions

```yaml
tests:
  - vars:
      business_name: "Test Business"
      total: "387"
    assert:
      # Check that the total is mathematically correct
      - type: javascript
        value: |
          const total = 387;
          const matches = output.match(/€(\d+(?:\.\d{2})?)/g);
          if (!matches) return false;
          const amounts = matches.map(m => parseFloat(m.replace('€', '')));
          return amounts.includes(total);
        description: "Total €387 must appear in the quote"
      
      # Check language
      - type: javascript
        value: |
          const spanishWords = ['cliente', 'presupuesto', 'trabajo', 'total'];
          return spanishWords.some(word => output.toLowerCase().includes(word));
        description: "Quote must be in Spanish"
      
      # Check completeness using LLM judge
      - type: llm-rubric
        value: |
          The quote must contain all 7 required sections:
          1. Professional header
          2. Client information
          3. Scope of work
          4. Itemized pricing
          5. Total cost
          6. Payment terms
          7. Professional closing
          
          Score 1.0 if all 7 present, 0.7 if 5-6, 0.4 if 3-4, 0.1 if fewer.
        threshold: 0.8
```

### Promptfoo for All 20 Automations

Create a separate config file for each automation:

```bash
# File structure
prompt-tests/
├── quote_generator.yaml
├── email_drafter.yaml
├── customer_support.yaml
├── content_calendar.yaml
├── competitor_analysis.yaml
└── ... (one per automation)
```

**Run all evaluations:**
```bash
# Run all configs
for config in prompt-tests/*.yaml; do
    echo "Running: $config"
    promptfoo eval --config $config
done
```

---

## Promptfoo in CI/CD

```yaml
# .github/workflows/prompt-tests.yml
name: Prompt A/B Tests

on:
  push:
    paths:
      - 'prompts/**'

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Install Promptfoo
        run: npm install -g promptfoo
      
      - name: Run prompt tests
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          promptfoo eval --config prompt-tests/quote_generator.yaml
          promptfoo eval --config prompt-tests/email_drafter.yaml
      
      - name: Check results
        run: |
          # Fail if any test has score below 0.75
          promptfoo eval --config prompt-tests/ --fail-threshold 0.75
```

---

## Promptfoo vs Other Tools: Decision Guide

| Use Case | Use Promptfoo | Use DeepEval | Use FutureAGI |
|----------|--------------|--------------|---------------|
| Compare prompt v1 vs v2 | ✅ Best | ❌ Not designed for this | ❌ Not designed for this |
| A/B test across models | ✅ Best | ❌ | ❌ |
| Visual comparison UI | ✅ Best | ❌ | ✅ |
| pytest integration | ❌ | ✅ Best | ❌ |
| Production monitoring | ❌ | ❌ | ✅ Best |
| Simulation | ❌ | ❌ | ✅ Best |
| Guardrails | ❌ | ❌ | ✅ Best |

**The rule**: Use Promptfoo when you're deciding between prompt versions. Use DeepEval for ongoing testing. Use FutureAGI for production monitoring.

---

## Key Takeaways from Module 9

1. **Promptfoo answers "which prompt is better?"** — The specific question other tools don't answer well.

2. **YAML configuration** — Simple, readable, version-controllable configuration.

3. **Visual comparison** — The web UI makes it easy to see differences at a glance.

4. **Multi-provider comparison** — Test the same prompt across Claude, GPT-4, and others.

5. **CI/CD integration** — Block deployments when new prompts score below threshold.

---

*Next module: Building Evaluation Datasets — Creating Test Cases That Actually Test What Matters*