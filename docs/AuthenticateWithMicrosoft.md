# AuthenticateWithMicrosoft API

**Available in:** infoRouter 9.0 and later

Signs a user in with their Microsoft 365 (Entra ID) account instead of an infoRouter password. The browser gets an ID token from Microsoft for this installation's app registration (MSAL) and posts it here; the server checks the token, finds the infoRouter user with the token's email address and returns exactly what [AuthenticateUser](AuthenticateUser.md) returns: an authentication ticket and profile information. A user is never created this way.

Microsoft sign-in is switched on and configured by an administrator in the Control Panel ([SetSocialSignInSettings](uiInternals/SetSocialSignInSettings.md)): the application (client) ID, the directory (tenant) ID and the Microsoft cloud. The sign-in page reads the public values from `GetAppInfo` (`socialSignIn.microsoft`).

## Endpoint

```
/srv.asmx/AuthenticateWithMicrosoft
```

## Methods

- **POST** `/srv.asmx/AuthenticateWithMicrosoft` (form data)
- **SOAP** Action: `http://tempuri.org/AuthenticateWithMicrosoft`

There is no GET form: a token in the address would be written to IIS and proxy logs and the browser's history.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `Token` | string | Yes | The ID token (a JWT) Microsoft issued for this installation's application (client) ID |

> **Note:** This method does not require an `authenticationTicket`: it is a login method that produces one.

## What the server checks

Nothing in the token is believed until all of these pass, in this order:

1. The signature, against the signing keys Microsoft publishes for the tenant (fetched over HTTPS and cached; fetched again when a token names a key the cache does not have).
2. The audience: the configured application (client) ID.
3. The lifetime (`exp`, `nbf`), with five minutes' allowance for clock drift.
4. The tenant (`tid`): the configured directory. A token of any other directory is refused, so only the organisation's own Entra administrators can set the address that is matched.
5. The issuer: the tenant's own, in the configured cloud (`login.microsoftonline.com`, or `login.microsoftonline.us` for GCC High and DoD).

The address is the token's `email` claim, else `preferred_username` (the user principal name). The infoRouter user with that address, compared without regard to case, is signed in. The system administrator account always signs in with its infoRouter password, and a disabled user, or an address several users share, is refused.

## Response

### Success Response

The same as [AuthenticateUser](AuthenticateUser.md):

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
      isAuthenticated="True"
      previousLogonDate="2026-09-28T07:42:10.000Z" />
```

### Error Response

```xml
<root success="false" error="This Microsoft account is not part of your organization's directory." errorCode="4013" />
```

The `error` is a sentence the user can act on. Each case has its own `errorCode`:

| `errorCode` | When |
|---:|---|
| `4011` | Microsoft sign-in is not switched on |
| `4012` | the token is not valid, has expired, or is not for this installation |
| `4013` | the account is not in the configured directory |
| `4015` | no infoRouter user has the address |
| `4017` | the address is the system administrator's: it signs in with its password |
| `4010` | the account cannot sign in: disabled, or several users have the address |
| `6000`-`6010` | the license refuses the sign-in, as for [AuthenticateUser](AuthenticateUser.md) |
| `5030` | the server could not fetch Microsoft's signing keys; the reason is in the server's error log |

## Required Permissions

- No prior authentication is required.
- Microsoft sign-in must be switched on, and the user must exist, be active, and have the account's address.

## Example

### Request (POST)

```
POST /srv.asmx/AuthenticateWithMicrosoft HTTP/1.1
Content-Type: application/x-www-form-urlencoded

Token=eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6...
```

## Notes

- The server needs outbound HTTPS to `login.microsoftonline.com` (or `login.microsoftonline.us`) to fetch the signing keys.
- No client secret is used: the apps are public clients.
- See also [AuthenticateWithGoogle](AuthenticateWithGoogle.md).
