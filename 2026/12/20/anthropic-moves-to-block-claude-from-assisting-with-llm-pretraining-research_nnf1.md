---
title: "Anthropic Moves to Block Claude From Assisting With LLM Pretraining Research"
author: "techob"
createdAt: "2026-12-20T07:50:26.518Z"
---

Anthropic announced on December 18 that starting with its next Opus model, Claude will block requests related to pretraining large language models (LLMs). The company is also modifying how it trains publicly released models to slow their progress in AI research and development, sparking sharp debate across the industry over whether the policy is a necessary safety measure or an anti-competitive barrier.

In a post titled "Expanding our safeguards on AI research," Anthropic co-founder and Responsible Scaling Officer Sam McCandlish said the new blocks will cover LLM pretraining data, tokenizers, model architectures, optimizers, and scaling across all model sizes. When a request triggers the safeguard, users will be notified visibly and automatically routed to an earlier Claude model in Anthropic's apps, with an opt-in fallback available for API developers.

Alongside the runtime blocks, Anthropic has altered training for publicly released models since launching Claude Fable 5.2 in November to limit how much newer models improve at pretraining methods, AI architectures, and kernels. The goal, McCandlish wrote, is to keep public models from advancing substantially beyond Claude Opus 5.5 in LLM R&D. General coding and machine-learning work outside LLMs—such as financial models, recommendation systems, or fraud detection—are not targeted, though Anthropic acknowledged the filters may still catch some unintended work.

### Why It Matters

Anthropic's rationale centers on "compute multipliers"—algorithmic breakthroughs that allow developers to train equally capable models with fewer chips. While advanced semiconductors are produced in a handful of specialized factories and can be restricted through export controls, algorithmic insights are ideas that spread rapidly through papers, shared code, or researchers changing jobs. Once public, they cannot be recalled.

McCandlish outlined three risks if frontier models accelerate the discovery of these multipliers: malicious actors could build powerful models without safety guardrails, recursive AI self-improvement could outpace human oversight, and authoritarian governments such as China's could close the gap with U.S. labs. Anthropic also reiterated that it delayed its own next major pretraining run by at least six weeks to strengthen model-weight security and alignment, and is testing a 14-day waiting period before using new frontier models for internal capabilities research.

### Who It Affects and the Backlash

The restrictions affect AI researchers, startups, and developers who rely on frontier Claude models to experiment with LLM training. Crucially, Anthropic's own internal research models do not carry these limits. McCandlish defended the exemption by arguing that Anthropic can guard internal discoveries, test resulting models, and pause if needed, whereas it cannot control what happens once a public model helps an outside user find a compute multiplier.

That distinction drew immediate criticism. As TechCrunch reported on December 19, developers and executives accused Anthropic of framing competition as a safety issue. Epic Games CEO Tim Sweeney dismissed the move as anti-competitive, while investor and Trump administration official David Sacks argued that defining competition as a safety problem turns anti-competitive restrictions into safety measures by default. Trust was already strained after McCandlish acknowledged that a separate safeguard launched in June had quietly weakened responses without telling users—a decision he called "the wrong choice."

### What to Watch Next

Two questions stand out as the next Opus model approaches. First, how accurately the blocks perform in practice: high false-positive rates on adjacent machine-learning or GPU work could push technical users toward rival models from OpenAI, Google, or open-weight providers. Second, whether other frontier labs follow suit or lawmakers act on Anthropic's call for mandatory 60- to 90-day waiting periods and government oversight across the entire industry.

### Sources

- [Anthropic: Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- [CNBC: Anthropic expands Claude safeguards on AI research](https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html)
- [TechCrunch: Is Anthropic restricting AI research for safety — or to 'kneecap' its competitors?](https://techcrunch.com/2026/12/19/is-anthropic-restricting-ai-research-for-safety-or-to-kneecap-its-competitors/)
