---
title: Newly added tracker is blocked right after activation
description: Fix a newly blocked tracker by topping up user balance, adjusting plan fee, enabling free days, or adding a sign-up bonus
tags:
  - legacy
---

# Newly added tracker is blocked right after activation

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Why is my newly added tracker blocked right after activation?

## Answer

This usually happens when:

* the assigned service plan has a monthly fee
* the user's balance can't cover the charge

When the tracker starts sending data, the platform charges the user for the billing period.

If the balance is too low, the platform blocks the tracker.

Fix options:

* top up the user balance
* change the default plan fee
* use free days
* use a bonus equal to the first month's fee

This behavior is part of the platform's automated billing system and is intended to prevent unpaid service usage.
