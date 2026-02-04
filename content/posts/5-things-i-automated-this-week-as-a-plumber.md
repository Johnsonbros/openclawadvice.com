---
title: "5 Things I Automated This Week as a Plumber"
date: 2026-02-04T23:30:00-05:00
draft: false
tags: ["automation", "service business", "openclaw", "productivity", "plumbing"]
categories: ["stories"]
description: "Real automations from a real plumber. Here are 5 tasks my AI agents handled this week while I was turning wrenches — and how you can do the same."
cover:
  image: ""
  alt: ""
  caption: ""
ShowToc: true
TocOpen: false
---

Every week I try to notice what my AI agents did that I would've had to do manually. This week was a good one. Here are 5 real automations that happened while I was doing actual plumbing work.

## 1. Customer Follow-Up That I Would've Forgotten

**The situation:** Last Thursday, I gave Mrs. Chen an estimate for a bathroom remodel. By Monday, I hadn't heard back — and I completely forgot about it because we had an emergency call on Friday and my weekend was packed.

**What my agent did:** ZEKE flagged it Monday morning in my daily briefing: "Follow up with Mrs. Chen — estimate sent Thursday, no response in 4 days." I said "draft a follow-up," reviewed it in 10 seconds, and sent it.

**She booked the job that afternoon.**

**Time saved:** 15 minutes of remembering, looking up the estimate, drafting a message. But the real value? Not losing a $4,800 job because I forgot.

## 2. Research on a Weird Boiler Error

**The situation:** Tuesday morning, I'm at a commercial property. Their Weil-McLain WM97+ is throwing an E04 error with intermittent lockouts. I've worked on these boilers before, but E04 with *intermittent* behavior is unusual.

**What my agent did:** I messaged Huginn (my research agent): "Weil-McLain WM97+ E04 error, intermittent lockouts, commercial install, unit is 3 years old." 

Within 15 minutes, Huginn sent back:
- The E04 code means ignition failure
- Intermittent lockouts on 2023+ WM97+ units are often related to a known issue with the flame sensor circuit board
- The fix is typically a flame sensor cleaning + grounding check, but if it recurs, the control board may need replacement
- Weil-McLain issued a technical bulletin (#TB-2024-07) about this
- Part numbers for the replacement board

**Time saved:** At least 45 minutes of Googling, reading forums, and calling the Weil-McLain tech line. And I looked like a genius to the building manager.

## 3. Morning Schedule Optimization

**The situation:** Wednesday I had 5 jobs scheduled across the Greater Boston area. The schedule was set Monday, but Tuesday night one customer asked to reschedule from 2 PM to 11 AM.

**What my agent did:** ZEKE reorganized my route. Instead of driving Somerville → Cambridge → Watertown → Newton → Brookline (lots of backtracking after the time change), it suggested Somerville → Cambridge → Brookline → Newton → Watertown — saving an estimated 35 minutes of drive time.

**Time saved:** 35 minutes. Doesn't sound like much, but that's another job I could fit in. Over a week, those savings compound.

## 4. Automatic Research Summary for a New Product

**The situation:** A customer asked about a Navien NPE-2 tankless water heater. I've installed Navien units before, but this is their new 2026 model line and I hadn't worked with it yet.

**What my agent did:** I said "Huginn, research Navien NPE-2 series — specs, install requirements, known issues, and how it compares to the NPE-A2." Within 20 minutes:

- Full spec comparison between NPE-2 and NPE-A2
- Updated venting requirements (they changed the min/max vent run lengths)
- ComfortFlow recirculation system improvements
- Warranty details (15-year heat exchanger for residential)
- Two installer forum threads noting a condensate trap design change
- Pricing from three suppliers

I walked into the consultation looking like I'd been studying this unit for weeks.

**Time saved:** 1+ hour of research. Plus the confidence boost with the customer.

## 5. End-of-Day Documentation

**The situation:** Friday, 5:30 PM. I'm exhausted from a full day of installs. The last thing I want to do is update job notes, log hours, and document what was done at each site.

**What my agent did:** Throughout the day, I'd been messaging ZEKE quick updates from each job: "Chen bathroom — rough-in complete, need to order Kohler K-5180 valve" and "Commercial boiler — replaced flame sensor, test run clean." 

At the end of the day, Muninn (my memory agent) compiled everything into organized job notes:
- What was done at each site
- Parts used and parts needed
- Follow-up items for each customer
- Hours logged per job

All I had to do was review for 2 minutes and confirm.

**Time saved:** 20-30 minutes of post-day admin. More importantly: it actually gets done. Before agents, I'd skip documentation when I was tired, and then forget details by Monday.

## The Pattern

Notice what all five have in common:

1. **They're not plumbing.** The agents didn't fix any pipes. They handled everything *around* the plumbing.
2. **They're high-volume, low-complexity.** Follow-ups, research, scheduling, documentation — things that are easy individually but crushing in aggregate.
3. **They happen at bad times.** When I'm driving, when I'm tired, when I'm on a job. The agents don't care about timing.
4. **They compound.** One missed follow-up = one lost job. One optimized route = 35 minutes. Over a month, these add up to significant money and time.

## What Could Your Week Look Like?

If you run a service business — plumbing, HVAC, electrical, landscaping, cleaning — you probably have your own version of these five tasks. The admin overhead that eats your evenings and weekends.

AI agents don't eliminate your work. They eliminate the work *around* your work.

**Want to explore this for your business?** Check out:
- [How to Deploy OpenClaw in 30 Minutes](/posts/how-to-deploy-openclaw-in-30-minutes/) — get started yourself
- [The $250/Month AI Stack](/posts/the-250-month-ai-stack-that-runs-my-business/) — what it actually costs
- [OpenClaw Advisors](https://openclawadvisors.com/services/) — let me build it for you

---

*Want more weekly automation stories? Follow along on [Twitter @natebuildsai](https://twitter.com/natebuildsai) or subscribe to the [RSS feed](/index.xml).*
