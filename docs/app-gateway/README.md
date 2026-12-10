---
noIndex: true
description: >-
  App Gateway connects Marketplace applications to Navixy: it delivers lifecycle calls, signs people in, and checks what a person may do.
tags:
  - overview
  - preview
---

# App Gateway

App Gateway is the Navixy service that your Marketplace application uses for everything except workspace data. It delivers lifecycle calls to your application, signs in the people who open it, and tells it what a person may do. Your application reads and changes workspace data through the [Navixy GraphQL API](https://app.gitbook.com/s/eaPUYn5ATRhY1fALtOkq/graphql-basics) directly, with the same application token.

This page is for developers who build applications for Marketplace. It explains what App Gateway does and how your application works with it. It assumes that you know REST and HTTP.

## What App Gateway does

| Function | What it does for your application |
| --- | --- |
| Lifecycle calls | Tells your application when it's added to a workspace, enabled, disabled, or removed. See [Lifecycle calls](lifecycle-calls/README.md). |
| Person sign-in | Signs in the person who opens your application, and returns a viewer token that names that person. See [Person sign-in](person-sign-in.md). |
| Access checks | Tells your application whether a person may do something, and which items a person may act on. See [Access checks](access-checks.md). |
| Installation state | Returns your installation's state: enabled, not enabled, or removed. See [Check your installation's state](#check-your-installations-state). |
| Authentication | Accepts your installation's application token in the `Authorization` header, and no other token there. |

Your application's role limits what its GraphQL requests can read and change. The person who uses your application doesn't add rights to it. Use the access checks to decide what your screens show to that person.

{% hint style="warning" %}
TODO: Navixy production doesn't check an application's role on every call yet. Remove this note when that check is on. Evgenii Romanov can say when it's on.
{% endhint %}

## Addresses

Your application learns its addresses from the `installed` call:

| Field | Address |
| --- | --- |
| `app_gateway_url` | App Gateway. Its REST paths start with `/v1`, except the paths for signing in a person, which start with `/signin`. |
| `graphql_endpoint` | The Navixy GraphQL API. |
| `token_endpoint` | The token exchange, where your application gets an application token. |

Each region has its own addresses. An application token works only in the region where Navixy issued it.

## Key concepts

| Term | Description |
| --- | --- |
| Application | A service that you host on your own servers and connect to Navixy. It works in a workspace after a Marketplace administrator adds it and it's enabled. |
| Installation | One application in one workspace. Each installation has its own access. |
| Lifecycle call | An HTTPS request that Navixy sends to your application when its installation changes: `installed`, `enabled`, `suspended`, or `removed`. |
| Lifecycle address | Your application's address that receives lifecycle calls. You set it when you publish a version. |
| Installation secret | A private value that Navixy sends to your application once, in the `installed` call. The application exchanges it for an application token. |
| Application token | Your installation's access token. It lives 10 minutes and has no refresh. Navixy issues it only while the application is enabled. |
| Viewer token | A token that names the person who opened your application, the workspace, and the application. It has no roles and lives 5 minutes. It contains the person's name and email only when your application asks for them and the Marketplace administrator agrees. |

## How an application works with App Gateway

An application goes through these steps:

1. A Marketplace administrator adds the application to a workspace. App Gateway delivers an `installed` call with the installation secret and the addresses.
2. The application is enabled in Console hub. App Gateway delivers an `enabled` call. Navixy issues a token to an application only while it's enabled.
3. Your application exchanges the installation secret for an application token. The token lives 10 minutes, so your application exchanges the secret again to get a new token.
4. Your application reads and changes workspace data through the Navixy GraphQL API with the token.
5. A person opens your application. The application sends the browser to App Gateway to sign the person in, and gets a viewer token. See [Person sign-in](person-sign-in.md).
6. Your application asks App Gateway what that person may do, and shows the person only what they may use. See [Access checks](access-checks.md).
7. When the application is disabled in Console hub, App Gateway delivers a `suspended` call.
8. When a Marketplace administrator removes the application, App Gateway delivers a `removed` call.

An enabled application can work at any time, even when nobody has it open. For example, it can send scheduled notifications.

## Check your installation's state

To learn whether your installation is enabled, send `GET /v1/console/installation` to App Gateway with your application token. App Gateway returns the installation that the token belongs to.

The response has the installation's IDs and these 2 fields:

| Field | Description |
| --- | --- |
| `state` | `enabled`, `not_enabled`, or `removed`. |
| `reason` | Why the installation isn't enabled. `not_covered`: the application isn't available to the workspace's organization, for example while Navixy blocks it, or just after a Marketplace administrator added it. `disabled`: the application was disabled, or wasn't enabled yet. `workspace_inactive`: the workspace isn't active. It comes only with `not_enabled`, and it can be absent. |

The full request, the response, and the errors are in [API reference](api-reference/README.md#get-v1-console-installation).

## When an application gets no token

Navixy issues no new application token in these cases:

* The application is disabled in Console hub.
* Navixy blocks the application. `GET /v1/console/installation` then returns `not_enabled` with the reason `not_covered`.
* Navixy blocks the workspace because its balance stayed negative.

A token that Navixy issued earlier works for up to 10 minutes.

## What Navixy records and limits

The audit log records your application's GraphQL calls. Each event names your application. When your application gets its token together with a person's viewer token, the events also name that person.

App Gateway accepts up to 20 requests a second for each installation. The other limits are in [API reference](api-reference/README.md#limits). The Navixy GraphQL API applies its own limits to your GraphQL requests.

## When App Gateway isn't available

While App Gateway isn't available, nobody can sign in to your application. Your application's token exchange and its GraphQL requests keep working. If an access check returns the status 503, treat the result as no.

{% hint style="warning" %}
TODO: the limits come from the OpenAPI specification and the App Gateway code, and the behavior during an outage comes from proposed decision records. Check them again when App Gateway is on production. Danil Zakharov can supply the current values.
{% endhint %}

## Next steps

* [Lifecycle calls](lifecycle-calls/README.md): Learn which calls Navixy sends to your application and how your application responds to them.
* [Person sign-in](person-sign-in.md): Learn how your application signs a person in and gets a viewer token.
* [Access checks](access-checks.md): Learn how to ask what the signed-in person may do.
* [API reference](api-reference/README.md): Read the error format, the limits, and each operation.

{% hint style="warning" %}
TODO: add a page for the token exchange, and the addresses of the test stand for the examples. Link the Marketplace documentation on publishing applications when its space exists (TD-555). The token that names a person may not work in every region yet.
{% endhint %}

{% hint style="warning" %}
TODO: document the usage report, `POST /v1/billing/usage`, when applications can be paid. At the moment, every application is free, as the product owner's decision D4 says. App Gateway already serves the path: on 2026-12-08, the test stand returned 401 without a token.
{% endhint %}
