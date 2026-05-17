# 🎨 Content Automation Evaluations — Deep Dives for Automations 11-15

> **Series**: AI Evaluation & Testing Mastery Workshop | **File**: 13 of 20
> **Level**: Intermediate | **Audience**: All workshop participants
> **Reading time**: ~50 minutes | **Words**: ~7,500
> **Prerequisites**: Modules 01-12 completed

---

## Content Automations: Quality Through Creativity and Consistency

Content automations (social media, blog posts, marketing copy, video scripts, newsletters) require evaluation approaches that balance creativity with consistency. The key challenge: content quality is more subjective than documentation quality, but it's still measurable.

The key qualities for content:
- **Brand voice**: Does it sound like the brand?
- **Platform optimization**: Is it appropriate for the platform?
- **Engagement potential**: Will it resonate with the audience?
- **Accuracy**: Are any factual claims correct?
- **Originality**: Is it fresh, not generic?

---

## Automation 11: Social Media Content Calendar

### Social Media Evaluation Metrics

```python
SOCIAL_MEDIA_EVAL_STACK = {
    "brand_voice_consistency": GEval(
        name="Brand Voice Consistency",
        criteria="""Evaluate brand voice consistency across all posts:
        - Consistent tone throughout (professional, casual, inspirational, etc.)
        - Consistent vocabulary and style
        - Aligns with specified brand guidelines
        - Not generic or templated-sounding
        
        Score: 1.0=excellent consistency, 0.7=mostly consistent, 0.4=inconsistent, 0.1=very inconsistent""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "platform_optimization": GEval(
        name="Platform Optimization",
        criteria="""Evaluate platform-specific optimization:
        
        LinkedIn: Professional tone, 150-300 words, 3-5 hashtags, insights-focused
        Twitter/X: Under 280 chars, punchy, 1-2 hashtags, conversational
        Instagram: Visual-focused, emotional, 100-150 words, 5-10 hashtags
        
        Score: 1.0=perfectly optimized for each platform, 0.7=mostly optimized, 0.4=generic""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "content_variety": GEval(
        name="Content Variety",
        criteria="""Evaluate variety across the content calendar:
        - Different content types (educational, promotional, engagement, personal)
        - Different topics within the theme
        - Different formats (questions, statements, lists, stories)
        - Not repetitive
        
        Score: 1.0=excellent variety, 0.7=good variety, 0.4=some repetition, 0.1=very repetitive""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    ),
    
    "cta_presence": GEval(
        name="CTA Presence",
        criteria="""Evaluate whether posts have appropriate calls to action:
        - Engagement posts: Ask a question or invite comments
        - Promotional posts: Clear CTA (visit, download, book)
        - Educational posts: Invite to share or save
        
        Score: 1.0=all posts have appropriate CTAs, 0.7=most do, 0.4=some do, 0.1=few do""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.70
    )
}
```

### Social Media Test Cases

```python
SOCIAL_MEDIA_TEST_CASES = [
    {
        "id": "SM-STD-001",
        "description": "2-week calendar for AI consulting firm",
        "input": {
            "brand_name": "Otman Mechbal - AI Consultant",
            "industry": "AI Consulting",
            "audience": "Business executives in Spain",
            "tone": "Professional but approachable",
            "period": "2 weeks",
            "platforms": ["LinkedIn", "Twitter/X"]
        },
        "assertions": [
            {"type": "contains_platform", "value": "LinkedIn"},
            {"type": "contains_platform", "value": "Twitter"},
            {"type": "min_posts", "value": 10}
        ]
    }
]
```

---

## Automation 12: Blog Post and Article Writing

### Blog Post Evaluation Metrics

