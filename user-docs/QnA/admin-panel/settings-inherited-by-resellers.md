---
title: Settings inherited by resellers
description: "A reseller inherits the GIS package from the partner, but not the domain, branding, language, currency, pricing plans, or gateways."
tags:
  - legacy
---

# Settings inherited by resellers

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

Which settings does a reseller inherit, and which settings aren't copied, such as the domain, logos, gateways, and SSL?

## Answer

A reseller inherits the GIS package from the partner, the account that created the reseller. The reseller can't change that package.

These settings aren't copied from the partner:

* The domain. The partner sets it in Navixy Admin Panel: open **Resellers**, select the reseller, and click **Edit reseller**. If the partner provides the domain, the partner validates the CNAME record. Otherwise, contact Navixy Support. Navixy Support installs the SSL certificate for the domain.
* The branding: logos, the login page background, the favicon, and the color theme. The reseller sets them in **Settings** → **Branding**.
* The language, the currency, and the pricing plans. The reseller sets them.
* The email gateway and the payment gateway. Each gateway belongs to the account that configures it.

Each account uses only its own SMS gateway. The partner can't send SMS through the reseller's gateway, and the reseller can't send SMS through the partner's gateway. An account with no SMS gateway has no SMS service, even when the other account has an SMS gateway. To install an SMS gateway for the reseller, the partner contacts Navixy Support.

## Links

* [Resellers](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/resellers)
* [Navixy GIS packages](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/settings/maps/navixy-gis-packages-compare)
* [Branding](https://app.gitbook.com/s/KdgeXg71LpaDrwexQYwp/settings/branding-options)
* [Reseller cannot change their domain name](reseller-cannot-change-their-domain-name.md)
