# GetNextSearchPage2 API

**Available in:** infoRouter 9.0 and later

Retrieves the next page of results from a previously prepared search, with the number of rows chosen for this call. It is [GetNextSearchPage1](GetNextSearchPage1.md) with one more parameter, `searchId`, which names the search to page: several searches on one ticket - two browser tabs, two threads of an integration - are paged apart. The response is the same.

## Endpoint

```
/srv.asmx/GetNextSearchPage2
```

## Methods

- **GET** `/srv.asmx/GetNextSearchPage2?authenticationTicket=...&withrules=...&withPropertySets=...&withSecurity=...&withOwner=...&withVersions=...&rowCount=...&searchId=...`
- **POST** `/srv.asmx/GetNextSearchPage2` (form data)
- **SOAP** Action: `http://tempuri.org/GetNextSearchPage2`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. Must belong to the same session that executed the `Search` call. |
| `withrules` | bool | Yes | `true` to include folder rules (`<Rules>` child element) in each folder result. |
| `withPropertySets` | bool | Yes | `true` to include applied custom property set data in each result. |
| `withSecurity` | bool | Yes | `true` to include the access control list (`<AccessList>` child element) in each result. |
| `withOwner` | bool | Yes | `true` to include owner user information in each result. |
| `withVersions` | bool | Yes | `true` to include document version history in each document result. |
| `rowCount` | int | Yes | How many rows this page holds. `0` or less uses the system **Search Page Size** setting. More than `500` is served as `500`. |
| `searchId` | string | No | The `searchId` that [Search](Search.md) or [GetFoldersAndDocumentsByPage2](GetFoldersAndDocumentsByPage2.md) answered with. Empty for the ticket's latest search, as `GetNextSearchPage1` does. |

## Response

The same document as [GetNextSearchPage](GetNextSearchPage.md): `FirstPage`, `LastPage`, `from` and `to` on the root, and one `<folder>` or `<document>` element per row.

### Success Response

```xml
<response success="true" error="" FirstPage="true" from="1" to="3" LastPage="false">
  <document DocumentID="13620" Name="page1.htm" ... />
  <document DocumentID="13621" Name="page2.htm" ... />
  <document DocumentID="13622" Name="page3.htm" ... />
</response>
```

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

## Required Permissions

Any authenticated user. Results are filtered to the items the caller may read.

## Example

### Request (POST)

```
POST /srv.asmx/GetNextSearchPage2 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&withrules=false&withPropertySets=false&withSecurity=false&withOwner=false&withVersions=false&rowCount=3&searchId=6f1c2a8e-3b7d-4c55-9a51-0d2e8b4f7c10
```

## Notes

- A ticket keeps its last 10 searches; preparing an eleventh deletes the one used longest ago. Paging a search counts as using it.
- A `searchId` is only good with the ticket that prepared it: another session's id, an id that is not one, or a search that has been deleted is refused with `4000`.
- Each search keeps its own place: paging one does not move another.
- The page starts where the last page served ended, whatever size that page was. `from` and `to` say which rows came back.
- `rowCount` may change from one call to the next, and calls may be mixed with `GetNextSearchPage`, which always uses the system page size.
- After the last page (`LastPage="true"`), another call starts again from where that last page started.
- [GetPreviousSearchPage2](GetPreviousSearchPage2.md) steps back with a row count of its own.

- Each `<document>` carries the ISO reviewer (`ISOReviewById`, `ISOReviewByName`, `ISOReviewWorkflowName`); see the notes of [GetNextSearchPage](GetNextSearchPage.md).

## Related APIs

- [Search](Search.md) - Prepare the search these pages are read from
- [GetNextSearchPage1](GetNextSearchPage1.md) - The same call for the latest search of the ticket
- [GetPreviousSearchPage2](GetPreviousSearchPage2.md) - Get the previous page with a row count for the call

## Error Codes

| `errorCode` | When |
|---:|---|
| `4000` | No search has been run in this session, its result has expired, or `searchId` names no search of this session |
| `4010` | `[901]` the ticket is expired or unknown |
