---
description: >-
  What to do when X-GPS Mobile doesn't sign you in, signs you out, shows no
  assets on the map, or shows a message about access or an update.
tags:
  - troubleshooting
  - beta
---

# Troubleshooting

This page helps when X-GPS Mobile doesn't sign you in, shows no assets, or shows a message that you don't know how to act on. Each section starts with what you see in the app, and then gives the cause and the fix.

The page quotes the messages as the app shows them in English.

## The app shows a form with Email and Password fields

You tap **Sign in** on the start screen. No browser window opens, or it closes without a sign-in. Instead, the app shows a form with **Email** and **Password** fields and a back arrow.

This form signs in to Navixy 3, the previous generation of the Navixy platform. An account on Navixy 4, the new-generation platform, can't sign in there.

The sign-in page in the browser window also has **Email** and **Password** fields, so check which one you see. The app's form has a back arrow at the top and **Server URL** under the fields. The sign-in page has the browser's address bar at the top and no **Server URL** link.

Check the causes in this order:

<table><thead><tr><th width="250">What you see</th><th width="190">Cause</th><th>What to do</th></tr></thead><tbody><tr><td>On the start screen, before you tapped <strong>Sign in</strong>: "To sign in through the browser, turn on or install one that opens private pages, such as Chrome." The form itself doesn't show this message.</td><td>Your phone has no browser that can open the sign-in page.</td><td>Install or update Chrome, or turn it on if it's disabled in your phone's settings. Return to the app, tap the back arrow, and tap <strong>Sign in</strong> again.</td></tr><tr><td>The link under the form shows <strong>Server URL: custom</strong></td><td>The app saved the address of a company's own Navixy 3 installation, or the app couldn't check the saved address.</td><td>Tap <strong>Server URL: custom</strong>, delete the address, and tap <strong>Save</strong>. Then tap the back arrow and tap <strong>Sign in</strong> again.</td></tr><tr><td>Neither of these, after you closed the browser window</td><td>The app couldn't reach the sign-in service.</td><td>Check your internet connection, tap the back arrow, and tap <strong>Sign in</strong> again after a minute.</td></tr><tr><td>Neither of these, and no browser window opened</td><td>The browser on your phone couldn't confirm the app's sign-in address.</td><td>Contact Navixy support.</td></tr></tbody></table>

The fix worked when **Sign in** opens a page in a browser window over the app.

## The sign-in page can't find my account

You enter your email address on the **Sign in to X-GPS** page and tap **Continue**. The page shows "We couldn't find an account with this email. Check the spelling or try a different one" above the **Email** field.

Check these causes in order:

1. The email address has a typo. Enter it again.
2. Your account uses another email address. Enter that address, or ask the person who invited you to Navixy which address your account uses.
3. Your company runs its own Navixy 3 installation. The sign-in page can't find accounts there. Close the page, tap **Server URL** on the start screen, and enter your server's address.

## The sign-in page says that something went wrong

You enter your email address on the **Sign in to X-GPS** page and tap **Continue**. The page shows "Something went wrong. Try again" and lists every region under **Modern** and **Legacy**.

Navixy couldn't complete the search for your account. You can still sign in: select the region that has your account.

The search also fails after more than 10 tries with one email address in 15 minutes. To let the page find your account again, wait 15 minutes.

## The sign-in page doesn't accept my password

You enter your password on the sign-in page, and the page says that the email address or the password is wrong.

Check these causes in order:

1. The password is wrong. Enter the password again, or reset it: tap **Forgot password?** on the **Sign in to X-GPS** page.
2. Your account is in another region than the region that you selected. Close the browser window, tap **Sign in** again, and select another region when the page asks where your account is.
3. Your company runs its own Navixy 3 installation. Close the page, tap **Server URL** on the start screen, and enter your server's address. If you don't know the address, ask the administrator of your Navixy 3 installation.

## The app opens an interface that I don't expect

You sign in, and the app opens the Navixy 3 interface, but you expected the **Tracking**, **Business data**, and **Account** tabs. The reverse can also happen.

The app opens the interface for the platform where Navixy found your account. If you have accounts on both platforms with the same email address, the sign-in page asks where your account is. To open the other interface, follow these steps:

1. Sign out of the app.
2. On the start screen, tap **Use another account**. If the screen lists no accounts, tap **Sign in**.
3. Enter your email address and tap **Continue**.
4. When the page asks where your account is, select the other region.

Navixy 4 regions are under **Modern**, and Navixy 3 regions are under **Legacy**.

If the page doesn't ask, Navixy found your account in one place only. Ask the person who manages Navixy in your company which platform it uses.

