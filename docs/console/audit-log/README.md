---
description: >-
  The Audit log page of Console: which changes it records, what each event
  shows, and how to find, inspect, and export events.
tags:
  - reference
  - beta
---

# Audit log

**Audit log** shows who changed your organization's setup and when. It covers organizations and workspaces, users, roles and invitations, API keys, plans and payments, and the business data of the selected workspace, such as assets and geo objects. Use it to find out who removed a member, which role an API key received, or when a workspace was renamed. The page shows the events of the organization that you selected in the top navigation bar. To open it, click **Audit log** on the sidebar.

The Console hub also shows the 10 most recent Console and Business Data Repository events under **Recent activity**, without the events from the **Internal** source. Click **Audit log** next to it to see the full list, filtered to these 2 products.

Any member can open the page. Each product shows its events only if your role allows you to read them. For example, to see Console events, you need the Owner role or a role that includes the Console product, and so on. When your role covers every workspace of the organization, the page shows all Billing events related to them. Otherwise, it shows the Billing events of the selected workspace. Business Data Repository events are always those of the selected workspace. When a product's events can't be loaded, the page lists other products' events.

<figure><img src="../.gitbook/assets/audit-log-page.png" alt="The Audit log page of Console. The top navigation bar has the organization and workspace dropdown menus and a search field. Below the title and its description are the search icon, the period menu set to Last 30 days, and the filter and hide columns icons. The list has a checkbox in each row and the columns Time, Performed by, Action, Record, Source, Product, and Details. Each event shows the record type and its ID on one line, and a View button in Details."><figcaption><p>The Audit log page</p></figcaption></figure>

Here's what you can do in **Audit log**:

