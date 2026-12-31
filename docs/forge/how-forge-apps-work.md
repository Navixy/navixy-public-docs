---
description: >-
  What an app built by Navixy Forge can read from Navixy, what it stores, who
  can open it, and which limits apply.
tags:
  - fundamentals
  - beta
---

# How Forge apps work

Every app that Navixy Forge builds follows the same rules. It reads the same kinds of Navixy data, stores its own data in the same way, and has the same limits. Read this page before you write a request to learn what Forge can build.

## What an app can read from Navixy

An app reads the data of its workspace using the rights of the user who opened the app. It can read the following data:

| Data | What the app gets |
| --- | --- |
| [Assets](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/assets) | Each asset's title, type, custom fields, and primary device. Also asset types, asset groups, and the assets in each group. |
| [GPS devices](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management) | Each device's title, type, model, status, identifiers, tags, and the asset that it's assigned to. |
| [Geo objects](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/geo-objects) | Each geo object's title, type, shape, and custom fields. |
| Tracking state | Each device's position, movement, and connection status, and the time of its last message. The app can also read the devices that aren't assigned to an asset. This requires the [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product in the workspace. |
| Device readings | The newest value of each reading that a device reported, such as mileage, engine hours, ignition, or fault codes. This also requires the Tracking product. |
| User and workspace | The names of the signed-in user and the workspace. |

If a custom field points to a device, the app can't read which device it is.

An app reads the current state only. It gets the newest value of each reading and no history of readings or trips. To show how a value changed over time, an app saves the value each time that someone opens the page.

## What an app stores

An app stores its own data, separately from Navixy and from every other app. For example, a maintenance app stores its service plans, its work orders, and its list of workshops.

2 rules decide who sees the stored data:

* Data that the app stores for one asset, device, or geo object is visible only to the users who can see that object in Navixy. For example, a user can see the work orders of the vehicles that their role allows.
* Other data is visible to every user of the app, for example, a list of workshops.

An app can also keep data about an object in a shared list. Every user of the app can see such data.

A change to the app can add to what the app stores. Forge never removes or renames what an app already stores, so a new version keeps your data.

## What an app can't do

At the moment, the apps made in Forge can't do the following:

* **Change Navixy data.** An app reads Navixy data and writes only to its own storage. It can't create or edit an asset, a device, or a geo object.
* **Work when nobody uses it.** An app does its work only while a user has it open. For example, a rule that opens a work order runs when someone opens the list, not the moment the reading changes.
* **Connect to other services.** An app can't send data to a service outside Navixy or read data from it.
* **Store files.** An app can't keep photos, documents, or other files.
* **Have its own user accounts.** Every user signs in with a Navixy account.
* **Serve more than one workspace.** An app works with the workspace that it was built for. You can't offer it to other organizations.

## Who can open an app

* **The preview**: Only the user who created the app.
* **The launched app**: Only the user who created the app, or all members of the app's workspace. The creator chooses at the first launch. A user outside the workspace can never open the app.

To change the choice later, see [Change who can open an app](manage-apps.md#change-who-can-open-an-app).

Every user signs in with a Navixy account. The app has no rights of its own: it shows each user the Navixy data that the user's role allows. To learn how roles work, see [Users and roles](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) in the Console documentation.

## How versions, the preview, and the launched app work together

Each build that succeeds creates a new version of the app. Versions are numbered from 1. A version that you ask for always goes to preview first. It doesn't reach other users until you launch it.

The preview and the launched app run separately, and each has its own data. Data that you enter in the preview stays in the preview. Launching a version changes the pages and the logic of the launched app and keeps the data that the launched app stores.

Navixy periodically updates Forge. After an update, Navixy can rebuild your apps so that they keep working. A rebuilt app gets a new version number without a launch, and its data stays. Forge can refuse to launch a version that it built before the update. In that case, make a change to build a new version.

## When Forge asks you to confirm access

For each version, Forge lists what the version reads from Navixy and what it stores. Forge asks you to confirm the list for these versions:

* Each version before the first launch of the app
* A version that reads a kind of data that the launched version doesn't read
* A version that changes what the app stores

Forge asks before you open the version's preview, in the **Preview** panel. **Reads from Navixy** lists the Navixy data that the version reads. **Stores** lists each table and field that the app stores. The mark **New** shows data that the launched version doesn't read. If you launch a version without confirming it, the launch window shows the same list, and launching confirms it.

Every user who sees the app in **Forge apps** can confirm access. A version that tries to connect to a service outside Navixy fails its checks, so it never reaches the preview.

## Limits

* **Spending limit.** Each workspace has its own monthly spending limit, shared by all apps of the workspace. Each build that you ask for uses part of it. When the limit is spent, Forge starts no new builds in that workspace. Builds that are already running finish. The limit resets on the first day of the next month at 00:00 UTC.
* **Building at the same time.** Forge runs a limited number of builds at the same time for all users in a region. One app has one build at a time.
* **Build time.** A build that takes too long stops running.

## Pilot terms

Forge is in a pilot. During the pilot, the following terms apply:

* Each app keeps its own copy of the data that it stores.
* Navixy manually handles requests about personal data in an app.
* When an app is deleted, its data can stay in backup copies for up to 5 days. You can't restore an app from these copies.

The person who created an app can delete it. See [Restart, stop, or delete an app](manage-apps.md#restart-stop-or-delete-an-app).

## See also

* [Write requests](write-requests.md): Learn what to ask for when an app can't do what you want.
* [Getting started](getting-started.md): Build your first app and launch it.
* [Manage apps](manage-apps.md): Change an app, launch a new version, choose who can open it, and check what it can access.
* [Troubleshooting](troubleshooting.md): Find out what to do when a build fails or an app doesn't open.