## The start screen shows a sign-in error

The start screen shows one of these messages:

<table><thead><tr><th width="300">Message</th><th>What to do</th></tr></thead><tbody><tr><td>"Sign-in was canceled."</td><td>The browser window closed before the sign-in completed. Tap <strong>Sign in</strong> again.</td></tr><tr><td>"Service temporarily unavailable."</td><td>The app can't reach Navixy. Check your internet connection and tap <strong>Sign in</strong> again.</td></tr><tr><td>"Sign-in failed" with or without a code after it</td><td>The sign-in didn't complete. Tap <strong>Sign in</strong> again. If the message returns, send the code to Navixy support.</td></tr><tr><td>"Failed to read the accounts saved on this device."</td><td>The app can't show the accounts that you used before. Tap <strong>Sign in</strong> and enter your email address.</td></tr><tr><td>"Sign-in didn't finish." with a <strong>Try again</strong> button</td><td>The sign-in reached your Navixy 3 platform, but the platform didn't complete it. Tap <strong>Try again</strong>.</td></tr><tr><td>"You can't sign in with this account."</td><td>The selected Navixy 3 platform has no account for this sign-in, for example, for the Google account that you used. Tap <strong>Sign in</strong> and use another account or your password.</td></tr></tbody></table>

A window can also say that the app can't reach a region, such as Europe. That region's Navixy 3 platform didn't respond. Tap **Try again**, or tap **Back** to return to the start screen.

## The app signed me out

You open the app, and it shows the start screen with a message instead of your assets.

<table><thead><tr><th width="300">Message</th><th>Cause and what to do</th></tr></thead><tbody><tr><td>"Your session ended. Sign in again to continue."</td><td>Navixy ended your session. Sign in again.</td></tr><tr><td>"Your organization requires a stronger sign-in. Sign in again to continue."</td><td>Your organization requires a second sign-in step. Sign in again.</td></tr></tbody></table>

After you sign in, the app opens your account's first available workspace. To open another workspace, select it in the **Account** tab.

## Tracking shows no assets

You open the **Tracking** tab, and the map has no markers. A message over the map usually gives the reason:

<table><thead><tr><th width="300">Message</th><th>Cause and what to do</th></tr></thead><tbody><tr><td>"Select a workspace in the "Account" tab."</td><td>No workspace is open. Tap <strong>Account</strong>, tap the workspace under <strong>Organization and workspace</strong>, select a workspace, and tap <strong>Apply</strong>.</td></tr><tr><td>"Tracking isn't enabled for this workspace."</td><td>The workspace doesn't include Tracking. Ask someone who can enable products in Console to enable Tracking, or select another workspace.</td></tr><tr><td>"You don't have access to Tracking in this workspace."</td><td>Your role doesn't give you access to Tracking. Ask someone who manages roles for access.</td></tr><tr><td>"This workspace has more assets than live tracking can follow."</td><td>The workspace has too many assets for the live map. Contact Navixy support.</td></tr><tr><td>"Too many live tracking connections."</td><td>Too many live maps are open at the same time. The app tries again automatically. If the message stays, close Tracking on the phones and in the browser tabs that you don't use.</td></tr><tr><td>"Live tracking failed." with an error code</td><td>Live tracking stopped with an unexpected error. Select another workspace, or sign out and sign in again. If the message returns, send the code to Navixy support.</td></tr><tr><td>"No assets yet" in the asset list</td><td>The workspace has no assets. Create assets in the Navixy web interface, or switch to <strong>Devices</strong> to see your GPS devices.</td></tr><tr><td>"No matches found" in the asset list</td><td>No asset matches the text in the search field. Clear the search field.</td></tr><tr><td>"No assets with a position"</td><td>No asset on the map sent a position yet. Check that the assets have GPS devices and that the devices work.</td></tr><tr><td>"Service temporarily unavailable."</td><td>The app can't reach Navixy, for example, because the phone has no internet connection. You stay signed in, and the app keeps trying to connect. Check your internet connection.</td></tr><tr><td>"Data as of" with a time</td><td>The map shows the last data that the app received. You see this for a moment when you return to the tab, and for longer when the app loses its connection to Navixy. The app reconnects automatically. If the message stays, check your internet connection.</td></tr><tr><td>"Tracking stopped" in the asset list</td><td>Navixy refused live tracking, and the app doesn't try again. The message over the map gives the reason. Select another workspace, or sign out and sign in again.</td></tr><tr><td>"No devices yet"</td><td>The workspace has no GPS devices. Activate devices in the Navixy web interface.</td></tr><tr><td>"No devices with a position"</td><td>No GPS device sent a position yet. Check that the devices work.</td></tr><tr><td>"This workspace has more devices than live tracking can follow."</td><td>The workspace has too many GPS devices for the live map. Contact Navixy support.</td></tr><tr><td>"Failed to read 2 devices."</td><td>Navixy couldn't read the latest state of these devices. Their entries show the state before, until the next update.</td></tr></tbody></table>

