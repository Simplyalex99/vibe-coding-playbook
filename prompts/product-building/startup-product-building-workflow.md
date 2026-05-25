# Startup Product Building Prompt Workflow

A reusable prompt workflow for validating, planning, launching, and monetizing a startup or product idea with the help of an LLM.

## Purpose

Use this workflow when you want to move from a rough product idea to a more practical startup plan. It helps with idea validation, niche discovery, customer pain points, MVP planning, customer acquisition, and fast monetization.

## How to Use

1. Replace anything inside `[brackets]` with your own information.
2. Run the prompts in order if you already have an idea.
3. Start with Prompt 2 if you do not have an idea yet.
4. Save the LLM responses after each step.
5. Use the answers from earlier steps as context for later prompts.

---

# Prompt Sequence

## 1. Startup Idea Validator

### Goal

Analyze whether a startup idea is practical, risky, or worth improving before launch.

### Prompt
```txt
Act like an experienced startup mentor.

Analyze this business idea: [describe your idea].

Evaluate the market demand, target audience, and competitors.

Highlight the biggest risks, weaknesses, and opportunities, and suggest practical ways to improve the idea before launching.
```

## 2. Profitable Niche Finder

### Goal

Generate realistic startup ideas based on your skills, interests, or resources.

### Prompt
```txt
Based on the skills, interests, or resources I have: [describe them], generate 10 realistic startup ideas that can be started with little to no money.

Focus on ideas with strong market demand, clear target customers, and the potential to generate revenue quickly.
```

## 3. Customer Pain Point Researcher

### Goal

Understand the real problems your target customers face and what they may pay to solve.

### Prompt
```txt
Act like a market researcher.

For the business idea: [describe idea], identify the top problems or frustrations the target customers face.

Explain why these problems exist, how people currently try to solve them, and what kind of solution customers would be willing to pay for.
```

## 4. Lean Startup Business Plan Builder

### Goal

Turn the idea into a simple lean startup plan.

### Prompt
```txt
Create a simple lean startup plan for this idea: [describe idea].

Include the target customer, core value proposition, revenue model, key distribution channels, and the fastest way to launch a minimum viable product with zero or very low cost.
```

## 5. Minimum Viable Product Creator

### Goal

Design the simplest version of the product that can be launched quickly.

### Prompt
```txt
Help me design a simple minimum viable product (MVP) for this business idea: [describe idea].

Explain what the basic version should include, how I can build it using free tools, and how I can launch it quickly to test whether customers are willing to pay.
```

## 6. First Customers Acquisition Plan

### Goal

Create an organic strategy for getting the first 50–100 users or customers.

### Prompt
```txt
Act like a growth strategist.

For the startup idea: [describe idea], create a step-by-step plan to get the first 50–100 customers without spending money on ads.

Focus on organic strategies like communities, social media, partnerships, and direct outreach.
```

## 7. Fast Revenue Strategy

### Goal

Find a simple way to start making money from the idea as early as possible.

### Prompt
```txt
For this startup idea: [describe idea], design a simple monetization strategy that can start generating revenue quickly.

Suggest pricing options, early offers, and practical ways to convert early users or interest into paying customers.
```
