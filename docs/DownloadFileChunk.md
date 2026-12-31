# DownloadFileChunk API

**Available in:** infoRouter 8.7 and 9.x

Downloads a single chunk of a staged file using an open download handler. Returns the chunk bytes as base64-encoded content inside an XML element, along with metadata about the chunk and the total file. This is the second step in the chunked download workflow.

## Endpoint

```

/srv.asmx/DownloadFileChunk

```

## Methods

- **GET** `/srv.asmx/DownloadFileChunk?authenticationTicket=...&DownloadHandler=...&StartOffset=...&ChunkSize=...`

- **POST** `/srv.asmx/DownloadFileChunk` (form data)

- **SOAP** Action: `http://tempuri.org/DownloadFileChunk`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `DownloadHandler` | string (GUID) | Yes | The handler GUID returned by `GetDownloadHandler`, `GetDownloadHandlerByVersion`, or `DownloadZipWithHandler`. Must be a valid GUID string. |
| `StartOffset` | int over SOAP, long over GET and POST | Yes | Byte offset within the file at which to begin reading, `0` or more. Use `0` for the first chunk. For each subsequent chunk, increment by the previous chunk's `chunklength` value. Equal to the file length: an empty last chunk. Over SOAP it is the 32-bit `int` of the 8.7 WSDL, which reaches 2 GB; a SOAP client that reads a larger file (a large `DownloadZipWithHandler` archive) calls [DownloadFileChunk1](DownloadFileChunk1.md). Over GET and POST a 64-bit number is taken. |
| `ChunkSize` | int | Yes | Maximum number of bytes to read for this chunk, `1` or more. Above 33554432 (32 MB) it is reduced to 32 MB. The bytes returned (`chunklength`) are fewer at the end of the file. |

## Response

### Success Response

The chunk bytes are returned as **base64-encoded text** in the XML element body. File metadata and chunk integrity information are provided as attributes.

```xml

<response success="true"

          filelength="1048576"

          chunklength="65536"

          lastchunk="false"

          chunkCRC32="a3f1c29d">

  JVBERi0xLjQKJeLjz9MKNiAwIG9iag==...

</response>

```

| Attribute | Type | Description |
|-----------|------|-------------|
| `success` | bool | `true` if the chunk was read successfully. |
| `filelength` | int | Total size of the staged file in bytes. Use this to calculate the total number of chunks. |
| `chunklength` | int | Actual number of bytes returned in this chunk. May be less than `ChunkSize` for the final chunk. Always use `chunklength` (not `ChunkSize`) when advancing `StartOffset`. |
| `lastchunk` | bool | `"true"` when this chunk reaches the end of the file (`StartOffset + chunklength >= filelength`). Stop iterating when this is `"true"`. |
| `chunkCRC32` | string | CRC32 checksum of this chunk's bytes. Use to verify chunk integrity after decoding from base64. |
| *(body)* | string | Base64-encoded bytes of the chunk content. |

### Error Response

```xml

<response success="false" error="Error message" />

```

---

## Required Permissions

Any authenticated user may call this API. The download handler must have been created by the same authenticated user's session.

---

## Chunked Download Workflow

1. **`GetDownloadHandler`** (or `GetDownloadHandlerByVersion` / `DownloadZipWithHandler`) -" Prepare the file and obtain a `DownloadHandler` GUID and the total file size.

2. **`DownloadFileChunk`** *(this API)* -" Call repeatedly, advancing `StartOffset` by `chunklength` after each response, until `lastchunk="true"`.

3. **`DeleteDownloadHandler`** -" Clean up the handler and its temporary file.

### Iteration Example

```

// First chunk

StartOffset=0, ChunkSize=65536

-' chunklength=65536, lastchunk="false"

// Second chunk

StartOffset=65536, ChunkSize=65536

-' chunklength=65536, lastchunk="false"

// Final chunk (file size = 180000 bytes)

StartOffset=131072, ChunkSize=65536

-' chunklength=48928, lastchunk="true"  --- stop here

```

Always advance `StartOffset` by `chunklength` (not `ChunkSize`) to correctly handle the shorter final chunk.

---

## Example

### GET Request

```

GET /srv.asmx/DownloadFileChunk

  ?authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301

  &DownloadHandler=a1b2c3d4-e5f6-7890-abcd-ef1234567890

  &StartOffset=0

  &ChunkSize=65536

HTTP/1.1

```

### POST Request