If no message shows, a filter can hide your assets. A dot on <picture><source srcset=".gitbook/assets/icons/list-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/list.svg" alt="Asset list" data-size="line"></picture> on the map means that a filter is applied. Open the asset list and tap <picture><source srcset=".gitbook/assets/icons/filter_alt-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/filter_alt.svg" alt="Open filters" data-size="line"></picture>. If a preset is selected, tap the preset to clear it. Then tap <picture><source srcset=".gitbook/assets/icons/refresh-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/refresh.svg" alt="Clear filters" data-size="line"></picture> in the panel's header and tap **Show assets**.

The fix worked when the markers appear on the map and the asset list shows your assets.

## The map doesn't load

The map area stays empty, and the app says "Failed to load the map. Select another map provider in "Map settings"."

The selected map provider doesn't work on your phone. Tap <picture><source srcset=".gitbook/assets/icons/layers-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/layers.svg" alt="Open map settings" data-size="line"></picture> on the map and select another option under **Map provider**.

## An asset has no trips

You open an asset's trips, and the trip list is empty or unavailable.

<table><thead><tr><th width="300">What you see</th><th>Cause and what to do</th></tr></thead><tbody><tr><td>The <strong>Trips</strong> button or <strong>Trip history</strong> is unavailable</td><td>The asset has no primary GPS device, and Navixy builds trips from the primary device's positions. Assign a primary device to the asset in the web interface.</td></tr><tr><td>"No trips for this period"</td><td>The asset didn't move in the period. Tap <picture><source srcset=".gitbook/assets/icons/calendar_month-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/calendar_month.svg" alt="Change period" data-size="line"></picture> in the list's header and select a longer period. Then tap <strong>Apply</strong>.</td></tr><tr><td>"Some days had more data than the app could load. Some trips are missing."</td><td>On some days, the device sent more data than the app loads. The list shows the trips that the app loaded.</td></tr><tr><td>"Too many requests. Try again in a moment.", "Service temporarily unavailable. Failed to load trips.", or "Failed to load trips." with an error code</td><td>The app couldn't load the trips. Check your internet connection and tap <strong>Retry</strong>. If the message returns with a code, send the code to Navixy support.</td></tr><tr><td>"The trips of this device aren't available to you." or "You don't have access to trips in this workspace."</td><td>Your role doesn't give you access to these trips. Ask someone who manages roles for access.</td></tr></tbody></table>

## A list in Business data doesn't load

You open a list in the **Business data** tab, and the list shows a message instead of its entries.

<table><thead><tr><th width="300">Message</th><th>Cause and what to do</th></tr></thead><tbody><tr><td>"You don't have access to this list in this workspace."</td><td>Your role doesn't give you access to this kind of data. Ask someone who manages roles for access.</td></tr><tr><td>"Too many requests. Try again in a moment."</td><td>Wait a moment and tap <strong>Retry</strong>.</td></tr><tr><td>"Service temporarily unavailable."</td><td>Check your internet connection and tap <strong>Retry</strong>.</td></tr><tr><td>"Failed to load the list." with an error code</td><td>The app couldn't load the list. Tap <strong>Retry</strong>. If the message returns, send the code to Navixy support.</td></tr><tr><td>"Nothing here yet"</td><td>No workspace is open. Select a workspace in the <strong>Account</strong> tab.</td></tr></tbody></table>

If a list is on the screen and its reload fails, the message shows above the entries. Pull down the list to reload it again.

## The app tells me to update it

A list, the map, or the trip list shows a message that ends with "Update the app." For example: "This version of the app can't read the trips. Update the app."

Navixy changed its data in a way that your app version can't read. Install the latest version from [Google Play](https://play.google.com/store/apps/details?id=com.squaregps.xgps.mobile) or the [App Store](https://apps.apple.com/us/app/x-gps-mobile/id6739621705).

## Contact support

If nothing on this page helps, contact your service provider or Navixy support. Include the following:

* The message that the app shows, with its code if the message has a code.
* Your user ID. To copy it, tap and hold your user ID in the **Account** tab.
* The app's version. To copy it, tap and hold the version line at the bottom of the **Settings** screen.
