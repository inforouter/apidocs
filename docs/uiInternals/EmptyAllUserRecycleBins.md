---
search:
  exclude: true
---

# EmptyAllUserRecycleBins API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Empties every user's Recycle Bin into the system recycle bin, one user at a time. It is
[EmptyRecycleBin](../EmptyRecycleBin.md) for every user at once. **Nothing is purged.** The users can no longer see
([GetRecycleBinContent](../GetRecycleBinContent.md)) or restore the items themselves, but a system administrator can still find them
([SearchRecycledItems1](../SearchRecycledItems1.md)), restore them ([RestoreRecycleBinItem](../RestoreRecycleBinItem.md))
or purge them for good ([PurgeRecycleBinItem](../PurgeRecycleBinItem.md)) in the system recycle bin. The system
recycle bin's automatic purge, if it is configured, applies to them from then on.

## Endpoint

```
/api/UIInternals/EmptyAllUserRecycleBins
```

## Methods

- **GET** `/api/UIInternals/EmptyAllUserRecycleBins?authenticationTicket=...`
- **POST** `/api/UIInternals/EmptyAllUserRecycleBins` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket of a system administrator, obtained from `AuthenticateUser`. |

---

## Response

### Success Response

```xml
<response success="true" error="" recycleBinCount="2" folderCount="1244" documentCount="232" totalSize="410046">
  <recyclebin username="utkuc" userId="1071" firstName="Utku" lastName="Cakar" folderCount="22" documentCount="220" totalSize="200023" />
  <recyclebin username="jane" userId="1062" firstName="Jane" lastName="Doe" folderCount="1222" documentCount="12" totalSize="210023" />
</response>
```

On the root, the totals of the whole call:

| Attribute | Description |
|-----------|-------------|
| `recycleBinCount` | How many users' recycle bins this call emptied (bins it found already empty are not counted); the number of `<recyclebin>` elements. |
| `folderCount` | How many recycled folders this call moved. A folder counts once, with everything in it. |
| `documentCount` | How many recycled documents this call moved, not counting the documents inside the moved folders. |
| `totalSize` | The total size of what this call moved, in bytes, as a plain integer (no separators). |

One `<recyclebin>` per user recycle bin this call emptied, in the order it emptied them, with the same three
numbers for that bin alone (the answer of [EmptyUserRecycleBin](../EmptyUserRecycleBin.md) for that user):

| Attribute | Description |
|-----------|-------------|
| `username` | The user the recycle bin belongs to. Empty for a recycle bin nobody owns any more. |
| `userId`, `firstName`, `lastName` | The owner's id and name (new in 9.0.321). `0` and empty for a recycle bin nobody owns any more. |
| `folderCount`, `documentCount`, `totalSize` | What this call moved from that recycle bin. A folder's size is that of its contents when it was deleted. |

The root's four numbers are `0`, and there is no `<recyclebin>`, when every user's Recycle Bin was already empty.
The root's `totalSize` and the `<recyclebin>` elements are new on 2026-11-06.

### Error Response

```xml
<response success="false" error="Only the system administrator can perform this operation" errorCode="4030" />
```

---

## Required Permissions

**System administrators only.** Everyone else, User Managers included, gets `4030`.

---

## Example

### GET Request

```
GET /api/UIInternals/EmptyAllUserRecycleBins?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301 HTTP/1.1
```

### POST Request

```
POST /api/UIInternals/EmptyAllUserRecycleBins HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
```

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report.

```javascript
async function call(action, params) {
  const response = await fetch(`/api/UIInternals/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

Empties every user's recycle bin. Then, if the items are to go for good, the system recycle bin is purged one item
at a time.

```javascript
const result = await call('EmptyAllUserRecycleBins', { authenticationTicket: ticket });
console.log(`${result.getAttribute('recycleBinCount')} recycle bins emptied`);
for (const bin of result.getElementsByTagName('recyclebin')) {
  console.log(`${bin.getAttribute('username')}: ${bin.getAttribute('documentCount')} documents, ` +
              `${bin.getAttribute('folderCount')} folders, ${Number(bin.getAttribute('totalSize')).toLocaleString()} bytes`);
}

// If the request was dropped before an answer came back, calling it again carries on.
// The items are now in the system recycle bin: SearchRecycledItems1 with searchIn=1 finds them, and
// PurgeRecycleBinItem removes them for good, one by one.
```

## Notes

- **Long running, and safe to cut off.** The call works through the users' Recycle Bins one after another. Each
  item moves to the system recycle bin in a transaction of its own, together with its delete-log entries. A call
  that is cut off (a timeout, a dropped connection, a server restart) leaves every item either moved and logged
  or untouched. **Calling it again carries on** with what the users' Recycle Bins still hold, so a client that
  got no answer simply calls it again. The counts of a repeated call cover only what that call moved; a call that
  is cut off answers nothing, so what it did is not reported anywhere but in the delete log.
- **Nothing is destroyed.** To remove the items for good, purge them from the system recycle bin with
  [PurgeRecycleBinItem](../PurgeRecycleBinItem.md).
- **Logged.** Every moved item is written to the delete log as a recycle-bin empty by the calling administrator,
  with each document and subfolder inside a moved folder logged as well, exactly as `EmptyRecycleBin` logs a
  user's own empty.
- **Items already in the system recycle bin are not touched**, nor are items a user deletes while the call runs
  in a recycle bin the call has already passed. The next call picks those up.

---

## Related APIs

- [EmptyRecycleBin](../EmptyRecycleBin.md) - Empty the current user's own Recycle Bin into the system recycle bin
- [EmptyUserRecycleBin](../EmptyUserRecycleBin.md) - Empty one user's Recycle Bin, with counts and total size (admin only)
- [SearchRecycledItems1](../SearchRecycledItems1.md) - Search the Recycle Bins a page at a time; `searchIn=1` for the system recycle bin only (admin only)
- [RestoreRecycleBinItem](../RestoreRecycleBinItem.md) - Restore a recycled item
- [PurgeRecycleBinItem](../PurgeRecycleBinItem.md) - Permanently delete a single recycled item (admin only)

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4030` | the caller is not a system administrator |
