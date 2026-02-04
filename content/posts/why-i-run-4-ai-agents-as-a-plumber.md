---
title: "Why I Run 4 AI Agents as a Plumber"
date: 2026-02-04T20:00:00-05:00
draft: false
tags: ["openclaw", "ai agents", "service business", "automation"]
categories: ["stories"]
description: "I'm a plumber in Greater Boston. I run 4 AI agents that handle my scheduling, research, memory, and business operations. Here's why — and how."
cover:
  image: ""
  alt: ""
  caption: ""
ShowToc: true
TocOpen: true
---

## The Problem Nobody Talks About

I co-own a plumbing company. Johnson Bros. Plumbing & Drain Cleaning, Greater Boston area. My brother Nick and I handle everything from clogged drains to boiler installs.

Here's what nobody tells you about running a service business: **the work isn't the hard part.** I can fix a frozen pipe. I can install a water heater. That's muscle memory at this point.

The hard part is everything *around* the work:
- Answering calls while you're elbow-deep in someone's crawl space
- Remembering which customer needs a follow-up
- Researching that weird Viessmann boiler error code at 9 PM
- Keeping track of scheduling across 50+ active jobs
- Not dropping balls when your phone has 47 unread messages

That's the stuff that kills you. Not the plumbing.

## Enter OpenClaw

In early 2026, I found [OpenClaw](https://openclaw.ai) — an open-source platform for building AI agents. Not chatbots. Not "assistants" that forget everything after each conversation. Actual agents that maintain memory, use tools, and work autonomously.

I started with one agent. Now I run four.

## The Roster

### ZEKE — The Operator
My primary agent. Runs on Claude Opus (Anthropic's most capable model). ZEKE is my extension — handles communications, orchestrates the other agents, manages my schedule, and keeps me informed.

When a customer texts, ZEKE drafts the response. When I need to check my calendar while my hands are covered in PVC cement, I message ZEKE on Telegram. When I'm driving between jobs, ZEKE gives me a morning briefing of what's ahead.

### Huginn — The Researcher
Named after Odin's raven of thought. When I encounter something I don't know — a new boiler model, a business opportunity, a competitor's pricing — I tell Huginn to research it. Twenty minutes later, I get a structured report: the problem, three possible approaches, and a recommendation.

Last week, Huginn researched error codes on a Viessmann Vitodens 200-W that was throwing F.357 and F.359 faults. Turned out it was a known manufacturer pattern with insufficient gas supply on post-2021 units. Saved me hours of diagnostic time and helped me advise the customer to check their warranty first.

### Muninn — The Memory Keeper
Named after Odin's raven of memory. Muninn maintains project continuity — organizing knowledge, cross-referencing research, keeping the institutional memory that would otherwise live only in my head (and die when I get busy).

Every few hours, Muninn reviews what happened, updates documentation, and makes sure nothing falls through the cracks. It's like having someone whose entire job is making sure you don't forget things.

### Odin — The Architect
The strategic thinker. When I'm planning a new system, evaluating a business decision, or need to think through complex tradeoffs, Odin does the analysis. It doesn't execute — it plans, then hands off to the right agent.

## What It Actually Costs

Let's be real about money:
- **Server:** ~$40/month (AWS EC2 t3.medium)
- **AI APIs:** $100-200/month depending on usage
- **Total:** ~$150-250/month

That's less than one service call. And it saves me hours every single day.

## What I've Learned

**1. AI is leverage, not replacement.**
My agents don't do plumbing. They do everything *around* plumbing — the coordination, research, memory, and planning that would otherwise eat my evenings and weekends.

**2. Start with one agent, add as you need.**
I didn't build four agents on day one. I started with ZEKE. Then I realized I needed dedicated research (Huginn). Then memory management (Muninn). Then architecture (Odin). Each one solved a specific pain point.

**3. The "blue collar + AI" gap is massive.**
Almost nobody in the trades is doing this. The AI conversation is dominated by tech companies and knowledge workers. But service businesses — plumbers, electricians, HVAC, landscapers — have *more* to gain, because we're already stretched thin.

**4. Open source matters.**
I chose OpenClaw because it's open source. My data stays on my server. My agents work for me, not for some SaaS company. When something breaks, I can fix it. When I need a feature, I can build it.

## What's Next

I'm building this blog to share the playbook. Not theory — actual configurations, actual workflows, actual results from running AI agents while running a real business.

If you're a service business owner wondering whether AI is worth the hype: it is. But not the way most people are selling it.

It's not about replacing humans. It's about giving normal people leverage in systems designed to confuse them.

---

*Questions? [Get in touch](/about/) or [book a call](/services/).*
