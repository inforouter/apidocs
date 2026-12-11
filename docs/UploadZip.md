# UploadZip API

**Available in:** infoRouter 9.0 and later

Imports a ZIP archive as a folder and document structure into the specified folder.

## Endpoint

```
/srv.asmx/UploadZip
```

## Methods

- **POST** `/srv.asmx/UploadZip` (form data)
- **SOAP** Action: `http://tempuri.org/UploadZip`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `folderPath` | string | Yes | Full infoRouter path of the destination folder (e.g. `/Domain/Folder`). The folder must exist |
| `zipContent` | byte[] | Yes | Raw ZIP file bytes; Base64-encoded when sent over HTTP |
| `changedOnly` | bool | Yes | When `true`, a document already in the folder is skipped (a notice in the log) if the uploaded content is the same as its current version. Takes effect with `checkOutCheckIn=true` |
| `checkOutCheckIn` | bool | Yes | When `true`, a document already in the folder is checked out, gets the new version and is checked back in. When `false`, such a document is refused as existing, whatever `changedOnly` says |
| `sendEmail` | bool | Yes | When `true`, email notifications are sent to folder subscribers |

## Response

### Success

```xml
<root success="true">
  <logs>
    <log notice="true"><item>report.docx</item><error>Document successfully published.</error></log>
    <log notice="true"><item>budget.xlsx</item><error>Skipped. No change was detected.</error></log>
  </logs>
</root>
```

`success="true"` means no item was refused. The `<logs>` element can still hold notices, marked
`notice="true"`: a new version of a document that was already in the folder, a file skipped as unchanged
(`changedOnly`), or a document that was imported although a step after it (such as queueing infoRouter
Connect work) failed. The messages are in the user's language.

### Failure

When the ZIP cannot be unpacked, is over the limits (see Notes), or at least one item was refused, `success="false"` is returned. Every refused item has a `<log>` without the `notice` attribute; the other items were imported, and notices can appear beside them:

```xml
<root success="false">
  <logs>
    <log><item>upload.zip</item><error>Unzip operation failed: invalid ZIP format</error></log>
  </logs>
</root>
```

### Error (authentication or folder not found)

```xml
<root success="false" error="[901]Session expired or Invalid ticket" />
```

## Required Permissions

- User must be authenticated.
- Caller must be allowed to add documents or folders to the destination folder. This is checked before the ZIP is
  unpacked; without it the call is refused as a whole with `4030` and nothing is imported or written to the server.
- Each file is then checked again as it is imported (document creation permission, folder rules).
- If the folder rule `DisallowNewDocument` is set, the import will be rejected.

## Example Requests

### Request (POST)

```
POST /srv.asmx/UploadZip HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&folderPath=/MyDomain/Imports&zipContent=<base64-encoded-zip>&changedOnly=true&checkOutCheckIn=true&sendEmail=false
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/UploadZip"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <UploadZip xmlns="http://tempuri.org/">
      <authenticationTicket>abc123</authenticationTicket>
      <folderPath>/MyDomain/Imports</folderPath>
      <zipContent><!-- Base64-encoded ZIP bytes --></zipContent>
      <changedOnly>true</changedOnly>
      <checkOutCheckIn>true</checkOutCheckIn>
      <sendEmail>false</sendEmail>
    </UploadZip>
  </soap:Body>
</soap:Envelope>
```

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, there is no ticket at all, or the ticket is a guest's (anonymous access): a guest imports nothing, whatever the folder grants (since 9.0.325) |
| `4041` | no folder at `folderPath` |
| `4000` | the ZIP is larger than the zip upload size (`ZipUploadMaxSize`); nothing is written or unpacked |
| `4030` | the caller may add neither documents nor folders there (nothing is unpacked), or a file was refused by the folder rules |
| `HTTP 415` | the call was a GET; the content can only be posted |
| `HTTP 400` | a required parameter was empty; refused by model binding, so there is no error document |
| `4080` | (REST) the request was still arriving when the `FileUploadTimeOut` time ran out; see GetGeneralAppSettings |

| Error | Description |
|-------|-------------|
| `[901] Session expired or Invalid ticket` | Invalid or expired authentication ticket |
| Folder not found | The specified `folderPath` does not exist |
| Access denied | Caller lacks document creation permission on the destination folder |
| Unzip operation failed | The uploaded bytes are not a valid ZIP archive |
| Over the limits | More files than `ZipUploadMaxCount`, more than 10 GB unpacked, not enough free disk space, or a name outside the folder; logged under the ZIP's name and nothing is imported |

## JavaScript

```javascript
// Anything carrying bytes is POST-only: a byte[] cannot be bound from a query string, and a GET is
// answered HTTP 415 before the operation runs.
async function post(action, fields) {
  const response = await fetch(`/srv.asmx/${action}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({ authenticationTicket: ticket, ...fields })
  });

  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml').documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}

const base64 = bytes => btoa(String.fromCharCode(...bytes));
```

```javascript
await post('UploadZip', {
  folderPath: '/Finance/Reports',
  zipContent: base64(zipBytes),
  changedOnly: 'false',
  checkOutCheckIn: 'false',
  sendEmail: 'false'
});
```

The archive is unpacked into the folder, keeping the paths inside it - so a zip holding
`reports/Q1.pdf` produces a `reports` folder. `changedOnly` skips entries whose content matches what
is already there, `checkOutCheckIn` checks documents out and back in around each write, and
`sendEmail` notifies subscribers.

**The answer's root element is `<root>`, not the `<response>` almost every other operation returns**,
and what could not be unpacked is listed inside `<logs>`.

## Notes

- Limits (9.0): a ZIP is refused, and nothing in it imported, when it holds more files than the zip upload count
  (`ZipUploadMaxCount`, 100,000 by default), unpacks to more than 10 GB, would leave less than 1 GB free on the
  server's temp drive, or names a file outside the destination folder (`../`). The refusal is a `<log>` under the
  ZIP's name.
- A ZIP file larger than the zip upload size (`ZipUploadMaxSize`, 1 GB by default) is refused with `4000` before it
  is unpacked (9.0.322). Both limits are general
  settings an administrator sets in the Control Panel.
- The ZIP archive's internal folder structure is recreated under the destination folder. Subfolders in the archive become subfolders in infoRouter.
- A document that is already in the folder is updated only with `checkOutCheckIn=true`; otherwise it is refused as existing. `changedOnly=true` then skips it when its content has not changed.
- The following parameters are always applied with system defaults during import: classification level (`NoMarkings`), importance (`0`), retention schedule (`none`), declassify/downgrade dates (`none`).
- The response `<log>` children are emitted for refused items and for notices (`notice="true"`); only the refused ones make `success` `false`.

## Related APIs

- `GetFoldersAndDocuments` — Browse folder contents to find the destination folder ID
- `UploadDocument` — Upload a single document
- `CreateFolder` — Create a subfolder manually before importing
