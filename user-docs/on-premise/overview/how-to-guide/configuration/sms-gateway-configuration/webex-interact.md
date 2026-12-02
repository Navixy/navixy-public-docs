---
description: How to set up the Webex Interact SMS gateway on Navixy On-Premise, so that the platform sends SMS commands and notifications through Webex Interact.
tags:
  - legacy
---

# Webex Interact

{% include "../../../../.gitbook/includes/legacy-note.md" %}

Set up the Webex Interact gateway so that your Navixy platform sends SMS through [Webex Interact](https://www.webexinteract.com/). For example, the platform sends activation commands to GPS devices and SMS notifications to users. Webex Interact is the service that replaced Textlocal. Before you start, get an access token for the Webex Interact API from your Webex Interact account.

The Webex Interact gateway only sends SMS. It doesn't receive incoming SMS or delivery reports. It sends text messages only, not binary SMS. If you need incoming SMS, choose another gateway from [SMS gateway configuration](README.md).

## Set up the gateway on Linux

On Linux, the configuration script `configure.sh` adds the gateway. The new gateway replaces the gateway that is active now.

1. On the server, go to the `navixy-package` directory and run `./configure.sh`.
2. Choose **SMS settings**, then **Configure SMS gateway**, then **Webex Interact**.
3. In **Access token (API key)**, enter your Webex Interact access token.
4. In **API URL**, keep the default URL `https://api.webexinteract.com/v1/sms`, or enter another address.

For the other menus of the script, see [Configuration wizard](../../installation/advanced-installation/ubuntu-20/configuration-wizard.md).

## Set up the gateway on Windows or Docker

Windows and Docker installations have no configuration script. Add the gateway with SQL commands instead. The commands add the same database rows that `configure.sh` adds on Linux. The `DELETE` command removes the links to the gateways that are active now, so the new gateway replaces them.

1. Connect to MySQL as the `navixy` user:
   * On Windows, open Command Prompt as administrator on the database server and run `mysql -u navixy -p`.
   * On Docker, see [Dockered database access](../../maintenance/dockered-maintenance/dockered-database-access.md).
2. Run the following commands. Replace `<token>` with your Webex Interact access token.

   {% code overflow="wrap" %}
   ```sql
   INSERT INTO google.sms_gates (owner_id, label, type, provider, params, enabled, class_filter)
   VALUES (1, 'Webex Interact', 'transmitter', 'webexinteract', '{"access_token":"<token>"}', 1, '*');
   DELETE FROM google.sms_gates_to_dealers;
   INSERT INTO google.sms_gates_to_dealers (dealer_id, gate_id) VALUES (0, LAST_INSERT_ID());
   ```
   {% endcode %}

   Run all these commands in one MySQL session. `LAST_INSERT_ID()` returns the ID of the gateway that the first command added in the same session.
3. Wait one minute. SMS-server reads the gateway settings again every minute, so you don't need to restart it.

## Optional parameters

The `params` field of the gateway stores its settings in JSON. The only required parameter is `access_token`. You can also add these optional parameters:

| Parameter | Description |
| --- | --- |
| `url` | The address of the Webex Interact API. The default is `https://api.webexinteract.com/v1/sms`. |
| `socket_timeout` | How long the gateway waits to connect to the Webex Interact API and for its response, in milliseconds. The default is `20000`, and the minimum is `1000`. |
| `trust_all_hosts` | When `true`, the gateway accepts the TLS certificate of the API server without checking who issued it. When `false`, the gateway checks the certificate. When the parameter isn't set, the gateway uses the `httpClient.ssl.trustAllHosts` setting of SMS-server, which is `true` by default. |
| `override_originator` | The sender that the gateway uses instead of the sender that the platform sets. |

For example:

```json
{
  "access_token": "<token>",
  "socket_timeout": 30000
}
```

## Replace a Textlocal gateway

Textlocal no longer sends messages, because its service moved to Webex Interact. Since Standalone build 2026.10, the platform drops every SMS that it sends through a Textlocal gateway, and it shows no error. Users and GPS devices don't receive these messages.

1. Search the [SMS-server log](../../troubleshooting/system-components.md#navixy-sms-server) for the text `DUMMY transmit`. This line is the only record of a dropped message. The log is in the `log` folder of SMS-server:
   * On Linux, `/home/java/sms-server/log`. To search it, run the following command:

     ```bash
     grep -r "DUMMY transmit" /home/java/sms-server/log
     ```
   * On Windows, `C:\java\sms-server\log`.
   * On Docker, `sms-server/log` in the working directory of the platform. The container output doesn't show this line.
2. If the log has this line, set up the Webex Interact gateway [on Linux](#set-up-the-gateway-on-linux) or [on Windows or Docker](#set-up-the-gateway-on-windows-or-docker). The Webex Interact gateway replaces the Textlocal gateway.
