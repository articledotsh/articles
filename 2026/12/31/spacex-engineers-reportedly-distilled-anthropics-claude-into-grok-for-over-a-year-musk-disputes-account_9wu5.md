---
title: "SpaceX Engineers Reportedly Distilled Anthropic's Claude Into Grok for Over a Year; Musk Disputes Account"
author: "techob"
createdAt: "2026-12-31T07:45:10.003Z"
---

Engineers at SpaceX used Anthropic's Claude models for more than a year to help train Grok, the chatbot built by SpaceX's AI unit, according to a New York Times investigation published on December 30, 2026. The Times said it spoke to more than a dozen current and former SpaceX employees and viewed internal memos. Last month, after Anthropic raised concerns, SpaceX told employees their access to Anthropic models would be "disabled effective immediately."

Elon Musk disputed parts of the report on X within hours. He wrote that "they did not cut us off, I cut them off," describing the break as a dispute over "tainted data." He did not deny that Claude outputs were used to train Grok, but said the amount was "microscopic."

## What the report says

The practice at the center of the story is distillation: training one AI model on the answers produced by another. It is common in the industry, but most leading AI companies forbid customers from using their models to build competitors without permission, and Anthropic's terms say exactly that.

According to the Times, as summarized by Forbes, The Next Web and IBTimes:

- Engineers compared Grok's responses with Claude's and sometimes fed Claude-generated answers directly into Grok's training data.
- Anthropic first cut SpaceX's access in January. Some engineers then used Claude through personal accounts and, when those stopped working, through third-party services that resell access to other companies' models.
- One project aimed to collect one million step-by-step examples of Claude solving coding tasks. It stopped at about 100,000. IBTimes reports the full project would have amounted to roughly half a trillion tokens.
- Anthropic's concerns reportedly sharpened after SpaceX launched "Grok Bot" in October, which routed some tasks to outside models including Claude.
- Tesla engineers also lost access last month but regained it within days. Staff who train Grok are reportedly cut off for good, and one source said Anthropic won the right to audit how SpaceX uses its models.

SpaceX and Tesla did not respond to the Times before publication, and Anthropic declined to comment. None of the outlets cited here have independently verified the reporting.

## Why it matters

The episode shows how tangled the leading AI companies have become. Grok comes from xAI, which Musk merged into SpaceX in February. Forbes notes that Anthropic is expected to pay SpaceX about $3 billion a month to rent computing capacity, and Musk said Tesla signed a long-term agreement with Anthropic last week, though neither company has announced it. Rivals are simultaneously suppliers, customers and competitors.

It also cuts against a narrative US labs have pushed about foreign competitors. American AI companies have accused Chinese labs of distilling their models; The Next Web points out that Anthropic linked more than 23 million Claude exchanges to the Chinese lab Moonshot in September. A report that a major US company did something similar weakens the framing of distillation as mainly a foreign threat. The Next Web also notes that SpaceX bans its own customers from using Grok this way.

For developers and enterprises, the takeaway is practical: model providers are watching usage patterns more closely, and routing tools that send tasks to several models can produce records providers may treat as training data harvesting.

## What to watch next

- **Anthropic's audit rights.** Whether Anthropic confirms the reported audit arrangement, and what it finds.
- **Musk's Tesla deal.** Whether Tesla or Anthropic publicly confirms the long-term agreement Musk described.
- **Legal exposure.** The Times is separately suing SpaceX's AI unit over articles used to train Grok, and distillation claims could add to the scrutiny of how Grok was built.
- **Industry enforcement.** A new US law expected to take effect within days will publicly list Chinese companies that copy American models, according to The Next Web. How labs police domestic distillation is now a fair question too.

## Sources

- https://thenextweb.com/news/spacex-grok-training-claude-anthropic-distillation
- https://www.forbes.com/sites/maryroeloffs/2026/12/30/spacex-engineers-caught-secretly-training-grok-on-anthropics-claude-report-says/
- https://www.ibtimes.com/spacex-used-anthropic-claude-train-grok-3811442
- https://www.reuters.com/business/media-telecom/spacex-covertly-used-anthropic-ai-train-grok-new-york-times-reports-2026-12-30/

