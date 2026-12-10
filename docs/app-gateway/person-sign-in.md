---
noIndex: true
description: >-
  Sign in the person who opens your Marketplace application through App Gateway, and get a viewer token that names that person.
tags:
  - fundamentals
  - preview
---

# Person sign-in

Your application learns who opened it by signing the person in through App Gateway. The result is a viewer token: a signed token that names the person, the workspace, and your application. This page explains the sign-in steps, each request, the viewer token, and the errors.

This page is for developers who build applications for Marketplace. Before you start, your application needs these 3 things:

* An enabled installation in the workspace. See [Lifecycle calls](lifecycle-calls/README.md).
* An application token for that installation. See [Key concepts](README.md#key-concepts).
* At least one redirect address in its published version. See [Register the redirect addresses](#register-the-redirect-addresses).

## How sign-in works

A sign-in has these steps:

1. Your application sends the person's browser to `GET /signin` on App Gateway, with a `state` value of its own.
2. The person signs in to Navixy. A person who is already signed in to Navixy sees no sign-in page.
3. App Gateway sends the browser back to your redirect address with a one-time `code` and your `state`.
4. Your application's server sends the code to `POST /signin/token` within 60 seconds and receives the viewer token.
5. Your application uses the viewer token in [access checks](access-checks.md). The token expires 5 minutes after Navixy issues it. Then your application signs the person in again.

The sign-in paths start with `/signin`, not with `/v1`. They are on the same address as the other App Gateway paths: the `app_gateway_url` of the `installed` call.

The browser opens `/signin` and `/signin/callback`, so these 2 paths accept no credentials. Never put the installation secret, the application token, or a viewer token in their URLs. Only `/signin/token` accepts the application token, and only your server calls it.

## Register the redirect addresses

A redirect address is the address in your application where the browser returns after the sign-in. List the addresses in `redirect_uris` when you submit a version of your application:

* A version has up to 5 redirect addresses.
* Each one is an absolute HTTPS address on a public host, without a fragment, of up to 2048 characters.
* App Gateway compares the addresses character for character, so `redirect_uri` in a sign-in must match one of them exactly.

To change the list, submit a new version. After a workspace updates to that version, App Gateway uses the new list within 5 minutes.

## Start the sign-in

Send the person's browser to `/signin` as a link or a redirect. Don't open the address in a frame. The following address starts a sign-in:

```
https://apps.example.com/signin?application_code=fleet_report&workspace_id=7a4f2c18-e5b9-4d03-9f61-b8a30c5e7d24&redirect_uri=https%3A%2F%2Fapp.example.com%2Fsignin%2Fdone&state=af0ifjsldkj
```

Parameters:

| Parameter | Description |
| --- | --- |
| `application_code` | The code of your application. |
| `workspace_id` | The ID of the workspace that the person signs in to. Your application must be added to that workspace. |
| `redirect_uri` | One of the redirect addresses of the version that the workspace has. If the address has a query of its own, App Gateway keeps it and adds its parameters after it. |
| `state` | A value that your application creates: 1 to 512 printable ASCII characters. App Gateway returns it unchanged. Make it hard to guess, and store it for this browser, so that your application can refuse a response that another browser started. |

All 4 parameters are required. The full description of the operation is in [API reference](api-reference/README.md#get-signin).

App Gateway redirects the browser to the Navixy sign-in page and sets a cookie that connects the sign-in to this browser. The person has 10 minutes to finish the sign-in, in the same browser.

When App Gateway can't trust the request, it shows the person a page with an error and doesn't redirect the browser to your application. This happens in these cases:

* A parameter is missing, repeated, or in the wrong format.
* `redirect_uri` isn't one of your redirect addresses.
* Your application isn't added to the workspace.

{% hint style="warning" %}
TODO: how your application learns the `workspace_id` of the person who opens it isn't defined yet. The OpenAPI specification lists it among the items that are still to come. Danil Zakharov can say when it's defined.
{% endhint %}

## Receive the code

After the person signs in, App Gateway redirects the browser to your redirect address with `code` and `state`:

```
https://app.example.com/signin/done?code=SplxlOBeZQQYbYS6WxSbIA&state=af0ifjsldkj
```

Check `state` before you use the code. Accept the response only when `state` equals the value that your application stored for this browser.

When the sign-in fails, the browser returns with `error` and `state` instead, and sometimes with `error_description`:

```
https://app.example.com/signin/done?error=access_denied&state=af0ifjsldkj
```

The `error` values are the codes of [RFC 6749, section 4.1.2.1](https://www.rfc-editor.org/rfc/rfc6749#section-4.1.2.1):

| Value | When it occurs | How to resolve |
| --- | --- | --- |
| `access_denied` | The person didn't sign in. | Offer the person to sign in again. |
| `temporarily_unavailable` | The Navixy sign-in page didn't respond. | Start the sign-in again later. |
| `server_error` | The sign-in failed on the Navixy side. | Start the sign-in again later. |

In 2 cases, the browser doesn't return to your application, and App Gateway shows the person a page instead:

* The sign-in expired, was already finished, or started in another browser. The person opens your application again.
* No role of the person in the workspace includes your application. The page tells the person to ask an administrator of the workspace for such a role.

## Exchange the code for a viewer token

Send the code from your application's server to `POST /signin/token`, with the application token of the installation that the person signed in to:

```bash
curl -L \
  --request POST \
  --url 'https://apps.example.com/signin/token' \
  --header 'Authorization: Bearer <APPLICATION_TOKEN>' \
  --header 'Content-Type: application/json' \
  --data '{
    "code": "SplxlOBeZQQYbYS6WxSbIA"
  }'
```

Response:

```json
{
  "viewer_token": "<VIEWER_TOKEN>",
  "expires_in": 297
}
```

| Field | Description |
| --- | --- |
| `viewer_token` | The viewer token of the person. |
| `expires_in` | The number of seconds until the viewer token expires. |

A code works for 60 seconds and only once. Any request with the code uses it up, whether the request succeeds or not, so don't retry a request with the same code. The request body can have up to 4 KiB. The full request and responses are in [API reference](api-reference/README.md#post-signin-token).

{% hint style="warning" %}
TODO: nobody has sent the requests on this page yet. The examples come from the OpenAPI specification, because the test stand has no application with a token. Danil Zakharov can supply a sample application on the test stand.
{% endhint %}

## What the viewer token contains

The viewer token is a signed JWT. Navixy issues it to your application alone, for one installation and one person. It has these claims:

| Claim | Description |
| --- | --- |
| `aud` | `application:` and the code of your application, such as `application:fleet_report`. |
| `installation_actor_id` | The ID of the actor that represents your installation in Navixy. |
| `actor_id` | The ID of the person. `actor_type` is `user`. |
| `organization_id` | The ID of the workspace's organization. |
| `workspace_id` | The ID of the workspace. |
| `name`, `email` | The person's name and email. The token has them only when your application's version asks for them and the Marketplace administrator agreed. |
| `exp` | When the token expires: 5 minutes after Navixy issued it. |

The token has no roles. To learn what the person may do, use [access checks](access-checks.md). The token can have other claims. Ignore them.

Check the token once, when your server receives it, before you use any of its claims:

1. Verify the signature with a key from the Navixy key set for viewer tokens. Use the key set address from your application's settings, never an address from the token.
2. Use the algorithm that the key states. Refuse a token whose header has `jku`, `jwk`, `x5u`, or `x5c`. Also refuse the algorithm `none` and every algorithm that starts with `HS`.
3. Check that `aud` names your application, and that `installation_actor_id` is the ID of your installation.
4. Check the issuer, and check that the time isn't past `exp`. Allow up to 30 seconds of difference between the clocks.

{% hint style="warning" %}
TODO: add the issuer, the signing algorithm, and the address of the key set for viewer tokens. The OpenAPI specification lists them among the items that are still to come. Danil Zakharov can supply them.
{% endhint %}

After the check, send the same token, unchanged, in these 2 places until it expires:

* In `viewer_token` of an [access check](access-checks.md).
* In `actor_token` of the token exchange, so that the audit log names the person. See [What Navixy records and limits](README.md#what-navixy-records-and-limits).

No API accepts a viewer token in the `Authorization` header.

## Sign-in errors

`POST /signin/token` returns errors in the format of the other App Gateway paths: a JSON body with a code and a message. See [API reference](api-reference/README.md).

| Code | When it occurs | How to resolve |
| --- | --- | --- |
| `invalid_request` | The body isn't a JSON object with a `code` string of 1 to 512 printable ASCII characters. | Send the code as the browser brought it. |
| `invalid_grant` | The code is unknown, expired, or already used, or Navixy issued it for another installation. | Sign the person in again. |
| `token_invalid` | The request has no application token, or the token isn't valid in this region. | Get a new application token. |
| `payload_too_large` | The body is larger than 4 KiB. | Send only the `code` field. |
| `unsupported_media_type` | The body isn't JSON in UTF-8. | Send the header `Content-Type: application/json`. |
| `rate_limited` | Your installation sent too many requests. | Wait for the number of seconds in the `Retry-After` header. |
| `upstream_unavailable` | App Gateway couldn't finish the request this time. | Sign the person in again later. |

The following response is an `invalid_grant` error:

```json
{
  "error": {
    "code": "invalid_grant",
    "message": "The code is unknown, expired, used, or issued to another installation"
  }
}
```

### How to handle an invalid or expired code

Don't send the same code again, because any request uses the code up. Start a new sign-in: send the browser to `/signin` with a new `state`. A person who is still signed in to Navixy sees no sign-in page, so the new sign-in needs only one redirect.

## Best practices

* Create a new `state` for each sign-in, and compare it when the browser returns. Without the comparison, another person's code can sign a browser in.
* Keep the viewer token on your server. Don't write it to a log, and don't send it to the browser.
* Accept a viewer token only from the response of `POST /signin/token`. Refuse a viewer token that arrives in a URL, from a browser, or from another service.
* Sign the person in again when the viewer token expires. Don't keep the person's identity longer than the token allows.

## See also

* [Access checks](access-checks.md): Learn how to ask what the signed-in person may do.
* [API reference](api-reference/README.md): Read the full request and response of each App Gateway operation.
* [App Gateway](README.md): Learn what App Gateway does and how your application works with it.
