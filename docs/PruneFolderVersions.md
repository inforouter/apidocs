# PruneFolderVersions API

**Available in:** infoRouter 9.0 and later

Deletes old versions of every document in a folder, and in its subfolders when asked, retaining the N most recent published and M most recent unpublished versions of each document. It is [PruneDocumentVersions](PruneDocumentVersions.md) for a whole folder: one call, and a log of the documents that were refused.

## Endpoint

```
/srv.asmx/PruneFolderVersions
```

## Methods

- **GET** `/srv.asmx/PruneFolderVersions?authenticationTicket=...&folderPath=...&keepPublished=...&keepUnpublished=...&includeSubFolders=...`
- **POST** `/srv.asmx/PruneFolderVersions` (form data)
- **SOAP** Action: `http://tempuri.org/PruneFolderVersions`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `folderPath` | string | Yes | Full infoRouter path of the folder (e.g. `/Finance/Reports`). A library is named by its root, `/Finance`. |
| `keepPublished` | integer | Yes | Number of most recent published versions to retain in each document, the current published version included. Must be 1 or greater. |
| `keepUnpublished` | integer | Yes | Number of most recent unpublished versions to retain in each document. Must be 0 or greater. |
| `includeSubFolders` | boolean | Yes | `true` prunes the documents of the subfolders as well, at every depth. `false` prunes only the documents directly in the folder. |

## Response

### Every document was pruned

```xml
<response success="true" error="" />
```

A folder with no documents, and documents with nothing to remove, answer the same.

### Some documents were refused

The answer is MultiStatus, `2070`, with one `<log>` entry per refused item. `<item>` is the path of the document, or of a subfolder that could not be entered; `<error>` says why. **Everything not in the log was pruned.**

```xml
<response success="false" error="MultiStatus" errorCode="2070">
  <log>
    <item>/Finance/Reports/Q1Summary.pdf</item>
    <error>Insufficient rights.
Given permission: Read
Required permission: Change</error>
  </log>
  <log>
    <item>/Finance/Reports/2025/Budget.xlsx</item>
    <error>...</error>
  </log>
</response>
```

### Nothing was done

```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4030" />
```

## Required Permissions

- **The folder:** the caller must be able to list `folderPath`. If not, the call is refused with `4030` and nothing is pruned.
- **Each document:** the library's **Folder Prune** policy is asked for every document, since the owner and the access list differ from one document to the next. With the default policy that is the document's owner, a library manager, or a user with the Change right on the document. A library can change who its policy lets through (action `FolderPrune` in [GetDomainPolicies](GetDomainPolicies.md)), and the call follows it.
- **A document the policy refuses** keeps all its versions and is named in the log. The other documents are pruned.
- **A subfolder the caller may not list** is named in the log and not entered: nothing below it is pruned or named.
- **Anonymous users** cannot prune.

## Pruning Rules

The rules are those of [PruneDocumentVersions](PruneDocumentVersions.md), applied to each document:

- Only versions below the published version are looked at. A document with no published version is pruned below its latest version.
- Approved versions are never deleted. They count towards the number kept.
- A document in a workflow is refused and named in the log.

## Example

### Request (POST)

Keep the current published version only, in a folder and everything below it:

```
POST /srv.asmx/PruneFolderVersions HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=3f2504e0-4f89-11d3-9a0c-0305e82c3301&folderPath=/Finance/Reports&keepPublished=1&keepUnpublished=0&includeSubFolders=true
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/PruneFolderVersions"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <PruneFolderVersions xmlns="http://tempuri.org/">
      <authenticationTicket>3f2504e0-4f89-11d3-9a0c-0305e82c3301</authenticationTicket>
      <folderPath>/Finance/Reports</folderPath>
      <keepPublished>1</keepPublished>
      <keepUnpublished>0</keepUnpublished>
      <includeSubFolders>true</includeSubFolders>
    </PruneFolderVersions>
  </soap:Body>
</soap:Envelope>
```

## Notes

- This operation is **irreversible**. Deleted versions cannot be recovered.
- **It does not stop at a refusal.** A caller that needs every document pruned reads the log and deals with the items in it; calling again prunes only what is still there to prune.
- **The whole folder is pruned inside the one request.** A large tree takes time; allow for it in the client's timeout.
- Version deletions are written to each document's history as the library's policy logging says, as with PruneDocumentVersions.

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4000` | `keepPublished` is less than 1, or `keepUnpublished` is less than 0 |
| `4041` | no folder at that path - including a document path, and a folder the caller cannot reach |
| `4030` | the caller may not list the folder |
| `2070` | MultiStatus: some documents or subfolders were refused; they are in the log and the rest were pruned |
| `HTTP 400` | a required parameter was empty; refused by model binding, so there is no error document |

## Related APIs

- [PruneDocumentVersions](PruneDocumentVersions.md) - Prune the versions of one document
- [GetDocumentVersions](GetDocumentVersions.md) - Get the complete version history for a document
- [GetDomainPolicies](GetDomainPolicies.md) - Read a library's policies, Folder Prune among them
