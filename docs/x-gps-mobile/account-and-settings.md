---
description: >-
  See which account you are signed in with, switch to another organization or
  workspace, sign out, and set the app's color scheme and language.
tags:
  - reference
  - beta
---

# Account and settings

The **Account** tab shows who is signed in to X-GPS Mobile and which workspace is active in the app. Use the tab to switch to another fleet's workspace, to copy your user ID for support, or to sign out on a shared phone.

In Navixy, your company is an organization. Navixy stores the company's fleet data in workspaces: one workspace for the whole company or a workspace for each fleet, depot, or branch. The **Tracking** and **Business data** tabs show one workspace at a time, so only one can be active.

This page describes the **Account** tab and the **Settings** screen. To learn how the sign-in works, see [Sign-in](sign-in.md).

## Account tab

The **Account** tab is where you check your account, select the workspace, and sign out. To open the tab, tap **Account** in the tab bar.

Here's what you can do:

* Check who is signed in: The tab shows your name, your email address, and your user ID. To copy a value, tap and hold it.
* Switch to another workspace: **Organization and workspace** shows the organization and the workspace that are active in the app. Tap the workspace to select another.
* Change how the app looks: <picture><source srcset=".gitbook/assets/icons/settings-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/settings.svg" alt="Settings" data-size="line"></picture> in the tab's header opens the **Settings** screen.
* Sign out: On Android, tap <picture><source srcset=".gitbook/assets/icons/logout-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/logout.svg" alt="Sign out" data-size="line"></picture> in the tab's header to sign out of the app on this phone. The icon is red. On iOS, tap **Sign out** in the tab.

To reload your account details and your workspace list, pull down the tab.

## Organization and workspace

{% columns %}
{% column width="60%" %}
The app shows one workspace's data: its assets, GPS devices, geo objects, and schedules. When you sign in, the app opens your account's first available workspace. When you select another workspace, the app opens that workspace again the next time that you open the app, until you sign out.

To switch to another workspace, tap the workspace under **Organization and workspace**. A panel lists your organizations, each with its workspaces. In the panel, select a workspace, check it under **Selected**, and tap **Apply**.
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/account-workspace-panel.png" alt="The Organization and workspace panel. Under Organizations, an organization is expanded with its workspaces, one of them selected. Under them, the Selected box shows the organization and the workspace, and the Apply button is at the bottom." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

After you switch:

* **Tracking** shows the new workspace's assets.
* **Business data** shows the new workspace's lists. The app clears the search and the filters in this tab and closes any open item.

Some workspaces can't be selected in the panel:

* A workspace marked **Not ready** is still being created, is stopped, or failed to start. If the workspace stays **Not ready**, contact someone who manages workspaces in Console.
* If the app can't open the selected workspace, the panel stays open and shows the reason.

## Settings

The **Settings** screen changes how the app looks on this phone. To open the screen, tap <picture><source srcset=".gitbook/assets/icons/settings-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/settings.svg" alt="Settings" data-size="line"></picture> in the **Account** tab's header.

The screen has these settings:

<table><thead><tr><th width="220">Setting</th><th>What it does</th></tr></thead><tbody><tr><td><strong>Color scheme</strong></td><td>Sets the app's light or dark look. <strong>System</strong> follows your phone's settings. The map has its own appearance setting: see <a href="tracking/README.md#map-settings">Map settings</a>.</td></tr><tr><td><strong>Application language</strong></td><td>Opens your phone's language settings for the app. On Android, this setting requires Android 13 or later.</td></tr><tr><td><strong>Notifications</strong></td><td>Opens your phone's notification settings for the app.</td></tr><tr><td><strong>Location</strong></td><td>On iOS only. Allows or changes the app's access to your location.</td></tr></tbody></table>

The app's text follows the text size that you set on your phone. On Android, the asset names on the map keep the same size. On iOS, the text gets larger only when you choose a size above the default size, and it stops growing at the largest sizes.

The app's version and build number are at the bottom of the screen. To copy them, for example, for a support request, tap and hold the version line.

## Sign out

Signing out ends your session in the app on this phone. The app asks you to confirm and then returns to the start screen.

The app can also end your session:

* When Navixy ends your session, the start screen says that the session ended.
* When your organization requires a stronger sign-in than your last sign-in, the start screen says so.

In both cases, sign in again to continue. To learn more, see [Troubleshooting](troubleshooting.md#the-app-signed-me-out).

