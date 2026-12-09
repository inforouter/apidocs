# RenewTicket API

**Available in:** infoRouter 8.7 and 9.x

Validates the user's credentials and either renews an existing authentication ticket or issues a new one. This is useful for long-running client applications that need to keep a session alive without requiring a full login cycle.

The caller always supplies their credentials (`UID` / `PWD`). If a valid `OldTicket` is provided, it is renewed and its expiration window is reset. If the old ticket has already expired, the credentials are used to authenticate normally and a fresh ticket is returned.

No prior authentication ticket is required -" this method acts as a combined validate-and-refresh login.

## Endpoint

```
/srv.asmx/RenewTicket
```

## Methods

- **GET** `/srv.asmx/RenewTicket?UID=...&PWD=...&Lang=...&OldTicket=...`
- **POST** `/srv.asmx/RenewTicket` (form data)
- **SOAP** Action: `http://tempuri.org/RenewTicket`

!!! warning "Use POST or SOAP, not GET"
    A GET request carries the password (`PWD`) in the address. infoRouter does not log addresses, but IIS does by
    default (the query string is in `u_ex*.log`), and so do reverse proxies and load balancers; a browser
    keeps it in its history. POST and SOAP send it in the body, where none of these record it. The GET form is
    kept only so that integrations written for infoRouter 8.7 keep working; do not use it in new code.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `UID` | string | With `PWD` | The user's login name. Always validated against the database regardless of ticket status. With `ReauthToken` it may be left out; given, it must be the session's user. |
| `PWD` | string | Unless `ReauthToken` | The user's password. Always validated regardless of ticket status. |
| `Lang` | string | No | Language code for the session (e.g. `en`, `de`, `fr`, `tr`). If omitted or empty, the user's preferred language from their profile is used. |
| `OldTicket` | string | No | The existing ticket GUID to renew. If omitted or empty, the server checks the `ticket` HTTP cookie. If no cookie is present either, a completely fresh session is created. Must be a valid GUID string if supplied -" an invalid format returns an error immediately. |
| `ReauthToken` | string | No | **POST and SOAP only, 9.0.321 and later.** In place of `PWD`, for a user who signs in with Microsoft or Google: a fresh ID token from them. See below. |

## Response

### Success Response

```xml
<response success="true"
      ticket="3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c"
      userid="42"
      username="jsmith"
      firstName="John"
      lastName="Smith"
      fullname="John Smith"
      email="jsmith@example.com"
      expireOn="2026-03-20T14:35:00Z"
      isAuthenticated="True"
      previousLogonDate="2026-09-28T07:42:10.000Z"
      signInMethod="Password" />
```

### Response Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `success` | boolean | `true` on success |
| `ticket` | GUID string | The renewed or newly issued authentication ticket |
| `userid` | integer | Internal numeric user ID |
| `username` | string | The user's login name |
| `firstName` | string | User's first name |
| `lastName` | string | User's last name |
| `fullname` | string | User's full display name |
| `email` | string | User's email address |
| `expireOn` | datetime (UTC) | New ticket expiration timestamp (30-day sliding window from this call) |
| `isAuthenticated` | boolean string | Whether the session is authenticated (`True`/`False`) |
| `previousLogonDate` | datetime (UTC) | As in [AuthenticateUser](AuthenticateUser.md) |
| `signInMethod` | string | How the credentials were presented: `Password` (infoRouter's or an external authority's), `Windows`, `OpenIdConnect`, `Microsoft` or `Google`. A password re-prompt asks for the password, or sends the user to Microsoft or Google and renews with [RenewTicket](RenewTicket.md)'s `ReauthToken`. [GetCurrentUser](GetCurrentUser.md) answers it too. Since 9.0.321 |

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

## Presenting the password again

RenewTicket is also how a client presents the user's password again for an action under the password re-prompt policy: called with the user name, the password and the current ticket, it keeps the same ticket and records that the password was just presented. See [Actions that ask for the password again](rules/password-re-prompt.md).

A renewed session stays the kind it was: a WebDAV session or an
Office editing session keeps its type and its own expiry date. Since 9.0.321; before, a renewal made it an
ordinary session, which ends after the generic timeout of minutes.

When `OldTicket` names a session of the user in `UID` and the credentials are refused, that session is ended: the ticket is no longer valid and the user signs in anew. A refusal by the license does not end it.

## Presenting a Microsoft or Google sign-in again

A user who signs in with Microsoft or Google has no password to present: the session's `signInMethod` says so. For a re-prompt the app gets a fresh ID token from the provider, as at sign-in (MSAL, Google Identity Services), and sends it as `ReauthToken` with the session's ticket (`OldTicket`, or the cookie), by POST or SOAP. `PWD` is left out.

