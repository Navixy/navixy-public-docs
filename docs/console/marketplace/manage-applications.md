---
description: >-
  How to add a Marketplace application to your workspaces, enable it, give
  people access to it, update it, and remove it.
tags:
  - how-to
  - beta
---

# Manage applications

## Add an application to workspaces

An application from Marketplace adds a feature to a workspace, such as temperature alerts or a shift plan. You add it to one or more workspaces of the organization selected in the top navigation bar. To add an application, you need a role that includes the **Marketplace** and **IAM** products and covers the workspace. The Owner and Admin roles include both.

Before you add the application, the window shows the access rights that it requires. They can't exceed your own rights in the workspace. A role that you have until an expiration date doesn't count toward these rights. If the application requires a product, the workspace must have that product first. The application's page shows which of your workspaces have that product.

To add an application, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Find the application and click **Add** next to it. The **Add to workspaces** window opens.
3. Under **Workspaces**, check each workspace that needs the application. To check all of them, check **All workspaces**.
4. Read **Required access rights**. The application gets these rights in each workspace that you checked.
5. Click **Add to workspace**. For several workspaces, the button shows their number.
6. In the **Application added** window, click **Open Console hub** to enable the application now, or click **Done**.

The application is now in the workspaces, but it's disabled. It starts to work after you enable it. See [Enable an application](#enable-an-application).

In the window, the workspace selected in the top navigation bar is already checked when it can get the application. A workspace that you can't check shows the reason. It already has the application, you have no access to it, or it doesn't have a required product.

To add an application to more workspaces later, click the application under **Added**. On its page, click **Add to workspaces**, or click <picture><source srcset="../.gitbook/assets/icons/add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add.svg" alt="Add to the workspace" data-size="line"></picture> in a workspace's row under **Workspaces**. The same window opens. Click **Add to workspace** in it.

{% hint style="warning" %}
Console can say that the application asks for more access rights than your roles give you. In that case, you can't add it to that workspace. Ask a person with more access rights in the workspace to add it. If Console says that a newer version was approved, the window shows the new version. Read its access rights and click **Add to workspace** again.
{% endhint %}

## Enable an application

An added application stays disabled until you enable it in the workspace's Console hub. The Console hub is the page that lists the workspace's products and applications. To enable or disable an application, you need the Owner role or a role that includes the **Console** product.

To enable an application, follow these steps:

1. In the top navigation bar, select the workspace from the right dropdown menu.
2. On the sidebar, click **Console hub**.
3. Under **Applications**, click **Enable** for the application.

**Open** and **Disable** replace **Enable**. If the application is in several workspaces, enable it in each workspace.

To disable an application, click **Disable** for the application and confirm it. People can't open the application until you enable it again. A disabled application can't get new access to the workspace. Access that it already received lasts up to 10 minutes.

If Navixy blocks a workspace because its balance stayed negative, the workspace's applications won't be available either. They'll work again when Navixy unblocks the workspace.

{% hint style="warning" %}
Console reports a failure when the application's server doesn't respond to the change. Disable the application, then enable it again. If it fails again, contact the application's publisher.
{% endhint %}

## Give people access to an application

By default, a person can open an application only when one of their roles includes it. On the role's page, the application is under **Products**, in the **Applications** group. The group shows only the applications that are enabled in the role's workspaces, so enable the application first. A role with **Products** set to **All** already includes every application. To edit a role, you need the Owner role or a role that includes the **Console** and **IAM** products.

To add an application to a role, follow these steps:

1. Go to **Users and roles** and open the **Roles** tab.
2. Click <picture><source srcset="../.gitbook/assets/icons/edit-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/edit.svg" alt="Edit" data-size="line"></picture> next to the role to open its page.
3. Under **Products**, open the **Applications** group and check the application.
4. Click **Save changes**.

Everyone who has the role can now open the application in the workspaces that the role covers. To open it, click **Open** in the Console hub. A person without access to the workspace can't open it. If the application's developer allows everyone with access to the workspace to open it, you can skip this instruction.

## Update an application

When Navixy approves a newer version of an application, Marketplace offers an update. Each workspace keeps its earlier version, and the application keeps working, until you update it. To update an application, you need a role that includes the **Marketplace** product and covers the workspace.

To update an application, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Under **Added**, click **Update** next to the application.
3. If a confirmation window opens, read **Required access rights**. The rights that the new version adds are marked **New**.
4. Click **Update**.

