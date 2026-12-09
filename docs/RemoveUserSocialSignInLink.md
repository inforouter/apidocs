# RemoveUserSocialSignInLink API

**Available in:** infoRouter 9.0 and later

Removes a user's link to their Google or Microsoft account. The next sign-in with that account matches by email address again, as the first one did, and links anew. Use it for a wrong pick from the "choose an account" list, or when the address has been given to someone else.

## Endpoint

```
/srv.asmx/RemoveUserSocialSignInLink
```

## Methods

- **GET** `/srv.asmx/RemoveUserSocialSignInLink?AuthenticationTicket=...&UserName=...&Provider=...`
- **POST** `/srv.asmx/RemoveUserSocialSignInLink` (form data)
- **SOAP** Action: `http://tempuri.org/RemoveUserSocialSignInLink`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `AuthenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `UserName` | string | Yes | The user whose link is removed |
| `Provider` | string | Yes | `Microsoft` or `Google`, without regard to case |

## Response

### Success Response

```xml
<response success="true" error="" />
```

### Error Response

```xml
<response success="false" error="This user has no Microsoft sign-in link." errorCode="4041" />
```

| `errorCode` | When |
|---:|---|
| `4000` | `Provider` is neither Microsoft nor Google |
| `4010` | the ticket is expired or unknown |
| `4030` | the caller is not an administrator |
| `4041` | the user has no link for the provider, or no user has the name |

## Required Permissions

Administrators only.

## Example

### Request (POST)

```
POST /srv.asmx/RemoveUserSocialSignInLink HTTP/1.1
Content-Type: application/x-www-form-urlencoded

AuthenticationTicket=abc123&UserName=jsmith&Provider=Microsoft
```

## Notes

- Deleting a user removes their links too.
- See [GetUserSocialSignInLinks](GetUserSocialSignInLinks.md).
