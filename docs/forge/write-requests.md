---
description: >-
  Describe an app so that Navixy Forge builds what your team needs: what to put
  in a request, what to leave out, and how to change an app step by step.
tags:
  - guide
  - beta
---

# Write requests

A request is your description of an app or a change you want to make written in plain words. Navixy Forge builds the app from the request alone, so a clear request is more likely to produce a working app on the first try. This guide explains what to put in a request and how to describe what you want the app to do. It also shows how to change an app in small steps.

The guide is for anyone who builds apps with Forge. Before you start, read [Getting started](getting-started.md) to learn how to send a request and launch an app.

## 1. Decide the purpose of the app

Before you write, answer these questions for yourself:

* Who uses the app? For example, a maintenance manager, a dispatcher, or a workshop.
* What decision or task does the app help with? For example, which vehicles are due for service this week.
* Which Navixy data does the app need? For example, assets, their mileage, or geo objects.
* What does the app store that Navixy doesn't have? For example, service plans, work orders, or a list of workshops.

An app reads the data of one workspace and shows each user only what their role allows. It sees the current state of each asset and device, not their history. See [How Forge apps work](how-forge-apps-work.md) for the full list of what an app can read.

The app can only use a reading that your GPS devices actually send. If the app needs mileage or engine hours, check that the devices report them. To learn how to see a device's readings, see [Check an asset's current readings](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking/track-assets#check-an-assets-current-readings) in the Location Intelligence documentation.

## 2. Describe the app

A good request names the users, the pages, the data that the app stores, and the rules with their numbers. Forge doesn't ask follow-up questions, so what the request leaves out, Forge decides for you.

The following request is too short. Forge has to guess the pages, the rules, and what to store:

```text
Build an app for our maintenance team.
```

The following request gives Forge everything that it needs:

{% code overflow="wrap" %}
```text
Build an app that tells our maintenance manager which vehicles are due for service and tracks the work until it is done.
The manager sets service plans for one vehicle or several: every 15,000 km, 250 engine hours or 180 days, whichever comes first, with a warning 10% before the limit.
A due list shows each vehicle's mileage and engine hours, what is left until the next service, and a status: OK, due soon or overdue.
Work orders are open, in progress, done or cancelled, and have a vehicle, a workshop, dates, a total cost and notes.
Closing a work order records the mileage and engine hours and restarts its plan.
Keep a list of workshops with name, address, phone and email.
```
{% endcode %}

When you write your own request, follow these rules:

* Name each page or list and say what it shows: the due list, a page for each vehicle, a list of workshops.
* Give numbers. Write "a warning 10% before the limit," not "a warning before the limit."
* Name the states that an item can have, such as "Open," "In progress," and "Done."
* Name everything that the app stores and its fields. A later change can add data, but Forge never removes or renames what an app already stores.
* Write in the language of the app's users. The app's pages are in the language of your request, unless the request names another language. If a language is written from right to left, such as Arabic, Forge builds the app in English.
* Leave out sign-in, hosting, and addresses. Forge provides them for every app. Users sign in with their Navixy accounts, and the app gets its own address.

## 3. When an app can't do what you want

Some requests need different wording, because Forge apps have limits. The table shows what to ask instead:

| You want | What an app can't do | What to ask for |
| --- | --- | --- |
| A history, such as fuel used per day or trips last month | Read past readings or trips | A counter that the device keeps, such as mileage or engine hours. Or ask the app to save a value each time that someone opens a page. |
| A rule that runs at a set time, such as a daily check | Work when nobody has it open | A rule that the app checks when someone opens a list or a page. |
| A change in Navixy, such as an edited asset | Change Navixy data | Data that the app stores itself, such as a note or a status about the asset. |
| An email or a message to the team | Connect to services outside Navixy | A list or a status in the app that the team checks. |
| Photos or documents, such as pictures from an inspection | Store files | Text that the app stores, such as a note or the number of a document. |

For example, the following request for a fuel report needs a history of readings, so the app can't show it:

{% code overflow="wrap" %}
```text
Build a fuel report: fuel used per vehicle per day, refuels, and suspected drains.
```
{% endcode %}

The following rule works, because the app checks it when someone opens a page:

{% code overflow="wrap" %}
```text
When a vehicle reports a fault code, open one work order for this code. Check it when someone opens the due list or a vehicle's page.
```
{% endcode %}

The app sees only the reading at the moment when someone opens the page. It finds a fault code that the vehicle still reports. It misses a value that rose and fell between 2 visits, such as a high engine temperature.

## 4. Check the result in the preview

Before you send the request, write down what the app must do, one line per item. When the preview opens, check each item and note the result.

For example, for the maintenance app:

* The due list shows the vehicles that your role allows.
* The mileage on a vehicle's page matches the mileage in [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking/track-assets).
* A plan turns "due soon" and "overdue" at the right mileage.
* Closing a work order restarts the plan.

Forge writes to you in the chat in English. If an item fails, describe the problem in a change request, as the next section says.

## 5. Change the app in small steps

A change request describes what to add or fix in an app that already exists. Forge starts from the current version and keeps the data that the app stores.

When you write a change request, follow these rules:

* Ask for one change, or a few related changes, in each request. A small change is easier to check in the preview.
* Describe the result, not only the problem. Write "Show the workshop's phone on the work order page," not "The phone is missing."
* Say what must stay as it is, if the change touches a page that works well.
* Check the preview after each change against your list, before you launch it.

Each build that you ask for uses part of your workspace's spending limit, also a build that fails. A clear change request saves a second build to fix the first one.

{% hint style="success" %}
You know what to put in a request and how to word what an app can't do directly. You can also check the result and change it.
{% endhint %}

## Next steps

* [Getting started](getting-started.md): Send your first request and launch the app.
* [Manage apps](manage-apps.md): Change an app, launch a new version, and check that the app works.
* [How Forge apps work](how-forge-apps-work.md): Learn what an app can read and store and which limits apply.
