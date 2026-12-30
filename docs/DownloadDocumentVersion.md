# DownloadDocumentVersion API

**Available in:** infoRouter 8.7 and 9.x

Downloads a specific version of a document and returns its content as a raw byte array. Use this when you need a particular historical version rather than the latest. For large files, use the chunked download workflow (`GetDownloadHandlerByVersion` -' `DownloadFileChunk` -' `DeleteDownloadHandler`) instead.

## Endpoint

```

/srv.asmx/DownloadDocumentVersion

```

## Methods

- **GET** `/srv.asmx/DownloadDocumentVersion?authenticationTicket=...&Path=...&VersionNumber=...`

- **POST** `/srv.asmx/DownloadDocumentVersion` (form data)

- **SOAP** Action: `http://tempuri.org/DownloadDocumentVersion`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `Path` | string | Yes | Full infoRouter path of the document (e.g. `/MyLibrary/Reports/Report.pdf`). |
| `VersionNumber` | int | Yes | Version to download, or `0` for the published one. A small number (`1`, `2`, `3`) is multiplied by 1,000,000 internally, which makes it a **major** version - not the second or third version of the document. Use the numbers `GetDocumentVersions` reports. |

## Response

### Success Response

The response body contains the raw binary content of the specified document version.

- **REST (GET/POST)**: Returns `application/json` - a JSON **string** holding the content as base64,
  not raw bytes. `await response.json()` gives the base64; decode it before use.

- **SOAP**: Returns a `base64`-encoded byte array within the SOAP response envelope.

### Error Response

On any error (authentication failure, document not found, version not found, offline document, or download failure), an **empty byte array** is returned. There is no XML error message. The caller must check whether the returned byte array is empty to detect failure.

---

## Required Permissions

Any authenticated user with read access to the document may call this API.

---

## Example

### GET Request

```

GET /srv.asmx/DownloadDocumentVersion

  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301

  &Path=/MyLibrary/Reports/Report.pdf

  &VersionNumber=3000000

HTTP/1.1

```

### POST Request

```

POST /srv.asmx/DownloadDocumentVersion HTTP/1.1

Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301

&Path=/MyLibrary/Reports/Report.pdf

&VersionNumber=3000000

```

### SOAP Request

```xml

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"

               xmlns:tns="http://tempuri.org/">

  <soap:Body>

    <tns:DownloadDocumentVersion>

      <tns:authenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:authenticationTicket>

      <tns:Path>/MyLibrary/Reports/Report.pdf</tns:Path>

      <tns:VersionNumber>3000000</tns:VersionNumber>

    </tns:DownloadDocumentVersion>

  </soap:Body>

</soap:Envelope>

```

### SOAP Response (success)

```xml

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">

  <soap:Body>

    <DownloadDocumentVersionResponse xmlns="http://tempuri.org/">

      <DownloadDocumentVersionResult>JVBERi0xLjQK...</DownloadDocumentVersionResult>

    </DownloadDocumentVersionResponse>

  </soap:Body>

</soap:Envelope>

```

---

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report.

```javascript
async function call(action, params) {
  const response = await fetch(`/srv.asmx/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

**The download operations do not answer XML, and over REST they do not answer raw bytes either.**
They are declared to return `byte[]`, and the REST stack serialises that as `application/json`: the
body is a JSON string whose contents are base64. Decode it before writing anything to disk.

```javascript
async function download(action, params) {
  const response = await fetch(`/srv.asmx/${action}?${new URLSearchParams(params)}`);
  const base64 = await response.json();            // a JSON string, not an object

  if (base64 === '') throw new Error('empty - see below');

  return Uint8Array.from(atob(base64), c => c.charCodeAt(0));
}
```

**A failure is reported on the HTTP response.** The body of a byte-returning operation has no room
for an error document, so it is still the empty answer - but the REST response carries the HTTP
status the error code bands to (`404` for a missing document, `403` for a refusal, and so on) and
two headers beside it:

| Header | What it holds |
|---|---|
| `X-InfoRouter-ErrorCode` | the infoRouter error code, e.g. `4041` |
| `X-InfoRouter-Error` | the message, as one line of ASCII |

