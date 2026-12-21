---
search:
  exclude: true
---

# GetServerAlerts API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Returns the server's current alerts: the things an administrator should know about right now, such as a warehouse disk that is almost full or an internet outage. An alert is removed by the server when its problem is gone, so the list is always the present state. Call it every few minutes to show the alerts in the user interface.

## Endpoint

```
/api/UIInternals/GetServerAlerts
```

## Methods

- **GET** `/api/UIInternals/GetServerAlerts?authenticationTicket=...`
- **POST** `/api/UIInternals/GetServerAlerts` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |

## Response

### Success Response
```xml
<response success="true" error="">
  <Alert Type="WarehouseDiskSpaceLow" Subject="D:\" Severity="Warning" SeverityValue="2"
         Description="The disk D:\ is almost full." Detail="18.2 GB free of 500 GB"
         FirstSeen="2026-11-19T09:10:00" LastSeen="2026-11-19T14:10:00"
         Dismissed="true" DismissedBy="jsmith" DismissedOn="2026-11-19T10:02:00" />
</response>
```

No alerts is `<response success="true" error="" />`. The most serious alerts come first, then the oldest.

| Attribute | Type | Description |
|-----------|------|-------------|
| `Type` | string | The kind of alert: `WarehouseDiskSpaceLow`, `CustomerServicesUnreachable`, `RepeatedWrongPasswords` or `SnapshotReadsOff`. More kinds may be added; show an alert of a kind you do not know by its `Description`. |
| `Subject` | string | What the alert is about when one kind can occur more than once: the disk. Empty otherwise. `Type` and `Subject` together identify the alert. |
| `Severity` | string | `Warning`, `Critical` or `Fatal`. |
| `SeverityValue` | int | The same as a number, for sorting and colouring: `2`, `3` or `4`. There is no `1`. |
| `Description` | string | One sentence in the language of the caller. |
| `Detail` | string | Free text for the administrator: sizes, or the error message. Not translated. May be empty. |
| `FirstSeen` | datetime | When the problem was first noticed (server time). |
| `LastSeen` | datetime | When the problem was last confirmed. |
| `Dismissed` | boolean | `true` when an administrator dismissed the alert. A dismissed alert stays in the list until the server clears it. |
| `DismissedBy` | string | The user name of the administrator who dismissed it. Only present when `Dismissed` is `true`. |
| `DismissedOn` | datetime | When it was dismissed. Only present when `Dismissed` is `true`. |

### Severities

| Value | Name | Means |
|-------|------|-------|
| 2 | Warning | Something is wrong; the application works. |
| 3 | Critical | The application will stop working, or lose a function, unless somebody acts. |
| 4 | Fatal | The application, or a part of it, has stopped. |

### Alert types

| Type | Subject | Raised when | Severity |
|------|---------|-------------|----------|
| `WarehouseDiskSpaceLow` | the disk | A disk that holds a warehouse path has less than 10 % free space. | Warning; Critical under 2 % |
| `CustomerServicesUnreachable` | empty | The license requires the server to be online and infoRouter customer services cannot be reached. Raised once they have failed 3 times in a row over 2 hours; a shorter outage is only logged. The description names the day the application will stop: 30 days after the alert was raised. | Warning; Critical in the last 7 days; Fatal once the application has stopped |
| `RepeatedWrongPasswords` | the user name | Wrong passwords were typed for one account 10 times in a row, and again at every further 10. `Detail` gives the count, the address the last one came from and the time. The account is not locked: its sign-in is only slowed (see [AuthenticateUser](../AuthenticateUser.md)). The server does not remove this alert; an administrator dismisses it. | Warning |
| `SnapshotReadsOff` | empty | SQL Server only: the database has `READ_COMMITTED_SNAPSHOT` turned off, so requests that read wait for requests that write and some fail under load. Checked by the maintenance job every few minutes. `Detail` gives the statement a database administrator runs to turn it on; the alert goes away by itself afterwards. | Warning |

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4030" />
```

| errorCode | When |
|-----------|------|
| 4010 | No authentication ticket, or an invalid or expired one |
| 4030 | The caller is not a system administrator |

## Required Permissions

System administrators only.

## Example

### Request (GET)
```
GET /api/UIInternals/GetServerAlerts?authenticationTicket=abc123 HTTP/1.1
```

## Notes

- The server checks for the problems in its maintenance job, so an alert appears or disappears within a few minutes of the problem, not at once.
- An alert goes away by itself when the problem is gone; nobody has to dismiss it. To hide one meanwhile, use [DismissServerAlert](DismissServerAlert.md).
- A dismissed alert is shown again (`Dismissed="false"`) when its severity rises.
- Everything that happens to an alert - raised, severity changed, dismissed, cleared - is written to the `Alerts` log, readable with [GetLogs](../GetLogs.md).
- When an alert is raised, and again when its severity rises, one email goes to the technical contact of the mail settings, or to the sysadmin account when there is none.
- While the application is stopped by a Fatal `CustomerServicesUnreachable` alert, every API answers with that alert's text as the error, this one included.
