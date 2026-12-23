---
title: API rate limit configuration on standalone
description: "Turn API rate limits on, change them, or turn them off on a standalone installation, then restart api-server to apply the change."
tags:
  - legacy
---

# API rate limit configuration on standalone

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

How do I turn on, change, or turn off API rate limits on a standalone installation?

## Answer

API rate limits are off by default on a standalone installation. Turn them on in the api-server configuration file, separately for the User API and the Navixy Admin Panel API, then restart `api-server`. Turning them on costs nothing and needs no specific license.

The configuration file is:

* `/home/java/api-server/conf/config.properties` on Linux
* `C:\java\api-server\conf\config.properties` on Windows

Each limit has a rate and a burst size. The rate is the average number of requests per second that one user can send. The burst size is the number of requests that can arrive at once before the rate applies. The built-in defaults are a rate of 20 and a burst size of 25.

### Turn on the User API limit

Add these properties to `config.properties`. In this example, the rate and the burst size are 50 instead of the defaults:

```properties
rateLimits.enabled.api=true
rateLimits.enableDefaultLimit.api=true
rateLimits.defaultLimitRate=50
rateLimits.defaultLimitBurst=50
rateLimits.defaultLimitMode=global
```

`rateLimits.defaultLimitMode` sets what one counter includes:

* `global`: all API calls of one user.
* `resource`: one API call of one user. Each call has its own counter.

All sessions of one user share one counter. Sub-users and API keys have their own counters. The entry on API rate limits per user on standalone, in the links below, explains them.

### Limit the Admin Panel API

The Admin Panel API reads its limits from a rules file. Add these properties to `config.properties`:

```properties
rateLimits.enabled.panel=true
rateLimits.rulesFile.panel=conf/rate-limits.panel.json
```

On Linux, the path is relative to the api-server folder. On Windows, use the full path to the file.

Create `conf/rate-limits.panel.json` with this rule. The rule limits every Admin Panel call to 10 requests per second for each TSP account:

```json
[
  {
    "limit": {
      "rate": 10,
      "burst_size": 10
    },
    "required_attributes": [
      { "type": "userId", "value": "*" }
    ]
  }
]
```

In an Admin Panel rule, `userId` is the ID of the TSP account.

### Limit one account or one call

A rule applies to a request when the request matches all the attributes in `required_attributes`:

* `"value": "*"` matches every value. With `{ "type": "userId", "value": "*" }`, each account has its own counter.
* To give one account a different limit, add a second rule with that account's ID as the `userId` value. It replaces the rule with `*` for that account only if both rules have the same attribute types. Otherwise, both rules apply, and the lower limit wins.
* To limit only one call, add an attribute with the type `resourceName`, for example `{ "type": "resourceName", "value": "user/session/create" }`. Write the call without the `/panel/` prefix. In the Admin Panel API, `user/session/create` creates a session for one of your users.

The User API has its own rules file. Set its path in `config.properties`:

```properties
rateLimits.rulesFile.api=conf/rate-limits.api.json
```

The default User API limit in the `global` mode has 2 attribute types, `userId` and `sessionType`. To replace it for one user, include both types in the rule. This rule gives the user with the ID 12345 a limit of 100 requests per second:

```json
[
  {
    "limit": {
      "rate": 100,
      "burst_size": 100
    },
    "required_attributes": [
      { "type": "userId", "value": "12345" },
      { "type": "sessionType", "value": "*" }
    ]
  }
]
```

### Choose the limits

No single rate fits every reporting application. Give each customer its own user ID, and start with a moderate limit. Raise the limit only after you measure the response time and the number of HTTP 429 responses on your own server. Keep the burst size close to the rate.

When a user goes over the limit, the API returns HTTP 429 with error 15, "Too many requests."

### Turn the limits off

Set `rateLimits.enabled.api` and `rateLimits.enabled.panel` to `false`, then restart `api-server`.

### Apply the change

api-server reads `config.properties` and the rules file only when it starts, so restart it after every change. On Linux:

```bash
sudo systemctl restart api-server
```

{% hint style="warning" %}
The API is unavailable for a short time while `api-server` restarts. Restart it during a maintenance window.
{% endhint %}

### Check the limit

This command sends 100 requests to the User API, 45 at a time, and counts the HTTP status codes of the responses:

```bash
seq 1 100 | xargs -P 45 -I{} curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST "http://YOUR_SERVER:8084/v2/user/settings/read" \
  -H "Content-Type: application/json" \
  -d '{"hash":"YOUR_SESSION_HASH"}' | sort | uniq -c
```

1. Replace `YOUR_SERVER` with the address of your server, and `YOUR_SESSION_HASH` with the session hash of a user.
2. Run the command on a computer that can connect to port 8084 of the server.
3. Check the output. Lines with `429` show that the limit works.

## Links

* [API rate limits per user on standalone](api-rate-limits-per-user-on-standalone.md)
* [System limits](https://app.gitbook.com/s/kUnMmePH99SsdChtqqu7/on-premise/how-to-guide/configuration/system-limits)
