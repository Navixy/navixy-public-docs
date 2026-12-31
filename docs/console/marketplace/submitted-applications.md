---
description: >-
  Publish your own application in Marketplace: what you submit, how Navixy
  reviews it, and where you follow its status and its installations.
tags:
  - reference
  - beta
---

# Submitted applications

You might have a service that works with Navixy data, such as a fuel report or a link to your accounting system. It can be published in Marketplace as an application so that you and other organizations can add it to workspaces. You submit the application in Console, Navixy reviews it, and the approved application appears in Marketplace.

Your organization will own the application as its publisher. Its name will be displayed on the application's page. If you rename the organization, Marketplace will show the new name after Navixy approves your next version. You don't need to register as a publisher: the only requirement is a role that includes the **Console** and **Marketplace** products. Without them, **Marketplace** doesn't appear on the sidebar.

This page describes the **Submitted applications** page, the details of one submitted application, the **Submit application** form, and the review. To learn how to submit an application or a new version, see [Publish applications](publish-applications.md).

## Submitted applications page

**Submitted applications** lists every application that your organization submitted, grouped by who acts next. To open it, click **Marketplace** on the sidebar, then click **Submitted applications**.

<figure><img src="../.gitbook/assets/submitted-applications-page.png" alt="The Submitted applications page of Console. The top navigation bar has the organization and workspace dropdown menus and a search field. Below the title are the groups Needs your attention and Waiting for Navixy. Each application has its icon, name, version, the date when it was submitted, and its status."><figcaption><p>The Submitted applications page</p></figcaption></figure>

Here's what you can do:

* See what needs your action: **Needs your attention** lists the applications whose latest version was rejected, whose code wasn't accepted, or that Navixy blocked.
* Follow a review: **Waiting for Navixy** lists the applications with a version in review, and the approved applications that aren't in Marketplace yet.
* See what is published: **In Marketplace** lists the applications that people can add, and **Withdrawn** lists the applications that Navixy took out of Marketplace.
* Open an application: Each row shows the application's name, its latest version, the date when you submitted it, and the status. Click a row to open the application's page.

## Statuses

An application and each of its versions have one of these statuses:

| Status | Description |
| --- | --- |
| **In review** | You submitted the version, and Navixy hasn't decided yet. |
| **Approved** | Navixy approved the version. A first approved version isn't in Marketplace at once: the application's page says that Navixy is preparing it, and you don't need to do anything. An approved version that a newer version replaced also keeps this status. |
| **In Marketplace** | People can find the application in Marketplace and add this version. |
| **Rejected** | Navixy rejected the version. The reviewer's comment says why. |
| **Code unavailable** | Navixy approved the version, but the application's code can't be used. Submit the application under another code. |
| **Withdrawn** | Navixy took the application out of Marketplace. The workspaces that have it keep it working. |
| **Blocked** | Navixy blocked the application. It's out of Marketplace and stopped in every workspace. |

## Application details

The **Application details** page of a submitted application shows its status, its versions, and the workspaces that have it. To open it, click the application on the **Submitted applications** page.

The page consists of these parts:

* The application's name, status, and description, with **Submit new version**. For an application whose code wasn't accepted, the button is **Use another code**. When the status needs an explanation, a notice under the name gives it. For a rejected version, the notice has the reviewer's comment.
* **Versions**: Every version that you submitted, the newest first, with its status and the date when you submitted it. The latest rejected version's comment is in the notice. **View comment** in the row of an earlier rejected version shows its comment under the row.
* **Installations**: The workspaces that have the application. See [Installations](#installations).
* **Details**: The latest version, the code, and whether the application requires a role to open it.
* **Addresses**: The addresses that you submitted. <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Copy" data-size="line"></picture> next to an address copies it.
* **Required products** and **Required access rights**: What you submitted in these parts of the form. **Personal information** is listed with the access rights.

### Installations

An installation is your application in one workspace. **Installations** lists them, the newest first. Navixy doesn't show you the workspace or its organization: each installation has only an ID.

| Column | Description |
| --- | --- |
| **Installation** | The installation's ID and the application's version in that workspace. |
| **Installed** | When the application was added to the workspace. |
| **Status** | **Active**, or **Removed** after the application was removed from the workspace. |
| **Secret delivery** | Whether your application received its installation secret. **Not sent** means that Navixy hasn't sent it yet. **Answered** with a status code shows your server's response. **Not delivered** means that the message didn't reach your server: Navixy either keeps trying or has stopped. **Pending** means that the first attempt isn't finished. **Address refused** means that Navixy can't send messages to the application's Lifecycle URL. |

The installation secret is a private value that Navixy sends to your Lifecycle URL when the application is added to a workspace. Your application uses it to get access to that workspace. If your application lost the secret, or the secret may have leaked, re-issue it. See [Re-issue an installation secret](publish-applications.md#re-issue-an-installation-secret).

## Submit application form

**Submit application** on the **Marketplace** page opens the form. The form has 6 parts: **Application**, **Addresses**, **Access rights**, **Required products**, **Personal information**, and **Settings**. A list next to the form lets you move between them. After you click **Submit for review**, the list marks each part that has a problem.

You submit an application as a version. A version can't change after you submit it, so any change, also to an address, is a new version.

### Application

| Field | Description |
| --- | --- |
| **JSON file** | Fills in the form from a file that describes the application, created in Navixy Forge or another tool. The file has up to 256 KB. The icon and the visibility stay as you set them. For a new version, the file must have the application's code. |
| **Icon** | The application's image in Marketplace: a PNG file of up to 10 MB. Marketplace stores the icon as a square of up to 512 × 512 pixels and 256 KB. If your file is larger or isn't square, a window opens where you place the image in the square, and Console reduces it. A new version keeps the last version's icon unless you click **Replace** and upload another. |
| **Name** | Up to 80 characters. |
| **Code** | The application's unique ID in Navixy. People don't see it in Marketplace. Console creates the code from the name, and you can change it: 2 to 40 lowercase letters, digits, and underscores, starting with a letter. If the name has no Latin letters or digits, enter the code yourself. Console refuses a code that another organization's application uses. You can't change the code after you submit the first version. |
| **Description** | Up to 160 characters. People see it under the application's name in Marketplace. |
| **About (optional)** | Up to 8,000 characters. People read it on the application's page in Marketplace, without formatting. |
| **Screenshots (optional)** | Up to 5 PNG or JPEG files, each up to 512 KB and 2,560 × 2,560 pixels. People see them on the application's page. A new version shows only the screenshots that you add to it. |
| **Version** | 3 numbers, such as 1.0.0. Each version needs a number that you haven't submitted before. For a new version, the hint under the field shows the last version's number. |
| **What's new (optional)** | Only for a new version. Up to 2,000 characters about what changed. People read it on the application's page before they update the application. |

### Addresses

| Field | Description |
| --- | --- |
| **Application URL** | **Open** in the Console hub opens this address in a new browser tab. |
| **Location Intelligence URL (optional)** | When you enter it, **Open** opens this address in a new browser tab in place of the Application URL. |
| **Lifecycle URL** | Navixy sends a message to this address when the application is added, enabled, disabled, or removed in a workspace. The address uses port 443 or has no port. |
| **Redirect URL (optional)** | People return to this address after they sign in to your application with their Navixy account. Sign-in needs at least 1 redirect URL. **Add URL** adds another address, up to 5. The address can't have a part that starts with #. |

Every address starts with https://, has up to 2,048 characters, and must be reachable from the internet. Every organization that sees your application in Marketplace can read these addresses. Don't put anything secret in an address, such as a token or a password.

### Access rights

Access rights are what your application can do in a workspace. They have the same form as a role. You check each product that the application uses. The product then shows its features and its data resources, and you select the actions for each type of data, such as **View** and **Edit**. A product starts with no features and no actions, so select everything that the application needs. A product that has nothing to configure shows **Full access**.

These rules apply:

* The application needs at least 1 product.
* At the moment, an application can get access rights only to Business Data Repository, Tracking, and IoT Logic, so the form lists only these products. More products will follow.
* The rights can't exceed your own rights. If your role doesn't include a right that you selected, Console says so after you click **Submit for review**.
* A person who adds the application must have these rights in the workspace too, so ask only for what the application needs.

### Required products

Optional. The application can be added only to workspaces that have the products that you select here. The products that you check under **Access rights** are always required, even if you don't select them here. An application can require up to 20 products in total.

### Personal information

Optional. Check **Name**, **Email**, or both. The application then gets this information about each person who opens it. People who add the application see this request next to the access rights.

### Settings

| Setting | Description |
| --- | --- |
| **Bill this application** | Off. At the moment, every application is free, and you can't turn this setting on. |
| **Require a role to open it** | On by default. When it's on, only people whose role includes the application can open it. The application appears on the role's page, in the **Applications** group, after someone enables the application in one of the role's workspaces. When it's off, everyone with access to the workspace can open it. |
| **Visibility** | Which organizations see the application in Marketplace. **Own organization**, the default, means only your organization. **Selected organizations** means your organization and up to 100 organizations that you select from the ones you belong to and the ones under them. An organization under a selected one sees the application only if you select it too. **Public** means every organization. To change the visibility, submit a new version. |

{% hint style="info" %}
At the moment, Marketplace has only free applications. If you want to charge for your application, write to <support@navixy.com>.
{% endhint %}

## How Navixy reviews a version

Navixy reviews every version of an application. A reviewer approves the version or rejects it with a comment. The comment can start with the part of the application that it's about, such as **Addresses** or **Access rights**. A rejected version stays rejected: fix what the comment describes, and submit the fix as a new version.

After Navixy approves an application's first version, Navixy prepares the application for Marketplace. The application then gets the **In Marketplace** status, and people can add it. A version that Navixy approves later appears in Marketplace at once.

Navixy can't accept a code that a Navixy product uses or that Navixy reserves for its products. The application then gets the **Code unavailable** status and can't appear in Marketplace. No workspace has it yet, so nothing stops working. Submit it under another code.

### Why Navixy rejects a version

Navixy rejects a version if the application:

* Is used for illegal activity, or helps others break the law.
* Misleads people: its name, description, or images promise what it doesn't do.
* Asks for access rights that it doesn't need for what its description says it does.
* Collects, uses, or shares data without people's consent, or has no privacy policy that says what data it takes and why.
* Isn't secure: it sends or stores data and secrets unprotected.
* Harms people, devices, or networks, for example, by spreading malware or tricking people into actions.
* Interferes with Navixy or other applications, for example, by overloading the API or breaking pages in Console.
* Tries to get around Navixy's access controls, or hides features from the review.
* Pretends to be Navixy or someone else, or suggests that Navixy endorses it.
* Uses trademarks, content, or other intellectual property without the owner's permission.
* Doesn't work: it can't be added or opened, doesn't do what its description says, or its links are broken.

For the same reasons, Navixy can block an application at any time, also after approving it. See [Versions, withdrawal, and blocking](#versions-withdrawal-and-blocking).

## Versions, withdrawal, and blocking

Marketplace offers the approved version with the highest number. While a newer version is in review, the earlier approved version stays in Marketplace. Each workspace keeps the version that it has until someone updates the application there.

A new version can require more access rights, or ask for a person's name or email for the first time. Each workspace then needs a person's agreement before the update. Until then, the workspace keeps the earlier version and its rights.

Navixy can withdraw an application from Marketplace. For example, it can withdraw an abandoned application: the publisher doesn't answer support requests or no longer maintains it. A withdrawn application keeps working in the workspaces that have it, and nobody can add it again. To bring it back to Marketplace, submit a new version.

Navixy can also block an application at any time and without prior notice, even after approving it. It blocks an application that breaks the rules in [Why Navixy rejects a version](#why-navixy-rejects-a-version) or puts people or their data at risk. A blocked application leaves Marketplace and stops working in every workspace until Navixy unblocks it. The application's page shows the date of the block but not its reason.

## See also

* [Publish applications](publish-applications.md): Submit an application, a new version, or an application under another code, and re-issue an installation secret.
* [Marketplace](README.md): Learn what people see in Marketplace and how an application works in a workspace.
