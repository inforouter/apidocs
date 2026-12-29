---
search:
  exclude: true
---

# infoRouter for Telegram: the calls of the Telegram service

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for the infoRouter for Telegram service, a separate program with its own setup. It is not part of
    the public web API: there is no SOAP form and no promise of backward compatibility, and it may change
    in any release without notice. Do not use it in an integration.

The Telegram service proves itself with a key on every call and never holds a user's password. The server
keeps who is linked, and gives the service a short ticket for a linked user.

## Switching it on

Put the service's key in `config\telegram-setting.json` in the application folder:

```json
{ "ModuleKey": "the key the Telegram service was set up with" }
```

- The key must be at least 32 characters. Use a long random one.
- The server reads the file at start and on `FlushApplicationCache`, and rewrites it with the key encrypted.
- No file, or no key: the feature is off, every call below is refused, and the Document Library hides its
  Telegram entry.
- The support subscription must be running (legacy customers always).

## Endpoint

```
/api/TelegramModule/<CallName>
```

POST only, form data. The key goes in the body as `moduleKey`, never in the address.

## Calls

| Call | Sent | Answer |
|------|------|--------|
| `LinkTelegramAccount` | `code`, `telegramUserId`, `telegramName` | `Status`: `Linked`, `UnknownCode`, `TelegramAccountTaken` or `UserAlreadyLinked` |
| `GetTelegramUser` | `telegramUserId` | `UserId`, `UserName` |
| `GetTelegramLinkedUsers` | `botUserName` | one `<TelegramUser TelegramUserId="..." />` for each linked, enabled user |
| `CreateTelegramUserTicket` | `telegramUserId` | `UserId`, `UserName`, `Ticket`, `ExpiresOn` |
| `GetTelegramTaskDetail` | `telegramUserId`, `taskIds` (numbers separated by commas) | one `<Task TaskId="..." Detail="Normal" />` or `Detail="Minimal"` for each |
| `EndTelegramLink` | `telegramUserId` | success |

`telegramUserId` is Telegram's own number for the account. It is above 32 bits. The server never matches on a
Telegram user name or phone number.

### LinkTelegramAccount

A person opens the bot with a code from [CreateTelegramLinkCode](CreateTelegramLinkCode.md); the service hands
that code back with the Telegram account that opened the bot. The answer is always `success="true"` with a
`Status`:

| Status | Meaning |
|--------|---------|
| `Linked` | The account is linked to the user the code was made for. |
| `UnknownCode` | The code is not known, was used, or is older than ten minutes. |
| `TelegramAccountTaken` | The Telegram account belongs to another infoRouter user. |
| `UserAlreadyLinked` | The user who made the code has another Telegram account linked. |

A code is used up by this call, whatever the status.

### GetTelegramUser

Says which user a Telegram account belongs to. Call it on every message, so that a removed link stops working at
once. A disabled user is answered as not linked; the link is kept and works again when the user is enabled.

### GetTelegramLinkedUsers

The accounts to ask `GetTasks1` for. Send the bot's user name with it: the server keeps it for the address the
Document Library opens the bot at.

### CreateTelegramUserTicket

A ticket for the linked user, with that user's own rights. It is not an ordinary ticket:

- It ends five minutes after it is made, whether it is used or not. Ask for a new one when the server answers `4010`.
- It works only for `GetTasks1`, `GetTask`, `SetTaskApprovalStatus`, `CompleteTask`, `DocumentExists` and
  `UploadDocument1`, over REST or SOAP. Everywhere else it is answered as no ticket: every other operation,
  document downloads, WebDAV, the pages, `RenewTicket`.
- It never counts as a password given. With the password prompt on for task reviews, `SetTaskApprovalStatus`
  answers `4031`: the decision has to be finished in infoRouter.
- It does not end or change the user's other sessions.
- Removing the link ends it at once.

### GetTelegramTaskDetail

Whether the bot may say what a task is about. `Minimal` means: say only that there is a task, with no names and
no buttons. It is the answer for a task on a classified document (Confidential, Secret or Top Secret) and for a
task the server cannot find. Ask before each message about a task and before each decision, since a document can
be classified after its task was announced. What is not a number in `taskIds` gets no answer.

### EndTelegramLink

The person wrote `/stop` to the bot. Succeeds when the account was not linked.

## Errors

```xml
<response success="false" error="Error message" errorCode="4010" />
```

| errorCode | When |
|-----------|------|
| 4010 | The key is not the server's, or no key is set on the server |
| 4030 | The support subscription has ended |
| 4041 | The Telegram account is not linked, or its user is disabled (`GetTelegramUser`, `CreateTelegramUserTicket`, `GetTelegramTaskDetail`) |

## Example

```
POST /api/TelegramModule/CreateTelegramUserTicket HTTP/1.1
Content-Type: application/x-www-form-urlencoded

moduleKey=...&telegramUserId=5123456789
```

```xml
<response success="true" error="" UserId="42" UserName="jdoe" Ticket="0b0f6c1e-5d2a-4a57-9a51-7b9f0d6c2e11" ExpiresOn="2026-12-28 14:10:11" />
```

## Notes

- A link ends when the user removes it ([RemoveMyTelegramLink](RemoveMyTelegramLink.md)), when the person writes
  `/stop`, and when the user is deleted. A password change does not end it.
- The built-in `sysadmin` can link like any other user. Guests cannot.
- The bot's token, what the bot says, and where files are filed are settings of the Telegram service. The server
  does not know them.
