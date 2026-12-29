---
description: >-
  Describe the app that your team needs in plain words. Navixy Forge builds it
  on your workspace's data, and you launch it for your team.
tags:
  - overview
  - beta
---

# Navixy Forge

Most fleet teams have tasks that no existing product fully covers. For example, you might need a service plan with your own intervals or a list of work orders for your workshop. Navixy Forge can build an app for that exact task. Describe what you want in plain words in a chat message, and Forge will design the app, build it on your workspace's data, check it, and open a preview. No need to write a single string of code.

This is a maintenance app that Forge built from a one-sentence request. The app takes the mileage of each vehicle from Navixy and shows when the next service is due.

<figure><img src=".gitbook/assets/forge-app-example.png" alt="A maintenance app built by Forge. The due list shows the number of overdue services, a search field, and the vehicles with the distance left until the next service."><figcaption></figcaption></figure>

{% hint style="info" %}
Forge is in a pilot. See [Pilot terms](how-forge-apps-work.md#pilot-terms) to learn how an app's data is kept during the pilot.
{% endhint %}

## What you can do with Forge

* **Get a working app from a description.** You say what the app is for and what it must do. Forge builds the pages, connects them to your Navixy data, and checks the result.
* **Test an app before your team sees it.** Each new version opens in a preview that only the app's creator can open. The preview and the launched app have separate data.
* **Choose who can open an app.** You launch an app for yourself or for everyone in the workspace, and you can change this later.
* **Change an app at any time.** Describe a change in the same chat, and Forge will build a new version. The data that the app already stores will stay in place.
* **Control what an app can access.** Before you open the preview of a new app, Forge shows what the app reads from Navixy and what it stores, and you confirm it. Until the first launch, Forge asks you to confirm each new version. After that, it asks only when a version reads a new kind of data or changes what the app stores. The app reads Navixy data with the rights of the user who opened it and can't change that data. Each user sees only the Navixy data that their role allows.

## Who Forge is for

Forge is for the people who know what their team needs and don't write code: a fleet manager, an operations lead, or a partner who sets up Navixy for customers. You build an app for a [workspace](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/organization/manage-workspaces) that you're a member of, and the other members work with it.

## How Forge works

Here's a typical workflow:

1. You describe the app in the chat or start from an example.
2. Forge builds the app and shows each step in the chat. When the app passes the checks, you confirm what it can access and open it in a preview.
3. You try the preview and launch the app for yourself or for everyone in the workspace. Users open the launched app at its own address and sign in with their Navixy accounts.
4. You change the app from the same chat. Each change creates a new version, which you try in the preview and then launch.

An app reads Navixy data and doesn't change it. It works in one workspace. See [How Forge apps work](how-forge-apps-work.md) to learn what an app can read, what it stores, and what it can't do.

## Key concepts

| Term | Description |
| --- | --- |
| App | A web app that Forge builds for one workspace. It has its own pages and its own stored data. |
| Request | Your description of the app or of a change, in plain words. |
| Build | The work that Forge does on one request. A build that succeeds creates a new version. |
| Version | The app created by a single build. Versions start at 1. |
| Preview | The place where you try a new version. Only the user who created the app can open it. |
| Launched app | The version at the app's permanent address. Either you alone or everyone in the workspace can open it. |
| Control panel | The page where you check an app's health, choose who can open the app, and restart, stop, or delete it. |
| Spending limit | The amount that Forge can spend in a month on the builds of one workspace. Each request uses part of it. |

## Where to start

* [Getting started](getting-started.md): Build your first app, try it in the preview, and launch it for your team.
* [Write requests](write-requests.md): Describe an app so that Forge builds what your team needs, and change it step by step.
* [Manage apps](manage-apps.md): Change an app, launch a new version, choose who can open it, and check that it works.
* [How Forge apps work](how-forge-apps-work.md): Learn what an app can read and store, who can open it, and which limits apply.
* [Troubleshooting](troubleshooting.md): Find out what to do when a build fails or an app doesn't open.
