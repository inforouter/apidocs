# CreateTicketforUser API

**Available in:** infoRouter 8.7 and 9.x

Creates an authentication ticket for any specified infoRouter user without requiring that user's password. Instead, the calling application presents the password of the server's **trusted account**, and calls from an address the server accepts. This enables secure server-to-server impersonation and integration scenarios.

A typical use case is a trusted back-end service that needs to act on behalf of different users without storing or knowing individual passwords.

## Endpoint

```
/srv.asmx/CreateTicketforUser
```

## Methods

- **GET** `/srv.asmx/CreateTicketforUser?TrustedUserPwd=...&UserName=...`
- **POST** `/srv.asmx/CreateTicketforUser` (form data)
- **SOAP** Action: `http://tempuri.org/CreateTicketforUser`

!!! warning "Use POST or SOAP, not GET"
    A GET request carries the server's trusted-user secret (`TrustedUserPwd`), which signs in as any user, in the address. infoRouter does not log addresses, but IIS does by
    default (the query string is in `u_ex*.log`), and so do reverse proxies and load balancers; a browser
    keeps it in its history. POST and SOAP send it in the body, where none of these record it. The GET form is
    kept only so that integrations written for infoRouter 8.7 keep working; do not use it in new code.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `TrustedUserPwd` | string | Yes | The password of the trusted account, the `TrustedLDAPAccount` of the server's sign-on settings (`config\signon-setting.json`). The account's authentication authority checks it. This is a shared server-side secret, not the target user's password. |
| `UserName` | string | Yes | The login name of the infoRouter user for whom the ticket is created. The system administrator account cannot be impersonated via this method. |

> **Note:** This method does not require an `authenticationTicket`. Access is controlled by the caller's address and the `TrustedUserPwd` server secret.

## Response

### Success Response

```xml
<root success="true" ticket="3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c" />
```

### Response Attributes

| Attribute | Type | Description |
|-----------|------|-------------|
| `success` | boolean | `true` on success |
| `ticket` | GUID string | Authentication ticket to use in subsequent API calls on behalf of `UserName` |

> **Note:** Unlike `AuthenticateUser`, this response returns **only** `ticket` -" it does not include `userid`, `username`, `firstName`, `lastName`, `email`, `expireOn`, or `isAuthenticated`.

### Error Response

```xml
<root success="false" error="[ErrorCode] Error message" />
```

## Required Permissions

- No infoRouter authentication ticket is required.
- The caller must know the password of the **trusted account** configured on the server.
- The call must come from an **accepted address**: see below.
- The system administrator account **cannot** be impersonated, however its name is typed (other case, trailing spaces): the account the name finds is what is checked, and the call returns `[902]`.

## Accepted addresses

The server accepts this call only from the addresses listed with the trusted account, in `TrustedLDAPAccountAddresses` of `config\signon-setting.json`:

```json
"TrustedLDAPAccount": "svc-tickets@LDAP1",
"TrustedLDAPAccountAddresses": [ "10.1.2.3", "192.168.5.0/24" ]
```

- Each entry is an IP address (IPv4 or IPv6) or a network in CIDR form.
- **No address listed: only the server itself is accepted**, that is a caller on the same machine (the loopback address, or the server's own address). This is the default.
- With addresses listed, only those are accepted. List `127.0.0.1` and `::1` as well if a program on the server itself also calls.
- The address is the one the connection comes from. A proxy or load balancer in front of infoRouter is that address for every caller behind it, so list its address only when nobody else can reach infoRouter through it.
- Any other caller is answered `4030` with its address in the message, before the password or the user name is looked at. The message tells the administrator which address to list.
- A change to the file takes effect after [FlushApplicationCache](FlushApplicationCache.md) or a restart.

## Example

### Request (GET)

```
GET /srv.asmx/CreateTicketforUser?TrustedUserPwd=MyServerSecret&UserName=jsmith HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/CreateTicketforUser HTTP/1.1
Content-Type: application/x-www-form-urlencoded

TrustedUserPwd=MyServerSecret&UserName=jsmith
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/CreateTicketforUser"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <CreateTicketforUser xmlns="http://tempuri.org/">
      <TrustedUserPwd>MyServerSecret</TrustedUserPwd>
      <UserName>jsmith</UserName>
    </CreateTicketforUser>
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

Mints a ticket for somebody else without their password, for a trusted service signing its own users
in. `TrustedUserPwd` is the shared secret that authorises it.

```javascript
const root = await call('CreateTicketforUser', {
  TrustedUserPwd: '<the trusted password>',
  UserName: 'jsmith'
});
const ticket = root.getAttribute('ticket');
```

Keep the trusted password on a server. Anything holding it can sign in as anyone.

## Notes

- **Trusted password is a server secret:** `TrustedUserPwd` is the password of the trusted account named in `config\signon-setting.json` on the infoRouter server. It is not an infoRouter user's password and is not stored in the user database. Treat it like an API key -" rotate it periodically and never expose it in client-side code.
- **No trusted account, no tickets:** while `TrustedLDAPAccount` is empty, which is the default, every call is refused with `4010`. So is a call with an empty `TrustedUserPwd`.
- **A wrong trusted password is answered slowly:** after one second at least, or the server's login delay when that is longer.
- **Sysadmin is always blocked:** Creating a ticket for the system administrator account is explicitly prevented regardless of the trusted password. This is a hardcoded security constraint.
- **Ticket privileges:** The returned ticket carries the full permissions of the impersonated user. Any subsequent API call using this ticket is indistinguishable from the user having logged in normally.
- **Ticket expiry:** The created ticket uses the standard 30-day sliding expiration.
- **Reduced response:** This method returns only `ticket` on success, unlike `AuthenticateUser` which also returns `userid`, `username`, `firstName`, `lastName`, `email`, `expireOn`, and `isAuthenticated`. If profile information is needed, call `GetCurrentUser` using the returned ticket.
- **Transport security:** Because `TrustedUserPwd` grants impersonation of any user, always transmit it over HTTPS. Never pass it in query string parameters in production environments -" use POST instead.

## Related APIs

- [AuthenticateUser](AuthenticateUser.md) - Standard username/password login returning full profile info
- [AuthenticateUser1](AuthenticateUser1.md) - Standard login with explicit session language
- [GetCurrentUser](GetCurrentUser.md) - Retrieve profile information of the currently authenticated user
- [LogOut](LogOut.md) - Invalidate the authentication ticket

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4030` | The call does not come from an accepted address (see Accepted addresses). Checked first |
| `4010` | `[900]` the trusted password is wrong or empty, or the server has no trusted account |
| `4000` | `[902]` the account may not be issued a ticket at all - the system administrator account is one |


| Error | Description |
|-------|-------------|
| `Access denied. CreateTicketforUser is not accepted from this address (address).` | The caller's address is not listed in `TrustedLDAPAccountAddresses`, or none is listed and the caller is not the server itself |
| `[902] Ticket generation are not allowed for this user.` | The specified `UserName` is the system administrator account, which cannot be impersonated |
| `[900] Authentication failed` | The `TrustedUserPwd` is incorrect, the user does not exist, or the user account is inactive |