Until 9.0 every failure was `""` with HTTP 200 and nothing else, so a document that is not there, a
path naming a folder, a version nobody has, a refusal and a file that really is empty were all the
same answer. A SOAP caller still gets the empty array and no status: there is nowhere in a SOAP
envelope to put one.

```javascript
const bytes = await download('DownloadDocumentVersion', {
  authenticationTicket: ticket,
  Path: '/Finance/Reports/Q1.pdf',
  VersionNumber: 1000000        // 0 means the published version
});
```

`VersionNumber` is in the large-integer scheme - version 1 is `1000000` - and `0` means whichever
version is published. A version number nothing uses comes back as the empty string like any other
failure.

## The 8.7 answer form over GET and POST

infoRouter 8.7 answered a byte array over GET and POST as an XML element, and a client written for it still gets that:

```xml
<?xml version="1.0" encoding="utf-8"?>
<base64Binary xmlns="http://tempuri.org/">JVBERi0xLjQK...</base64Binary>
```

Which form is answered goes by the request's `Accept` header:

| `Accept` header | Answer |
|---|---|
| none at all | the `base64Binary` element, `text/xml` |
| names XML and not JSON (`text/xml`, `application/xml`) | the `base64Binary` element, `text/xml` |
| anything else, `*/*` included, or one that names JSON | the JSON string, `application/json` |

A browser always sends an `Accept` header (`*/*` from `fetch`), so the JSON string described on this page is what it gets. A proxy generated from the WSDL (the `SrvHttpGet` and `SrvHttpPost` ports) sends none, and gets the element the WSDL describes. A client of another kind that sends no `Accept` header and wants the JSON string sends `Accept: application/json`.

A failure in the 8.7 form is what it was in 8.7: HTTP 200 and the empty element, `<base64Binary xmlns="http://tempuri.org/" />`, which a client reads as an empty array. The `X-InfoRouter-ErrorCode` / `X-InfoRouter-Error` headers still say why. The JSON form keeps the HTTP status described on this page. SOAP is not affected. Up to 9.0.338 every caller was answered the JSON string.

## Notes

- A version number below 1,000,000 is multiplied by 1,000,000 before the lookup, so `2` means major version 2 rather than the document's second version. infoRouter packs a major, a minor and a revision into one integer as `major * 1000000 + minor * 1000 + revision`. The first version of a document is `1000000` and the second is `1000001`; `2000000` is major version 2, not the second version. Values between `1` and `999,999` are rejected. Use `GetDocumentVersions` to read the numbers a document actually has rather than computing them.

- If the document is in **Offline** state, an empty byte array is returned.

- On any error, the response is an **empty byte array** with no accompanying error message. Use `GetDocumentVersions` to verify the version exists before downloading if you need explicit error details.

- To download the latest version without specifying a version number, use `DownloadDocument`.

- For large files, prefer the chunked download workflow to avoid memory and timeout issues: `GetDownloadHandlerByVersion` -' `DownloadFileChunk` -' `DeleteDownloadHandler`.

---

## Related APIs

- [DownloadDocument](DownloadDocument.md) - Download the latest version of a document

- [GetDocumentVersions](GetDocumentVersions.md) - List all versions of a document (use to retrieve valid VersionNumber values)

- [GetDownloadHandlerByVersion](GetDownloadHandlerByVersion.md) - Prepare a specific document version for chunked download

- [DownloadFileChunk](DownloadFileChunk.md) - Download a chunk of a file using a handler

- [DeleteDownloadHandler](DeleteDownloadHandler.md) - Clean up a download handler after use

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4041` | no document at that path, or no version of it carries that number |
| `4030` | the caller may not read it |
| `4010` | the ticket is expired or unknown |

All of them on the HTTP response rather than in the body; see above.

| Condition | Result |
|-----------|--------|
| Invalid or missing authentication ticket | Empty byte array returned |
| Document not found at the specified path | Empty byte array returned |
| Version not found | Empty byte array returned |
| Document is in Offline state | Empty byte array returned |
| Download failure | Empty byte array returned |

---

