# UploadDocument3 API

**Available in:** infoRouter 8.7 and 9.x

Uploads a new document or creates a new version of an existing document at the specified path using a raw byte array, with both a version comment and a post-upload checkout option. This combines the features of `UploadDocument1` (version comment) and `UploadDocument2` (checkout).

## Endpoint

```
/srv.asmx/UploadDocument3
```

## Methods

- **POST** `/srv.asmx/UploadDocument3` (form data -" recommended for binary content)
- **SOAP** Action: `http://tempuri.org/UploadDocument3`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `path` | string | Yes | Full infoRouter destination path including file name (e.g. `/Finance/Reports/Q1-Report.pdf`). |
| `fileContent` | byte[] | Yes | The raw binary content of the file, encoded as Base64 when sent over HTTP. |
| `versionComment` | string | No | A comment describing this version. Recorded in the version history. |
| `checkout` | bool | Yes | `true` to lock the document immediately after upload. `false` to leave it available for other users. |

---

## Response

### Success Response

```xml
<root success="true" DocumentId="12345" VersionId="1000003" />
```

### Error Response

```xml
<root success="false" error="[901] Session expired or Invalid ticket" />
```

---

## Required Permissions

The calling user must have **write** (upload) permission on the destination folder.

---

## Example

### POST Request

```
POST /srv.asmx/UploadDocument3 HTTP/1.1
Content-Type: multipart/form-data; boundary=----FormBoundary

------FormBoundary
Content-Disposition: form-data; name="authenticationTicket"

3f2504e0-4f89-11d3-9a0c-0305e82c3301
------FormBoundary
Content-Disposition: form-data; name="path"

/Finance/Reports/Q1-2024-Report.pdf
------FormBoundary
Content-Disposition: form-data; name="fileContent"; filename="Q1-2024-Report.pdf"
Content-Type: application/octet-stream

[binary file content]
------FormBoundary
Content-Disposition: form-data; name="versionComment"

Revised revenue figures
------FormBoundary
Content-Disposition: form-data; name="checkout"

true
------FormBoundary--
```

### SOAP Request

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"
               xmlns:tns="http://tempuri.org/">
  <soap:Body>
    <tns:UploadDocument3>
      <tns:authenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:authenticationTicket>
      <tns:path>/Finance/Reports/Q1-2024-Report.pdf</tns:path>
      <tns:fileContent>JVBERi0xLjQ...</tns:fileContent>
      <tns:versionComment>Revised revenue figures</tns:versionComment>
      <tns:checkout>true</tns:checkout>
    </tns:UploadDocument3>
  </soap:Body>
</soap:Envelope>
```

---

## JavaScript

```javascript
// Post anything that carries bytes: a GET takes them in the address, which holds very little.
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
await post('UploadDocument3', {
  Path: '/Finance/Reports/Q1.pdf',
  FileContent: base64(bytes),
  VersionComment: 'Figures corrected after review',
  Checkout: 'true'
});
```

[UploadDocument1](UploadDocument1.md) and [UploadDocument2](UploadDocument2.md) together: a version
comment and the checkout flag. See the note on that flag under `UploadDocument2` - it does not mean
what its name suggests.

### The upload family

Two ways in. Either the bytes travel with the call, or they are staged first and the call names the
handler that holds them.

| Bytes with the call | Staged, by handler | Adds |
|---|---|---|
| [UploadDocument](UploadDocument.md) | [UploadDocumentWithHandler](UploadDocumentWithHandler.md) | nothing |
| [UploadDocument1](UploadDocument1.md) | [UploadDocumentWithHandler1](UploadDocumentWithHandler1.md) | a version comment |
| [UploadDocument2](UploadDocument2.md) | | the `Checkout` flag |
| [UploadDocument3](UploadDocument3.md) | [UploadDocumentWithHandler2](UploadDocumentWithHandler2.md) | a comment, and a checkout flag or a version number |
| [UploadDocument4](UploadDocument4.md) | [UploadDocumentWithHandler3](UploadDocumentWithHandler3.md) | a parameter document |
| | [UploadNewDocumentWidthHandler](UploadNewDocumentWidthHandler.md) | a folder and a name instead of one path |

**Uploading over a document that already exists is a new version, and only whoever holds the checkout
may make one.** Without a checkout the answer is `4092` "this document is not checked out" (`4000` up to 9.0.329). The
`Checkout` flag means *check it out for me if it is not already*: the operation then checks out,
uploads and checks back in, leaving the document free. It does not mean "leave it checked out".

## Notes

- For large files, use the chunked upload approach: `CreateUploadHandler` -' `UploadFileChunk` -' `UploadDocumentWithHandler1` (with version comment).
- Use `UploadDocument4` for additional options (publish option, send emails, custom dates) via an XML parameters string.

---

## Related APIs

- [UploadDocument](UploadDocument.md) - Upload without extra options
- [UploadDocument1](UploadDocument1.md) - Upload with version comment only
- [UploadDocument2](UploadDocument2.md) - Upload with checkout only
- [UploadDocument4](UploadDocument4.md) - Upload with extended XML parameters
- [UploadDocumentWithHandler1](UploadDocumentWithHandler1.md) - Chunked upload with version comment

## The 8.7 parameter form over GET and POST

infoRouter 8.7 took a byte array over GET and POST as one value for each byte, a number from `0` to `255`, the name repeated:

```
FileContent=80&FileContent=75&FileContent=3&FileContent=4...
```

That is what a proxy generated from the WSDL sends (in the `SrvHttpGet` and `SrvHttpPost` ports a byte array is a string array), and it is still taken, beside the single base64 value described on this page. The two cannot be mistaken for one another: the 8.7 form is every value being one to three digits, and a base64 value is four characters or more. A value above `255` is refused with HTTP 400. Over POST the size of the request is the only limit on the number of values; over GET the address holds a few hundred bytes at most, as it did in 8.7. SOAP is not affected. Up to 9.0.338 only the base64 value was taken, and a GET was answered HTTP 415.

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4092` | a document is already at that path and is not checked out. `4000` up to 9.0.329 |
| `4041` | no folder at the parent of the path |
| `4030` | the caller may not add documents there, or the folder rules forbid the file type |
| `HTTP 400` | a required parameter was empty; refused by model binding, so there is no error document |
| `4080` | (REST) the request was still arriving when the `FileUploadTimeOut` time ran out; see GetGeneralAppSettings |

| Error | Description |
|-------|-------------|
| `[900] Authentication failed` | Invalid or missing authentication ticket. |
| `[901] Session expired or Invalid ticket` | The ticket has expired or does not exist. |
| Folder not found | The destination folder in the path does not exist. |
| Access denied | The user does not have upload permission on the destination folder. |
| `SystemError:...` | An unexpected server-side error occurred. |

---