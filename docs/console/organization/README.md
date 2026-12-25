---
description: >-
  The Organization page of Navixy Console: the summary, workspaces, child
  organizations, and the organization and workspace details.
tags:
  - reference
  - beta
---

# Organization

An organization is your company in Navixy. It has your users, your roles, and your workspaces. Everyone that you invite joins the organization, and the roles that you create apply only inside it.

A workspace is the place that stores your business data: devices, assets, geo objects, and the products that work with them. Each workspace has its own products and tariff plan, and its data isn't visible from the organization's other workspaces. Use separate workspaces for separate fleets, teams, or departments.

An organization that is a channel partner can also have child organizations, one for each company it works with. See [Set up Navixy for your customers](../getting-started/set-up-navixy-for-your-customers.md).

This page describes the **Organization** page, organization details, and workspace details. To learn how to work with organizations and workspaces, see [Create organization](create-organization.md) and [Manage workspaces](manage-workspaces.md).

## Organization page

**Organization** is where you see a summary of your organization, create workspaces and organizations, and open the details of the organization and its workspaces. To open it, click **Organization** on the sidebar. If your roles don't include the **Console** product, the sidebar doesn't show it. The page shows the organization that you selected in the top navigation bar.

<figure><img src="../.gitbook/assets/organization-page.png" alt="The Organization page of Console. The top navigation bar has the organization and workspace dropdown menus and a search field. Next to the title is the status Active, and a See details link is on the right. Below are the buttons Create workspace and Create organization. Three summary cards follow: Members with the number of members, the number of pending invitations, and an Invite a user link, Assets with no data, and Workspaces with the number of workspaces. Next to the tabs Child organizations and Workspaces are the search, filter, and hide columns icons. The Workspaces table lists the workspaces with their number of products, the region, the balance, the plan, the status, and the creation date. Under the table are the number of selected workspaces and the page controls."><figcaption><p>The Organization page</p></figcaption></figure>

Here's what you can do:

- Switch organizations and workspaces: The left dropdown menu of the top navigation bar selects the organization you work in, and the right one selects the workspace. The workspace list shows only the workspaces that your roles give access to. Both are available on every page of Console. <picture><source srcset="../.gitbook/assets/icons/more_horiz-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/more_horiz.svg" alt="Organization actions" data-size="line"></picture> next to the organization and <picture><source srcset="../.gitbook/assets/icons/more_horiz-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/more_horiz.svg" alt="Workspace actions" data-size="line"></picture> next to the workspace open a menu that copies its ID or name.
- Create workspaces and organizations: Click **Create workspace** or **Create organization**.
- See a summary of the organization: The header shows the organization's status. **Members** shows the number of members and, below it, the number of pending invitations, and **Invite a user** opens the **Users** tab of **Users and roles**. **Assets** counts the tracked assets, and **Workspaces** counts the workspaces. A card that Console can't fill says that its data is unavailable.
- Browse workspaces and child organizations: **Workspaces** lists the organization's workspaces with their products, region, balance, plan, status, and creation date. Click a workspace's name to open its [details](#workspace-details). **Child organizations** lists the organizations under yours with their users, devices, assets, and status. On both tabs, <picture><source srcset="../.gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/search.svg" alt="Search" data-size="line"></picture> searches the list by name, <picture><source srcset="../.gitbook/assets/icons/filter_list-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/filter_list.svg" alt="Filter" data-size="line"></picture> filters it, and <picture><source srcset="../.gitbook/assets/icons/visibility_off-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/visibility_off.svg" alt="Hide columns" data-size="line"></picture> hides any column except the first one. You can filter workspaces by product, region, status, and creation date, and child organizations by status. If your organization has child organizations, the **Workspaces** tab also shows **Billing workspace for child organizations**. It's the workspace that your child organizations' usage will be billed to. This billing is planned and coming soon.
- Open the organization details: Click **See details**.

## Organization details

**See details** opens a side panel titled with the organization's name and **Edit organization**. Its top shows the organization ID, with <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy organization ID" data-size="line"></picture>, the currency, and the creation date.

The **General** tab has the following fields:

| Field                                             | Description                                                                                                                                                                 |
| ------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Display name**                                  | The organization's name, as everyone that you invite sees it.                                                                                                               |
| **URL**                                           | The organization's short name in addresses. Navixy sets it when the organization is created. You can't change it.                                                          |
| **Brand name**                                    | Your brand name, if it differs from the organization's name.                                                                                                                |
| **Growth manager**, **Contract type**, **Region** | You can't change them. Navixy sets **Growth manager** and **Contract type**. **Region** shows where the organization's data is stored: **EU** or **US**. The person who registers selects it on the registration page. An organization created in Console is in the region of the organization it was created from. Every workspace of the organization is in the same region. |
| **Language**, **Country**                         | The organization's language and country.                                                                                                                                    |
| **Country code**, **Phone number**                | The organization's contact phone number.                                                                                                                                    |
| **Notes**                                         | Any text for your team.                                                                                                                                                     |
| **Channel partner**                               | Shows whether the organization can create child organizations. Navixy grants this status to your organization. A channel partner can grant it to their child organizations. |

The **Billing details** tab lists the organization's invoice recipients. An invoice recipient is a set of legal and bank details that a workspace's invoices show. It has a legal name and address, a tax ID or VAT number, bank accounts, and a billing email. To add one, click **Add invoice recipient**, and then click **Save**.

Each workspace's invoices are issued to the invoice recipient selected for it. When you add the organization's first invoice recipient, Console selects it for every workspace that has none. You can't delete an invoice recipient that a workspace uses. To edit a child organization's invoice recipients, switch to that organization first.

**Delete organization** deletes the organization and every organization under it. You can't delete your last organization.

## Workspace details

Clicking a workspace's name on the **Workspaces** tab opens a side panel titled with that name. Its top shows the workspace **ID**, the date it was **Created**, the **Organization**, and the **Tariff plan**. Below are the workspace's fields, including its **Region**, which you can't change, and its products.

You can change the **Workspace name**, the **Description**, and the **Invoice recipient**. The **Invoice recipient** field appears when the organization has at least one invoice recipient. See [Rename a workspace](manage-workspaces.md#rename-a-workspace). **Delete workspace** deletes the workspace, which can't be undone. An organization must keep at least one workspace, so you can't delete the last one. See [Delete a workspace](manage-workspaces.md#delete-a-workspace).

A new workspace shows the status **Requested**, then **Creating** while Navixy sets it up, and **Active** when it's ready to use. If a workspace shows **Failed**, contact Navixy.
