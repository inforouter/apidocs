---
search:
  exclude: true
---

# RemoveMyTelegramLink API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Removes the caller's own Telegram link. The Telegram service stops working for the caller at once: the tickets it holds for them are ended.

## Endpoint

```
/api/UIInternals/RemoveMyTelegramLink
```

## Methods

- **GET** `/api/UIInternals/RemoveMyTelegramLink?authenticationTicket=...`
- **POST** `/api/UIInternals/RemoveMyTelegramLink` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |

## Response

### Success Response
```xml
<response success="true" error="" />
```

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4010" />
```

| errorCode | When |
|-----------|------|
| 4010 | No authentication ticket, an invalid or expired one, or the caller is a guest |

## Required Permissions

Any signed-in user, for themselves.

## Example

### Request (POST)
```
POST /api/UIInternals/RemoveMyTelegramLink HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123
```

## Notes

- Succeeds when there was no link.
- The Telegram account can be linked again, to this user or to another, with a new code.
