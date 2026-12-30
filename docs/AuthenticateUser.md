# AuthenticateUser API

**Available in:** infoRouter 8.7 and 9.x

Authenticates a user against infoRouter using their user name and password, and returns an authentication ticket along with basic profile information. The ticket must be passed to all subsequent API calls as `authenticationTicket`.

## Endpoint

```
/srv.asmx/AuthenticateUser
```

## Methods

- **GET** `/srv.asmx/AuthenticateUser?UID=...&PWD=...`
- **POST** `/srv.asmx/AuthenticateUser` (form data)
- **SOAP** Action: `http://tempuri.org/AuthenticateUser`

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

> **Note:** This method does not require an `authenticationTicket` -" it is the login method that produces one.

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
- If the application is configured for Windows Authentication, native credential login may be restricted -" use `AuthenticateUserViaWindows` instead.

## Example

### Request (GET)

```
GET /srv.asmx/AuthenticateUser?UID=jsmith&PWD=Secret123! HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/AuthenticateUser HTTP/1.1
Content-Type: application/x-www-form-urlencoded

UID=jsmith&PWD=Secret123!
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/AuthenticateUser"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <AuthenticateUser xmlns="http://tempuri.org/">
      <UID>jsmith</UID>
      <PWD>Secret123!</PWD>
    </AuthenticateUser>
  </soap:Body>
</soap:Envelope>
```

## JavaScript

Every other call needs the ticket this one returns, so start here. The answer is XML whatever the
outcome, and `success` is the only thing worth branching on - a failure is still an HTTP 200.

```javascript
async function authenticate(uid, pwd) {
  const params = new URLSearchParams({ UID: uid, PWD: pwd });

  const response = await fetch(`/srv.asmx/AuthenticateUser?${params}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    // errorCode is a number from enum_IR.IrErrorNumbers; error is the text, in the caller's language
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }

  return root.getAttribute('ticket');
}

const ticket = await authenticate('sysadmin', 'pass');
```

Hold on to the ticket and pass it as `authenticationTicket` to everything else.

## Notes

- A sign-in counts as presenting the password for the password re-prompt policy: the actions under it are allowed for the number of seconds the policy gives each, and after that [RenewTicket](RenewTicket.md) presents the password again. See [Actions that ask for the password again](rules/password-re-prompt.md).
- The `ticket` value in the response is a GUID and must be stored by the client and passed as `authenticationTicket` in every subsequent API call.
- Tickets use a **30-day sliding expiration** -" each successful API call resets the timer.
- The system administrator account (`SysadminAccountName` in config) cannot generate tickets via this method.
- **A sign-in that fails has one answer.** A user name nobody has, a wrong password, and a wrong password for a disabled account are answered alike, `4010` with the same text, and take the same time: the answer does not say which names are users. What is wrong with an account - it is disabled, the license has no free seat - is said only to a caller who gave the account's password; the code is still `4010` and the text names the reason.
- **Wrong passwords slow the sign-in; they never lock an account.** Each wrong password typed for a user name adds one second to the wait before the next password for that name is looked at, right or wrong, up to 20 seconds. The right password signs in after that wait and clears the count; so does half an hour without a wrong password. The count is by user name, whatever address the calls come from, and is kept by each server on its own. Sign-ins for one name also take turns: several sent at once wait as if each one before them were wrong, and one whose turn would come more than 20 seconds away is answered `4010` at once, its password not looked at. While somebody keeps guessing a name, its user's own sign-in may be answered that way until the guessing stops. A client should allow a sign-in at least 30 seconds before timing out.
- At every tenth wrong password in a row for an existing account, the server writes the count and the caller's address to its error log and raises a `RepeatedWrongPasswords` server alert for administrators.
- If Windows Authentication is enabled at the IIS/server level, all requests may be pre-authenticated by the OS; use `AuthenticateUserViaWindows` in that configuration.
- Passwords are validated against the configured authentication source (native infoRouter database, LDAP, or an external authority defined in `appsettings.json`).
- Use `LogOut` when the session is finished to release server-side resources.

## Related APIs

- [AuthenticateUser1](AuthenticateUser1.md) - Authenticate and specify a session language
- [AuthenticateUserViaWindows](AuthenticateUserViaWindows.md) - Authenticate using Windows (NTLM/Kerberos) credentials
- [CreateTicketforUser](CreateTicketforUser.md) - Create a ticket for a user via server-to-server trusted password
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
| `[902] Ticket generation not allowed` | The account is not permitted to generate API tickets (e.g. the system admin account) |
