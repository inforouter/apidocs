# AuthenticateUser1 API

**Available in:** infoRouter 8.7 and 9.x

Authenticates a user against infoRouter using their user name and password, and creates a session using the specified language ID. Returns an authentication ticket and basic profile information. Use this variant instead of `AuthenticateUser` when your application needs to force a specific UI language for the session.

## Endpoint

```
/srv.asmx/AuthenticateUser1
```

## Methods

- **GET** `/srv.asmx/AuthenticateUser1?UID=...&PWD=...&Lang=...`
- **POST** `/srv.asmx/AuthenticateUser1` (form data)
- **SOAP** Action: `http://tempuri.org/AuthenticateUser1`

!!! warning "Use POST or SOAP, not GET"
    A GET request carries the password (`PWD`) in the address. infoRouter does not log addresses, but IIS does by
    default (the query string is in `u_ex*.log`), and so do reverse proxies and load balancers; a browser
    keeps it in its history. POST and SOAP send it in the body, where none of these record it. The GET form is
    kept only so that integrations written for infoRouter 8.7 keep working; do not use it in new code.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `UID` | string | Yes | The user's login name (case-insensitive) |
| `PWD` | string | Yes | The user's password |
| `Lang` | string | No | Language code for the session (e.g. `en`, `de`, `fr`, `tr`, `nl`). If omitted or empty, the user's preferred language from their profile is used. The value is matched case-insensitively against the languages configured on the server. |

> **Note:** This method does not require an `authenticationTicket` -" it is a login method that produces one.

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
| `success` | boolean | `true` on successful authentication |
| `ticket` | GUID string | Authentication ticket to use in all subsequent API calls |
| `userid` | integer | Internal numeric user ID |
| `username` | string | The user's login name |
| `firstName` | string | User's first name |
| `lastName` | string | User's last name |
| `fullname` | string | User's full display name (`firstName lastName`) |
| `email` | string | User's email address |
| `expireOn` | datetime (UTC) | Ticket expiration timestamp (30-day sliding window) |
| `isAuthenticated` | boolean string | Whether the session is authenticated (`True`/`False`) |
| `previousLogonDate` | datetime (UTC) | When the user last signed in before this sign-in, for a "last signed in on …" notice. Empty on the user's first sign-in. It is read before this sign-in replaces it, so no other API can return it afterwards: GetUser's `LastLogonDate` already shows this sign-in. |
| `signInMethod` | string | How the credentials were presented: `Password` (infoRouter's or an external authority's), `Windows`, `OpenIdConnect`, `Microsoft` or `Google`. A password re-prompt asks for the password, or sends the user to Microsoft or Google and renews with [RenewTicket1](RenewTicket1.md)'s `ReauthToken`. [GetCurrentUser](GetCurrentUser.md) answers it too. Since 9.0.321 |

### Error Response

```xml
<response success="false" error="[900] Authentication failed" />
```

## Required Permissions

- No prior authentication is required.
- The user account must exist and be **active** (not disabled or deleted).

## Example

### Request (GET)

```
GET /srv.asmx/AuthenticateUser1?UID=jsmith&PWD=Secret123!&Lang=de HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/AuthenticateUser1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

UID=jsmith&PWD=Secret123!&Lang=de
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/AuthenticateUser1"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <AuthenticateUser1 xmlns="http://tempuri.org/">
      <UID>jsmith</UID>
      <PWD>Secret123!</PWD>
      <Lang>de</Lang>
    </AuthenticateUser1>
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

Same as `AuthenticateUser`, plus the language the answer should be written in - which matters most
when the call fails, because nobody is signed in yet to have a language of their own.

```javascript
const root = await call('AuthenticateUser1', { UID: 'sysadmin', PWD: 'pass', Lang: 'tr' });
const ticket = root.getAttribute('ticket');
```

Leave `Lang` empty and the browser's `Accept-Language` decides.

## Notes

- The `Lang` parameter overrides the user's own preferred language setting for this session only. The user's stored profile preference is not permanently changed.
- If an unrecognised or unsupported language code is supplied, the server falls back to the system default language.
- The returned `ticket` must be stored by the client and passed as `authenticationTicket` in every subsequent API call.
- Tickets use a **30-day sliding expiration** -" each successful API call resets the timer.
- **A sign-in that fails has one answer.** A user name nobody has, a wrong password, and a wrong password for a disabled account are answered alike, `4010` with the same text, and take the same time: the answer does not say which names are users. What is wrong with an account - it is disabled, the license has no free seat - is said only to a caller who gave the account's password; the code is still `4010` and the text names the reason.
- To simply authenticate without specifying a language, use `AuthenticateUser`.

## Related APIs

- [AuthenticateUser](AuthenticateUser.md) - Authenticate without specifying a session language
- [AuthenticateUserViaWindows](AuthenticateUserViaWindows.md) - Authenticate using Windows (NTLM/Kerberos) credentials
- [RenewTicket](RenewTicket.md) - Renew a ticket that is about to expire
- [isValidTicket](isValidTicket.md) - Check whether a ticket is still valid
- [LogOut](LogOut.md) - Invalidate the authentication ticket

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | `[900]` the sign-in was refused: a wrong user name or password (one text for both), or, with the right password, an account that cannot be signed in to (the text says why) |
| `6010` | `[900]` the anonymous account, on a licence without Anonymous Access, or (9.0.322, not for a legacy customer) once the support subscription has ended - the message then says so and names the end date; a client can stop offering guest access |


| Error | Description |
|-------|-------------|
| `[900] Authentication failed` | The user name or password is incorrect; or the password is right and the account is disabled or has no free license seat |
| `[902] Ticket generation not allowed` | The account is not permitted to generate API tickets |
