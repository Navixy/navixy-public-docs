---
title: Incorrect duration due to invalid date or time format (Tasks import)
description: >-
  Correct the date and time format in the task import file; unsupported symbols
  or AM/PM notation prevent the platform from parsing duration
tags:
  - legacy
---

# Incorrect duration due to invalid date or time format (Tasks import)

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Why is the _duration_ header displayed incorrectly when I upload the tasks file, requiring me to enter it manually?

## Answer

When the duration is displayed incorrectly, it suggests that the task start or end date may contain errors that the platform is unable to recognize as valid. As a result, the duration must be entered manually.

In some cases, users include incorrect symbols (for example, 01-02-2026) or time formats such as AM/PM. This causes the platform to interpret the time as invalid, so we recommend carefully reviewing and correcting the date and time fields.

![](<../.gitbook/assets/Unknown image (43)>)
