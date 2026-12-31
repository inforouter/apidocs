# UploadFileChunk API

**Available in:** infoRouter 8.7 and 9.x

Uploads a single binary chunk to a server-side upload handler as part of a chunked large-file upload workflow. Each chunk is verified against its CRC32 checksum before being appended. When `lastChunk=true`, the handler is marked as complete and ready for finalization.

## Endpoint

```
/srv.asmx/UploadFileChunk
```

## Methods

- **POST** `/srv.asmx/UploadFileChunk` (form data -" recommended for binary content)
- **SOAP** Action: `http://tempuri.org/UploadFileChunk`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `uploadHandler` | string (GUID) | Yes | The upload handler GUID returned by `CreateUploadHandler`. |
| `fileChunk` | byte[] | Yes | The binary chunk data, encoded as Base64 when sent over HTTP. The recommended chunk size is returned by `CreateUploadHandler` (256 KB minimum, 32 MB maximum). |
| `chunkHEXCRC` | string | Yes | The CRC32 checksum of this chunk, expressed as a hexadecimal string (e.g. `A3F2B1C0`). The server verifies the checksum before appending the chunk. |
| `lastChunk` | bool | Yes | `true` if this is the final chunk of the file. `false` for all intermediate chunks. Setting `true` marks the handler as ready for finalization. |

---

## Chunked Upload Workflow

```
1. CreateUploadHandler  -' returns UploadHandler GUID + recommended ChunkSize
2. UploadFileChunk      -' upload chunk 1 (lastChunk=false)
3. UploadFileChunk      -' upload chunk 2 (lastChunk=false)
   ...
N. UploadFileChunk      -' upload last chunk (lastChunk=true)
N+1. UploadDocumentWithHandler[X] -' finalize and create the document
```

---

## Response

### Success Response (non-final chunk)

```xml
<root success="true" tryagain="false" />
```

### Success Response (final chunk)

```xml
<root success="true" tryagain="false" />
```

### Checksum Mismatch (retry this chunk)

```xml
<root success="true" tryagain="true" />
```

> When `tryagain="true"` is returned, the chunk was NOT appended -" resend the same chunk.

### Error Response

```xml
<root success="false" errorCode="4000" error="The upload handler is not a handler. It is the GUID CreateUploadHandler answered with." />
```

---

## Required Permissions

The calling user must be authenticated. The handler must have been created by the same authenticated session.

---

## Example

### POST Request (chunk upload)

```
POST /srv.asmx/UploadFileChunk HTTP/1.1
Content-Type: multipart/form-data; boundary=----FormBoundary

------FormBoundary
Content-Disposition: form-data; name="authenticationTicket"

3f2504e0-4f89-11d3-9a0c-0305e82c3301
------FormBoundary
Content-Disposition: form-data; name="uploadHandler"

a1b2c3d4-e5f6-7890-abcd-ef1234567890
------FormBoundary
Content-Disposition: form-data; name="fileChunk"; filename="chunk"
Content-Type: application/octet-stream

[binary chunk bytes]
------FormBoundary
Content-Disposition: form-data; name="chunkHEXCRC"

A3F2B1C0
------FormBoundary
Content-Disposition: form-data; name="lastChunk"

false
------FormBoundary--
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

### Staging content

```javascript
// 1. open a handler and read back the chunk size the server chose
const opened = await call('CreateUploadHandler', {
  authenticationTicket: ticket, PreferedChunkSize: 1048576
});
const handler = opened.getAttribute('UploadHandler');
const chunkSize = Number(opened.getAttribute('ChunkSize'));

// 2. send the file a chunk at a time, each with its own CRC32
for (let offset = 0; offset < bytes.length; offset += chunkSize) {
  const chunk = bytes.slice(offset, offset + chunkSize);
  const last = offset + chunkSize >= bytes.length;

  let sent = await post('UploadFileChunk', {
    UploadHandler: handler,
    FileChunk: base64(chunk),
    ChunkHEXCRC: crc32Hex(chunk),        // uppercase hex, no padding
    LastChunk: String(last)
  });

  // a checksum mismatch asks for that chunk again rather than for the whole upload
  while (sent.getAttribute('tryagain') === 'true') {
    sent = await post('UploadFileChunk', { /* the same chunk */ });
  }
}

// 3. commit it - this consumes the handler
await call('UploadDocumentWithHandler', {
  authenticationTicket: ticket, Path: '/Finance/Reports/Q1.pdf', UploadHandler: handler
});
```

**A handler is consumed by the call that commits it.** Committing the same handler twice is `4000`
"upload handler cannot be found". Abandon one that is no longer wanted with
[DeleteUploadHandler](DeleteUploadHandler.md).

The answer carries `tryagain`, and on the last chunk `filehexcrc` - the checksum of the whole staged
file, for a client that wants to check it before committing. `ChunkHEXCRC` is CRC-32 in hex, computed
over the chunk's raw bytes rather than over its base64. The server compares it as a number: upper or lower
case, with or without leading zeros (`A1B2C3` and `00a1b2c3` are the same). Before 9.0.325 it compared the
text, so eight padded digits were refused with `tryagain` whenever the CRC began with a zero. `filehexcrc`
is written in uppercase with no padding.

## Notes

- Once the last chunk has arrived the upload is finished (9.0). If the answer to the last chunk was lost, send the same last chunk again: it is answered with the same `filehexcrc` and not appended a second time. Any other chunk on a finished upload is refused with `4000`. A chunk before the last cannot be told from the next one, so resend one only when the server answered `tryagain="true"`.
- An upload may grow to the larger of the document size limit (`UploadSettings/DocumentMaxSize`) and the zip upload size (`ZipUploadMaxSize`), because the server cannot tell yet whether it will be a document or a ZIP (9.0.322). A chunk that would take it further is refused with `4000`, and the upload is cancelled: its file is deleted, so later chunks on the handler are refused too. Both limits are general settings an administrator sets in the Control Panel.
- Always check the `tryagain` attribute in the response. If `tryagain="true"`, the chunk checksum did not match -" resend the same chunk without advancing.
- The recommended chunk size is returned by `CreateUploadHandler` and is between 256 KB and 32 MB.
- Chunk sizes below 256 KB are automatically raised to 256 KB by the server.
- CRC32 is computed over the raw binary chunk bytes before Base64 encoding.

---

## Related APIs

- [CreateUploadHandler](CreateUploadHandler.md) - Create the upload handler before calling this API
- [UploadDocumentWithHandler](UploadDocumentWithHandler.md) - Finalize the upload after all chunks are sent
- [UploadDocumentWithHandler3](UploadDocumentWithHandler3.md) - Finalize with XML parameters
- [DeleteUploadHandler](DeleteUploadHandler.md) - Discard the handler without creating a document
- [DownloadFileChunk](DownloadFileChunk.md) - Download a file in chunks

## The 8.7 parameter form over GET and POST

infoRouter 8.7 took a byte array over GET and POST as one value for each byte, a number from `0` to `255`, the name repeated:

```
FileChunk=80&FileChunk=75&FileChunk=3&FileChunk=4...
```

That is what a proxy generated from the WSDL sends (in the `SrvHttpGet` and `SrvHttpPost` ports a byte array is a string array), and it is still taken, beside the single base64 value described on this page. The two cannot be mistaken for one another: the 8.7 form is every value being one to three digits, and a base64 value is four characters or more. A value above `255` is refused with HTTP 400. Over POST the size of the request is the only limit on the number of values; over GET the address holds a few hundred bytes at most, as it did in 8.7. SOAP is not affected. Up to 9.0.338 only the base64 value was taken, and a GET was answered HTTP 415.

---

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4000` | the upload handler is unknown, expired, or has already been committed |
| `4000` | the upload is already finished (its last chunk arrived) and this is not the same last chunk again |
| `4000` | the chunk would take the upload past the larger of `DocumentMaxSize` and `ZipUploadMaxSize`; the upload is cancelled and its file deleted |
| `none` | a checksum mismatch is `success="false"` with `tryagain="true"`, meaning send that chunk again |
| `HTTP 400` | a required parameter was empty; refused by model binding, so there is no error document |
| `4080` | (REST) the request was still arriving when the `FileUploadTimeOut` time ran out; see GetGeneralAppSettings |

| Error | Description |
|-------|-------------|
| `[900] Authentication failed` | Invalid or missing authentication ticket. |
| `[901] Session expired or Invalid ticket` | The ticket has expired or does not exist. |
| The upload handler is not a handler. | The value is not a valid GUID. The message is a translated one; it used to be the untranslated literal `Invalid upload handler.`. |
| Handler not found / expired | The handler file does not exist -" it may have expired or been deleted. |
| `tryagain="true"` | Chunk checksum mismatch -" resend the chunk. |
| `SystemError:...` | An unexpected server-side error occurred. |

---