* Find events: The list shows the newest events first. Click <picture><source srcset="../.gitbook/assets/icons/search-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/search.svg" alt="Search events" data-size="line"></picture> to search by person or API key name, record, or trace ID, or <picture><source srcset="../.gitbook/assets/icons/filter_list-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/filter_list.svg" alt="Filter events" data-size="line"></picture> to filter the list. See [Search and filters](./#search-and-filters).
* Open an event: Click <picture><source srcset="../.gitbook/assets/icons/open_in_full-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/open_in_full.svg" alt="Open event details" data-size="line"></picture> in the event's **Time** cell to open its details. They show who made the change, which record changed, where the request came from, and the data that changed. See [Event details](./#event-details).
* See everything that one action changed: One action can change records in several products. For example, creating an API key also gives the key a role, so both Console and IAM record events. From an event's details, **View related events** lists every change that the same action made. Use it when one event doesn't explain the whole change. See [Event details](./#event-details).
* Export events: Select the events and click **Export to CSV** or **Export to JSON** in the bar that appears. See [Export](./#export).
* Hide columns: <picture><source srcset="../.gitbook/assets/icons/visibility_off-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/visibility_off.svg" alt="Hide columns" data-size="line"></picture> hides any column except **Time**. The choice is saved in your browser.

The list shows the events of the period selected in the period menu, by default the last 30 days. To see other events, select another period, such as **All time**, or select **Custom range** and choose the dates. The list first loads up to 1,000 of the most recent events in the period for each product. To see older ones, click **Load older events** under the list, or narrow down the list with a filter or a search.

## What the audit log records

Each product records its own changes, in the same format. An event describes one change to one record: who made it, what happened, and the values before and after.

<table><thead><tr><th width="103.7999267578125">Product</th><th>Records</th></tr></thead><tbody><tr><td><strong>Console</strong></td><td><ul><li>Organizations: created, changed, attached to or unlinked from a parent organization, suspended or reactivated, deleted. </li><li>Workspaces: created, renamed or changed, suspended or reactivated, a request to enable or disable a product, a requested or completed termination. </li><li>Invoice recipients: created, changed, deleted, selected for a workspace.</li><li>Members: renamed, removed, signed out on every device. Invitations: sent, accepted, revoked, expired. API keys: created, deleted.</li></ul></td></tr><tr><td><strong>IAM</strong></td><td><ul><li>Roles: created, changed, deleted.</li><li>Role assignments: a role given to a person or an API key, reissued with another expiration date, revoked, expired, or ended with the membership.</li><li>Security profiles: created, changed, deleted.</li></ul></td></tr><tr><td><strong>Billing</strong></td><td><ul><li>Created and changed plans and their parts.</li><li>Subscriptions: a workspace subscribed to a plan or a cancelled subscription. Issued invoices.</li><li>Payments and balance corrections that Navixy added manually.</li></ul></td></tr><tr><td><strong>Business Data Repository</strong></td><td><ul><li>Assets, asset groups, devices, geo objects, schedules, custom fields, and the other business data of the selected workspace: created, changed, deleted.</li></ul></td></tr></tbody></table>

A person stays the author of their changes after they leave the organization. There is no time limit for stored events.

## Event list

The audit log's event list has these columns:

<table><thead><tr><th width="135">Column</th><th>Description</th></tr></thead><tbody><tr><td><strong>Time</strong></td><td>When the change happened, in your browser's time zone. Click a column heading to sort the list by that column. The sorting covers the events that the page has loaded.</td></tr><tr><td><strong>Performed by</strong></td><td>Who made the change: a member, an API key, or an application, shown by its name. <strong>Staff</strong> means a Navixy employee. For a change that Navixy made on its own, it shows the service that made it, such as <strong>Invoicing</strong> or <strong>System</strong>. <strong>Unknown</strong> means that Console has no record of the person or key, and their ID is shown instead.</td></tr><tr><td><strong>Action</strong></td><td>What happened to the record, such as <strong>Workspace created</strong>, <strong>Role assigned</strong>, or <strong>Invoice issued</strong>.</td></tr><tr><td><strong>Record</strong></td><td>What changed: the record type, such as <strong>Workspace</strong>, <strong>Role assignment</strong>, or <strong>API key</strong>, with its ID under it.</td></tr><tr><td><strong>Source</strong></td><td>Where the change came from: <strong>API</strong> for a person in Console, an app, or Navixy staff, <strong>AI agent</strong> for a change that an AI client made through Core MCP, <strong>AI Assistant</strong> for a change that Navixy AI Assistant made, <strong>Internal</strong> for a change that Navixy made on its own. A product can also record <strong>Web</strong>, <strong>Mobile</strong>, or <strong>Integration</strong>.</td></tr><tr><td><strong>Product</strong></td><td>The product that recorded the event: <strong>Console</strong>, <strong>IAM</strong>, <strong>Billing</strong>, or <strong>Business Data Repository</strong>.</td></tr><tr><td><strong>Details</strong></td><td><strong>View</strong> opens the changed data in JSON format, with a button that copies it. An event without data shows a dash.</td></tr></tbody></table>

Change the organization or the workspace in the top navigation bar to reload the list and clear the search and the filters.

## Event details

The details panel shows everything that was recorded about one change. Its title is the record type, with the time of the change under it. It opens when you click <picture><source srcset="../.gitbook/assets/icons/open_in_full-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/open_in_full.svg" alt="Open event details" data-size="line"></picture> in the event's **Time** cell.

<table><thead><tr><th width="154.199951171875">Section</th><th>Description</th></tr></thead><tbody><tr><td><strong>Event ID</strong></td><td>The ID of the event. Click <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy event ID" data-size="line"></picture> to copy it for a support request or for a developer.</td></tr><tr><td><strong>Performed by</strong></td><td>Who made the change, with the <strong>Source</strong> and the <strong>Product</strong>.</td></tr><tr><td><strong>Record</strong></td><td>The <strong>Action</strong>, the <strong>Type</strong> of the record that changed, and its <strong>ID</strong>, with <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy record ID" data-size="line"></picture> to copy it. For a workspace or a person, it's the same ID that Console shows on their page.</td></tr><tr><td><strong>Request</strong></td><td>The <strong>IP address</strong> and the <strong>User agent</strong> of the request, when they are known. The <strong>Trace ID</strong> identifies the request that caused the change. Every change that one request made has the same trace ID, and a developer can use it to find the request in the app's own logs. Click <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy trace ID" data-size="line"></picture> to copy it.</td></tr><tr><td><strong>Event data</strong></td><td>The changed fields with their old and new values and the record's state before and after the change. The data is shown as the product recorded it, so the field names are the product's own, not the labels you see in Console.</td></tr></tbody></table>

**View related events** lists every change that the same action made, in every product. Use it when one event doesn't explain the whole change, such as which role a new API key received. It filters the list by the event's trace ID, which all these events share. The button shows only when the event has a trace ID. A request that didn't send a trace ID receives one from Navixy, so that related events can be found.

## Search and filters

The search finds events based on the member, API key, or **System** name, record ID or type, or trace ID. It looks through every event of the organization in the selected period, not only the events shown on screen. The search also finds the removed members and the revoked API keys. It finds members and API keys by name only if your roles include **Console**. Without **Console**, the search finds them only when one of their events is already in the list. It finds Navixy staff and other services the same way, and the applications of the selected workspace by name if your roles include **Console**. Events with **Unknown** in **Performed by** may not be found by name.

The filters narrow the list by one or several of these fields:

<table><thead><tr><th width="161.4000244140625">Filter</th><th>Value</th></tr></thead><tbody><tr><td><strong>Product</strong></td><td>One or more products, such as Console or Business Data Repository.</td></tr><tr><td><strong>Action</strong></td><td>One or more actions, such as <strong>Role assigned</strong>.</td></tr><tr><td><strong>Record type</strong></td><td>One or more types. The list shows only those that belong to already loaded events.</td></tr><tr><td><strong>Record ID</strong></td><td>An ID, or part of one. Copy it from the page of a workspace or a person, or from another event.</td></tr><tr><td><strong>Source</strong></td><td>One or more sources. The list shows only those that belong to already loaded events.</td></tr><tr><td><strong>Performed by</strong></td><td>One or more members, API keys, or services. The list shows only those that belong to already loaded events.</td></tr><tr><td><strong>Trace ID</strong></td><td>A trace ID or part of one.</td></tr></tbody></table>

Each filter can be used once. The filters combine: an event must match every filter you set. A text value takes up to 255 characters, with no tabs or line breaks. When nothing matches the search and the filters, the list says so. **Clear filters** removes all of them and sets the period to **All time**.

## Export

Select the events to export. The bar that appears shows how many are selected and the options **Export to CSV** and **Export to JSON**. You can select events on one page at a time, so a file contains at most one page of events, up to 100 with the largest page size. The files are named `audit-log.csv` and `audit-log.json`. They contain the values as the products recorded them, not the labels you see in Console. For example, the product is `iam`, not `IAM`, and the action is `workspace_created`, not `Workspace created`.

## See also

* [Investigate changes](investigate-changes.md): Find who changed a workspace, a role, or an API key, the other changes that the same request made, and what to pass to a developer.
* [Users and roles](../users-and-roles/): Learn how users, roles, and invitations work.
* [API keys](../api-keys/): Learn what an API key can do and when Console deletes it.
* [Audit log](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/audit-log) in Navixy GraphQL API: Learn how developers read the same events through the API.

