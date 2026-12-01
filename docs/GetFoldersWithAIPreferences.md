# GetFoldersWithAIPreferences API

**Available in:** infoRouter 9.0 and later

Returns a paged list of the folders in which infoRouter Connect (AI) is turned on: the folders that have at least one automatic operation switched on. Only the folder IDs and paths are returned; call [GetFolderAIPreferences](GetFolderAIPreferences.md) for the preferences of a folder.

Every such folder is listed. A subfolder that received its preferences from a parent folder (`ApplyToSubfolders`) is listed as well, because its preferences can be changed on their own afterwards.

## Endpoint

```
/srv.asmx/GetFoldersWithAIPreferences
```

## Methods

- **GET** `/srv.asmx/GetFoldersWithAIPreferences?authenticationTicket=...&DomainName=...&StartingRow=...&RowCount=...`
- **POST** `/srv.asmx/GetFoldersWithAIPreferences` (form data)
- **SOAP** Action: `http://tempuri.org/GetFoldersWithAIPreferences`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `DomainName` | string | No | Name of a library (e.g. `Finance`). Only the folders of that library are listed. When empty, the folders of every library the caller may see are listed. |
| `StartingRow` | int | No | Zero-based position of the first folder to return. Default `0`. |
| `RowCount` | int | No | Number of folders to return. Default `100` (also when `0` is passed), at most `1000`. |

---

## Response

### Success Response

```xml
<response success="true">
  <Folders TotalCount="238" StartingRow="0">
    <Folder FolderID="1042" Path="/Finance/Reports" />
    <Folder FolderID="1043" Path="/Finance/Reports/2026" />
    <Folder FolderID="2210" Path="/Legal/Contracts" />
  </Folders>
</response>
```

### Error Response

```xml
<response success="false" error="Only the system administrators and library managers can perform this operation." />
```

### Folders Attributes

| Attribute | Description |
|-----------|-------------|
| `TotalCount` | Number of folders in the whole list, not only in this page. |
| `StartingRow` | Zero-based position of the first folder of this page. |

### Folder Attributes

| Attribute | Description |
|-----------|-------------|
| `FolderID` | Id of the folder. |
| `Path` | Full infoRouter path of the folder. |

---

## Required Permissions

Only **administrators** and **library managers** can call this API.

- An administrator gets the folders of every library.
- A library manager gets the folders of the libraries they manage, and is refused when `DomainName` names a library they do not manage.

---

## Paging

The folders are returned in folder ID order. Ask for the next page with `StartingRow` increased by the number of folders received, until `StartingRow` reaches `TotalCount`.

```javascript
const folders = [];
let total = Infinity;
while (folders.length < total) {
  const root = await call('GetFoldersWithAIPreferences', {
    authenticationTicket: ticket,
    DomainName: 'Finance',
    StartingRow: folders.length
  });
  const list = root.querySelector('Folders');
  total = Number(list.getAttribute('TotalCount'));
  const page = [...list.querySelectorAll('Folder')].map(f => f.getAttribute('Path'));
  if (page.length === 0) break;
  folders.push(...page);
}
```

---

## Example

### GET Request

```
GET /srv.asmx/GetFoldersWithAIPreferences
  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
  &DomainName=Finance
HTTP/1.1
```

### POST Request

```
POST /srv.asmx/GetFoldersWithAIPreferences HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301
&DomainName=Finance
&StartingRow=100
&RowCount=100
```

### SOAP Request

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:tns="http://tempuri.org/">
  <soap:Body>
    <tns:GetFoldersWithAIPreferences>
      <tns:AuthenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:AuthenticationTicket>
      <tns:DomainName>Finance</tns:DomainName>
      <tns:StartingRow>0</tns:StartingRow>
      <tns:RowCount>100</tns:RowCount>
    </tns:GetFoldersWithAIPreferences>
  </soap:Body>
</soap:Envelope>
```

---

## Notes

- A folder is listed when at least one of `AutoSummarize`, `AutoDescribe`, `AutoAbstract`, `AutoExtractKeywords`, `AutoOCR`, `AutoClassify` is on, or `ExtractDataPropertySet` names a property set. A folder whose preferences were saved with everything off is not listed.
- The list says where the preferences are on, not whether the work runs: that also requires infoRouter Connect to be configured and licensed on the server.
- The list can change between two pages when preferences are changed in the meantime.

---

## Related APIs

- [GetFolderAIPreferences](GetFolderAIPreferences.md) - Get the AI preferences in effect for a folder
- [SetFolderAIPreferences](SetFolderAIPreferences.md) - Set the AI preferences of a folder

---

## Error Codes

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is missing, expired or unknown |
| `4030` | the caller is neither an administrator nor a library manager, or does not manage the library named |
| `4041` | no library with the name given |
