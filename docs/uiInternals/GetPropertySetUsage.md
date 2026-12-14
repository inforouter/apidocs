---
search:
  exclude: true
---

# GetPropertySetUsage API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Counts the documents, folders and users a property set is applied to, or that have a value in one of its fields.

[DeletePropertySetDefinition](../DeletePropertySetDefinition.md) and [DeletePropertySetField](../DeletePropertySetField.md) delete those values for good and do not ask first. Call this before either one, and show the user what would be lost.

## Endpoint

```
/api/UIInternals/GetPropertySetUsage
```

## Methods

- **GET** `/api/UIInternals/GetPropertySetUsage?authenticationTicket=...&propertySetName=...&fieldName=...`
- **POST** `/api/UIInternals/GetPropertySetUsage` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser`. |
| `propertySetName` | string | Yes | Name of the property set. |
| `fieldName` | string | No | A field of the set, in any case. Only items with a value in it are counted. Empty counts every item the set is applied to. |

## Response

### Success Response

```xml
<response success="true" error="">
  <PropertySetUsage PropertySetName="PROJECTMETADATA" FieldName="STATUS" Documents="1240" Folders="35" Users="0" />
</response>
```

| Attribute | Description |
|-----------|-------------|
| `PropertySetName` | The property set. |
| `FieldName` | The field counted, in upper case; empty when the whole set was counted. |
| `Documents` | Documents counted. |
| `Folders` | Folders counted. |
| `Users` | Users counted. |

### Error Response

```xml
<response success="false" error="[ErrorCode] Error message" />
```

## Required Permissions

System administrators only, as for the two deletes.

## Example

### Request (POST)

```
POST /api/UIInternals/GetPropertySetUsage HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&propertySetName=ProjectMetadata&fieldName=STATUS
```

## Notes

- An item counts once, however many rows of the set it has.
- An empty text is not a value. In a Boolean field, a stored "no" is one.
- Items in the recycle bin keep their values and are counted.
- The counts are those of the moment; nothing is locked until the delete.

## Related APIs

- [DeletePropertySetDefinition](../DeletePropertySetDefinition.md) - Delete a property set and all its values
- [DeletePropertySetField](../DeletePropertySetField.md) - Delete a field and all its values

## Error Codes

| `errorCode` | When |
|---:|---|
| `4010` | The ticket is expired or unknown |
| `4030` | The caller is not a system administrator |
| `4041` | No property set by that name, or the set has no such field |
| `HTTP 400` | `propertySetName` was left out or empty; refused by model binding, so there is no error document |