```

POST /srv.asmx/DownloadFileChunk HTTP/1.1

Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301

&DownloadHandler=a1b2c3d4-e5f6-7890-abcd-ef1234567890

&StartOffset=0

&ChunkSize=65536

```

### SOAP Request

```xml

<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/"

               xmlns:tns="http://tempuri.org/">

  <soap:Body>

    <tns:DownloadFileChunk>

      <tns:authenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:authenticationTicket>

      <tns:DownloadHandler>a1b2c3d4-e5f6-7890-abcd-ef1234567890</tns:DownloadHandler>

      <tns:StartOffset>0</tns:StartOffset>

      <tns:ChunkSize>65536</tns:ChunkSize>

    </tns:DownloadFileChunk>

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

Reads one piece of an archive staged by [DownloadZipWithHandler](DownloadZipWithHandler.md).

```javascript
const chunk = await call('DownloadFileChunk', {
  authenticationTicket: ticket,
  DownloadHandler: handler,
  StartOffset: 0,
  ChunkSize: 65536
});

const bytes = Uint8Array.from(atob(chunk.textContent), c => c.charCodeAt(0));

console.log(chunk.getAttribute('filelength'),    // the whole archive
            chunk.getAttribute('chunklength'),   // bytes in this piece
            chunk.getAttribute('chunkCRC32'),    // checksum of this piece
            chunk.getAttribute('lastchunk'));    // "true" when there is no more
```

The chunk is base64 in the element's own text, so `chunklength` counts the bytes it decodes to, not
the characters that carry them. Advance `StartOffset` by `chunklength` each time and stop when
`lastchunk` is `"true"`.

An offset past the end of the archive is `4000`, not an empty last chunk - so a loop that steps past
the end gets an error rather than a quiet stop. A handler that has been deleted, has expired, or was
never a GUID is also `4000`.

## Notes

- The chunk content is **base64-encoded** in the XML body -" decode it before writing to the output file.

- Use `chunklength` (not `ChunkSize`) when advancing `StartOffset` to correctly handle the shorter final chunk and a `ChunkSize` the server reduced.

- From 9.0.318 to 9.0.338 the WSDL declared `StartOffset` a `long`. It is the `int` of 8.7 again, so a client generated from the 8.7 WSDL matches it; a client generated from the WSDL of one of those builds is to be generated again, or pointed at [DownloadFileChunk1](DownloadFileChunk1.md).

- Before 9.0 a final chunk shorter than `ChunkSize` failed, so a file could only be read to the end with a chunk size that divided its length exactly.

- Check `chunkCRC32` after decoding each chunk to verify it was not corrupted in transit.

- Stop iterating when `lastchunk="true"`. Do not make a further call with the next offset.

- Passing a string that is not a valid GUID for `DownloadHandler` returns an error immediately.

- If the handler file has been deleted or expired, an error is returned.

- After all chunks are collected, call `DeleteDownloadHandler` to free the temporary file on the server.

---

## Related APIs

- [DownloadFileChunk1](DownloadFileChunk1.md) - The same read with a 64-bit `StartOffset` over SOAP too

- [GetDownloadHandler](GetDownloadHandler.md) - Prepare a document for chunked download and obtain the handler GUID

- [GetDownloadHandlerByVersion](GetDownloadHandlerByVersion.md) - Prepare a specific document version for chunked download

- [DownloadZipWithHandler](DownloadZipWithHandler.md) - Prepare a zip archive of folders and documents for chunked download

- [DeleteDownloadHandler](DeleteDownloadHandler.md) - Clean up the download handler after all chunks are retrieved

- [UploadFileChunk](UploadFileChunk.md) - Upload counterpart for chunked uploads

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4000` | `StartOffset` is past the end of the file |
| `4000` | `StartOffset` is negative, or `ChunkSize` is `0` or negative |
| `4000` | the handler is unknown, expired or already deleted |
| `4000` | `DownloadHandler` is not a GUID |
| `4010` | the ticket is expired or unknown, or there is no ticket at all |

| Error | Description |
|-------|-------------|
| `[900] Authentication failed` | Invalid or missing authentication ticket. |
| `[901] Session expired or Invalid ticket` | The ticket has expired or does not exist. |
| The download handler is not a handler. | `DownloadHandler` is not a valid GUID string. The message is a translated one; it used to be the untranslated literal `Invalid download handler. (guid)`. |
| Handler not found | The handler file does not exist (deleted or expired). |

---

