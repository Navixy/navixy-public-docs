---
title: Allowed domain for User applications
description: "Add the Navixy address from the browser's address bar to frame-ancestors in the Content-Security-Policy header of the embedded site."
tags:
  - legacy
---

# Allowed domain for User applications

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Which exact domain must a third party allow so their website can open inside User applications?

## Answer

The third party adds one address to the `frame-ancestors` directive of the `Content-Security-Policy` header on their site. It is the Navixy address that users see in the browser's address bar when they open the site in **User applications**. Each account uses one of these addresses:

* Users of a service provider without its own domain: `https://<instance>.navixy.com`. Every new service provider account starts with an address of this form.
* Users of a service provider with its own domain: that domain, for example `https://my.company.com`. The domain is set in Navixy Admin Panel, in **Settings → Service preferences → Domain and URLs**. After the domain is active, the `<instance>.navixy.com` address stops working.
* Users of an account without a service provider domain: `https://app.navixy.com`.

For example:

```http
Content-Security-Policy: frame-ancestors https://my.company.com;
```

Also remove `X-Frame-Options: DENY` and `X-Frame-Options: SAMEORIGIN` from the responses of the site. Older browsers read only `X-Frame-Options` and block the frame. The site must use HTTPS. Other Navixy addresses, such as `saas.navixy.com`, `panel.navixy.com`, or the API address, never appear in the address bar, so the header doesn't need them.

## Links

* [Domain name](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/settings/domain-name)
* [Creating new User applications](https://app.gitbook.com/s/446mKak1zDrGv70ahuYZ/guide/account/user-applications/creating-new-user-applications)
