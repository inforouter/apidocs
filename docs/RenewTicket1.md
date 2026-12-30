# RenewTicket1 API

**Available in:** infoRouter 9.0 and later

[RenewTicket](RenewTicket.md) with one more parameter, `ReauthToken`: a fresh Microsoft or Google ID token presented in place of the password. It is how an app answers the password re-prompt for a user who signs in with Microsoft or Google. Without `ReauthToken` it does exactly what RenewTicket does.

## Endpoint

```
/srv.asmx/RenewTicket1
```

## Methods

- **POST** `/srv.asmx/RenewTicket1` (form data)
- **SOAP** Action: `http://tempuri.org/RenewTicket1`

There is no GET form: the token and the password are not sent in an address.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `UID` | string | With `PWD` | The user's login name. With `ReauthToken` it may be left out; given, it must be the session's user. |
| `PWD` | string | Unless `ReauthToken` | The user's password. |
| `Lang` | string | No | Language code for the session (e.g. `en`, `de`, `fr`, `tr`). If omitted or empty, the user's preferred language from their profile is used. Not read with `ReauthToken`. |
| `OldTicket` | string | No | The ticket of the session to renew. If omitted or empty, the server checks the `ticket` HTTP cookie. With `ReauthToken` one of the two is needed. |
| `ReauthToken` | string | No | In place of `PWD`: a fresh ID token from Microsoft or Google. |

## Response

The same as [RenewTicket](RenewTicket.md): `ticket`, `userid`, `username`, `firstName`, `lastName`, `fullname`, `email`, `expireOn`, `isAuthenticated`, `previousLogonDate` and `signInMethod`.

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
      signInMethod="Microsoft" />
```

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4016" />
```

## Presenting a Microsoft or Google sign-in again

A user who signs in with Microsoft or Google has no password to present: the session's `signInMethod` says so. For a re-prompt the app gets a fresh ID token from the provider, as at sign-in (MSAL, Google Identity Services), and sends it as `ReauthToken` with the session's ticket (`OldTicket`, or the cookie), by POST or SOAP. `PWD` is left out.

- The token is checked as [AuthenticateWithMicrosoft](AuthenticateWithMicrosoft.md) and [AuthenticateWithGoogle](AuthenticateWithGoogle.md) check it; the issuer says which provider it is from. It must lead to the session's own user: the account the user is linked to, or, not linked yet, an account with the user's address that would offer this user. Another user's account is refused with `4016`.
- The session is renewed under its ticket, with `signInMethod` the provider. It starts when the user signed in at the provider (the token's `auth_time`), else when the token was issued, so that a token the app refreshed without the user does not pass for a password just presented. Ask the provider for a fresh sign-in (`prompt=login`, `max_age=0`) to satisfy a re-prompt.
- A refused token does not end the session, unlike a refused password: a signed token cannot be guessed.

| `errorCode` | When |
|---:|---|
| `4000` | neither `PWD` nor `ReauthToken` was sent; the session is kept. Or `OldTicket` is not a guid |
| `4010` | no session has the ticket, or `UID` is not its user |
| `4011`-`4014` | the token was refused, as at sign-in |
| `4016` | the account is not the session user's |

## Required Permissions

- No prior authentication ticket is required for the password form; with `ReauthToken` the session to renew must exist.
- The user account must exist and be active.

## Example

### Request (POST)

```
POST /srv.asmx/RenewTicket1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

OldTicket=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c&ReauthToken=eyJhbGciOiJSUzI1NiIs...
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/RenewTicket1"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <RenewTicket1 xmlns="http://tempuri.org/">
      <OldTicket>3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c</OldTicket>
      <ReauthToken>eyJhbGciOiJSUzI1NiIs...</ReauthToken>
    </RenewTicket1>
  </soap:Body>
</soap:Envelope>
```

## Notes

- From 9.0.321 to 9.0.338 the token was a fifth parameter of RenewTicket. It moved here so that RenewTicket keeps the signature it had in infoRouter 8.7; RenewTicket no longer reads `ReauthToken`.
- With `PWD` and no `ReauthToken`, everything on the [RenewTicket](RenewTicket.md) page applies, a refused password ending the session included.

## Related APIs

- [RenewTicket](RenewTicket.md) - Validate credentials and renew an existing ticket or issue a fresh one
- [AuthenticateWithMicrosoft](AuthenticateWithMicrosoft.md) - Sign in with a Microsoft ID token
- [AuthenticateWithGoogle](AuthenticateWithGoogle.md) - Sign in with a Google ID token
- [GetCurrentUser](GetCurrentUser.md) - Answers the session's `signInMethod`
