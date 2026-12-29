---
description: >-
  Add applications by Navixy and other organizations to your workspaces, and
  see what each application can access before you add it.
tags:
  - reference
  - beta
---

# Marketplace

Your business might need a feature that Navixy doesn't offer, such as temperature alerts for refrigerated trailers or a shift plan for your dispatchers. Marketplace is where you find applications that add such features and add them to your workspaces, or publish your own. Navixy reviews each application before it appears in Marketplace.

To use a Marketplace application, add it in Marketplace and enable it in the Console hub. Before you add an application, Marketplace shows the access rights that it requires. The application receives exactly those rights.

This page describes the **Marketplace** page, Marketplace applications, and how they work in a workspace. To learn how to add, enable, update, and remove applications, see [Manage applications](manage-applications.md). To learn how to publish an application of your own, see [Submitted applications](submitted-applications.md).

## Marketplace page

**Marketplace** lists the applications that your organization already has and the applications that you can add. To open it, click **Marketplace** on the sidebar. To open the page, you need the Owner role or a role that includes the **Console** and **Marketplace** products. Without them, **Marketplace** doesn't appear on the sidebar. The page shows the applications for the organization that you selected in the top navigation bar.

<figure><img src="../.gitbook/assets/marketplace-page.png" alt="The Marketplace page of Console. The top navigation bar has the organization and workspace dropdown menus and a search field. Below the title and its description are the buttons Submit application and Submitted applications, and a Search Marketplace field on the right. The page has no applications yet, so it says that applications appear after Navixy approves them."><figcaption><p>The Marketplace page</p></figcaption></figure>

On this page, you can:

* Find an application by its name, its description, or its publisher. The publisher is the organization that owns the application.
* See which applications your workspaces have, under **Added**.
* Add an application, update it, or remove it. See [Manage applications](manage-applications.md).
* Open an application's page to read what it does, what access it needs, and which of your workspaces have it.
* Submit an application of your own, and follow its review. See [Submitted applications](submitted-applications.md).

## Applications shown in Marketplace

Marketplace shows applications available to everyone, applications their publishers made available to your organization, and your organization's own applications. Navixy reviews every version of an application before it appears in Marketplace.

## How an application works in a workspace

To work in an application, add it in Marketplace and enable it in the workspace's Console hub. Anyone with the right role can do this, not only the Owner or an Admin.

{% hint style="info" %}

An enabled application can work at any time, even when nobody has it open. For example, it can send scheduled notifications.

{% endhint %}

To open an enabled application, click **Open** for the application in the Console hub. By default, this requires a role that includes the application. The application's developer can allow everyone with access to the workspace to open it.

To learn how to add, enable, and open applications, see [Manage applications](manage-applications.md).

## What an application can access

An application receives only the access rights that it requires. You'll see them when adding it. The rights are set up like [roles](../users-and-roles/README.md): products, features, and types of data, with actions such as **View**, **Edit**, and **Delete**. For example, an application can require **View** and **Edit** for devices in Business Data Repository.

An application can also ask for the name and email of each person who opens it. You have to agree to that when adding it as well.

An application's rights can't exceed the rights of the developer who submitted it or your own rights in the workspace when you add it. After that, the application keeps its rights. A person who opens the application can see data in it that their own role doesn't include. The application decides what it shows to each person.

The publisher runs an application on its own servers, so the data that the application reads is processed outside Navixy. Make sure to read about the required access rights before you add an application.

## Updates and removal

A developer can submit a new version of an application. Each workspace keeps its earlier version until you update the application there. When you remove an application, it stops working in the workspace, and the data that it created stays. The audit log shows the changes that an application makes.

To learn how to update and remove an application and how to find an application's changes in the audit log, see [Manage applications](manage-applications.md).

## See also

* [Manage applications](manage-applications.md): Add an application to workspaces, enable it, give people access to it, update it, and remove it.
* [Submitted applications](submitted-applications.md): Learn what a developer submits and how Navixy reviews it.
* [Publish applications](publish-applications.md): Submit an application or a new version for review.
* [Users and roles](../users-and-roles/README.md): Learn how roles work.
