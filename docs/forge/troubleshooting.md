---
description: >-
  What to do when a Navixy Forge build fails or stops, a version doesn't launch,
  or an app doesn't open or shows less data than you expect.
tags:
  - troubleshooting
  - beta
---

# Troubleshooting

This page lists the problems that you can meet in Navixy Forge, by what you see on the screen. Each section says what the state or the message means and what to do.

## A build fails

The build's state in the chat is **Build failed**, and the chat says what went wrong. Usually, the app didn't pass the checks. The chat lists the steps that Forge finished and the ones that it didn't.

Forge checks each version that you ask for and uses it in a browser before the preview is ready. When something fails, Forge fixes the app once and checks it again. The build fails when the app still doesn't pass. The preview keeps the version that it had before.

Send the request again. If the build fails again, contact Navixy support.

The chat can also say that the browser check was inconclusive. In that case, the version passed the other checks and is ready. Check yourself in the preview that the app does what you asked for.

## A build stops or doesn't start because of a limit

The build's state is **Stopped by limit** when the build used up the share of AI work that Forge allows for one build. This limit is separate from the monthly spending limit. The app keeps the version that it had before.

Send a smaller request and describe the rest of the change in later requests. See the section about small steps in [Write requests](write-requests.md).

When your workspace's monthly spending limit is spent, Forge starts no new builds in the workspace. The request field says that the limit is spent and names the date when it resets. Builds that are already running finish.

Wait until the reset date, then send the request again. Your apps keep working while the limit is spent.

## A build takes too long

The build's state is **Took too long**, and the chat says that the build stopped.

Forge stops a build when building the app runs past its time limit. The app keeps the version that it had before. Send the request again or split it into smaller requests.

## You can't send a request

The line under the request field says why Forge didn't accept the request:

| What the line says | What to do |
| --- | --- |
| Forge is still working on the app. | Wait until the app's build ends. One app has one build at a time. |
| Too many builds are already running. | Wait until one of the running builds ends. Forge runs a limited number of builds at once for all users in a region. |
| Forge isn't taking new builds right now. | Forge paused new builds in all workspaces of your region. New builds start again on the first day of the next month at the latest. Send the request again after that date. Your apps keep working. |
| The app is stopped. | Click **Open the control panel** in the line, then click **Start**. |
| You have no access to the workspace. | If you just signed up, wait a few minutes, because Navixy can still be creating your workspace. Otherwise, check which workspace is selected in the navigation menu. If you need this workspace, ask someone who manages roles to give you a [role](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) in it. |
| Forge isn't responding. | Wait 1 minute and send the request again. |

When your session ends, Forge reloads the page to sign you in again and keeps the text that you entered. If you clicked a button at that moment, such as **Confirm** or **Launch**, click it again after the page reloads. If Forge can't sign you in this way, the page shows the **Sign in again to continue** button. Click the button and sign in with your Navixy account.

## A version doesn't launch

Forge can refuse to launch a version when you click **Launch** or **Launch changes**:

| What Forge says | What to do |
| --- | --- |
| The version was built before the last update of Forge. | Send a change to build a new version, then launch the new version. |
| The app is stopped. | Click **Open the control panel** in the line, then click **Start**. |
| Forge is still working on the app. | Wait until the app's build ends, then launch. |
| Forge isn't responding. | Reload the page and check the app's state, because the launch can still succeed. If the state didn't change, launch the version again. |

A build can also end with the state **Launch failed**. In that case, Forge built the version and couldn't start it, and your app didn't change. Send the request again.

## The app doesn't open

In **Forge apps**, click <picture><source srcset=".gitbook/assets/icons/monitor_heart-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/icons/monitor_heart.svg" alt="Health" data-size="line"></picture> in the app's entry. The control panel shows the health of the launched app:

* **Asleep** or **Starting**: The app starts when someone opens it. Wait a moment and reload the app's page.
* **Stopped**: Someone stopped the app. Click **Start**, then open the app.
* **Not responding**: Click **Restart** under **Launched app**. If the health is still **Not responding** after a few minutes, contact Navixy support. If Forge says that the hosting isn't answering, try again in a minute.
* **Unknown**: Forge couldn't read the health. Look again in a minute.
* **Running**: The app works. Check what the user sees on the page.

A user can see one of these pages instead of the app:

| What the page says | What to do |
| --- | --- |
| The user has no access to the app. | Check that the user signed in with the right account and is a member of the app's workspace. Check that the user has the address of the launched app, not of the preview. Then check in the control panel who can open the app. If only its creator can, see [Change who can open an app](manage-apps.md#change-who-can-open-an-app). |
| The request failed. | Check that the address is correct. Then check in the control panel that the app isn't stopped. If the address is of the preview, the app's creator must first confirm what the version can access. If the creator can't find the app in **Forge apps** of its workspace, the app was deleted. |
| Access is denied. | The sign-in took too long. Open the app's address again and sign in within 3 minutes. |
| Too many requests came in at once, or the server didn't answer. | Wait a minute and click **Try again**. |

## The app shows less data than you expect

An app shows each user only what that user can see in Navixy. Check these causes in order:

1. The user's role. If the role doesn't allow an asset, the app doesn't show that asset. The app also hides the records that it stores for that asset. Data in a shared list stays visible to every user of the app.
2. The [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product. Without Tracking in the workspace, the app can't read positions, connection status, movement, or device readings. The app can then show the error "Navixy did not answer. Try again in a minute." each time.
3. The kind of data. An app reads the newest value of each reading and no history. See [What an app can read from Navixy](how-forge-apps-work.md#what-an-app-can-read-from-navixy).
4. The number of assets. In a workspace with more than 1,000 assets, a page of the app can show only the first 1,000.
5. The preview. The preview and the launched app each have their own data. Data that you entered in the preview isn't in the launched app.
