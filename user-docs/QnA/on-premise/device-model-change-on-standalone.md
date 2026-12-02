---
title: Device model change on standalone
description: "On a standalone installation, change the device model in the database, then restart tcp-server and api-server to apply it."
tags:
  - legacy
---

# Device model change on standalone

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

How do I change a device model on a standalone installation?

## Answer

Change the model in the database, then restart `tcp-server` and `api-server`. Both services keep the information about each GPS device in memory, so the old model stays in use until the restart.

{% hint style="warning" %}
The restart disconnects every device for a short time, and the devices then reconnect automatically. Restart the services at a time of low activity.
{% endhint %}

Run the commands on the server that hosts the database and the Navixy services. The commands are for Linux. Change the model of 3 to 5 GPS devices first. Check the result before you change the rest.

To change the model:

1. Find the object IDs and the model codes. In Admin Panel, open **Trackers** and select the device: the object ID is the first number in the upper-right corner. To list the object ID, label, and model of every device, run this query:

   ```bash
   sudo mysql google -e "SELECT object_id, client_id, source_id, label, model FROM objects WHERE deleted=0 ORDER BY object_id;"
   ```

   To list every model code that your installation supports, run this query:

   ```bash
   sudo mysql google -e "SELECT * FROM models ORDER BY model;"
   ```

2. Back up the rows that you will change. Replace `<user>` with your database user and `<ids>` with the object IDs.

   ```bash
   mysqldump -u <user> -p google objects --where="object_id IN (<ids>)" > objects_backup.sql
   ```

3. In the `google` database, set the new model. Replace `<new-model>`, `<current-model>`, and `<ids>`. The `SELECT` query shows each object's model after the change. For a change from G1C+ to G1C+ 5W, `<current-model>` is `gosafeg1cpro` and `<new-model>` is `gosafeg1c_5w`.

   ```sql
   UPDATE objects SET model='<new-model>' WHERE object_id IN (<ids>) AND model='<current-model>' AND deleted=0;
   SELECT object_id, source_id, model FROM objects WHERE object_id IN (<ids>);
   ```

4. Restart `tcp-server` and `api-server`. The steps are in [Restarting instance](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/maintenance/restarting-instance), or in [Restarting dockered instance](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/maintenance/dockered-maintenance/restarting-dockered-instance) for an installation in Docker.
5. Wait until the devices reconnect. Then open the device widget in the web interface and check that it shows the new model. Admin Panel also shows the model on the device's page in **Trackers**.

## Links

* [Where and how is data stored?](where-and-how-is-data-stored.md)
* [System components](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/troubleshooting/system-components)
