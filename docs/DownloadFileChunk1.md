# DownloadFileChunk1 API

**Available in:** infoRouter 9.0 and later

Downloads a single chunk of a staged file, exactly as [DownloadFileChunk](DownloadFileChunk.md) does, with a 64-bit `StartOffset` over SOAP too. `DownloadFileChunk` keeps the 32-bit `StartOffset` of the 8.7 WSDL, which reaches 2 GB; a SOAP client that reads a larger file (a large `DownloadZipWithHandler` archive) calls this operation.

## Endpoint

```
/srv.asmx/DownloadFileChunk1
```

## Methods

- **GET** `/srv.asmx/DownloadFileChunk1?authenticationTicket=...&DownloadHandler=...&StartOffset=...&ChunkSize=...`
- **POST** `/srv.asmx/DownloadFileChunk1` (form data)
- **SOAP** Action: `http://tempuri.org/DownloadFileChunk1`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `DownloadHandler` | string (GUID) | Yes | The handler GUID returned by `GetDownloadHandler`, `GetDownloadHandlerByVersion`, or `DownloadZipWithHandler`. |
| `StartOffset` | long | Yes | Byte offset within the file at which to begin reading, `0` or more. Use `0` for the first chunk, then advance by the previous chunk's `chunklength`. Equal to the file length: an empty last chunk. |
| `ChunkSize` | int | Yes | Maximum number of bytes to read for this chunk, `1` or more. Above 33554432 (32 MB) it is reduced to 32 MB. The bytes returned (`chunklength`) are fewer at the end of the file. |

## Response

### Success Response

```xml
<response success="true" filelength="3221225472" chunklength="65536" lastchunk="false" chunkCRC32="a3f1c29d">JVBERi0xLjQKJeLjz9MKNiAwIG9iag==...</response>
```

The attributes and the base64 body are those of [DownloadFileChunk](DownloadFileChunk.md).

### Error Response

```xml
<response success="false" error="Error message" errorCode="4000" />
```

## Required Permissions

Any authenticated user may call this API. The download handler must have been created by the same authenticated user's session.

## Example

### Request (POST)

```
POST /srv.asmx/DownloadFileChunk1 HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&DownloadHandler=a1b2c3d4-e5f6-7890-abcd-ef1234567890&StartOffset=3000000000&ChunkSize=65536
```

### SOAP Request

```xml
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tns="http://tempuri.org/">
  <soap:Body>
    <tns:DownloadFileChunk1>
      <tns:AuthenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</tns:AuthenticationTicket>
      <tns:DownloadHandler>a1b2c3d4-e5f6-7890-abcd-ef1234567890</tns:DownloadHandler>
      <tns:StartOffset>3000000000</tns:StartOffset>
      <tns:ChunkSize>65536</tns:ChunkSize>
    </tns:DownloadFileChunk1>
  </soap:Body>
</soap:Envelope>
```

## Notes

- Over GET and POST `DownloadFileChunk` takes a 64-bit `StartOffset` as well; the two operations differ only over SOAP.
- Advance `StartOffset` by `chunklength` (not `ChunkSize`) and stop when `lastchunk="true"`.
- After the last chunk, call `DeleteDownloadHandler` to free the temporary file on the server.

## Related APIs

- [DownloadFileChunk](DownloadFileChunk.md) - The 8.7 operation, with a 32-bit `StartOffset` over SOAP
- [GetDownloadHandler](GetDownloadHandler.md) - Prepare a document for chunked download and obtain the handler GUID
- [GetDownloadHandlerByVersion](GetDownloadHandlerByVersion.md) - Prepare a specific document version for chunked download
- [DownloadZipWithHandler](DownloadZipWithHandler.md) - Prepare a zip archive of folders and documents for chunked download
- [DeleteDownloadHandler](DeleteDownloadHandler.md) - Clean up the download handler after all chunks are retrieved

## Error Codes

| `errorCode` | When |
|---:|---|
| `4000` | `StartOffset` is past the end of the file |
| `4000` | `StartOffset` is negative, or `ChunkSize` is `0` or negative |
| `4000` | the handler is unknown, expired or already deleted, or `DownloadHandler` is not a GUID |
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
