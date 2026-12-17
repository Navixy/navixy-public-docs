---
hidden: true
noIndex: true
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
| [GPS devices](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/device-management) | Each device's type, model, status, identifiers, tags, and the asset that it's assigned to. |
| [Geo objects](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr/geo-objects) | Each geo object's shape and custom fields. |
| Tracking state | Position, connection status, and the movement of an asset's devices. This requires the [Tracking](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/tracking) product in the workspace. |
| Device readings | The newest value of each reading that a device reported, such as mileage, engine hours, ignition, or fault codes. |
| User and workspace | The names of the signed-in user and the workspace. |

An app reads the current state only. It gets the newest value of each reading and no history of readings or trips. To show how a value changed over time, an app saves the value each time that someone opens the page.

## What an app stores

An app stores its own data, separately from Navixy and from every other app. For example, a maintenance app stores its service plans, its work orders, and its list of workshops.

2 rules decide who sees the stored data:

* Data about one asset, device, or geo object is visible only to the users who can see that object in Navixy. For example, a user can see the work orders of the vehicles that their role allows.
* Other data is visible to every user of the app, for example, a list of workshops.

A change to the app can add to what the app stores. Forge never removes or renames what an app already stores, so a new version keeps your data.

## What an app can't do

At the moment, the apps made in Forge can't do the following:

* **Change Navixy data.** An app reads Navixy data and writes only to its own storage. It can't create or edit an asset, a device, or a geo object.
* **Work when nobody uses it.** An app does its work only while a user has it open. For example, a rule that opens a work order runs when someone opens the list, not the moment the reading changes.
* **Connect to other services.** An app can't send data to a service outside Navixy or read data from it.
* **Have its own user accounts.** Every user signs in with a Navixy account.
* **Serve more than one workspace.** An app works with the workspace that it was built for. You can't offer it to other organizations.

## Who can open an app

* **The preview**: Only the user who created the app.
* **The launched app**: The members of the app's workspace. A user outside the workspace is refused.

Every user signs in with a Navixy account. The app has no rights of its own: it shows each user the Navixy data that the user's role allows. To learn how roles work, see [Users and roles](https://app.gitbook.com/s/9BfYVQ80Aby5RbZ9vQVj/users-and-roles) in the Console documentation.

## How versions, the preview, and the launched app work together

Each build that succeeds creates a new version of the app, numbered at 1. A new version always goes to preview first. Nothing reaches your team until you launch it.

The preview and the launched app run separately, and each has its own data. Data that you enter in the preview stays in the preview. Launching a version changes the pages and the logic of the launched app and keeps the data that the launched app stores.

Navixy periodically updates Forge. After an update, Forge rebuilds your apps so that they keep working. Forge can refuse to launch a version that it built before the update. In that case, make a change to build a new version.

## When Forge asks you to confirm access

For each version, Forge lists what the version reads from Navixy and what it stores. Forge asks you to confirm the list for these versions:

* Each version before the first launch of the app
* A version that reads data that the launched version doesn't read
* A version that changes what the app stores

Forge asks before you open the version's preview and before you launch the version. The preview panel shows the list under the version's permissions. **Navixy queries** lists the Navixy data that the version reads. **Stored fields** lists each table and field that the app stores.

Any user who has access to the app's workspace can confirm access. Forge blocks a version that tries to connect to a service outside Navixy: you can't confirm or launch such a version.

## Limits

* **Spending limit.** Forge has one monthly spending limit, shared by everyone who uses Forge at the moment. Each build uses part of it. When the limit is spent, Forge starts no new builds. Builds that are already running finish. The limit resets on the first day of the next month at 00:00 UTC.
* **Building at the same time.** Forge runs a limited number of builds at the same time for all users. One app has one build at a time.
* **Build time.** A build that takes too long stops running.

## Pilot terms

Forge is in a pilot. During the pilot, the following terms apply:

* Each app keeps its own copy of the data that it stores.
* Navixy manually handles requests about personal data in an app.
* When an app is deleted, its data can stay in backup copies for up to 5 days.

Contact Navixy to delete an app.

## See also

* [Write requests](write-requests.md): Learn what to ask for when an app can't do what you want.
* [Getting started](getting-started.md): Build your first app and launch it.
* [Manage apps](manage-apps.md): Change an app, launch a new version, and check what the app can access.
* [Troubleshooting](troubleshooting.md): Find out what to do when a build fails or an app doesn't open.
