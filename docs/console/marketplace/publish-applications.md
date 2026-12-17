---
description: >-
  How to submit an application to Marketplace for review, submit a new
  version, use another code, and re-issue an installation secret.
tags:
  - how-to
  - beta
---

# Publish applications

## Submit an application

When you submit an application, Navixy reviews it, and the approved application appears in Marketplace, where people add it to their workspaces. To submit an application, you need the Owner role or a role that includes the **Console** and **Marketplace** products. Your organization becomes the application's publisher.

Prepare these items first: an icon as a PNG file, the address where the application opens, and the address where it receives messages from Navixy. The addresses start with https:// and must be reachable from the internet.

To submit an application, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Click **Submit application** to open the submission form.
3. Next to **Icon**, click **Upload** and select a PNG file. If a window opens, drag the image to place it in the square, and click **Save**.
4. Enter a **Name** and a **Description**. People will see both on the application's Marketplace page.
5. (Optional) In **About**, describe the application, and under **Screenshots**, click **Add screenshot** to add images. People see both on the application's page.
6. Enter a **Version** as 3 numbers, such as 1.0.0.
7. Enter the **Application URL** and the **Lifecycle URL**.
8. (Optional) If people sign in with their Navixy account, enter a **Redirect URL**.
9. Under **Access rights**, check each product that the application uses. Its features and data resources appear.
10. For each product, select the actions that the application needs. If the product has **Features**, set them to **All** or **Specific**. They start at **None**.
11. (Optional) Under **Required products**, select the products that a workspace must have.
12. (Optional) Under **Personal information**, check **Name**, **Email**, or both.
13. Under **Settings**, select who sees the application in **Visibility**. By default, only your organization sees it.
14. Click **Submit for review**.

A window says that the application was submitted. Click **View application** to open the application's page, or close the window to open the **Submitted applications** page. The application has the **In review** status. You don't need to do anything until Navixy decides. To follow the review, see [Submitted applications](submitted-applications.md#statuses).

You can fill in the form from a file created in Navixy Forge or another tool. Before step 3, click **Upload file** next to **JSON file**, and then check the fields that the file filled in.

Console creates the application's **Code** from its name. You can change the code before you submit the application, but not after. If the name has no Latin letters or digits, enter the code yourself.

**Require a role to open it** under **Settings** is on by default. Turn it off to let every member of a workspace open the application. See [Submit application form](submitted-applications.md#submit-application-form) to learn what each field does and its limits.

{% hint style="warning" %}
If the form shows errors after you click **Submit for review**, the list next to the form marks the parts that have a problem. Fix the fields in those parts and submit again. Console can say that your role doesn't include some access rights. Remove those rights from the application, or ask your organization's administrator to add them to your role.
{% endhint %}

## Submit a new version

Any change to an application is a new version: a new address, other access rights, or another description. Navixy reviews the new version as it reviewed the first. While the review lasts, the earlier approved version stays in Marketplace. The application keeps its code.

To submit a new version, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Click **Submitted applications**.
3. Click the application. Its page opens.
4. Click **Submit new version**. The form opens with the last version's values.
5. Enter a **Version** number that you haven't submitted before.
6. Change the fields that differ in this version.
7. (Optional) In **What's new**, describe what changed. Administrators read it before they update the application.
8. Click **Submit for review**.

The new version keeps the last version's icon. To change it, click **Replace** next to **Icon**. Screenshots work differently: the new version shows only the screenshots that you add to it.

Use a higher version number than the last version's. Marketplace offers the approved version with the highest number, so a lower number never replaces a higher approved version. After Navixy approves the new version, people update the application in their workspaces. An update that requires more access rights needs their agreement.

## Submit an application under another code

Navixy can approve an application and still not accept its code, for example, when a Navixy product uses the same code. The application then has the **Code not accepted** status and can't appear in Marketplace. An application keeps its code for good, so you submit it again as a new application with another code.

To submit the application under another code, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Click **Submitted applications**.
3. Under **Needs your attention**, click the application.
4. Click **Use another code**. The form opens with the application's values and a new code.
5. Check the new code in **Code**, and change it if you need to.
6. Next to **Icon**, click **Upload** and select the icon again. If the application had screenshots, add them again too.
7. Click **Submit for review**.

Navixy reviews the application again. No workspace has the first application, so nothing stops working.

## Re-issue an installation secret

When someone adds your application to a workspace, Navixy sends the application an installation secret for that workspace. The secret is a private value that the application uses to get access to the workspace. Re-issue it when the application lost the secret, when the secret may have leaked, or when **Secret delivery** shows **Not delivered**.

To re-issue a secret, follow these steps:

1. On the sidebar, click **Marketplace**.
2. Click **Submitted applications**.
3. Click the application. Its page opens.
4. Under **Installations**, click <picture><source srcset="../.gitbook/assets/icons/autorenew-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/autorenew.svg" alt="Re-issue secret" data-size="line"></picture> in the installation's row.
5. In the confirmation window, click **Re-issue secret**.

Navixy sends a new secret to the application's Lifecycle URL and stops accepting the current secret. **Secret delivery** shows **Pending** until the first attempt to deliver the secret ends.

Navixy sends a secret to an installation once an hour, at most. The hour counts from the last secret, including the one sent when the application was added. If you ask sooner, the re-issue waits, and Console shows when Navixy will send the new secret. The current secret works until then. You can't re-issue the secret of a removed installation.
