# AuthenticateWithMicrosoft API

**Available in:** infoRouter 9.0 and later

Signs a user in with their Microsoft 365 (Entra ID) account instead of an infoRouter password. The browser gets an ID token from Microsoft for this installation's app registration (MSAL) and posts it here; the server checks the token, finds the infoRouter user the account is linked to or that has its email address, and returns exactly what [AuthenticateUser](AuthenticateUser.md) returns: an authentication ticket and profile information. A user is never created this way.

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
| `UserName` | string | No | Only on the second call of the "choose an account" step: the account the person chose from the list the first call returned. Send the same `Token` |

> **Note:** This method does not require an `authenticationTicket`: it is a login method that produces one.

## What the server checks

Nothing in the token is believed until all of these pass, in this order:

1. The signature, against the signing keys Microsoft publishes for the tenant (fetched over HTTPS and cached; fetched again when a token names a key the cache does not have).
2. The audience: the configured application (client) ID.
3. The lifetime (`exp`, `nbf`), with five minutes' allowance for clock drift.
4. The tenant (`tid`): the configured directory. A token of any other directory is refused, so only the organisation's own Entra administrators can set the address that is matched.
5. The issuer: the tenant's own, in the configured cloud (`login.microsoftonline.com`, or `login.microsoftonline.us` for GCC High and DoD).

## Which user signs in

1. **The linked user.** The first sign-in with a Microsoft account links the user to the account's permanent ID (`tid` and `oid`; never `sub`, which differs per app registration). From then on that account signs in to that user, whatever address Microsoft gives and whatever the user's address now is: a new colleague handed a departed one's address does not land in the old account.
2. **Otherwise by address.** The users whose address is the token's `email` claim, else `preferred_username` (the user principal name), compared without regard to case. Left out: the system administrator account (it always signs in with its infoRouter password), disabled users, and users already linked to another Microsoft account.
    - **One** user: signed in and linked.
    - **Several:** the answer is the list to choose from (below), without a ticket. The app shows it, and calls again with the same `Token` and the chosen `UserName`. The server makes every check again and signs in, and links, only a user the list would offer. The token is still within its lifetime, so no second trip to Microsoft is needed. The list comes only after every check of the token has passed, never for a bare address.
    - **None:** refused.

A user is never created. An administrator sees a user's links with [GetUserSocialSignInLinks](GetUserSocialSignInLinks.md) and removes one with [RemoveUserSocialSignInLink](RemoveUserSocialSignInLink.md).

## Response

### Success Response

The same as [AuthenticateUser](AuthenticateUser.md), with `signInMethod="Microsoft"`. The password re-prompt for this session goes through Microsoft: [RenewTicket1](RenewTicket1.md) with `ReauthToken`.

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
      signInMethod="Microsoft" />
```

### Choose an account

Several users have the address and none is linked to this account:

```xml
<response success="true" error="" chooseAccount="true">
  <account username="jsmith" fullname="John Smith" />
  <account username="jsmith.admin" fullname="John Smith (admin)" />
</response>
```

### Error Response

```xml
<response success="false" error="This Microsoft account is not part of your organization's directory." errorCode="4013" />
```

The `error` is a sentence the user can act on. Each case has its own `errorCode`:

| `errorCode` | When |
|---:|---|
| `4011` | Microsoft sign-in is not switched on |
| `4012` | the token is not valid, has expired, or is not for this installation |
| `4013` | the account is not in the configured directory |
| `4015` | no infoRouter user this account can sign in to has the address |
| `4016` | `UserName` is not one of the accounts the list offers |
| `4017` | the address is the system administrator's: it signs in with its password |
| `4010` | the account cannot sign in: the only users with the address are disabled |
| `6000`-`6010` | the license refuses the sign-in, as for [AuthenticateUser](AuthenticateUser.md) |
| `5030` | the server could not fetch Microsoft's signing keys; the reason is in the server's error log |

## Required Permissions

- No prior authentication is required.
- Microsoft sign-in must be switched on, and the user must exist, be active, and be linked to the account or have its address.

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
- Every sign-in and every refusal is written to the sign-in logs ([GetLogs](GetLogs.md) `Logins` and `LoginAttempts`, when they are switched on) with the provider, the address, how the user was found and the refusal's code.
- A user linked to an account has no password reset: [ForgotPassword](ForgotPassword.md) sends no token.
- See also [AuthenticateWithGoogle](AuthenticateWithGoogle.md).
