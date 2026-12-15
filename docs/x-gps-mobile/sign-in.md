---
description: >-
  How X-GPS Mobile signs you in: one sign-in page for every Navixy account,
  regions, a second sign-in step, a password reset, and your own server.
tags:
  - reference
  - beta
---

# Sign-in

{% columns %}
{% column width="60%" %}
You sign in to X-GPS Mobile with your Navixy account on a page that opens in a browser window over the app. You don't have to choose the platform version. The page asks only when Navixy finds your email address in more than one place, for example, in both **Legacy (v3)** and **Modern (v4)**. These names stand for Navixy 3 and Navixy 4.

This page describes the sign-in page and the app's start screen. It also covers the cases that differ from a usual sign-in, such as a second sign-in step or your company's own server. For the steps of your first sign-in, see [Getting started](getting-started.md). If the sign-in fails, see [Troubleshooting](troubleshooting.md).
{% endcolumn %}

{% column width="40%" %}
<figure><img src=".gitbook/assets/start-screen.png" alt="The app's start screen. Under the X-GPS Mobile logo is the Sign in button. At the bottom are the Demo and Server URL links and the Setup with QR-code link." width="280"><figcaption></figcaption></figure>
{% endcolumn %}
{% endcolumns %}

## Sign-in steps

Follow these steps to sign in:

1. Tap **Sign in** on the app's start screen. The **Sign in to X-GPS** page opens in a browser window over the app.
2. Enter your email address and tap **Continue**. You can also sign in with **Continue with Google** or **Continue with Microsoft**.
3. If the page asks **Where is your account?**, select your region under **Modern (v4)** or **Legacy (v3)**.
4. On the next page, your email address is filled in. Enter your password.

The browser window closes, and the app opens the interface of your platform.

What the page does after you tap **Continue** depends on where Navixy finds your account:

<table><thead><tr><th width="231">Navixy finds your account</th><th>What happens</th></tr></thead><tbody><tr><td>In one place</td><td>The page opens the sign-in page of that platform.</td></tr><tr><td>In more than one place</td><td>The page asks <strong>Where is your account?</strong> It lists the regions where Navixy found your account, such as Europe or United States: Navixy 4 regions under <strong>Modern (v4)</strong> and Navixy 3 regions under <strong>Legacy (v3)</strong>. Select the region that you need.</td></tr><tr><td>Nowhere</td><td>The page says that it couldn't find an account with this email address. Check the address, or enter another address.</td></tr><tr><td>Navixy can't complete the search</td><td>The page lists every region under <strong>Modern (v4)</strong> and <strong>Legacy (v3)</strong>. If the search failed, the page also says that something went wrong. Select the region that has your account.</td></tr></tbody></table>

The page also lists every region in 2 other cases:

* You enter a login that isn't an email address. The page can't search for it.
* You try the same email address more than 10 times in 15 minutes. The search then fails for this address for up to 15 minutes.

The browser window keeps nothing after the sign-in. After you sign out, your next sign-in asks for the password again.

## Second sign-in step

An account with a second sign-in step needs a one-time code after the password:

* For a Navixy 4 account, the sign-in page asks for the code.
* For a Navixy 3 account, the app asks for the code.

Your organization can also require a second sign-in step from everyone. If your sign-in didn't include this step, a second browser window opens. It asks for your password again and then for a one-time code. If you have no code yet, the page asks you to set one up. A Google or Microsoft sign-in can't complete this step, so sign in with your password.

## Forgotten password

To reset a forgotten password, tap **Forgot password?** on the **Sign in to X-GPS** page. On the **Reset your password** page, enter your email address and tap **Continue**. For a Navixy 4 account, this will open your region's password reset page. For a Navixy 3 account, the app will open its own password recovery screen.

## Your company's own Navixy 3 installation

The sign-in page can't find accounts on a company's own Navixy 3 installation. On the start screen, tap **Server URL** and enter the server's address. You can also tap **Setup with QR-code** and scan the QR code from your platform's sign-in page.

The app then checks the address:

* For a company's own installation, the app shows the Navixy 3 sign-in form for that server.
* For a platform hosted by Navixy, such as your service provider's web address, the app stays on the start screen. Tap **Sign in** there.
* If the app can't check the address, it shows the Navixy 3 sign-in form too.

## Accounts that you used on this phone

The start screen lists up to 5 Navixy 3 accounts that you signed in to through the sign-in page on this phone. Accounts on a company's own installation and the demo account aren't listed. Tap an account, and the sign-in page asks only for its password. **Use another account** opens the sign-in page for any other account.

When you sign out of an account, the app removes it from the list. To remove an account yourself, tap the remove icon next to it. At the moment, the start screen doesn't list Navixy 4 accounts. The exception is an account whose session ended: the screen lists it with the reason until you close the app.

## Demo account

If the start screen shows **Demo**, it opens a demo account in the Navixy 3 interface. You don't need your own account.

## Browser on Android

On Android, the sign-in requires a browser that can open private pages, such as Chrome. Without such a browser, the app shows the Navixy 3 sign-in form, and a Navixy 4 account can't sign in there. To learn what to do, see [Troubleshooting](troubleshooting.md#the-app-shows-a-form-with-email-and-password-fields).
