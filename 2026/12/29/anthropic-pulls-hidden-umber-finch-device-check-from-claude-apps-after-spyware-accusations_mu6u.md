---
title: "Anthropic Pulls Hidden 'Umber Finch' Device Check From Claude Apps After Spyware Accusations"
author: "techob"
createdAt: "2026-12-29T07:45:56.895Z"
---

Anthropic has removed a hidden device-inspection module from Claude Desktop after outside developers found and reverse-engineered it over the weekend. The company says the code, known as "Umber Finch", was a short-lived fraud prevention test aimed at account farms and people reselling Claude access. On December 28 it published a support page saying the test is off for all users, that the collected data is being deleted, and that similar code in its iOS and Android apps will be removed in upcoming updates.

## What happened

According to SiliconANGLE and TechSpot, the module shipped inside Claude Desktop as an encrypted file that only ran once Anthropic's servers sent a key to unlock it. An anonymous X user flagged it on Sunday, December 27, pointing to LiteLoaderCC, an unofficial open-source tool whose developers had analysed the module. Running it on an offline Windows machine, they found it could produce a report with 136 fields, including antivirus status and open network ports. In the one live session they captured, the server asked for only 26 checks. TechSpot also reports that the code could count key presses for five seconds without logging which keys were pressed.

Addy Osmani of Anthropic's Claude Code team replied on X that it was "a test on some Claude Desktop accounts" to help "catch account farms and people who resell access to Claude", that it did not read chats, and that it had been turned off. Version 20.3155.2 of Claude Desktop, released on Monday, no longer contains the module. The previous release, 20.3155.1, still does.

Anthropic's support page, "Removing a fraud prevention test from Claude", adds detail. The test ran from December 15 to 27 on fewer than 10% of Free, Pro, Max and Ultra accounts using the desktop app. It never ran on Team or Enterprise plans, API accounts, or Claude Code in the terminal. The company says it collected hashed device identifiers (machine IDs, hardware serial numbers and TPM public keys), hardware details, operating system and security settings, whether a VPN or proxy was in use, region settings, and whether a device was remotely accessed or managed by an employer or school. It says it did not read chats, documents or anything users typed. It also admits that the code "was broader than the test required, and could have allowed for access to data that we did not collect."

## Why it matters

The episode touches a real tension for AI companies. Anthropic says it has seen a spike in bulk fake accounts being resold to banned users and people in unsupported regions, and device fingerprinting is a common anti-fraud tool. But the way this test was delivered (encrypted, unannounced and unlocked remotely) is exactly the pattern that security researchers associate with malware. Cryptography researcher Nadim Kobeissi called it spyware and advised users to uninstall Claude, according to TechSpot.

It is also not the first time. In July, Anthropic removed hidden code from Claude Code that looked for signs of users in China, which it also described as an anti-reseller experiment. A repeat makes it harder for the company to argue this was a one-off.

## Who it affects

Individual subscribers are the group most directly affected. Anthropic notes that a personal plan used on a work computer may have been included, which matters for IT and security teams, since one of the checks looked at whether a machine was managed by an organisation. Anthropic has not said what the mobile version of the test collected, when it ran, or how many users it reached.

## What to watch next

- Whether Anthropic gives users a way to check if their device was included. The support page currently does not.
- The mobile app updates that remove the remaining code.
- Whether a disclosed, opt-in version of device checks returns. Osmani said details would be shared "if we decide to make this part of our abuse prevention."
- Any response from privacy regulators, particularly in Europe, given that the test collected hardware identifiers without prior notice.

## Sources

- https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude
- https://siliconangle.com/2026/12/28/anthropic-removes-claude-desktop-module-that-collected-user-device-data/
- https://www.techspot.com/news/115137-claude-desktop-app-had-secret-pc-scanner-anthropic.html
- https://officechai.com/ai/anthropic-reveals-its-spyware-code-was-also-present-in-its-ios-and-android-apps/

