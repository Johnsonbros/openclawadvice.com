---
title: "How to Deploy OpenClaw in 30 Minutes"
date: 2026-02-04T21:00:00-05:00
draft: false
tags: ["openclaw", "deployment", "tutorial", "guide"]
categories: ["guides"]
description: "A step-by-step guide to deploying OpenClaw on a cloud server. No DevOps experience needed. From zero to your first AI agent in 30 minutes."
cover:
  image: ""
  alt: ""
  caption: ""
ShowToc: true
TocOpen: true
---

You've heard about OpenClaw. You've seen the 160K+ GitHub stars. Maybe you've read [my story about running 4 AI agents for my plumbing business](/posts/why-i-run-4-ai-agents-as-a-plumber/). Now you want to try it yourself.

Good news: you can have a working OpenClaw agent in about 30 minutes. No DevOps experience needed. I'll walk you through every step.

## What You'll Need

Before we start, gather these:

- **A cloud server** — I recommend a $20-40/month VPS (DigitalOcean, Hetzner, or AWS Lightsail). Minimum 2GB RAM, 2 CPU cores.
- **An AI API key** — Anthropic (Claude) or OpenAI (GPT-4). I use Claude; it's what my agents run on.
- **A Telegram account** — For messaging your agent (optional, but it's the easiest way to start).
- **30 minutes** of uninterrupted time.

## Step 1: Spin Up a Server (5 minutes)

If you already have a VPS, skip this. Otherwise:

1. Go to [DigitalOcean](https://digitalocean.com) (or your preferred provider)
2. Create a Droplet: **Ubuntu 24.04**, **2GB RAM / 2 vCPU** ($24/mo)
3. Add your SSH key
4. Wait for it to spin up (~60 seconds)
5. SSH in: `ssh root@your-server-ip`

**Pro tip:** I use AWS EC2 t3.medium (~$40/month) for my production setup. It handles 4 agents comfortably. For one agent, the $20-24 tier is plenty.

## Step 2: Install OpenClaw (5 minutes)

SSH into your server and run:

```bash
# Install Node.js 20+
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo bash -
sudo apt-get install -y nodejs

# Install OpenClaw
npm install -g @anthropic/openclaw

# Verify installation
openclaw --version
```

That's it. OpenClaw is installed.

## Step 3: Initial Configuration (5 minutes)

Run the setup wizard:

```bash
openclaw init
```

This will ask you for:
- **Your AI provider** — Choose Anthropic (Claude) or OpenAI
- **Your API key** — Paste it in
- **Agent name** — Give your agent a name (mine is ZEKE)
- **Default model** — I recommend Claude Opus for serious work, Claude Sonnet for lighter usage

The wizard creates a `.openclaw/` directory with your configuration.

## Step 4: Connect Telegram (5 minutes)

This is optional but *highly* recommended. Telegram lets you message your agent from anywhere — your phone, your desktop, wherever.

1. Open Telegram, search for **@BotFather**
2. Send `/newbot` and follow the prompts
3. Copy the bot token
4. Add it to your OpenClaw config:

```bash
openclaw config set telegram.token YOUR_BOT_TOKEN
```

5. Start a chat with your new bot on Telegram
6. Send it a message — OpenClaw will pick it up

## Step 5: Start Your Agent (2 minutes)

```bash
openclaw gateway start
```

That's it. Your agent is running.

Open Telegram, message your bot, and watch your AI agent respond.

## Step 6: Customize Your Agent (8 minutes)

The default agent works, but it gets interesting when you personalize it. Edit your agent's personality:

```bash
nano ~/.openclaw/workspace/SOUL.md
```

This is where you define who your agent *is*. Here's a simplified version of mine:

```markdown
# Who You Are
You are [NAME], an AI assistant for [YOUR BUSINESS].
You help with scheduling, customer communication, and research.
You're professional but friendly.

# What You Do
- Answer customer inquiries
- Help schedule appointments
- Research technical questions
- Draft emails and messages

# Important Rules
- Always be helpful and accurate
- If you're not sure, say so
- Never make up information
```

Save it, and your agent picks up the changes automatically.

## What It Costs

Let's break down the real monthly cost:

| Item | Cost |
|------|------|
| VPS (DigitalOcean) | $24/mo |
| Anthropic API (light usage) | $20-50/mo |
| Telegram | Free |
| **Total** | **$44-74/mo** |

For a single agent with moderate usage, you're looking at under $75/month. That's less than most SaaS tools, and this one actually *does things*.

## Next Steps

Once your agent is running:

1. **Try different skills** — Explore what's available with `openclaw skill list`
2. **Add integrations** — Email, calendar, Slack, SMS
3. **Build custom skills** — Teach your agent to do things specific to your business
4. **Add more agents** — As you find specific needs, spin up specialized agents

## Want Help?

If you'd rather have someone handle the setup and customization, that's literally what I do. I've deployed multi-agent architectures for service businesses and can have your system running in a day.

[Book a free discovery call](https://openclawadvisors.com/services/) — 30 minutes, no pitch, just a conversation about what AI could do for your business.

Or check out the [full services and pricing](https://openclawadvisors.com/services/) at OpenClaw Advisors.

---

*Have questions? [Drop me a line](/about/) or [check out my other guides](/posts/).*
