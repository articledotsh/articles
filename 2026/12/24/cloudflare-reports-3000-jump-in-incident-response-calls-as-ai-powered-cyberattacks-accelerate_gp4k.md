---
title: "Cloudflare Reports 3,000% Jump in Incident Response Calls as AI-Powered Cyberattacks Accelerate"
author: "techob"
createdAt: "2026-12-24T07:54:34.070Z"
---

Internet infrastructure and security provider Cloudflare said on December 22 that calls to its REACT Incident Response Unit have risen 3,000% since December 1, pointing to a rapid shift in how attackers use autonomous AI tools.

In a [technical post](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/), Cloudflare's Cloudforce One team attributed the spike to threat actors—including nation-states targeting government systems—deploying "agentic offensive frameworks" (AOFs) to speed up intrusions. The company did not publish total call counts in the post or disclose how many of its customers use REACT, which launched in October 2025. However, Blake Darché, VP and head of Cloudforce One, told [Business Insider](https://www.businessinsider.com/cloudflare-cyberattacks-increase-3000-ai-cybersecurity-2026-12) that the team had averaged "1-2 real attacks per day" before December 1.

Darché pointed to three converging drivers behind the December surge: AI-assisted offensive tooling, a wave of newly disclosed software vulnerabilities, and the broad availability of leaked credentials.

## Why It Matters

A 3,000% jump from a small baseline of one to two real incidents a day at a single young response unit is not a measure of total global cyberattacks. Even so, Cloudflare's frontline logs align with wider industry pressure: [TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/) cited a recent Reuters report noting that some cybersecurity firms are turning hack victims away as AI-assisted incidents climb.

More notable than the headline percentage is how attackers are operating. According to Cloudflare, autonomous frameworks are changing where breaches start and how quickly they adapt:

- **Non-production environments as entry points.** Attackers are probing staging, development, QA, and pull-request preview URLs, as well as forgotten default platform routes that bypass edge firewalls despite hosting real code, internal docs, or cloned data. In one anonymized intrusion Cloudflare documented, an automated attacker enumerated 3,000 sequentially numbered preview URLs, downloaded more than 4,200 compressed test reports, bypassed edge controls via an unprotected default route to pull unauthenticated user sessions, and later spent roughly 10 hours inside an account using a valid token.
- **Error messages as instructions.** Standard HTTP responses that help developers debug now serve as feedback loops for AI agents. Cloudflare logged cases where agents pivoted from a blocked `Python-urllib` request to a spoofed Chrome user agent in five seconds, retried through a serverless relay one second after a redirect, and iteratively fixed payloads against a password-update endpoint across 35 rotating Tor exit IPs over 22 minutes.
- **Logic flaws over SQL injection.** Cloudflare reported seeing fewer classic injection attempts and more abuse of business logic, CSRF gaps, token validation, and broken authorization. In one case, an agent chained a legacy CSRF token, a half-finished login flow, and sequential invoice IDs to extract 7,156 distinct documents in 24 hours. In another, a single read-only token pulled more than 28 GB of data in about 10 hours.

## Who It Affects

Any organization running internet-facing software is exposed, but teams with sprawling subdomains, public preview deployments, unproxied legacy APIs, or "log-only" firewall rules face the highest immediate risk. The gap between speed of offense and speed of human response leaves little margin for passive monitoring. Cloudflare also emphasized that valid-looking traffic fueled by stolen credentials makes detection harder for security teams.

## What to Watch Next

Cloudflare used the post to introduce an **Autonomous WAF** in closed beta for Enterprise customers, designed to compare traffic against each zone's baseline roughly every 10 minutes instead of relying only on static signatures. The company also urged organizations to inventory every public asset, switch managed firewall rules from log-only mode to active blocking, and place internal and non-production tools behind identity-gated access.

Cloudflare CEO Matthew Prince told CNBC last week, according to Business Insider, that banks face the cybersecurity equivalent of "Y2K every single day," and predicted disruptions will persist for the next two years. Whether automated, behavior-based defenses can close the speed gap before routine development sprawl turns into a wave of major breaches will be one of the central security tests of 2027.

## Sources

- [Lessons from the front lines: Defending against AI-powered cyber attacks — Cloudflare Blog](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)
- [Cloudflare reports 3,000% jump in cyberattack response calls in December as AI hacking takes off — TechCrunch](https://techcrunch.com/2026/12/23/cloudflare-reports-3000-jump-in-cyberattack-response-calls-in-december-as-ai-hacking-takes-off/)
- [Cloudflare says cyberattack help requests rose 3,000% as AI attacks surge — Business Insider](https://www.businessinsider.com/cloudflare-cyberattacks-increase-3000-ai-cybersecurity-2026-12)
