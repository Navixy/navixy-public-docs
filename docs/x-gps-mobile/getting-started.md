---
description: >-
  Install X-GPS Mobile, sign in with your Navixy account, select your
  workspace, find an asset on the map, and replay one of its trips.
tags:
  - guide
  - beta
---

# Getting started

This guide takes you from installing X-GPS Mobile to seeing an asset on the map. After completing it, you'll be signed in and the app will show your workspace. You'll also know where to find an asset, its status, and its trips.

If the app shows a different interface after you sign in, see the [overview](README.md#one-app-for-navixy-4-and-navixy-3). It says which documentation describes that interface.

## Prerequisites

Before you start, make sure that you have the following:

* An Android phone or tablet with Android 12 or later or an iPhone with iOS 18 or later
* On Android, a browser that can open private pages, such as Chrome
* A Navixy account with its email address and password
* Access to a workspace that includes Tracking and assets with assigned GPS devices

[Someone in your company or at your service provider](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/access-and-roles/who-manages-your-workspace) creates the workspace and gives you access to it.

{% hint style="warning" %}

You can't create a Navixy account in X-GPS Mobile. If your company doesn't use Navixy yet, register on the web first. For more information on registration, see [Getting started](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/getting-started) in the Console documentation.

{% endhint %}

## How to get started with X-GPS Mobile

### 1. Install the app

To install the app, follow these steps:

1. On your phone, open X-GPS Mobile on [Google Play](https://play.google.com/store/apps/details?id=com.squaregps.xgps.mobile) or the [App Store](https://apps.apple.com/us/app/x-gps-mobile/id6739621705).
2. Install the app.
3. Open the app.

The app opens on its start screen.

### 2. Sign in

{% columns %}
{% column width="60%" %}
The sign-in page opens in a browser window. To sign in, follow these steps:

1. On the start screen, tap **Sign in** to open **Sign in to X-GPS**.
2. Enter your email address and tap **Continue**. To sign in with a third-party provider, such as Google or Microsoft, tap the corresponding button.
3. If the page asks where your account is, select your region under **Modern**.
4. On the next page, enter your password and sign in.

The browser window closes, and the app opens on the **Tracking** tab.

{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/start-screen.png" alt="The app's start screen. Under the X-GPS Mobile logo is the Sign in button. At the bottom are the Demo and Server URL links and the Setup with QR-code link." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% hint style="warning" %}
If **Sign in** opens a form with **Email** and **Password** fields inside the app and no browser window, your account can't sign in there. See [Troubleshooting](troubleshooting.md#the-app-shows-a-form-with-email-and-password-fields).
{% endhint %}

### 3. Check your workspace

The app shows one workspace's data at a time. A workspace is where Navixy stores a set of fleet data: its own assets, GPS devices, geo objects, and schedules. Your company can have one workspace or a workspace for each fleet, depot, or branch.

{% columns %}
{% column width="60%" %}
After you sign in, the app opens your account's first available workspace. To check which workspace is open, follow these steps:

1. Tap **Account** in the tab bar.
2. Read the organization and the workspace under **Organization and workspace**.

To open another workspace, tap the workspace under **Organization and workspace**, select another workspace, and tap **Apply**. The app opens this workspace again the next time that you open the app, until you sign out.
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/account-workspace-panel.png" alt="The Organization and workspace panel. Under Organizations, an organization is expanded with its workspaces, one of them selected. Under them, the Selected box shows the organization and the workspace, and the Apply button is at the bottom." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

### 4. Find an asset on the map

The **Tracking** tab shows your workspace's assets on a map. Each asset has a marker in its status color: for example, green for a moving asset.

{% columns %}
{% column width="60%" %}
To find one asset, follow these steps:

1. Tap **Tracking** in the tab bar.
2. Tap <picture><source srcset=".gitbook/assets/icons/list-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/list.svg" alt="Asset list" data-size="line"></picture> on the map. The asset list opens.
3. Enter the asset's name or its license plate in the search field.
4. Tap the asset in the list.

The map centers on the asset, and a panel shows its status. While the asset is moving, the panel also shows its speed.
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/tracking-asset-panel.png" alt="The map centered on a selected asset, whose marker is highlighted. The asset panel at the bottom shows the asset's name, its status, and its speed, with the Details, Trips, and Live buttons." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

To learn what the statuses mean, see [Asset statuses](tracking/README.md#asset-statuses).

{% hint style="warning" %}
If the map shows no assets, the **Tracking** tab gives the reason. See [Troubleshooting](troubleshooting.md#tracking-shows-no-assets).
{% endhint %}

### 5. Replay a trip

A trip is one journey made by an asset. Navixy builds trips from the positions sent by the asset's GPS device.

{% columns %}
{% column width="60%" %}
To replay one of the asset's trips, follow these steps:

1. In the asset's panel, tap **Trips**. The list shows the trips that the asset made today.
2. To see earlier trips, tap <picture><source srcset=".gitbook/assets/icons/calendar_month-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/calendar_month.svg" alt="Change period" data-size="line"></picture> in the list's header and select another period. Then tap **Apply**.
3. Tap a trip. The trip's details open.
4. Tap **Show on map**. The map shows the trip's track, and the trip player opens.
5. Tap <picture><source srcset=".gitbook/assets/icons/play_arrow-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/play_arrow.svg" alt="Play" data-size="line"></picture>.

A marker moves along the track, and the player shows the time and the speed at each moment.
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/trips-player.png" alt="A trip's track drawn on the map, with the asset's marker at the start. The trip player under the map shows the trip's date, the device and the trip's times, the play button and the timeline, and the time, speed, and distance at the current moment. Under them are the Basic info, Full info, and Geo objects trip widgets, with Basic info open: Duration, Distance, Average speed, and Max speed." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

{% hint style="success" %}
You installed X-GPS Mobile, signed in, and opened your workspace. Then you found an asset on the live map and replayed one of its trips.
{% endhint %}

## Next steps

* [Sign-in](sign-in.md): Learn what to do when your organization requires a second sign-in step or your company has its own server.
* [Tracking](tracking/README.md): Learn how the asset list, the statuses, the filters, and the map settings work.
* [Trips](tracking/trips.md): Learn how the trip periods, the trip player, and the trip widgets work.
* [Customize Tracking](tracking/customize-tracking.md): Save your filters as a preset and add a trip widget to the trip player.
* [Business data](business-data.md): Learn what the app shows about your assets, devices, geo objects, and schedules.
