---
description: >-
  Follow your assets on a live map, replay their trips, and check your fleet's
  data on an Android phone or an iPhone with X-GPS Mobile.
tags:
  - overview
  - beta
---

# X-GPS Mobile

{% columns %}
{% column width="60%" %}
When you are away from your desk, you still need to know where your vehicles are and what they did today. X-GPS Mobile is the Navixy app for Android and iOS. It shows your assets on a live map, the history of their trips, and your fleet's other data. You sign in with the same account that you use in the Navixy web interface.

The screenshots and icons in this documentation are from the Android app. The iOS app can look slightly different. Where it works differently, the page says so.
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/tracking-tab.png" alt="The Tracking tab. A city map fills the screen, with colored markers that show where the assets are and what they are doing, each with the asset's name. Buttons on the map show all assets, open the map settings, zoom in and out, and open the asset list. The tab bar at the bottom has the Tracking, Business data, and Account tabs." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## One app for Navixy 4 and Navixy 3

X-GPS Mobile works with both generations of the Navixy platform: Navixy 4, the latest version, and Navixy 3, the previous generation. You install one app and sign in with your Navixy account. The app then opens the interface for the platform that has your account. You don't choose the platform before you sign in: see [Sign-in](sign-in.md).

The 2 interfaces look different and have different features, and each interface has its own documentation:

<table><thead><tr><th width="150">Your account is in</th><th>What the app shows after you sign in</th><th>Documentation</th></tr></thead><tbody><tr><td>Navixy 4</td><td>3 tabs: <strong>Tracking</strong>, <strong>Business data</strong>, and <strong>Account</strong>. The <strong>Account</strong> tab shows your organization and your workspace.</td><td>This documentation</td></tr><tr><td>Navixy 3</td><td>Your asset list, with events, geo links, and user applications.</td><td><a href="https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/x-gps-mobile-apps/x-gps-mobile">X-GPS Mobile for Navixy 3</a></td></tr></tbody></table>

The rest of this page and every other page in this documentation describe the app for Navixy 4.

## What you can do

**Monitor your fleet live.** The **Tracking** tab shows every asset on a map in its status color: moving, stopped, parked, or offline. The positions update as the GPS devices report. To find one asset, search by name or license plate, or filter the list by status, asset type, and asset group. To see your GPS devices in place of your assets, switch to **Devices**.

**Replay any trip.** Open an asset's trips for today, for last week, or for any dates. Play a trip on the map at up to 300 times the real speed, or follow a trip under way. Add a trip widget to see how the speed or a sensor reading changed along the route.

**Check your fleet's data.** The **Business data** tab lists your assets, GPS devices, geo objects, and schedules. Check which device a van has, what a trailer's sensors last reported, or when a depot is open.

At the moment, the app's focus is on viewing your fleet. You can activate devices and create and change assets, geo objects, and schedules in the Navixy web interface.

## Who it's for

X-GPS Mobile is for the people who manage a fleet, such as fleet managers and dispatchers, and for field workers.

The app doesn't replace the setup tools. You manage organizations, workspaces, users, and roles in [Console](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/), and you create assets in [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr).

## Basic concepts

The app uses the same terms as the Navixy web interface:

* **Workspace:** Where Navixy stores your company's fleet data. A company has one workspace, or a workspace for each fleet, depot, or branch. The app shows one workspace at a time.
* **Asset:** Something that you track, such as a vehicle, a person, or a container.
* **Primary device:** The GPS device that gives an asset its position. An asset without a primary device has no position and no trips.
* **Status:** What an asset is doing now, such as moving, parked, or offline. Navixy sets the status from the primary device's messages.
* **Trip:** One journey made by an asset. Navixy builds trips from the positions sent by the primary device.
* **Geo object:** A place that matters to your fleet, such as a depot, a customer site, or a delivery zone.

## Get the app

Install X-GPS Mobile from your phone's app store:

* Android 12 or later: [X-GPS Mobile on Google Play](https://play.google.com/store/apps/details?id=com.squaregps.xgps.mobile)
* iOS 18 or later: [X-GPS Mobile on the App Store](https://apps.apple.com/us/app/x-gps-mobile/id6739621705)

If you already have the app, update it to the latest version before you sign in with a Navixy 4 account.

## Where to start

* [X-GPS Mobile vs Navixy web](x-gps-mobile-vs-navixy-web.md): Check what you can do in the app and what you can do only in the web interface.
* [Getting started](getting-started.md): Install the app, sign in, and find your first asset on the map.
* [Sign-in](sign-in.md): Learn how the sign-in page finds your account, and how to sign in with a second sign-in step or to your company's own server.
* [Tracking](tracking/README.md): Learn how the live map, the asset list, the statuses, and the filters work.
  * [Trips](tracking/trips.md): Learn how the trip list, the trip player, and the trip widgets work.
  * [Customize Tracking](tracking/customize-tracking.md): Save your filters as a preset or add a trip widget to the trip player.
* [Business data](business-data.md): Learn what the app shows about your assets, devices, geo objects, and schedules.
* [Account and settings](account-and-settings.md): Switch workspaces, sign out, and set the app's color scheme and language.
* [Troubleshooting](troubleshooting.md): Find what to do when the app doesn't sign you in or shows no assets.
