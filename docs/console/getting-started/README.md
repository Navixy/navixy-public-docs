---
description: >-
  Register with Navixy, check your first workspace's products, add your data,
  invite the people who work with you, and create roles for other access.
tags:
  - guide
  - beta
---

# Getting started

This onboarding guide takes you from the registration form to an organization your colleagues can work in. It's written for the person who registers first, because that person becomes the Owner and decides what everyone else may do. It's also agent-friendly.

Each step names what Navixy creates for you, so you know what already exists before you configure anything. You don't need anything except an email address. Registering is the first thing you need to do to start working with Navixy.

After completing the steps, your team can start working. If you also run Navixy for other companies, complete this guide for your own company first, then continue with [Set up Navixy for your customers](set-up-navixy-for-your-customers.md).

## 1. Register

Registration requires an email address and a few choices: your region, your organization name, your first workspace name, and the Navixy products you need. It ends with you signed in to Console.

To create a Console account, follow these steps:

{% stepper %}
{% step %}
**Open the registration page**

Go to the [Navixy registration page](https://account.navixy.com/signup?utm_source=navixy-docs\&utm_campaign=console-getting-started).
{% endstep %}

{% step %}
**Select a region**

In **Region**, select where your organization's data is stored: **United States** or **European Union**. Navixy suggests the region nearest to you, based on your IP address. Check it and select the other region if you need it. Click **Continue**.

The region applies to your organization and to every workspace in it. You can't change it after registration. Your developers need it to connect to [Navixy GraphQL API](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/graphql-basics#endpoint-and-region).
{% endstep %}

{% step %}
**Enter your email address**

Enter your email address in **Email** and click **Sign up**.

If your email address already has an account in another region, the page says so. To sign in there, click **Sign in to** with that region's name, such as **Sign in to US**. To create a separate organization in the region that you selected, click **Create organization in** with its name.

Instead of entering an email address, you can register with a Google, Microsoft, or GitHub account. Navixy will use that account's email. You don't need to set a password in this case.
{% endstep %}

{% step %}
**Verify your email address**

Navixy sends a message to the address you entered. Open it and click the link. The **Email verification** page tells you where the message went and lets you send it again. The link works for 24 hours.
{% endstep %}

{% step %}
**Set a password**

On the **Create your password** page, enter a **Password** of at least 12 characters and repeat it in **Confirm password**. The password must differ from your email address. Click **Continue**.
{% endstep %}

{% step %}
**Name your organization**

An organization is your company in Navixy. It owns the users, the roles, and the workspaces you create under it.

Enter an **Organization name** of up to 128 characters. It's how your organization appears to everyone you invite. You can change the name later.
{% endstep %}

{% step %}
**Create your first workspace**

A workspace stores your business data, such as devices and assets. Each workspace has its own products and tariff plan, so you can use separate workspaces for separate fleets, teams, or departments.

The **Create your first workspace** page has 2 steps. The **Launch preview** panel beside them shows what you have chosen so far:

1. **Profile**: Keep the selected profile. Profiles marked as **Legacy** can't be selected.
2. **Products**: The standard set of Navixy products. They are already selected and marked as **Included**, so you don't need to change anything.
   Enter a **Workspace name** at this step too. It's required and can be up to 128 characters long. Every organization needs at least one workspace, and you can add more later. The workspace starts on the default tariff plan.

Click **Continue** to move to the next step and **Launch** on the last one.
{% endstep %}
{% endstepper %}

Registration is complete. Now you have:

* A Navixy user record, which is your identity on the platform. The same user can later belong to several organizations.
* An organization with the name you entered, in the region you selected. Its data is stored in that region.
* The Owner role, assigned to you. It has full rights in the organization and all its workspaces, and nobody can edit or delete it.
* The Admin role, assigned to nobody. It has the same full rights as the Owner role, and you can give it to the people you invite. See [Roles that Navixy creates](../users-and-roles/README.md#roles-that-navixy-creates).
* One workspace with its name and the standard set of products, in the region of the organization.
* A subscription for that workspace to the default tariff plan.

If you want to create another workspace, see [Create a workspace](../organization/manage-workspaces.md#create-a-workspace).

{% hint style="warning" %}
If the page **Setting up your organization** appears instead, the setup service didn't respond, but your account and your organization name were saved. Click **Retry setup** to open the **Create your first workspace** page again. Review your choices, enter the **Workspace name**, and click **Launch**.

If you close the browser before you finish, sign in again. Registration resumes where you stopped. Your password and your organization name are kept, but you need to make the choices on the **Create your first workspace** page again.
{% endhint %}

### Sign in after registration

To come back to Console later, go to [console.navixy.com](https://console.navixy.com). If you are still signed in, Console opens in the region that you used last. Otherwise, the **Sign in to Navixy** page opens.

To sign in, follow these steps:

1. Enter your email address and leave **Region** empty.
2. Click **Continue**. The sign-in page of your account's region opens.
3. Enter your password and click **Sign in**.

If you sign in with an external account, such as Google, leave **Region** empty too. If your email address has accounts in several regions, the **Select your region** page opens first. Select the region to sign in to.

If your email address isn't connected to a Navixy account, the **Create your Navixy account** page opens and says so. Select a region to create an account with this email address, or click **Use a different email** to go back.

{% hint style="warning" %}
If Navixy can't find your region, the **Select your region** page opens and says so. Click **Try again**, or select the region where your account is.
{% endhint %}

The address of Console shows your region, for example, `console.eu.navixy.com` or `console.us.navixy.com`. You can also open this address to go directly to the sign-in page of that region.

An account belongs to one region. To work in another region, you need a separate account there, with its own password and its own organization.

To open Console in another region, click your initials to open the **Account** menu. Under **Region**, your current region has a check mark. Another region shows **Sign in** when your email address has an account there. It shows **Create account** when your email address has no account there. **Create account** registers the same email address in that region.

You stay signed in to the first region when you open another region. **Sign out** in the **Account** menu signs you out of every region.

## 2. Check your products in the Console hub

After **Launch**, Console opens on the Console hub. Creating the workspace usually takes less than a minute, and the hub updates automatically. The top of the hub shows your tariff plan. To come back to the hub later, click **Console hub** on the sidebar.

{% hint style="info" %}
When you open Console hub for the first time, you'll see a questionnaire called **Welcome to Navixy**. Take a minute to respond. Your answers help Navixy improve the platform. In the last step, you can select **Yes, let's connect** and write a message to a Navixy solution architect, such as the topics to discuss or your phone number.
{% endhint %}

Under **Your products**, each product shows its status. The product status is **Enabling** while Navixy sets it up, which takes a few minutes. When the product is ready, a green dot appears on its icon, and the **Open** button appears. A product that isn't enabled has a red dot and an **Enable** button. The label next to **Your products** shows how many products are enabled, such as **6 of 9 enabled**.

The products required by your plan stay enabled, and the **Disable** button for them shows a lock. Click the button to learn why you can't disable them. You can enable or disable the other products with **Enable** and **Disable**. Disabling a product removes user access to it, but its data is kept. To use a product not covered by your plan, contact [sales@navixy.com](mailto:sales@navixy.com).

## 3. Set up your product data

Your workspace is empty after registration. Add your business data in the products before your team starts: without GPS devices and assets, the products have nothing to track and nothing to report on.

To add your data, follow these steps:

1. On the sidebar, click **Console hub**.
2. Under **Your products**, click **Open** for a product. The product opens in a new tab, in the same workspace.
3. Add your data in the product. For example, [Business Data Repository](https://app.gitbook.com/s/6RLA9o0EecKpLxHiaeR4/products/bdr) stores your GPS devices, vehicles, and the places that matter to your work.

## 4. Invite a user

An invitation reserves a place in the organization for one email address and stores the roles the person receives. Every invitation includes at least one role.

Your organization already has the Admin role. It gives full access to every product and workspace, so you can invite the colleagues who manage the organization with you right away. The Owner role can't be given in an invitation, because only one person can have it. For people who need less access, create a role in the next step and invite them with it.

To invite a user, follow these steps:

1. Go to **Users and roles** and click **Invite user**. The **Invite user** page opens.
2. Enter the **Email addresses** to invite, one per line or separated by commas.
3. Under **Access**, select one or more **Roles** that every invited person receives, such as **Admin**.
4. Under **Landing product**, select the product that opens when the person accepts the invitation. The list shows the products that the selected roles give access to. It leaves out the products that you can't open on their own, such as **Billing** and **IAM**. Later sign-ins aren't affected.
5.  Under **Security profile**, keep **Standard** for your own employees, or select **Limited** or **Protected** for contractors.

    <div data-gb-custom-block data-tag="hint" data-style="info" class="hint hint-info"><p>A security profile sets how strict the sign-in rules are for that person, such as how long a session lasts. To change it after the person accepts the invitation, open their details on the <strong>Users</strong> tab and select a profile under <strong>Security profile</strong>.</p></div>
6. Click **Send invitation**, or **Send invitations** for several addresses, then click **Done**.

The invitation appears on the **Invitations** tab with the status **Pending**. The person becomes a member when they accept, and appears on the **Users** tab with the status **Active**.

To accept, the person clicks the link in the invitation email. A person without a Navixy account fills in their profile and creates a password on the **Set up your Console account** page. A person with an account signs in. If their account has no password yet, for example because they didn't finish registering, the **Create your password** page opens first. Either way, the product selected under **Landing product** will open directly without any registration steps.

An address that already belongs to a member of the organization or already has a pending invitation won't receive another invitation.

## 5. Create a role to grant access rights

A role is what an organization gives to a user. It sets which workspaces the person can access, which products they use, and what they may do with the data. A role applies only in the organization where it's created.

Most people need less access rights than the Admin role gives, such as a dispatcher who sees only one depot's vehicles. Create a role that gives only the permissions they need.

To create a role, follow these steps:

{% stepper %}
{% step %}
**Open the Create role page**

Go to **Users and roles** and click **Create role**.

To start from an existing role instead, such as Admin, open the **Roles** tab and click <picture><source srcset="../.gitbook/assets/icons/content_copy-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/content_copy.svg" alt="Duplicate" data-size="line"></picture> next to it. Console opens a copy with "(copy)" added to its name.
{% endstep %}

{% step %}
**Name the role**

Under **Details**, enter a **Name** and add a **Description** that says who the role is for. Role names don't have to be unique.
{% endstep %}

{% step %}
**Choose the workspaces**

Set **Workspaces** to **All**, or choose **Specific** and select at least one workspace.

**All** also covers workspaces created later, so a role set to **All** doesn't need editing when a new workspace appears.
{% endstep %}

{% step %}
**Select the products available to the role**

Under **Products**, select each product that the role gives access to. A new role has no products selected. Selecting a product grants full access to it: every feature and every data resource, current and future.
{% endstep %}

{% step %}
**Configure the access**

Click <picture><source srcset="../.gitbook/assets/icons/chevron_right-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/chevron_right.svg" alt="Set access by feature and data resource" data-size="line"></picture> next to a selected product. Under **Data resources**, set each data type to **All**, **Specific**, or **None**. Then select the actions that the role allows, such as **View**, **Create**, **Edit**, and **Delete**.

Some products have **Features**. Set them to **All** or **Specific**. **All** means current and future items.
{% endstep %}

{% step %}
**Save the role**

Click **Save role**. The role becomes active immediately. There is no separate publishing step.

You can also assign the role to members of the organization on this page under **Assign to users**. Console will ask you to confirm the assignments when you save. Click **Save changes**. To give the role to someone who isn't a member yet, invite them.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
A role that manages the organization, its workspaces, and its users requires the **Console** product. Without **Console**, the people who have the role can't view or manage the organization, its workspaces, or its users. They can only open their products. To create, edit, delete, assign, or revoke roles, change when an assignment expires, or invite users, the role needs the **IAM** product as well. Without **IAM**, they can't do any of these things.
{% endhint %}

You can't grant more access rights than you have yourself. A role with wider access than your own is rejected when you save it.

When the role is saved, invite the people who need it. Follow the steps in [4. Invite a user](#id-4.-invite-a-user), and select this role under **Roles**.

## 6. Assign a role to a member

Assign a role when someone's work changes, or when the role they were invited with no longer covers what they do. Assign a role on the **Users** tab. The list on the **Roles** tab can't assign roles.

A member can have several roles. To give one person an extra permission, assign them another role instead of changing a role that other people share.

To assign a role, follow these steps:

1. Go to **Users and roles** and open the **Users** tab.
2. Click the person's name to open their details.
3. Click <picture><source srcset="../.gitbook/assets/icons/add-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/icons/add.svg" alt="Assign role" data-size="line"></picture> next to **Roles**. The **Assigned roles** window opens.
4. Next to a role under **Available roles**, click **Assign**.
5. In the confirmation window, click **Assign**.

To revoke a role, click **Revoke** next to it under **Assigned roles**, then click **Revoke** in the confirmation window.

{% hint style="info" %}
Console records a revocation straight away. The person can keep the access rights for up to 1 hour.
{% endhint %}

A member whose last role is revoked stays in the organization without a role, so you can assign them a role later without inviting them again.

A role assignment can have an expiration date. When the date passes, the person loses the access that the role gives. To set the date, open the role's page. See [Set role expiration date](../users-and-roles/manage-users.md#set-role-expiration-date).

## 7. Start working

Your organization is ready for everyday work. Your team works in the products, and each workspace is billed according to its tariff plan.

Every month from its subscription date, a workspace will receive an invoice for its usage in that month. To see a workspace's plans, balance, and balance history, click **Billing** on the sidebar. See [Billing](../billing/).

{% hint style="info" %}
Every new workspace starts on the default tariff plan. If you need products that it doesn't cover, contact [sales@navixy.com](mailto:sales@navixy.com), and Navixy will build a plan for your organization.
{% endhint %}

{% hint style="success" %}
Congratulations! Your organization is set up, and your onboarding is complete. Everyone you invited can start working in the products as soon as they accept their invitation.
{% endhint %}

## Next steps

* [Set up Navixy for your customers](set-up-navixy-for-your-customers.md): Create an organization and a workspace for each company that you work with, if you run Navixy for other companies.
* [Manage workspaces](../organization/manage-workspaces.md): Create more workspaces for other fleets, teams, or departments.
* [Create organization](../organization/create-organization.md): Create another organization, or one for each customer if you are a channel partner.
* [Manage users](../users-and-roles/manage-users.md): Invite more people, revoke invitations, assign and revoke roles, remove and rename members, and change security profiles.
* [Manage roles](../users-and-roles/manage-roles.md): Configure what a role allows, copy a role, and edit or delete roles.
