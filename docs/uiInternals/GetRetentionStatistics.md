---
search:
  exclude: true
---

# GetRetentionStatistics API

**Available in:** infoRouter 9.0 and later (9.0.322)

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Counts the retention state of one library, or of every library: its documents and folders, how many are under a
Retention & Disposition schedule, how many are on hold (the R&D freeze flag), how many libraries have no schedule
on their root, and the folders and documents under each schedule, unused schedules included. It only reads.

The lists behind the counts come from [Search](../Search.md): `RDDEFID` takes a schedule's id, `*` (any schedule)
or `NONE` (no schedule), and `RDFREEZE` takes `TRUE` or `FALSE`.

## Endpoint

```
/api/UIInternals/GetRetentionStatistics
```

## Methods

- **GET** `/api/UIInternals/GetRetentionStatistics?authenticationTicket=...&domainName=...`
- **POST** `/api/UIInternals/GetRetentionStatistics` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket of an administrator or an R&D Manager. |
| `domainName` | string | No | The library. Empty or left out counts every library. |

---

## Response

### Success Response

```xml
<response success="true" error="" libraryCount="1" unscheduledLibraryCount="1"
          documentCount="3" scheduledDocumentCount="2" frozenDocumentCount="1"
          folderCount="1" scheduledFolderCount="1" frozenFolderCount="0">
  <schedule RDDefId="12" name="Contracts 7 years" folderCount="1" documentCount="2" />
  <schedule RDDefId="14" name="Invoices 10 years" folderCount="0" documentCount="0" />
</response>
```

| Attribute | What it counts |
|-----------|----------------|
| `libraryCount` | The libraries counted: 1 for a named library, every library otherwise. |
| `unscheduledLibraryCount` | Of those, the libraries whose root has no schedule. |
| `documentCount` | Documents. |
| `scheduledDocumentCount` | Documents under a schedule. |
| `frozenDocumentCount` | Documents on hold. A hold needs a schedule, so these are among the scheduled ones. |
| `folderCount` | Folders, not counting the library's root (that is the library). |
| `scheduledFolderCount` | Folders under a schedule. |
| `frozenFolderCount` | Folders on hold. |

One `<schedule>` per schedule, in name order, unused ones with `0`: `RDDefId` (as in
[GetRandDSchedules](../GetRandDSchedules.md)), `name`, and the `folderCount` and `documentCount` under it.

Items in the recycle bin are not counted. Every document and folder of the libraries is read once, so on a large
instance the call for every library takes a few seconds; ask per library where that is enough.

### Error Response

```xml
<response success="false" error="Library not found" errorCode="4041" />
```

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket |
| `4030` | the caller is neither an administrator nor an R&D Manager |
| `4041` | no library named `domainName` |

---

## Required Permissions

**Administrators and R&D Managers** (the role that manages the schedules). Everyone else gets `4030`.

---

## Example

### GET Request

```
GET /api/UIInternals/GetRetentionStatistics?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&domainName=Contracts HTTP/1.1
```

### POST Request

```
POST /api/UIInternals/GetRetentionStatistics HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&domainName=
```

### The documents behind a count (Search)

```xml
<criteria>
  <item NAME="FOLDER" OPERATOR="" VALUE="/Contracts" />
  <item NAME="SEARCHFOR" OPERATOR="" VALUE="DOCUMENTSONLY" />
  <item NAME="RDFREEZE" OPERATOR="" VALUE="TRUE" />
</criteria>
```