The confirmation window opens if the new version requires more access rights or asks for a person's name or email for the first time. The new rights can't exceed your own rights in the workspace. Otherwise, the update starts when you click **Update**.

**Update** on the **Marketplace** page updates the application in every workspace that has an earlier version. To update it in one workspace, click the application to open its page and click <picture><source srcset="../.gitbook/assets/icons/arrow_circle_up-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/arrow_circle_up.svg" alt="Update in the workspace" data-size="line"></picture> in the workspace's row under **Workspaces**. The application's page also shows the changes in the new version.

A version that requires the same or fewer access rights updates as soon as you click **Update**. If you don't update the application, nothing changes: it keeps its earlier version and access rights in the workspace, and Navixy doesn't disable it.

An update that requires more access rights needs the same roles as adding the application. If the new version requires a product that the workspace doesn't have, Console refuses the update in that workspace.

A publisher can change who sees an application with a new version. If the new version isn't visible to your organization, the application keeps working in your workspaces. It gets no updates, and after removing it, you can't add it again.

## Remove an application from workspaces

Remove an application when a workspace no longer needs it. The application stops working in the workspace: it can't get new access, and access that it already received lasts up to 10 minutes. The data that it created in the workspace stays. To remove an application, you need a role that includes the **Marketplace** product and covers the workspace.

To remove an application, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Under **Added**, click <picture><source srcset="../.gitbook/assets/icons/more_horiz-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/more_horiz.svg" alt="Application actions" data-size="line"></picture> next to the application and select **Remove from workspaces**.
3. Check each workspace to remove the application from.
4. Click **Remove from workspace**. For several workspaces, the button shows their number.

If only one workspace has the application, step 3 is skipped: a confirmation window names the workspace, and you click **Remove from workspace** in it.

You can also remove the application from a workspace on the application's page. Click <picture><source srcset="../.gitbook/assets/icons/delete-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/delete.svg" alt="Remove from the workspace" data-size="line"></picture> in the workspace's row under **Workspaces** and click **Remove from workspace** in the confirmation window. You can add the application to the workspace again later.

The assets, devices, and other items that the application created stay in the workspace. The application's publisher stores other data on its own servers outside Navixy, so removing the application doesn't delete that data.

## Check which workspaces have an application

To see the application's status in each workspace, click the application on the **Marketplace** page. **Workspaces** shows every workspace of the organization with one of these statuses:

| Status | Description |
| --- | --- |
| **Enabled** | The workspace has the application, and the application is enabled. |
| **Not enabled** | The workspace has the application, but the application isn't enabled in the workspace's Console hub. |
| **Unknown** | The workspace has the application, but Console can't tell whether it's enabled. For example, your roles in that workspace don't include the **Console** product or the application. |
| **Not added** | The workspace doesn't have the application, and you can add it. |
| **Requires** with a product's name | The workspace doesn't have a product that the application requires. You can add the application after the workspace gets that product. |
| **No access** | You can't open this workspace, so you can't change its applications. |

Each row has the actions that fit its status: add, update, and remove.

## Applications withdrawn or blocked by Navixy

Navixy can withdraw an application from Marketplace. The application keeps working in the workspaces that have it until you remove it. Nobody can add it, and it gets no updates, until its publisher brings it back to Marketplace with a new version.

Navixy can also block an application at any time and without prior notice. A blocked application leaves Marketplace, and nobody can add or update it. It stops working in every workspace: it can't get new access, and access that it already received lasts up to 10 minutes. You can still remove it. When Navixy unblocks the application, it works again in the workspaces that still have it.

Under **Added** on the **Marketplace** page, a withdrawn application shows **No longer in Marketplace**, and a blocked application shows **Blocked**. An application that Navixy withdrew or blocked has no page in Marketplace. If you open its page from a saved link, Console says that the application isn't in Marketplace.

## When the person who added an application leaves

An application in a workspace belongs to the organization, not to the person who added it. When that person leaves the organization or loses their rights, the application keeps its rights and continues working. An API key works differently: Console deletes it when its creator's access changes. See [API keys](../api-keys/README.md).

## See what an application changed

The audit log names an application under **Performed by** when the application makes a change. When an application acts on its own, the log shows the application's name. When someone works through the application, the log shows the application together with that person or with their API key's name. See [Audit log](../audit-log/README.md).
