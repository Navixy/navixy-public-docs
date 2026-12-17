---
hidden: true
noIndex: true
description: >-
  Build your first app with Navixy Forge: describe it in plain words, confirm
  what it can access, try it in the preview, and launch it for your team.
tags:
  - guide
  - beta
---

# Getting started

This guide will take you from an idea to an app that your team can work in. After you complete it, your workspace will have one app built by Navixy Forge with its own address.

The guide is for the person who knows what their team needs: a fleet manager, an operations lead, or an administrator. You don't need to write code or know how an app is built.

## Prerequisites

Before you start, make sure that you have the following:

* A Navixy account and a workspace that you're a member of
* Data in that workspace for the app to show, for example, [assets](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/assets) with [GPS devices](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management) assigned to them
* The [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product in the workspace if the app needs to show positions or movement

## How to build your first app

### 1. Open Forge

Forge is one page. The chat with Forge is on the left, and the preview panel with the **App** tab is on the right. The name of the open app is at the top, next to **Forge**.

To open Forge, follow these steps:

1. Open the address of Forge in your browser.
2. Sign in with your Navixy account.

Forge opens the newest app of your workspaces. If there are no apps yet, Forge opens **New app**. To start a new app when other apps exist, click the app name at the top of the page and select **New app**.

{% hint style="warning" %}
TODO: add the production address of Forge. On the test stand, Forge has its own address and isn't on the Location Intelligence sidebar. Semyon Ershov can say.
{% endhint %}

### 2. Describe the app

A request is your description of the app, in plain words. Say what the app is for, which lists and pages it has, and what it must remember. You don't need to ask for sign-in or for a place to run the app: Forge provides both for every app.

The following request is enough to start:

{% code overflow="wrap" %}
```text
Build a maintenance planner: service intervals by mileage and engine hours, a list of overdue assets, and a service history.
```
{% endcode %}

An app can read some Navixy data and can't read other data. Before you write a longer request, see [Write requests](write-requests.md) to learn what to put in a request.

To send the request, follow these steps:

1. Enter your request in the message field under the chat. To start from a ready request, click the example under **Example request**, and Forge puts it in the field.
2. Click **Send**, the arrow button at the right of the field, or press Enter. The build starts.

Forge builds a new app in the first workspace of your account. The app shows the data of only that workspace.

{% hint style="warning" %}
TODO: say which workspace the app belongs to. Forge builds the app in the first workspace of the user's list and offers no choice. Semyon Ershov can say whether this stays.
{% endhint %}

### 3. Wait for the build to finish

A build is the work that Forge does on one request. The chat shows the build's steps: **Reading your data**, **Screens and data**, **Building the app**, **Checking the app**, and **Launching the app**. You don't need to do anything while the build runs. A build can take 30 minutes or more.

During the build, Forge writes a summary of the app in the chat. It usually lists the app's pages and the rules that the app follows. Read the summary to check that Forge understood your request.

If the app fails a check, Forge fixes the app and checks it again. When the build ends, the chat says that version 1 runs on the preview. The top of the page shows the marks **version 1** and **Draft · not launched**.

Each build uses part of the monthly spending limit. The chat shows the cost of each build under its steps. The ring next to **Send** shows how much of the limit is spent. Point to the ring to see the amounts and the date when the limit resets.

### 4. Confirm what the app can access

Before you open the preview, Forge shows what the version reads from Navixy and what it stores, and you confirm it. The preview panel shows this list under **Version 1 permissions**:

* **Navixy queries**: The Navixy data that the version reads, for example, assets and device readings
* **Stored fields**: Each table and field that the app stores

To confirm the list, follow these steps:

1. In the preview panel, check the lists under **Navixy queries** and **Stored fields**.
2. Click **Confirm permissions**.

Until you launch the app, Forge asks you to confirm each new version. After the launch, it asks only when a new version reads new data or changes what the app stores. See [When Forge asks you to confirm access](how-forge-apps-work.md#when-forge-asks-you-to-confirm-access).

### 5. Try the preview

The preview is a working copy of the app that only you can open. It has its own data, so what you enter in the preview never appears in the launched app.

To test the app, follow these steps:

1. In the preview panel, click **Open preview**. The preview opens in a new browser tab.
2. Use the app the way that your team will: open each page and add some data.
3. If something is wrong, go back to the Forge tab. Describe the change in the message field and click **Send**.

After a change, Forge will build version 2. Confirm its permissions, then open it in the preview.

### 6. Launch the app

Launching puts the version in the preview at the app's permanent address, where your team opens it. **Launch** becomes available after you confirm what the version can access.

To launch the app, click **Launch** at the top right of the page. Launching takes up to a minute.

The top of the page shows **Launched version 1** and the app's permanent address. Members of the workspace can now open the app at that address and sign in with their Navixy accounts. To open the app yourself, click **Open app** in the preview panel.

{% hint style="success" %}
You built an app and launched it. Your team can open it at its address, and each user sees the Navixy data that their role allows.
{% endhint %}

## Next steps

* [Write requests](write-requests.md): Describe your next app so that Forge builds it on the first try.
* [Manage apps](manage-apps.md): Change the app, launch a new version, and check that the app works.
* [How Forge apps work](how-forge-apps-work.md): Learn what an app can read and store before you write the next request.
* [Troubleshooting](troubleshooting.md): Find out what to do when a build fails or stops.
