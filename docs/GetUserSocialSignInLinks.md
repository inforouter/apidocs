# GetUserSocialSignInLinks API

**Available in:** infoRouter 9.0 and later

Returns a user's Google and Microsoft sign-in links: which account of each provider the user signs in with, the address it gave, when the link was made and when it was last used. A link is made by the user's first sign-in with [AuthenticateWithMicrosoft](AuthenticateWithMicrosoft.md) or [AuthenticateWithGoogle](AuthenticateWithGoogle.md); [RemoveUserSocialSignInLink](RemoveUserSocialSignInLink.md) removes one.

## Endpoint

```
/srv.asmx/GetUserSocialSignInLinks
```

## Methods

- **GET** `/srv.asmx/GetUserSocialSignInLinks?AuthenticationTicket=...&UserName=...`
- **POST** `/srv.asmx/GetUserSocialSignInLinks` (form data)
- **SOAP** Action: `http://tempuri.org/GetUserSocialSignInLinks`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `AuthenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `UserName` | string | Yes | The user whose links are returned |

## Response

### Success Response

```xml
<response success="true" error="">
  <Link Provider="Microsoft" Email="jsmith@example.com" LinkedOn="2026-12-09T08:15:02.000Z" LastUsedOn="2026-12-09T13:40:11.000Z" />
  <Link Provider="Google" Email="jsmith@example.com" LinkedOn="2026-12-09T09:02:47.000Z" LastUsedOn="2026-12-09T09:02:47.000Z" />
</response>
```

A user with no link answers `success="true"` and no `Link` element. A user has at most one link per provider.

| Attribute | Description |
|-----------|-------------|
| `Provider` | `Microsoft` or `Google` |
| `Email` | The address the provider gave when the link was made. Later sign-ins go through the link whatever address the provider gives, and whatever the user's infoRouter address now is |
| `LinkedOn` | When the link was made (UTC) |
| `LastUsedOn` | The last sign-in through the link (UTC) |

### Error Response

```xml
<response success="false" error="User not found." errorCode="4041" />
```

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | the caller is not an administrator |
| `4041` | no user has the name |

## Required Permissions

Administrators only.

## Example

### Request (POST)

```
POST /srv.asmx/GetUserSocialSignInLinks HTTP/1.1
Content-Type: application/x-www-form-urlencoded

AuthenticationTicket=abc123&UserName=jsmith
```