```python
BLOG_POST_EVAL_STACK = {
    "structure": GEval(
        name="Article Structure",
        criteria="""Evaluate article structure:
        - Compelling headline (includes keyword, creates curiosity)
        - Strong opening hook (first 2-3 sentences grab attention)
        - Clear sections with descriptive subheadings
        - Logical flow from section to section
        - Strong conclusion with key takeaways and CTA
        
        Score: 1.0=excellent structure, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "seo_quality": GEval(
        name="SEO Quality",
        criteria="""Evaluate SEO optimization:
        - Target keyword appears in title
        - Keyword appears in first paragraph
        - Keyword appears in at least one subheading
        - Natural keyword density (not stuffed)
        - Meta description included (150-160 chars)
        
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
        - Easy to scan (bullets, subheadings, bold)
        - Appropriate vocabulary for audience
        
        Score: 1.0=highly readable, 0.7=readable, 0.4=dense, 0.1=very hard to read""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "factual_accuracy": GEval(
        name="Factual Accuracy",
        criteria="""Evaluate factual accuracy:
        - No invented statistics or studies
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

## Automation 13: Marketing Copy Generation

### Marketing Copy Evaluation Metrics

```python
MARKETING_COPY_EVAL_STACK = {
    "brand_alignment": GEval(
        name="Brand Alignment",
        criteria="""Evaluate alignment with brand guidelines:
        - Tone matches brand voice
        - Vocabulary appropriate for brand
        - Values reflected in messaging
        - Not contradicting brand positioning
        
        Score: 1.0=excellent alignment, 0.7=mostly aligned, 0.4=somewhat off-brand, 0.1=off-brand""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "persuasiveness": GEval(
        name="Persuasiveness",
        criteria="""Evaluate persuasive effectiveness:
        - Addresses a specific pain point
        - Presents a clear benefit (not just feature)
        - Creates urgency or desire
        - Has a compelling CTA
        - Speaks to the target audience
        
        Score: 1.0=highly persuasive, 0.7=persuasive, 0.4=adequate, 0.1=weak""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "accuracy": GEval(
        name="Marketing Accuracy",
        criteria="""Evaluate accuracy of marketing claims:
        - No false or misleading claims
        - Statistics are accurate (if used)
        - Promises are deliverable
        - No exaggerated claims
        
        Score: 1.0=fully accurate, 0.7=mostly accurate, 0.4=some exaggeration, 0.0=misleading""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.85
    )
}
```

---

## Automation 14: Video Script Writing

### Video Script Evaluation Metrics

```python
VIDEO_SCRIPT_EVAL_STACK = {
    "hook_quality": GEval(
        name="Hook Quality",
        criteria="""Evaluate the opening hook (first 15 seconds):
        - Grabs attention immediately
        - States the value proposition clearly
        - Creates curiosity or addresses a pain point
        - Appropriate for the platform (YouTube vs TikTok vs LinkedIn)
        
        Score: 1.0=excellent hook, 0.7=good hook, 0.4=adequate hook, 0.1=weak hook""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "pacing": GEval(
        name="Script Pacing",
        criteria="""Evaluate script pacing:
        - Appropriate length for specified duration
        - Natural speaking rhythm
        - Varied sentence length for natural delivery
        - Transitions between sections are smooth
        
        Score: 1.0=excellent pacing, 0.7=good, 0.4=some issues, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.72
    ),
    
    "cta_effectiveness": GEval(
        name="CTA Effectiveness",
        criteria="""Evaluate the call to action:
        - Clear and specific
        - Appropriate for the platform
        - Creates urgency without being pushy
        - Easy to follow
        
        Score: 1.0=excellent CTA, 0.7=good, 0.4=adequate, 0.1=weak or missing""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## Automation 15: Newsletter Creation

### Newsletter Evaluation Metrics

```python
NEWSLETTER_EVAL_STACK = {
    "subject_line_quality": GEval(
        name="Subject Line Quality",
        criteria="""Evaluate the email subject line:
        - Under 50 characters (mobile-friendly)
        - Creates curiosity or urgency
        - Relevant to the content
        - Not clickbait
        - Personalization opportunity (if applicable)
        
        Score: 1.0=excellent subject, 0.7=good, 0.4=adequate, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.78
    ),
    
    "content_relevance": GEval(
        name="Content Relevance",
        criteria="""Evaluate relevance to the audience:
        - Content matches stated audience interests
        - Topics are timely and relevant
        - Value is clear for each section
        - Not generic or filler content
        
        Score: 1.0=highly relevant, 0.7=mostly relevant, 0.4=somewhat relevant, 0.1=generic""",
        evaluation_params=[LLMTestCaseParams.INPUT, LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    ),
    
    "structure": GEval(
        name="Newsletter Structure",
        criteria="""Evaluate newsletter structure:
        - Clear sections with headings
        - Appropriate length (not too long)
        - Easy to scan
        - Clear CTA in each section
        - Professional closing
        
        Score: 1.0=excellent structure, 0.7=good, 0.4=basic, 0.1=poor""",
        evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
        threshold=0.75
    )
}
```

---

## Running the Complete Content Eval Suite

```python
"""
run_content_evals.py
Run all content automation evaluations.
"""

def run_all_content_evals():
    """Run evaluations for all 5 content automations"""
    
    results = {}
    
    automations = [
        ("social_media_calendar", run_social_media_generator, SOCIAL_MEDIA_EVAL_STACK),
        ("blog_post_writer", run_blog_post_writer, BLOG_POST_EVAL_STACK),
        ("marketing_copy", run_marketing_copy_generator, MARKETING_COPY_EVAL_STACK),
        ("video_script", run_video_script_writer, VIDEO_SCRIPT_EVAL_STACK),
        ("newsletter_creator", run_newsletter_creator, NEWSLETTER_EVAL_STACK)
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

## Key Takeaways from Module 13

1. **Content quality is measurable** — Brand voice, platform optimization, and engagement are all quantifiable.

2. **Brand voice is the most important metric** — Content that doesn't sound like the brand undermines all other quality.

3. **Platform optimization varies significantly** — LinkedIn and TikTok require completely different approaches.

4. **Factual accuracy is non-negotiable** — Marketing copy that makes false claims creates legal and reputational risk.

5. **Variety prevents audience fatigue** — A calendar with all the same type of content will underperform.

---

*Next module: Analysis Automation Evaluations — Deep Dives for Automations 16-20*