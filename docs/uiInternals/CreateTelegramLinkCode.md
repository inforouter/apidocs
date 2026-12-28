---
search:
  exclude: true
---

# CreateTelegramLinkCode API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Makes a code the caller opens the Telegram bot with, to link their own Telegram account to their infoRouter user. The Document Library puts the code in the bot's start address; when the person presses Start in Telegram, the Telegram service hands the code back to the server and the account is linked.

## Endpoint

```
/api/UIInternals/CreateTelegramLinkCode
```

## Methods

- **GET** `/api/UIInternals/CreateTelegramLinkCode?authenticationTicket=...`
- **POST** `/api/UIInternals/CreateTelegramLinkCode` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |

## Response

### Success Response
```xml
<response success="true" error="" Code="pX3k...43 characters" ExpiresOn="2026-12-28 14:15:11" BotUserName="acme_inforouter_bot" />
```

| Attribute | Description |
|-----------|-------------|
| `Code` | The link code: 43 characters from `A-Z a-z 0-9 _ -`, which is what Telegram accepts in a start address. |
| `ExpiresOn` | When the code stops working: ten minutes from now. |
| `BotUserName` | The bot's user name in Telegram, without `@`; see [GetMyTelegram](GetMyTelegram.md). |

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4010" />
```

| errorCode | When |
|-----------|------|
| 4010 | No authentication ticket, an invalid or expired one, or the caller is a guest |
| 4030 | The feature is not switched on on this server, or the support subscription has ended |
| 4090 | The caller already has a Telegram account linked; remove it first with [RemoveMyTelegramLink](RemoveMyTelegramLink.md) |

## Required Permissions

Any signed-in user, for themselves.

## Example

### Request (POST)
```
POST /api/UIInternals/CreateTelegramLinkCode HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123
```

## Notes

- The code is random, works once, and only for ten minutes. A new code ends the caller's last one.
- Nothing is linked by this call. The account is linked when the Telegram service hands the code back; ask [GetMyTelegram](GetMyTelegram.md) until `Connected` is `true`.
- One user has one Telegram account, and one Telegram account belongs to one user.
- Codes are kept in the server's memory: a restart of the server loses the open ones, and the person asks for a new one.
