---
description: >-
  Export users from Wialon and import them into the Navixy Admin panel. Use the
  template file format with required fields: email, password, and account
  status.
tags:
  - legacy
---

# Users migration from Wialon

{% include "../../../.gitbook/includes/legacy-note.md" %}

The first step in the migration process is to transfer users from Wialon to Navixy. This procedure helps reduce the time it takes to register all your users from your previous system, ensuring that you can quickly and easily migrate your telematics solution to the Navixy platform.

1. On the Wialon CMS system, open the folder with users.\
   ![On-Premise - Users migration from Wialon](../../../../.gitbook/assets/image-20230810-094627.png)
2. Click the .xlsx button in the lower right corner to upload users.

![](../../../../.gitbook/assets/image-20230810-094742.png)

It will allow you to download exclusively the list of usernames, so that you do not forget anyone when migrating.

1. In the Navixy admin panel, select Users and click Import Users.

![](../../../../.gitbook/assets/image-20230810-094852.png)

2. Select a template to load an example file with the required fields.

![](../../../../.gitbook/assets/image-20230810-094954.png)

3. Fill out this file according to your list of users. Required fields: email address, password, status (1 - active, 0 - inactive). All other fields are optional.

User import is complete. All users are now in the Navixy system.
