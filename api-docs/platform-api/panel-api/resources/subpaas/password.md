---
title: Password
description: API call to change subpaas password.
tags:
  - legacy
---

# Change password

{% include "../../../../.gitbook/includes/legacy-note.md" %}

API call to change the password of a reseller (SubPaaS) account.

## API actions

API base path: `panel/subpaas/password`.

***

_required permissions_: `subpaas: "update"`.

The current password is not required: a parent telematics service provider (TSP) can reset a reseller's password directly.

{% include "../../../../.gitbook/includes/password-requirements.md" %}

{% openapi-operation spec="admin-panel" path="/panel/subpaas/password/change" method="post" %}
[OpenAPI admin-panel](../../reference/Admin_Panel.json)
{% endopenapi-operation %}

#### Errors

* 13 –
  * The TSP account is not paas.
  * The TSP account has different status than `NOT_BLOCKED`.
  * The tariff plan of the TSP account does not allow resellers.
  * Found subpaas is in `DELETED` status.
* 294 - Password was recently used - if `new_password` matches one of the recently used passwords.
