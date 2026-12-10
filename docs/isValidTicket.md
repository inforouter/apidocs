# isValidTicket API

**Available in:** infoRouter 8.7 and 9.x

Checks whether an existing authentication ticket is still valid and returns the session profile associated with it. Unlike `RenewTicket`, this method does not require credentials and does not extend the ticket's expiration -" it is a passive, read-only check.

Use this method when a client application needs to confirm that a previously obtained ticket is still alive before making further API calls.

## Endpoint

```
/srv.asmx/isValidTicket
```

## Methods

- **GET** `/srv.asmx/isValidTicket?AuthenticationTicket=...`
- **POST** `/srv.asmx/isValidTicket` (form data)
- **SOAP** Action: `http://tempuri.org/isValidTicket`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `AuthenticationTicket` | string | No | The authentication ticket to validate. If not supplied, the server checks the `ticket` HTTP cookie. If neither is present or valid, the call fails with `[901]`. |

## Response

### Success Response

```xml
<root success="true"
      ticket="3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c"
      userid="42"
      username="jsmith"
      firstName="John"
      lastName="Smith"
      fullname="John Smith"
      email="jsmith@example.com"
      expireOn="2026-03-20T14:35:00Z"
      isAuthenticated="True" />
```

### Response Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `success` | boolean | `true` on success |
| `ticket` | GUID | The ticket that was validated: the one passed in, or the one read from the `ticket` cookie when none was passed |
| `userid` | integer | Internal numeric user ID |
| `username` | string | The user's login name |
| `firstName` | string | User's first name |
| `lastName` | string | User's last name |
| `fullname` | string | User's full display name |
| `email` | string | User's email address |
| `expireOn` | datetime (UTC) | Current ticket expiration timestamp |
| `isAuthenticated` | boolean string | Whether the session is authenticated (`True`/`False`) |

### Error Response

```xml
<root success="false" error="[901] Session expired or Invalid ticket" />
```

## Required Permissions

- No special role is required.
- The ticket must exist in the server's in-memory session cache and not have expired.

## Example

### Request (GET)

```
GET /srv.asmx/isValidTicket?AuthenticationTicket=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/isValidTicket HTTP/1.1
Content-Type: application/x-www-form-urlencoded

AuthenticationTicket=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/isValidTicket"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <isValidTicket xmlns="http://tempuri.org/">
      <AuthenticationTicket>3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c</AuthenticationTicket>
    </isValidTicket>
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

Answers whether a ticket is still live, and who it belongs to. Note the lower-case first letter of
the action name.

```javascript
try {
  const root = await call('isValidTicket', { authenticationTicket: ticket });
  console.log('still signed in as', root.getAttribute('username'));
} catch {
  // 4010 - expired, cancelled, or never issued
}
```

## Notes

- A valid ticket does not mean every action is allowed: an action under the password re-prompt policy answers `4031` until the password is presented again with [RenewTicket](RenewTicket.md). See [Actions that ask for the password again](rules/password-re-prompt.md).
- **Passive check only:** This method does not renew or extend the ticket's 30-day sliding expiration. The expiration timestamp returned in `expireOn` reflects the current value, unchanged by this call.
- **Cookie fallback:** If `AuthenticationTicket` is not supplied as a parameter, the server checks for a `ticket` HTTP cookie. Browser-based clients that store the ticket in a cookie can omit the parameter entirely. This holds for every operation that takes a ticket, and only for requests made by a page of the infoRouter server itself or by the user (address bar, bookmark). The request must show where it comes from: the browser's `Sec-Fetch-Site` header (`same-origin` or `none`), or, where browsers do not send it (plain HTTP), an `Origin` or `Referer` naming this server. A request that a page of another site starts, or one that shows none of these, does not get the cookie's session: the call is served as a guest, or refused where guests are not licensed. A page on another host, a script or any client that sends no such header passes the ticket as the parameter. A page of the infoRouter server keeps its default referrer policy, or one that still sends the origin (do not set `no-referrer`), so that its calls over plain HTTP carry the `Referer`.
- **Picking up the session after an OIDC sign-in:** the `/oidc/complete/{provider}` redirect stores the new ticket only in the `ticket` cookie, which is HttpOnly by default, so a script cannot read it. Call `isValidTicket` with no parameter: the `ticket` attribute of the answer is the cookie's ticket, ready for the calls that take `authenticationTicket`. The account is the one that holds the e-mail address the provider reports. A sign-in that cannot be matched or is not allowed gets no session at all, not a guest one: no e-mail address or one the provider marks as not verified (`email_verified` is `false`), an address no account or more than one account holds, a disabled account, the system administrator account (it signs in with its password), and a licence for infoRouter sign-in only. The reason is left for the sign-in page in the `oidc_signin_error` cookie; see [GetSignInOptions](uiInternals/GetSignInOptions.md).
- **No credentials required:** Unlike `RenewTicket`, no `UID` or `PWD` need to be supplied -" the ticket itself is the only input.
- **Use `RenewTicket` to extend sessions:** If you want to both validate and reset the expiration window, use `RenewTicket` instead.
- **Already-expired tickets return `[901]`:** Once a ticket has expired and been evicted from the session cache, it cannot be recovered. A new login via `AuthenticateUser` is required.

## Related APIs

- [AuthenticateUser](AuthenticateUser.md) - Obtain a new authentication ticket
- [RenewTicket](RenewTicket.md) - Validate credentials and renew a ticket, resetting the expiration
- [LogOut](LogOut.md) - Explicitly invalidate a ticket

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | `[901]` the ticket is expired, cancelled, or never issued |
| `6010` | no ticket, or a guest ticket, on a licence without Anonymous Access, or once the support subscription has ended (9.0.322, not for a legacy customer) - including a guest ticket issued before |


| Error | Description |
|-------|-------------|
| `[901] Session expired or Invalid ticket` | The ticket is missing, already expired, or not found in the session cache |
