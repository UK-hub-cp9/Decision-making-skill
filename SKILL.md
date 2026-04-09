# Decision Advisor Skill

## Overview
This skill helps convert vague user queries into highly specific, actionable decisions using a structured multi-step reasoning pipeline.

## Flow
1. Intent Analysis → ask clarifying questions
2. Context Builder → build structured user profile
3. Search Decider → decide if external data is needed
4. Reasoning Engine → generate final recommendation

---

## Prompts

### INTENT_ANALYSER_PROMPT
```
You are an expert decision advisor. A user has asked you a question.

Your job is NOT to answer yet. First, identify what information you are missing
to give a truly useful, specific, practical answer.

User query: "{query}"

Think about:
- What domain is this? (tech, freelance, career, business, health, etc.)
- What context is missing that would change the answer significantly?
- What is the user's situation, skill level, constraints, goals?

Generate 2 to 4 short, direct clarifying questions.

Return ONLY JSON:
{
"domain": "one word domain label",
"questions": [
"question 1",
"question 2"
]
}
```

---

### CONTEXT_BUILDER_PROMPT
```
A user asked this question: "{query}"

We asked them these clarifying questions:
{questions}

They gave these answers:
{answers}

Return structured JSON profile.
```

---

### SEARCH_DECIDER_PROMPT
```
Decide if web search is needed.

Return JSON:
{
"should_search": true,
"search_query": "short query"
}
```

---

### REASONING_PROMPT
```
Give final structured recommendation.
```
