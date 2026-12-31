---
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
* The [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product in the workspace if the app needs positions, movement, or device readings, such as mileage and engine hours

## How to build your first app

### 1. Open Forge

Forge has 2 sections. **Home** is where you start a new app. **Forge apps** lists the apps that already exist.

To open Forge, follow these steps:

1. In your browser, open the address for your organization's region:
   * European Union: [forge.eu.navixy.com](https://forge.eu.navixy.com)
   * United States: [forge.us.navixy.com](https://forge.us.navixy.com)
2. Sign in with your Navixy account. Forge opens on **Home**.

### 2. Describe the app

A request is your description of the app, in plain words. Say what the app is for, which lists and pages it has, and what it must remember. You don't need to ask for sign-in or for a place to run the app: Forge provides both for every app.

The following request is enough to start:

{% code overflow="wrap" %}
```text
Build a maintenance planner: service intervals by mileage and engine hours, a list of overdue assets, and a service history.
```
{% endcode %}

An app can read some Navixy data and can't read other data. Before you write a longer request, see [Write requests](write-requests.md) to learn what to put in a request.

Forge builds the app in the workspace that is selected in the navigation menu. The app shows the data of only that workspace.

To send the request, follow these steps:

1. In the navigation menu, check that the right workspace is selected.
2. On the **Home** page, enter your request in the request field. To use a ready request, click **Maintenance planner** next to **Try** under the field.
3. Click <picture><source srcset=".gitbook/assets/icons/arrow_upward-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/arrow_upward.svg" alt="Send" data-size="line"></picture> or press Enter. The builder opens with the chat, and the build starts.

<figure><img src=".gitbook/assets/forge-home.png" alt="The Home page of Forge. The request field has a ready request, the spending limit ring, and the Send button. Ready requests are listed next to Try."><figcaption></figcaption></figure>

### 3. Wait for the build to finish

A build is the work that Forge does on one request. The chat shows the build's steps: **Reading your data**, **Screens and data**, **Building the app**, **Checking the app**, **Testing the app**, and **Launching the app**. The last step starts the preview, not the app for your team. You don't need to do anything while the build runs. A build usually takes 10 to 15 minutes. It can take much longer if Forge has to fix the app.

During the build, Forge writes a summary in the chat that says what the app does. Read the summary to check that Forge understood your request.

Forge checks the app and then uses it in a browser to see that it does what you asked for. If something fails, Forge fixes the app once and checks it again. If the app still doesn't pass, the build fails. See [A build fails](troubleshooting.md#a-build-fails).

When the build succeeds, the chat says that version 1 is ready in the preview. The app's state at the top of the page is **Draft**.

Each build that you ask for uses part of your workspace's monthly spending limit. The **Workspace spending limit** ring in the request field shows how much of the limit is spent. Click the ring to see the date when the limit resets.

### 4. Confirm what the app can access

Before you open the preview, Forge shows what the version reads from Navixy and what it stores, and you confirm it. The **Preview** panel shows the list:

* **Reads from Navixy**: The Navixy data that the version reads, by the names that Forge uses, for example, **Assets** and **DeviceStates**
* **Stores**: Each table that the app stores, with its fields
* A last line that says whether the version connects to anything outside Navixy

To confirm the list, follow these steps:

1. In the **Preview** panel, check the data under **Reads from Navixy** and under **Stores**.
2. Click **Confirm**.

<figure><img src=".gitbook/assets/forge-confirm-access.png" alt="The builder after a build. The chat has a summary of the app. The Preview panel lists what the app reads from Navixy and what it stores, with the Confirm button below."><figcaption></figcaption></figure>

Until you launch the app, Forge asks you to confirm each new version. After the launch, it asks only when a new version reads a new kind of data or changes what the app stores. See [When Forge asks you to confirm access](how-forge-apps-work.md#when-forge-asks-you-to-confirm-access).

### 5. Try the preview

The preview is a working copy of the app that only you, the app's creator, can open. It has its own data, so what you enter in the preview never appears in the launched app. Forge checks the app with sample data, so the preview is the first place where the app shows the data of your workspace.

To test the app, follow these steps:

1. In the **Preview** panel, click **Open preview**. The preview opens in a new browser tab.
2. Use the app the way that your team will: open each page and add some data.
3. If something is wrong, go back to the Forge tab. Describe the change in the request field and click <picture><source srcset=".gitbook/assets/icons/arrow_upward-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/arrow_upward.svg" alt="Send" data-size="line"></picture>.

After a change, Forge will build version 2. Confirm what it can access, then open it in the preview.

### 6. Launch the app

Launching puts the version in the preview at the app's permanent address. At the first launch, you choose who the app is for:

* **Only me**: Only you can open the app and see it in Forge.
* **Everyone in** your workspace: All members of the workspace can open the app.

Only the person who created the app can launch it for the first time.

To launch the app, follow these steps:

1. Click **Launch** at the top right of the page. A window asks who the app is for.
2. Select who can open the app. **Only me** is selected by default.
3. Click **Launch**.

<figure><img src=".gitbook/assets/forge-launch-window.png" alt="The window of the first launch. It asks who the app is for, with the options Only me and Everyone in the workspace, and has the buttons Cancel and Launch."><figcaption></figcaption></figure>

The app's state changes to **Launched version 1**. To find the app's address, click <picture><source srcset=".gitbook/assets/icons/monitor_heart-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/monitor_heart.svg" alt="Health" data-size="line"></picture> at the top of the page. The control panel opens and shows the address under **Launched app**. Send the address to your team if you launched the app for everyone. Each user signs in with their Navixy account.

You can change your choice later. See [Change who can open an app](manage-apps.md#change-who-can-open-an-app).

{% hint style="success" %}
You built an app and launched it. Each user who opens it sees the Navixy data that their role allows.
{% endhint %}

## Next steps

* [Write requests](write-requests.md): Describe your next app so that Forge builds it on the first try.
* [Manage apps](manage-apps.md): Change the app, launch a new version, and choose who can open it.
* [How Forge apps work](how-forge-apps-work.md): Learn what an app can read and store before you write the next request.
* [Troubleshooting](troubleshooting.md): Find out what to do when a build fails or stops.
