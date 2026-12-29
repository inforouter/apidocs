---
search:
  exclude: true
---

# GetTelegramLinks API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Lists everybody who has a Telegram account linked (infoRouter for Telegram), disabled users too. Answered whether the feature is switched on or not.

## Endpoint

```
/api/UIInternals/GetTelegramLinks
```

## Methods

- **GET** `/api/UIInternals/GetTelegramLinks?authenticationTicket=...`
- **POST** `/api/UIInternals/GetTelegramLinks` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |

## Response

### Success Response
```xml
<response success="true" error="">
  <TelegramLink UserId="42" UserName="jdoe" FullName="Jane Doe" Enabled="true" TelegramUserId="5123456789" TelegramName="Jane Doe" LinkedOn="2026-12-28 14:05:11" />
</response>
```

| Attribute | Description |
|-----------|-------------|
| `UserId`, `UserName`, `FullName` | The infoRouter user. |
| `Enabled` | `false` for a disabled user: the link is kept, and the Telegram service gets nothing for them until they are enabled. |
| `TelegramUserId` | Telegram's number for the linked account. |
| `TelegramName` | The name the account showed in Telegram when it was linked; empty when the Telegram service gave none. |
| `LinkedOn` | When it was linked. |

The list is whole, in user name order: there is no paging and no search.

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
POST /api/UIInternals/GetTelegramLinks HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123
```

## Notes

- When each link was made and removed, and by whom, is in the `Telegram` server log (`GetLogs`).
- To remove somebody's link: `RemoveTelegramLink`.
