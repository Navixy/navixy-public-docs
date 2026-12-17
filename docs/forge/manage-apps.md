---
hidden: true
noIndex: true
description: >-
  How to open, change, and launch an app built by Navixy Forge, check what the
  app can access, and check that it works.
tags:
  - how-to
  - beta
---

# Manage apps

After Navixy Forge builds an app, you keep working on it on the same page. You change it, launch new versions, and check that it runs. Each task described on this page assumes that the app already has at least one version.

## Open an app

When you open Forge, it shows the newest app of your workspaces. The name of the open app is at the top of the page, next to **Forge**.

To open another app, follow these steps:

1. Click the name of the open app at the top of the page. A list opens with the 20 newest apps of your workspaces, including the apps of other members.
2. Select the app.

To start a new app, select **New app** at the end of the list.

## Change an app

You change an app with a request, the same way that you created it. Forge builds a new version and shows it in the preview. The launched app doesn't change until you launch the new version, and the data that the app stores stays in place.

To change an app, follow these steps:

1. Open the app.
2. In the message field, describe the change. After the first build, Forge offers a ready change above the field. Click it to put it in the field.
3. Click **Send**.

While Forge works on the app, the message field is locked. You can send the next change when the build ends.

The chat keeps every request and build of the app. To see older requests, click **Show earlier requests** at the top of the chat.

## Launch a new version

When the preview has a newer version than the launched app, the top of the page shows the mark **Changes not launched**. It also shows the number of the launched version after **Launched version**. Launching replaces the version that your team uses with the new version.

To launch the new version, follow these steps:

1. Open the app.
2. If the preview panel shows **Confirm permissions**, check the lists under **Navixy queries** and **Stored fields**, and click **Confirm permissions**.
3. Click **Launch changes** at the top right of the page.

Forge asks you to confirm only when the new version reads new data from Navixy or changes what the app stores. Launching takes up to a minute. When it ends, the top of the page shows the new version's number after **Launched version**.

## Check what an app can access

Forge keeps a list of what each version reads from Navixy and what it stores. You can read the list at any time, for example, before you give the app to more users.

To read the list, open the app. The preview panel shows the list for the version in the preview, under the version's permissions:

* **Navixy queries**: The Navixy data that the version reads
* **Stored fields**: Each table and field that the app stores, with the type of its data

When the version needs your confirmation, the panel shows **Confirm permissions**. When it's confirmed or needs no confirmation, the panel shows **Open preview**. A version that tries to connect to a service outside Navixy is blocked, and you can't confirm or open it.

## Check that an app works

Forge shows the health of the preview and of the launched app separately, in the preview panel. The health of the preview is next to the **App** tab. The health of the launched app is next to **Launched version** and its number. While an app is starting, Forge updates its health by itself. To read the health again later, reload the page.

The health has one of these values:

| Value | Meaning |
| --- | --- |
| **Running** | The app works and opens at its address. |
| **Starting** | The app is starting. An app that nobody uses for some time stops and starts again when someone opens it. |
| **Not responding** | The app doesn't open. See [The app doesn't open](troubleshooting.md#the-app-doesnt-open). |

## Open a launched app

You and the other members of the app's [workspace](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/organization/manage-workspaces) open the launched app at its permanent address.

To open the app, follow these steps:

1. Open the app in Forge.
2. In the preview panel, click **Open app**. The app opens in a new browser tab.

To give the app to your team, send them the address that the top of the page shows after **Permanent address**. Each user signs in with a Navixy account.
