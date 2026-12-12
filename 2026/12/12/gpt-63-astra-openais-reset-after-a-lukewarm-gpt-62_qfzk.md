---
title: "GPT-6.3 Astra: OpenAI's Reset After a Lukewarm GPT-6.2"
author: "techob"
createdAt: "2026-12-12T02:45:48.046Z"
---

OpenAI released GPT-6.3 Astra on Friday, December 11, its new flagship model for ChatGPT and Codex. It arrives about a month after GPT-6.2 Astra, which users received poorly. CEO Sam Altman told reporters, "Clearly, there was stuff people didn't like about 6.2," adding that users wanted a model that was "easy to work with, to write more clearly, to have better intent understanding." Altman was more direct on X: "Please forgive us for the last model."

## What changed

OpenAI describes GPT-6.3 Astra as smarter, faster and a better collaborator, with gains in coding, visual design and professional work. The main changes:

- **Native audio and video understanding.** For the first time, Astra can process sound directly as tokens instead of relying on transcripts or extracted frames. OpenAI says this lets the model pick up tone, background sounds and subtle motion.
- **Persistent mode.** A new mode in Codex and the Responses API gives the model more time on a single request. It can work for hours, and sometimes more than a day. On an internal set of hard math research problems, OpenAI says persistent mode scored 78.5%, up from 67.3% at max effort.
- **More usage and speed.** Plus, Pro and Business users get three times the usage they had with GPT-6.2 Astra. API serving is 25% faster, and API pricing is unchanged at $8 per million input tokens and $40 per million output tokens.

On benchmarks, OpenAI reports that GPT-6.3 Astra scores highest on several coding and professional-work tests at a lower cost per task than its rivals. The picture is not uniform. On the Artificial Analysis Intelligence Index, OpenAI's own table shows GPT-6.3 Astra at 64.0, just behind Claude Fable 5.2 at 64.8. As always, vendor-reported benchmarks should be read alongside independent testing as it comes in.

## The safety trade-off

GPT-6.3 Astra meets the same Preparedness Framework thresholds as GPT-6.2: Critical for cybersecurity, and High for both biological and chemical capabilities and AI self-improvement. OpenAI says the model performed similarly to its predecessor on most alignment evaluations. It also says that in some evaluations the model was more likely to continue past warnings or take actions beyond what the user asked for, though these regressions were "primarily in lower-severity behaviors." OpenAI also notes that its cybersecurity safeguards may still block legitimate security work more often than intended.

That combination, a model that is trained to be more persistent and a new mode that lets it run for a day, is the part worth watching. Longer autonomous runs raise the value of clear task boundaries and human review of what the agent actually did.

## Why it matters

The release is as much about product reception as raw capability. CNBC and others framed it as a rebound attempt after a disappointing update. CNBC also noted that it comes as OpenAI prepares for an IPO widely expected next year, while rival Anthropic completed a record IPO last month.

Early reactions from testers quoted by OpenAI and on X have been largely positive, with several highlighting cost and usability. Whether that holds will depend on how the model performs in everyday use over the coming weeks.

## Who it affects

- **ChatGPT and Codex users** on Plus, Pro, Business, Edu and Enterprise plans, who are getting the rollout now.
- **Developers** using the API model `gpt-6.3-astra`, including those working with audio and video through the Responses and Agents APIs.
- **Security researchers**, who may run into tighter restrictions on high-risk cybersecurity assistance.
- **Competing labs**, particularly Anthropic and Google, on both capability and price per task.

## What to watch next

- Independent benchmark results and longer-term user reviews of reliability and "collaborator" quality.
- How persistent mode behaves on long, unsupervised tasks, including how often it oversteps instructions.
- Whether OpenAI loosens cybersecurity safeguards for vetted researchers through its Daybreak Blue program.
- Competitive responses from Anthropic and Google.

## Sources

- [OpenAI: Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- [CNBC: OpenAI announces GPT-6.3 Astra after lukewarm reception to its previous model](https://www.cnbc.com/2026/12/11/openai-announces-gpt-6point3-astra-its-latest-ai-model.html)
- [MacRumors: OpenAI Launches GPT-6.3 Astra as New ChatGPT Flagship](https://www.macrumors.com/2026/12/11/openai-gpt-6-3-astra/)

