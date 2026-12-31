---
description: >-
  How to change an app built by Navixy Forge, launch a new version, choose who
  can open the app, check that it works, and stop or delete it.
tags:
  - how-to
  - beta
---

# Manage apps

After Navixy Forge builds an app, you can keep working on it from **Forge apps**. You can change the app, launch new versions, choose who can open it, and check that it works. Each task described on this page assumes that the app already has at least one version.

**Forge apps** lists the apps of the [workspace](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/organization/manage-workspaces) that is selected in the navigation menu. You see every app that you created and the apps that other members launched for everyone in the workspace. You can change such an app and launch its new versions, but only its creator can open its preview.

<figure><img src=".gitbook/assets/forge-solutions.png" alt="The Forge apps page with a search field, filters by state, and the entries of two apps. Each entry shows the state and the health of the app and has icons that open the builder, the control panel, and the launched app."><figcaption></figcaption></figure>

## Change an app

You change an app with a request, the same way that you created it. Forge builds a new version and shows it in the preview. The new version doesn't reach the launched app until you launch it, and the data that the app stores stays in place.

To change an app, follow these steps:

1. Go to **Forge apps** and open the app.
2. In the request field, describe the change.
3. Click <picture><source srcset=".gitbook/assets/icons/arrow_upward-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/arrow_upward.svg" alt="Send" data-size="line"></picture>.

While Forge works on the app, the request field is locked. You can send the next change when the build ends.

If the new version needs your confirmation, the **Preview** panel shows what it reads and stores before it opens the preview. See [When Forge asks you to confirm access](how-forge-apps-work.md#when-forge-asks-you-to-confirm-access).

## Launch a new version

An app with a new version in the preview has the state **Changes not launched**. Launching replaces the version that your team uses with the new version.

To launch the new version, follow these steps:

1. Go to **Forge apps** and open the app.
2. Click **Launch changes**. A window asks whether to launch the new version.
3. If the window lists what the version reads and stores, check the list.
4. Click **Launch**.

The window has the list only when the version needs a confirmation and nobody confirmed it in the **Preview** panel. Launching the version confirms the list.

## Check what an app can access

Forge keeps a list of what each version reads from Navixy and what it stores. You can open the list at any time, for example, before you give the app to more users.

To open the list, follow these steps:

1. Go to **Forge apps** and open the app.
2. Click <picture><source srcset=".gitbook/assets/icons/verified_user-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/verified_user.svg" alt="Open what this app can access" data-size="line"></picture> next to the launch button. The panel **What this app can access** opens.

The panel shows the version in the preview: the data under **Reads from Navixy**, the data under **Stores**, and whether the version is confirmed.

## Change who can open an app

You choose who can open an app at its first launch. The control panel shows this choice and lets you change it: only the app's creator or everyone in the workspace. The app must be launched first. Its address, version, and data stay the same.

To change who can open an app, follow these steps:

1. Go to **Forge apps** and click <picture><source srcset=".gitbook/assets/icons/monitor_heart-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/monitor_heart.svg" alt="Health" data-size="line"></picture> in the app's entry. The app's control panel opens.
2. Under the text that says who can open the app, click **Change**.
3. Select who the app is for and click **Change**.

The app's creator and the holders of your organization's [Owner role](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) can make this change. In this window, **Only me** always means the app's creator, also when an Owner makes the change. When an app is open to its creator only, nobody else can find it in Forge. After that, only the creator can open the app to the workspace again.

## Check that an app works

The control panel shows the health of the preview and of the launched app separately, with the version and the address of each. It also shows the load of the app and its latest events, such as a start or a stop with an error.

<figure><img src=".gitbook/assets/forge-control-panel.png" alt="The control panel of an app. It shows who can open the app, and the health, version, and address of the preview and of the launched app. The buttons Open the builder, Stop, and Delete are at the top."><figcaption></figcaption></figure>

To check an app, go to **Forge apps** and click <picture><source srcset=".gitbook/assets/icons/monitor_heart-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/monitor_heart.svg" alt="Health" data-size="line"></picture> in the app's entry. The health has one of these values:

| Value | Meaning |
| --- | --- |
| **Running** | The app works. |
| **Starting** | The app is starting. Wait a moment. |
| **Asleep** | Nobody used the app for some time, so it stopped by itself. It starts again when someone opens it, and the first page can take longer to open. |
| **Stopped** | Someone stopped the app in the control panel. |
| **Not responding** | The app doesn't work. See [The app doesn't open](troubleshooting.md#the-app-doesnt-open). |
| **Unknown** | Forge couldn't read the health. Look again in a minute. |

## Restart, stop, or delete an app

The control panel has the buttons that restart, stop, and delete an app. You can't use them while a build of the app is running:

* **Restart** starts the preview or the launched app again. The app doesn't open until it has started. Its data stays.
* **Stop** closes the preview and the launched app for all users. The data stays. While the app is stopped, Forge accepts no change requests and no launches for it. To open the app again, click **Start**. The health is **Asleep** until someone opens the app.
* **Delete** removes the app, both of its addresses, and its data for good. You can't restore them. Copies of the data can stay in backups for up to 5 days. Only the person who created the app has this button.

Every user who sees the app in **Forge apps** can restart, stop, and start it.

## Open a launched app

A launched app opens at its own address, for its creator only or for everyone in the workspace.

To open the app, follow these steps:

1. Go to **Forge apps**.
2. Click <picture><source srcset=".gitbook/assets/icons/open_in_new-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/open_in_new.svg" alt="Open the launched app" data-size="line"></picture> in the app's entry. The app opens in a new browser tab.

To give the app to your team, send them the address under **Launched app** in the control panel. Each user signs in with a Navixy account.
