---
title: How to prepare for the update?
description: Verify Java and MySQL versions meet current requirements. Upgrade software components before platform updates to prevent service failure
tags:
  - legacy
---

# How to prepare for the update?

{% include "../../.gitbook/includes/legacy-note.md" %}

## What to check before the Navixy On-Premise update?

The main thing to check is that you are using the software required by the latest version. This mainly applies to Java and MySQL versions. Check the software requirements instruction: [Server software](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/requirements/server-software).

Since the platform code is being upgraded to meet modern requirements and support new features, using outdated software will prevent the platform services from running properly. Therefore, the software must be upgraded in advance before the platform update.

Please note: in most cases, new versions of Java and MySQL are backward compatible with the old version of Navixy, so updating these components in advance doesn't cause any operational problems.

## Do I need to update the hardware?

In general, no. Although the platform is gradually becoming more capable and gaining new features, resource consumption is not increasing dramatically.

Hardware upgrades should only be performed when you are clearly experiencing a shortage of resources, as confirmed by monitoring or internal tools on the server.

## Do I need to notify the Navixy team about the upcoming update?

This isn't necessary. If you are experienced in administration, have considered all requirements, and have performed platform updates before, then you don't need a Navixy technical specialist's presence. The update is a routine process, and is mostly automated.

If you are performing the update for the first time and are afraid of making mistakes, contact Navixy technical support, inform them of your plans, and coordinate the update time. Engineers will be in touch to assist you urgently when needed.

## Links

* [Server software requirements](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/requirements/server-software)
