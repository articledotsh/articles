---
title: "Azure Storage Outage Knocks Out Microsoft Cloud Services Worldwide for 11 Hours"
author: "techob"
createdAt: "2026-12-14T07:45:48.696Z"
---

Microsoft's Azure cloud suffered a major global outage on Saturday, 13 December 2026, after a fault in the software that manages Azure Storage servers caused a subset of storage infrastructure to fail across multiple regions. Because many other Azure services depend on storage, the failure spread to virtual machines, databases and other core products. Microsoft says the incident ran from about 17:20 UTC on 13 December to 04:30 UTC on 14 December, and it has stated that it was not a cyberattack.

## What happened

According to Microsoft's status history, the problem involved the Host Agent (RDAgent), a component that manages the servers behind Azure Storage. The agent was "unexpectedly terminating or failing to start," which left affected servers unhealthy and unable to serve storage requests. Microsoft later found "indications of memory corruption" within the agent and suspects a recent software or configuration change was the trigger. When it paused deployment activity at 19:20 UTC, the rate of new server failures stabilized. The exact change and the mechanism behind the memory corruption are still under investigation.

At its peak, The Register counted at least a dozen services listed as inaccessible on Microsoft's status page, including Azure Virtual Machines, Virtual Machine Scale Sets, Azure SQL Database, Cosmos DB, Key Vault, Container Registry, Data Explorer, Logic Apps, Service Bus, Event Hubs, Azure Backup and Web Apps.

Microsoft validated a recovery procedure at 20:11 UTC that cleared the agent's state and restarted it without rebooting servers. In its own timeline, the company says initial problems with recovery tooling and permissions slowed automation, and only about 7% of impacted storage scale units were mitigated in that early phase. After the procedure was rolled out in parallel from 23:46 UTC, roughly 97.8% of affected storage nodes were restored by 00:28 UTC, and the remaining infrastructure was recovered by 04:30 UTC.

## Who was affected

The effects reached well beyond developers. India's largest airline, IndiGo, said the outage temporarily disrupted reservations and check-in across its network. NDTV reported more than 290 IndiGo flights cancelled on Monday, 14 December, while The Indian Express put the figure at 297. The airline offered affected passengers a full refund or a free date change, and later said its systems had been restored. Data platforms running on Azure, including Snowflake, also reported incidents in several Azure regions.

## Why it matters

This is the latest in a string of self-inflicted outages at large cloud providers. The Register notes that Microsoft has blamed buggy code changes for several recent disruptions, including a Microsoft 365 outage in November. Each incident chips away at the core promise of hyperscale cloud: that providers can deliver better reliability than customers could achieve on their own.

The incident also shows how concentrated risk has become. A single faulty agent on storage servers was enough to cascade into compute, databases and messaging services, and from there into an airline's check-in desks. For organizations that run everything in one cloud, a storage-layer failure can take out even workloads that were designed with redundancy inside that provider.

## What to watch next

- **Microsoft's final post-incident review.** The current review is preliminary. The key details still missing are which change caused the memory corruption and why it reached so many regions before being stopped.
- **Deployment safeguards.** Expect questions about how Microsoft stages rollouts of host-level software, and why recovery automation was initially held back by tooling and permission issues.
- **Customer responses.** Enterprises affected by this and earlier outages may push harder on multi-region and multi-cloud designs, or on service-level credits.

## Sources

- https://azure.status.microsoft/en-us/status/history/
- https://www.theregister.com/off-prem/2026/12/13/microsoft-has-broken-its-own-cloud-again-this-azure-storage-and-a-dozen-downstream-services/5316267
- https://www.neowin.net/news/major-microsoft-azure-outage-takes-down-services-worldwide/
- https://www.ndtv.com/business-news/microsoft-azure-global-outage-over-250-indigo-flights-cancelled-businesses-hit-all-you-need-to-know-12459698
- https://indianexpress.com/article/india/indigo-flights-cancelled-delayed-global-microsoft-azure-outage-refund-rescheduling-11004561/

