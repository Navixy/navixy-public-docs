---
hidden: true
noIndex: true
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

The chat says that the build failed because the app didn't pass the checks. It lists the steps that Forge finished and the ones that it didn't.

Forge checks every version before it opens the preview. When a check fails, Forge fixes the app and checks it again. The build fails when the app still doesn't pass. The preview keeps the version that it had before.

Send the request again. If the build fails again, contact Navixy support.

## A build stops or doesn't start because of a limit

The chat says that the build stopped because of a limit. This happens when the build used up the share of AI work that Forge allows for one build. The app keeps the version that it had before.

Send a smaller request, and describe the rest of the change in later requests. See the section about small steps in [Write requests](write-requests.md).

When the monthly spending limit is spent, Forge starts no new builds. The message field says that the limit is spent and names the date when it resets. Builds that are already running finish.

Wait until the reset date, then send the request again. To see the date, point to the spending limit ring next to **Send**. Your apps keep working while the limit is spent.

## A build takes too long

The build stops, and the chat says that the build ran out of time.

Forge stops a build that runs past its time limit. The app keeps the version that it had before. Send the request again, or split it into smaller requests.

## You can't send a request

The line under the message field says why Forge didn't accept the request:

| What the line says | What to do |
| --- | --- |
| Forge is still working on the app. | Wait until the app's build ends. One app has one build at a time. |
| The maximum number of builds is already running. | Wait until one of the running builds ends. Forge runs a limited number of builds at once, for all its users together. |
| Your workspace isn't in the pilot, or you have no access to it. | Ask your organization's administrator for a [role](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) that gives you access to the workspace. |
| The line shows the **Sign in again to continue** button. | Click the button and sign in with your Navixy account. |
| Forge isn't responding. | Wait a moment, then click **Send** again. |

## A version doesn't launch

Forge can refuse to launch a version when you click **Launch** or **Launch changes**:

| What Forge says | What to do |
| --- | --- |
| The version's permissions aren't confirmed. | In the preview panel, check the lists and click **Confirm permissions**. Then launch the version. |
| The version was built before the last update of Forge. | Send a change to build a new version, then launch the new version. |
| Forge is still working on the app. | Wait until the app's build ends, then launch. |

The chat can also say that Forge couldn't launch the new version. In that case, Forge built the version and couldn't start it, and your app didn't change. Send the request again.

## The app doesn't open

Open the app in Forge and read the health of the launched app in the preview panel.

* **Starting**: An app that nobody uses for some time stops. It starts again when someone opens it. Wait a moment. Forge updates the health when the app runs.
* **Not responding**: Wait a few minutes and reload the Forge page. If the health is still **Not responding**, contact Navixy support.
* **Running**: The app works. If a user still can't open it, check that the user is a member of the app's workspace. Users outside the workspace are refused.

After the fix, the health is **Running**, and the app opens at its address.

## The app shows less data than you expect

An app shows each user only what that user can see in Navixy. Check these causes in order:

1. The user's role. If the role doesn't allow an asset, the app doesn't show that asset. The app also hides the data that it stores about the asset.
2. The [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product. Without Tracking in the workspace, the app can't read positions, connection status, or movement.
3. The kind of data. An app reads the newest value of each reading and no history. See [What an app can read from Navixy](how-forge-apps-work.md#what-an-app-can-read-from-navixy).
4. The preview. The preview and the launched app each have their own data. Data that you entered in the preview isn't in the launched app.
