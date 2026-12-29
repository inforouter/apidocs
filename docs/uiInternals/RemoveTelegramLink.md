---
search:
  exclude: true
---

# RemoveTelegramLink API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Removes another user's Telegram link (infoRouter for Telegram): somebody lost a phone, for one. The Telegram service stops working for that user at once: the tickets it holds for them are ended.

## Endpoint

```
/api/UIInternals/RemoveTelegramLink
```

## Methods

- **GET** `/api/UIInternals/RemoveTelegramLink?authenticationTicket=...&userId=...`
- **POST** `/api/UIInternals/RemoveTelegramLink` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `userId` | int | Yes | The user whose link is removed (`UserId` of `GetTelegramLinks`). |

## Response

### Success Response
```xml
<response success="true" error="" />
```

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4030" />
```

| errorCode | When |
|-----------|------|
| 4010 | No authentication ticket, an invalid or expired one, or the caller is a guest |
| 4030 | The caller is neither an administrator nor a User Manager |

## Required Permissions

Administrators and User Managers.

## Example

### Request (POST)
```
POST /api/UIInternals/RemoveTelegramLink HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&userId=42
```

## Notes

- Succeeds when the user had no link.
- Written to the `Telegram` server log as `Unlinked`, `How` `Administrator`, `By` the caller.
- The user is not disabled or changed in any other way, and can link a Telegram account again with a new code.
