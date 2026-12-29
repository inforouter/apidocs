---
search:
  exclude: true
---

# GetMyTelegram API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Returns the caller's own infoRouter for Telegram link, and whether the feature can be used on this server. The Document Library reads it to decide whether to show the "Connect Telegram" entry and what to show in it.

## Endpoint

```
/api/UIInternals/GetMyTelegram
```

## Methods

- **GET** `/api/UIInternals/GetMyTelegram?authenticationTicket=...`
- **POST** `/api/UIInternals/GetMyTelegram` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |

## Response

### Success Response
```xml
<response success="true" error="" Available="true" BotUserName="acme_inforouter_bot" Connected="true" TelegramName="Jane Doe" LinkedOn="2026-12-28 14:05:11" CanDecideTasks="true" />
```

| Attribute | Description |
|-----------|-------------|
| `Available` | `true` when the feature can be used: the Telegram service's key is set on the server, the support subscription is running (for legacy customers too). When `false`, every other attribute is empty or `false`. |
| `BotUserName` | The bot's user name in Telegram, without `@`. Empty until the Telegram service has called the server once. The address a person opens the bot at is `https://t.me/<BotUserName>?start=<Code>`. |
| `Connected` | `true` when the caller has linked a Telegram account. |
| `TelegramName` | The name the linked account showed in Telegram when it was linked. Empty when the Telegram service gave none. |
| `LinkedOn` | When it was linked. |
| `CanDecideTasks` | `false` when the password prompt is on for task reviews: an approval or rejection sent from Telegram is then answered with `4031` and has to be finished in infoRouter. |

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4010" />
```

| errorCode | When |
|-----------|------|
| 4010 | An invalid or expired authentication ticket, or no ticket: a guest is refused |

## Required Permissions

Any signed-in user. A guest is refused with `4010`.

## Example

### Request (POST)
```
POST /api/UIInternals/GetMyTelegram HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123
```

## Notes

- The dates are in the server's universal date format, as in the other calls.
