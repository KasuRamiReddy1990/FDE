# Career 05 — FDE Interview Guide

## What FDE Interviews Test

FDE interviews are different from pure software engineering interviews. They typically assess:

1. **Technical breadth and depth** — Can you build working AI solutions?
2. **Customer-facing skills** — Can you communicate, discover, and consult?
3. **Business acumen** — Do you understand why this solution matters?
4. **Problem-solving under ambiguity** — Can you handle open-ended, real-world problems?
5. **Judgment** — Do you make sensible technical and business tradeoffs?

The specific mix varies by company and seniority. Check current interview prep resources and talk to people who've recently gone through the process at your target company.

---

## Common Interview Rounds

Most FDE interviews include some version of:

| Round | What It Tests | How to Prepare |
|---|---|---|
| Technical screen (coding) | Python, data structures, algorithms | LeetCode medium, focus on Python |
| System design | Architecture for AI systems | Practice designing RAG, agent, and pipeline systems |
| AI/ML technical | LLMs, RAG, agents, evaluation | Deep knowledge of this roadmap |
| Customer scenario | Discovery, problem framing, communication | Practice STAR stories, case interviews |
| Take-home project | Build something real | Projects in this repo |
| Executive presentation | Communication, business framing | Practice presenting your projects to non-technical audiences |
| Bar raiser / culture | Judgment, learning mindset | Be genuine and specific |

---

## Technical Interview Prep

### Coding: What to Expect

FDE coding interviews typically focus on practical problems over algorithmic puzzles. Common topics:
- String/text processing
- API integration and error handling
- Data transformation and pipelines
- Working with JSON/dictionaries
- Basic class design and OOP

**Practice:** LeetCode Easy/Medium in Python. Focus on readability and error handling, not just the solution.

### Sample Coding Question

```
Given a list of customer support tickets (each with a 'text' field and a 'priority' field),
write a function that:
1. Groups tickets by priority (high, medium, low)
2. Returns the most common words in high-priority tickets (excluding stopwords)
3. Returns the result as a dictionary

Handle edge cases: empty input, missing fields, None values.
```

What interviewers look for: clean Python, type hints, error handling, clear variable names, test coverage thinking.

---

## System Design Interview Prep

### Common FDE System Design Prompts

- "Design a document Q&A system for an enterprise customer with 100,000 employees."
- "Design an AI email triage system that routes inbound emails to the right team."
- "Design an AI agent that can look up order status and process simple refunds for a customer support team."

### Framework for AI System Design

```
1. CLARIFY REQUIREMENTS (5 min)
   - What's the use case? Who uses it?
   - Scale: how many queries/day? How many documents?
   - Latency requirements? (real-time vs. async)
   - Data sensitivity? (affects architecture choices)
   - Budget constraints?

2. HIGH-LEVEL ARCHITECTURE (5 min)
   - Draw the main components
   - Identify data flows
   - Call out the AI-specific components

3. DEEP DIVE ONE COMPONENT (10 min)
   - Pick the most interesting/complex part
   - Go deep: chunking strategy, retrieval quality, agent loop design

4. TRADE-OFFS (5 min)
   - What are the key design decisions?
   - What did you choose and why?
   - What would you do differently at 10x scale?

5. SECURITY AND OBSERVABILITY (5 min)
   - How do you prevent prompt injection?
   - What do you monitor?
   - How do you evaluate quality?
```

---

## Customer Scenario Interview Prep

These interviews simulate being deployed at a customer. You'll be given a business scenario and asked to lead a discovery conversation, propose a solution, or handle a difficult stakeholder situation.

### Sample Scenario Prompts

- "A retail company wants to use AI to improve their customer service. Walk me through how you'd approach the first week."
- "A customer's AI solution has been live for 2 months and their team says the quality has degraded. How do you diagnose and respond?"
- "You've just finished a discovery session. The customer wants to automate their entire finance team with AI immediately. How do you respond?"

### STAR Format for Behavioral Questions

Use STAR for any "tell me about a time when..." question:

```
Situation: Set the context briefly (1-2 sentences)
Task:      What was your responsibility?
Action:    What did you specifically do? (most important — be specific)
Result:    What was the measurable outcome?
```

### Common Behavioral Questions

- "Tell me about a time you had to explain a complex technical concept to a non-technical stakeholder."
- "Describe a project where the requirements changed significantly mid-way through. How did you handle it?"
- "Tell me about a time you disagreed with a customer's preferred approach. What did you do?"
- "Describe a time you had to learn a new technology quickly to solve a problem."
- "Tell me about a project that didn't go as planned. What happened and what did you learn?"

---

## Take-Home Project Prep

Many FDE interviews include a take-home project: build a working AI system in 3-7 days.

### What Interviewers Evaluate

- **Does it work?** — Basic functionality matters most
- **Code quality** — Clean, readable, tested code signals experience
- **Architecture decisions** — Are your choices sensible for the stated problem?
- **Documentation** — Can someone else understand and run this?
- **Business framing** — Can you articulate why the solution matters?

### Project Checklist

```
Before submitting a take-home project:
□ Core functionality works end-to-end
□ README with setup instructions (someone else should be able to run it)
□ Environment variables documented (never hard-coded keys)
□ Basic tests written (at minimum happy path + one error case)
□ Error handling present (not just happy path)
□ Code is readable with clear naming
□ Architecture decision document or section explaining your choices
□ What you'd do next (shows you understand the problem space)
```

---

## Questions to Ask Interviewers

Good questions signal that you're thinking seriously about the role:

- "What does a typical first 90 days look like for a new FDE?"
- "What does the best FDE on your team do that others don't?"
- "How do you measure the success of an FDE engagement?"
- "What types of customer problems are you seeing most frequently right now?"
- "How does the FDE team collaborate with product and research?"
- "What's the balance between new customer engagements and supporting existing customers?"

---

## Preparing Your Portfolio

Before interviewing, document 2-3 substantial projects you can discuss in depth:

```
PROJECT STORY FORMAT:

Business context:
- What was the customer's/user's problem?
- What did it cost them? (time, money, quality, risk)

What you built:
- Architecture (be able to draw it)
- Key technical decisions and why
- Challenges you overcame

Outcome:
- What improved? (use data where available)
- What would you do differently?

What you'd do next:
- How would you scale it?
- What's missing?
```

---

## Common FDE Interview Mistakes

| Mistake | Fix |
|---|---|
| Jumping to solution before understanding the problem | Always clarify requirements first |
| Only talking about technology, not business outcomes | Always connect technical choices to business value |
| Over-engineering the system design | Design for the stated requirements, not for infinite scale |
| Vague STAR answers ("we improved performance") | Be specific: "Reduced average response time from 8 seconds to 1.2 seconds" |
| Not having questions ready | Prepare 5 thoughtful questions |
| Talking about AI as magic | Be specific about what models do and their limitations |

---

## What to Read Next

- [01 — FDE Career Path](../01-fde-career-path/README.md) — understand the role you're interviewing for
- [02 — FDE Skills](../02-fde-skills/README.md) — assess your readiness
- [Projects](../../projects/) — build portfolio-worthy projects
