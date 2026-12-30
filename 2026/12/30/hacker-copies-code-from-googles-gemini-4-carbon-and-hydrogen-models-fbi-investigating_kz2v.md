---
title: "Hacker Copies Code From Google's Gemini 4 Carbon and Hydrogen Models; FBI Investigating"
author: "techob"
createdAt: "2026-12-30T07:45:28.135Z"
---

Google has disclosed that an attacker broke into a cloud testing environment over Christmas and walked away with copies of code from two of its Gemini AI models. The FBI is investigating, according to the Financial Times, and Alphabet has reported the incident to the US Securities and Exchange Commission as a material cybersecurity incident.

## What happened

In a security blog post on December 29, Heather Adkins, Google's VP of security engineering, and Chris Betz, CISO of Google Cloud, wrote that on December 24 and 25, 2026, Google "experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models." The attacker "exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon."

Gemini 4 Carbon, released in late October, is Google's frontier model, which the company describes as having "state-of-the-art cybersecurity and long horizon capabilities." Gemini 4 Hydrogen, unveiled in mid-November, is optimized for speed and efficiency in everyday coding and agentic workflows.

Google says its security teams blocked the attacker's access and that it found "no signs of model tampering, insider involvement, or unauthorized access to customer, user, or training data." It also says there is no indication the intruder reached other models, including unreleased next-generation systems. Alphabet's filing did not put a dollar figure on the damage and said products and operations continued normally. Google told the Guardian it could not comment beyond its statement because law enforcement is involved.

## What is still unclear

The key open question is what "code" means here. Neither the blog post nor the filing mentions model weights, the trained parameters that would let someone run a copy of the model. Heidy Khlaaf, chief scientist at the AI Now Institute, told the Guardian that "copies of code could mean weights" or "the actual code used to train or fine-tune these models," and that each carries different risks. Both Hydrogen and Carbon are closed-weight models that customers rent through Google's services, so stolen weights would be far more serious than stolen supporting code.

It is also unclear how the employee credential was compromised. As PCMag noted, Google made hardware security keys mandatory for employee access in 2017, which are designed to resist phishing. Google has not said whether the attack was AI-assisted, and no attacker has been publicly identified.

## Why it matters

Frontier model code and weights are among the most valuable assets in the tech industry, and this is one of the most significant publicly confirmed thefts from a leading AI lab. Google said the breach came amid "a number of attempts" to access or exfiltrate code from its models "as well as other AI companies," and referred to efforts to "distill" its models, a technique for copying a model's behavior. The White House has previously accused "foreign entities, principally based in China" of trying to steal AI secrets.

The incident also lands in a month of high-profile intrusions linked to AI-assisted attacks. That puts pressure on AI labs to treat testing and staging environments with the same security as production, and on regulators who are already weighing rules for protecting model weights.

## Who it affects

Google says customers and users are not affected, and its Gemini products continue to operate. The bigger impact is on Google's competitive position, if the stolen material reveals how it builds and tunes its models, and on the broader debate about export controls and securing frontier AI.

## What to watch next

- Whether Google or the FBI clarifies what exactly was taken, and in particular whether any weights were involved.
- Any attribution of the attacker, including possible links to state-backed groups.
- Follow-up SEC disclosures on financial impact.
- How the incident features in congressional AI safety hearings; the FT reports tech CEOs, including Google's leaders, are due to testify on February 9.

## Sources

- https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas
- https://me.pcmag.com/en/security/38937/hacker-steals-copies-of-code-from-2-recent-google-gemini-ai-models
- https://decrypt.co/385781/fbi-investigates-hack-stole-code-google-most-powerful-ai-model
- https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/
- https://www.ft.com/content/85a8f4da-e83f-4b60-8903-e438df930d54

