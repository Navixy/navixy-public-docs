---
description: >-
  How to create a workspace in Navixy Console, switch between workspaces,
  enable or disable a product, rename a workspace, and delete a workspace.
tags:
  - how-to
  - beta
---

# Manage workspaces

## Create a workspace

Create another workspace when a fleet, a team, or a department needs its own business data, products, or tariff plan. A workspace belongs to one organization, and its data isn't visible from that organization's other workspaces. To create a workspace, you need the Owner role or a role that includes the **Console** product.

A new workspace starts with the products that the default tariff plan includes. To use another product that the plan covers, enable it after you create the workspace. See [Enable or disable a product](#enable-or-disable-a-product).

To create a workspace, follow these steps:

1. In the top navigation bar, select your organization from the left dropdown menu.
2. On the sidebar, click **Organization**, then click **Create workspace**. The **Create workspace** page opens.
3. Enter a **Workspace name** of up to 128 characters.
4. (Optional) If your organization has 2 or more invoice recipients, select an **Invoice recipient**. With one, Console selects it.
5. Click **Launch workspace**.

If you leave the page after you enter a name, Console asks whether to discard the workspace. To stay on the page, click **Keep editing**.

The workspace is in the region of its organization. The workspace starts on the default tariff plan. On the **Workspaces** tab of the **Organization** page, its status reads **Requested**, then **Creating** while Navixy sets it up, and **Active** when it's ready to use. If you need a different plan, contact <sales@navixy.com>.

## Switch to another workspace

Console works in one workspace at a time. The Console hub, the products, and their data all belong to the workspace that you selected.

To switch to another workspace, follow these steps:

1. In the top navigation bar, open the right dropdown menu.
2. Under **Switch workspace**, select the workspace.

Each workspace in the list shows its region, and its status while it isn't active yet. Console stays on the page that you were on and shows it for the selected workspace.

## Enable or disable a product

A workspace's tariff plan decides which products you can use in it. You can enable or disable the products that the plan covers, except for the products required by the plan, which stay enabled. To enable or disable a product, you need the Owner role or a role that includes the **Console** product.

To enable a product, follow these steps:

1. In the top navigation bar, select the workspace from the right dropdown menu.
2. On the sidebar, click **Console hub**.
3. Under **Your products**, click **Enable** for the product.
4. If the product has a price, a confirmation window shows its period fee and usage prices. Click **Enable**.

The product shows **Enabling** while Navixy sets it up, which takes a few minutes, and **Enabled** when it's ready.

To disable a product, follow these steps:

1. In the top navigation bar, select the workspace from the right dropdown menu.
2. On the sidebar, click **Console hub**.
3. Under **Your products**, click **Disable** for the product.
4. In the confirmation window, click **Disable**.

Users lose access to the product until you enable it again. Its data is kept.

If the **Disable** button shows a lock, you can't disable the product. Click the button to learn why.

To use a product that the workspace's plan doesn't cover, contact <sales@navixy.com> to change the plan.

## Rename a workspace

You can change a workspace's name and description. The name appears in the right dropdown menu of the top navigation bar and in every list of workspaces. The description appears under the name in the dropdown menu and in the list on the **Organization** page.

To rename a workspace, follow these steps:

1. On the sidebar, click **Organization**.
2. On the **Workspaces** tab, click the workspace's name. The workspace details open.
3. Change the **Workspace name**, up to 128 characters, and the **Description**.
4. Click **Save**.

## Delete a workspace

Deleting a workspace can't be undone. An organization must keep at least one workspace, so you can't delete the last one. To delete a workspace, you need the Owner role or a role that includes the **Console** product.

To delete a workspace, follow these steps:

1. On the sidebar, click **Organization**.
2. On the **Workspaces** tab, click the workspace's name. The workspace details open.
3. Under **Delete workspace**, click **Delete**.
4. In the confirmation window, click **Delete workspace**.

The workspace shows the status **Terminating** and stays in the list until Navixy finishes deleting it.