- The token is checked as [AuthenticateWithMicrosoft](AuthenticateWithMicrosoft.md) and [AuthenticateWithGoogle](AuthenticateWithGoogle.md) check it; the issuer says which provider it is from. It must lead to the session's own user: the account the user is linked to, or, not linked yet, an account with the user's address that would offer this user. Another user's account is refused with `4016`.
- The session is renewed under its ticket, with `signInMethod` the provider. It starts when the user signed in at the provider (the token's `auth_time`), else when the token was issued, so that a token the app refreshed without the user does not pass for a password just presented. Ask the provider for a fresh sign-in (`prompt=login`, `max_age=0`) to satisfy a re-prompt.
- A refused token does not end the session, unlike a refused password: a signed token cannot be guessed.

| `errorCode` | When |
|---:|---|
| `4000` | neither `PWD` nor `ReauthToken` was sent; the session is kept |
| `4010` | no session has the ticket, or `UID` is not its user |
| `4011`-`4014` | the token was refused, as at sign-in |
| `4016` | the account is not the session user's |

## Required Permissions

- No prior authentication ticket is required.
- The user account must exist and be active.

## Example

### Request (GET) -" renewing an existing ticket

```
GET /srv.asmx/RenewTicket?UID=jsmith&PWD=Secret123!&Lang=en&OldTicket=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c HTTP/1.1
Host: server.example.com
```

### Request (GET) -" fresh login (no old ticket)

```
GET /srv.asmx/RenewTicket?UID=jsmith&PWD=Secret123!&Lang=en HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/RenewTicket HTTP/1.1
Content-Type: application/x-www-form-urlencoded

UID=jsmith&PWD=Secret123!&Lang=en&OldTicket=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/RenewTicket"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <RenewTicket xmlns="http://tempuri.org/">
      <UID>jsmith</UID>
      <PWD>Secret123!</PWD>
      <Lang>en</Lang>
      <OldTicket>3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c</OldTicket>
    </RenewTicket>
  </soap:Body>
</soap:Envelope>
```

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report. `call` below is used by the sample on every page.

```javascript
async function call(action, params) {
  const response = await fetch(`/srv.asmx/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

Signs in and hands back the old ticket's session if there is one, so a client can refresh without
dropping what it had. With `OldTicket` empty it is an ordinary sign-in.

```javascript
const root = await call('RenewTicket', {
  UID: 'sysadmin', PWD: 'pass', Lang: 'en', OldTicket: currentTicket
});
const ticket = root.getAttribute('ticket');
```

An `OldTicket` that is not a guid is refused with "invalid ticket format".

## Notes

- **Credentials are always validated:** Unlike some renew patterns that skip credential checks when the old ticket is still valid, `RenewTicket` always authenticates `UID` and `PWD` against the database. If the credentials are wrong, the call fails even if `OldTicket` is currently valid.
- **`OldTicket` fallback to cookie:** If `OldTicket` is not supplied as a parameter, the server checks the `ticket` HTTP cookie. Browser-based clients that store the ticket in a cookie can omit `OldTicket` entirely.
- **Fresh login when no old ticket:** If neither `OldTicket` nor the cookie is present, the call behaves identically to `AuthenticateUser1` -" a brand-new session is created.
- **Which ticket comes back:** the old ticket is kept only when it names a session of the user who signs in. A ticket that names no session (expired, signed out, never issued) or the session of somebody else is not taken over: the call succeeds and returns a new ticket. Always continue with the `ticket` of the answer.
- **`OldTicket` format:** If `OldTicket` is supplied it must be a valid GUID string. Any other format is rejected immediately with `invalid ticket format` before any credential validation occurs.
- **Expiration reset:** On success the ticket's 30-day sliding expiration is reset from the current time, regardless of whether the old ticket was still valid or has expired.
- **`Lang` overrides session language:** Supplying `Lang` changes the session language for this ticket; the user's stored profile preference is not permanently changed.
- **Use `isValidTicket` for passive checks:** If you only need to verify whether a ticket is still alive without re-authenticating, use `isValidTicket` instead -" it does not require credentials.

## Related APIs

- [AuthenticateUser](AuthenticateUser.md) - Standard login returning a new ticket and full profile info
- [AuthenticateUser1](AuthenticateUser1.md) - Login with explicit session language
- [isValidTicket](isValidTicket.md) - Check ticket validity without supplying credentials
- [LogOut](LogOut.md) - Explicitly invalidate a ticket

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4000` | `OldTicket` is not a guid - the message is `invalid ticket format` |
| `4010` | `[900]` the credentials are wrong. When `OldTicket` names a session of the user in `UID`, that session is ended |


| Error | Description |
|-------|-------------|
| `invalid ticket format` | `OldTicket` was supplied but is not a valid GUID string |
| `[900] Authentication failed` | The `UID` or `PWD` is incorrect (one answer for both, as in [AuthenticateUser](AuthenticateUser.md)); or the password is right and the account is disabled |
| `[902] Ticket generation are not allowed for this user.` | The account is not permitted to generate API tickets |
