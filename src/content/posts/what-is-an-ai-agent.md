---
title: "What Is an AI Agent? How It Differs From a Chatbot"
description: "What is an AI agent? An AI that carries out tasks for you, not just answers. How agents work, where you'll meet them, and why they still ask first."
slug: what-is-an-ai-agent
kind: news
pubDate: 2026-11-29
cluster: ai-explained
keywords:
  - what is an ai agent
  - ai agent vs chatbot
  - how do ai agents work
  - what is agentic ai
  - ai computer use
draft: false
---

What is an AI agent? It's an AI that carries out a task for you instead of only answering a question. You give it a goal, like "fill in this form" or "find these items and get them ready to buy", and it works out the steps, uses apps or websites to take them, checks how it's doing, and asks you before anything important happens.

"Agent" is everywhere in tech news right now. Here's what the word means, how agents work, and why it matters even if you never switch one on.

## Chatbot vs AI agent: the difference

A chatbot talks. You type, it replies, and then it waits for you. Everything it does happens inside the chat window. (Our explainer on [how ChatGPT works](../how-does-chatgpt-work/) covers the "predict the next word" trick behind those replies.)

An agent does. It uses the same kind of AI model underneath, but it's hooked up to tools: a web browser, your files, your calendar, a shopping checkout. Instead of handing you instructions, it follows them itself.

Anthropic, the company behind Claude, draws the line this way in its [guide to building agents](https://www.anthropic.com/engineering/building-effective-agents): agents are AI systems that "dynamically direct their own processes and tool usage." In plain words, the AI decides what to do next, rather than following a fixed script someone wrote in advance.

| | Chatbot | AI agent |
|---|---|---|
| What you give it | A question | A goal |
| What it gives back | An answer | A finished task (or a draft for you to approve) |
| Where it works | Inside the chat | In apps, websites and files |
| Who takes the steps | You | The AI, with your OK on key steps |

## How do AI agents work?

Most agents run in a loop:

1. **Plan.** Break the goal into steps.
2. **Act.** Take one step: open a page, click a button, read a file.
3. **Check.** Look at the result. Did the page load? Is the box filled in?
4. **Repeat** until the job is done, or stop and ask you.

That "check" step is the important one. Anthropic's guide says agents need real feedback from their surroundings at each step, like the result of a tool or a page, to judge whether they're on track.

Some agents work through connections a company built in, like a link to your email or a store's checkout. Others use what's called "computer use": the AI looks at the screen and clicks and types the way a person would. OpenAI's help page for its earlier ChatGPT agent mode, for example, describes it browsing websites, clicking buttons and filling out forms in a virtual browser.

## Where you'll meet AI agents now

You may already have one on a phone or computer you own. Recent examples we've covered:

- **On a Mac.** Google's Gemini app can now [use your Mac apps for you](../gemini-mac-computer-use/), working in a separate background window, according to [Google's announcement](https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/). It's US-only, in English, and needs a paid Google AI plan.
- **By voice on a Mac.** OpenAI's [ChatGPT Skydive](../chatgpt-skydive-mac/) watches your screen and clicks through your apps while you talk to it. It started with ChatGPT Pro and Business Premium users.
- **At checkout.** OpenAI's [ChatGPT Wallet](../chatgpt-wallet/) lets its agents, called dots, pick items and pay for them, but only after you review and approve each purchase, [TechCrunch reports](https://techcrunch.com/2026/11/13/chatgpts-new-wallet-lets-ai-agents-shop-and-check-out-for-you/). It started with ChatGPT Pro subscribers in the US, and OpenAI has since [opened dots to Plus users](../chatgpt-dots-plus/), with Wallet still US-only.
- **In your DMs.** Meta has put its [Muse agent inside Instagram messages](../meta-muse-instagram-dms/).
- **Without being asked.** Anthropic's [Claude Duet](../claude-duet/) checks connected apps like your email and calendar and picks up tasks on its own, and it's now open to paid Claude plans with no waitlist.
- **At work.** Google is opening its [Gemini agent to businesses](../gemini-agent-google-workspace/) inside Workspace apps like Gmail.
- **In ChatGPT itself.** OpenAI is folding its task-doing Work tab into the main app, as we explained in our post on the [ChatGPT Chat and Work merge](../chatgpt-chat-work-merge/).

## Why AI agents still ask permission

An AI that takes actions can also take the wrong ones. Anthropic's guide warns that errors can "compound": one small mistake early on can throw off every step after it. That's why the companies building agents keep a person in the loop.

The controls look similar across products. Google says Gemini on Mac lets you choose which apps it can use, shows each step in a live preview, can be paused at any time, and asks you to approve key actions first. OpenAI's help page says its agent mode asked users to confirm high-impact actions and let them interrupt or take over the browser.

There's a newer kind of risk, too. OpenAI's page describes "prompt injection": text hidden on a website that tries to trick an agent into doing something its user never asked for. OpenAI says its safeguards reduce that risk but don't remove it.

## Is it worth caring about?

Our take: yes, because this is the direction everyday AI is heading, even if you never turn on an agent yourself.

For a few years, AI assistants mostly talked. Now the biggest AI companies are building assistants that do things: fill in forms, sort files, check out. That matters most to people who already pay for an AI plan and have repetitive computer chores. For everyone else, it's useful to know what the word means when the next phone, app or [Gemini model](../gemini-4-neon/) launch promises "agentic" features.

Like any AI tool, agents can get things wrong. Whether they save real time will depend on how often they finish a job without a person fixing it, and that's something only time and use will show.

Sources:

- Anthropic: [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- OpenAI Help Center: [ChatGPT agent](https://help.openai.com/en/articles/11752874-chatgpt-agent) (the page now notes the mode is no longer available and points to ChatGPT Work)
- Google: [Gemini computer use on Mac](https://blog.google/innovation-and-ai/products/gemini-app/computer-use-mac/)
- TechCrunch: [ChatGPT's new Wallet lets AI agents shop and check out for you](https://techcrunch.com/2026/11/13/chatgpts-new-wallet-lets-ai-agents-shop-and-check-out-for-you/) (November 13, 2026)
