---
title: API rate limits per user on standalone
description: "On a standalone installation, each user has their own API rate-limit counter, so users who call from one IP address don't share a limit."
tags:
  - legacy
---

# API rate limits per user on standalone

{% include "../.gitbook/includes/legacy-note.md" %}

## Question

On a standalone installation, do users who call the API from the same IP address share one rate limit?

## Answer

No. Each user has their own counter, so users who call the API from one IP address don't share a limit. The total number of requests from one IP address has no limit. For example, with a rate of 50, 2 users can each send 45 requests per second from one IP address. All their requests are accepted.

The counters work like this:

* All session hashes of one user share one counter. For example, with a rate of 50, 3 sessions of one user can each send 45 requests per second. About 50 requests per second are accepted in total.
* A sub-user has their own counter, separate from the counter of the main account.
* An API key has its own counter, separate from the sessions of the same user. An integration that reaches the limit on its API key doesn't block the user's ordinary sessions.
* The client IP address doesn't change these counters, also behind a reverse proxy.

When a user goes over the limit, the API returns HTTP 429 with error 15, "Too many requests." Wait before you retry, and wait longer after each refusal.

A limit by IP address exists only for user registration, `user/register`, and only as a custom rule in the rules file. For this rule, the server reads the client IP address from the `X-Real-IP` header, then from `X-Forwarded-For`. Behind a reverse proxy, the proxy must send these headers, or every request has the address of the proxy:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:8084/;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
}
```

Allow only the proxy to connect to the API port, 8084. Otherwise, a client can connect to the port directly and send any address in these headers.

## Links

* [API rate limit configuration on standalone](api-rate-limit-configuration-on-standalone.md)
* [API error codes and HTTP statuses](../apis/api-error-codes-and-http-statuses.md)
