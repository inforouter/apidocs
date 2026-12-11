---
search:
  exclude: true
---

# SetAuthenticationAndPasswordPolicy API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Updates the authentication and password policy settings by sending a serialized `AuthenticationAndPasswordPolicy` object. This API allows you to configure password complexity rules, expiration policies, and actions that require password re-confirmation.

## Endpoint

```
/api/UIInternals/SetAuthenticationAndPasswordPolicy
```

## Methods

- **GET** `/api/UIInternals/SetAuthenticationAndPasswordPolicy?authenticationTicket=...&settingsXml=...`
- **POST** `/api/UIInternals/SetAuthenticationAndPasswordPolicy` (form data)

> The `settingsXml` value must contain the `AuthenticationAndPasswordPolicy` XML. Always URL-encode the XML when calling the GET endpoint.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Ticket returned by `AuthenticateUser`. The caller must have `UpdateApplicationSettingsAndPolicies` admin permission. |
| `settingsXml` | string | Yes | XML representation of the `AuthenticationAndPasswordPolicy` object. Obtain the current structure via `GetAuthenticationAndPasswordPolicy`, update the desired values, then submit the modified XML here. |

## Response

### Success

```xml
<root success="true" />
```

### Error

```xml
<root success="false" error="[ErrorCode] Error message" />
```

Typical errors:
- `[2730]` when the user is not authenticated
- Admin permission error when the user lacks `UpdateApplicationSettingsAndPolicies` permission
- `Invalid settings XML format` when the payload cannot be deserialized
- The message returned by `UpdateAuthenticationAndPasswordPolicySettings` (for validation failures)

## Required Permissions

- `UpdateApplicationSettingsAndPolicies` admin permission
- Only authenticated administrators can invoke this method

## Example (REST POST)

```
POST /api/UIInternals/SetAuthenticationAndPasswordPolicy HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=6F9C2A...&
settingsXml=%3CAuthenticationAndPasswordPolicy%3E...%3C%2FAuthenticationAndPasswordPolicy%3E
```

## Sample `settingsXml` Payload

```xml
<AuthenticationAndPasswordPolicy>
  <PasswordPolicy>
    <Expires>90</Expires>
    <MinLen>8</MinLen>
    <MustIncludeAlphaNumericCharacters>true</MustIncludeAlphaNumericCharacters>
    <MustIncludeNumericCharacters>true</MustIncludeNumericCharacters>
    <MustIncludeNonAlphaNumericCharacters>true</MustIncludeNonAlphaNumericCharacters>
    <MustNotEqualEmailAddress>true</MustNotEqualEmailAddress>
    <MustNotEqualUserName>true</MustNotEqualUserName>
    <MustNotInCommonPasswordList>true</MustNotInCommonPasswordList>
  </PasswordPolicy>
  <PasswordRePromptActions>
    <DomainDelete>true</DomainDelete>
    <OnDelete>true</OnDelete>
    <UserDelete>true</UserDelete>
    <SecurityApply>true</SecurityApply>
    <OnOwnerChange>true</OnOwnerChange>
    <OnClassify>false</OnClassify>
    <OnReviewTask>false</OnReviewTask>
    <DomainDeleteSeconds>300</DomainDeleteSeconds>
    <OnDeleteSeconds>300</OnDeleteSeconds>
    <UserDeleteSeconds>300</UserDeleteSeconds>
    <SecurityApplySeconds>180</SecurityApplySeconds>
    <OnOwnerChangeSeconds>180</OnOwnerChangeSeconds>
    <OnClassifySeconds>180</OnClassifySeconds>
    <OnReviewTaskSeconds>60</OnReviewTaskSeconds>
  </PasswordRePromptActions>
</AuthenticationAndPasswordPolicy>
```

## AuthenticationAndPasswordPolicy Structure

### PasswordPolicy Properties

| Property | Type | Description |
|----------|------|-------------|
| `Expires` | integer | Password expiration in days (0 = never expires) |
| `MinLen` | short | Minimum password length (1-14 characters) |
| `MustIncludeAlphaNumericCharacters` | boolean | Require alphabetic characters |
| `MustIncludeNumericCharacters` | boolean | Require numeric characters |
| `MustIncludeNonAlphaNumericCharacters` | boolean | Require special characters (!@#$%^&*) |
| `MustNotEqualEmailAddress` | boolean | Password cannot equal user's email |
| `MustNotEqualUserName` | boolean | Password cannot equal username |
| `MustNotInCommonPasswordList` | boolean | Reject common/weak passwords |

### PasswordRePromptActions Properties

| Property | Type | Description |
|----------|------|-------------|
| `DomainDelete` | boolean | Re-prompt password when deleting a domain |
| `OnDelete` | boolean | Re-prompt password when deleting items |
| `UserDelete` | boolean | Re-prompt password when deleting users |
| `SecurityApply` | boolean | Re-prompt password when applying security |
| `OnOwnerChange` | boolean | Re-prompt password when changing ownership |
| `OnClassify` | boolean | Re-prompt password when classifying documents |
| `OnReviewTask` | boolean | Re-prompt password on review tasks |
| `DomainDeleteSeconds` | int | Seconds within which the password must have been presented for deleting a domain. Default 300; kept between 15 and 900 |
| `OnDeleteSeconds` | int | Seconds within which the password must have been presented for deleting or disposing documents/folders. Default 300; kept between 15 and 900 |
| `UserDeleteSeconds` | int | Seconds within which the password must have been presented for deleting users. Default 300; kept between 15 and 900 |
| `SecurityApplySeconds` | int | Seconds within which the password must have been presented for applying security changes. Default 180; kept between 15 and 900 |
| `OnOwnerChangeSeconds` | int | Seconds within which the password must have been presented for changing ownership. Default 180; kept between 15 and 900 |
| `OnClassifySeconds` | int | Seconds within which the password must have been presented for classifying. Default 180; kept between 15 and 900 |
| `OnReviewTaskSeconds` | int | Seconds within which the password must have been presented for a task approval decision. Default 60; kept between 15 and 900 |

A `...Seconds` element left out keeps the time stored for it (before 9.0.325 it was reset to the default).

The switches are enforced by the server: an action that is switched on is refused with error code `4031` unless the caller presented their password within its seconds. See [Actions that ask for the password again](../rules/password-re-prompt.md). A seconds element that is left out is set to its default.

## Usage Guidelines

1. Call `GetAuthenticationAndPasswordPolicy` to retrieve the current settings
2. Modify only the values you need to change; keep the structure intact
3. Validate business rules:
   - Password expiration: 0 or positive integer (days)
   - Minimum length: 1-14 characters
   - At least one complexity requirement should be enabled
4. Submit the updated XML via `SetAuthenticationAndPasswordPolicy`
5. Settings take effect immediately for new password changes

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report.

```javascript
async function call(action, params) {
  const response = await fetch(`/api/UIInternals/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

Takes what `GetAuthenticationAndPasswordPolicy` returns, **once the root element is renamed**. The reader answers
under `<Value>`; this deserializes against `<AuthenticationAndPasswordPolicy>`, so sending the reading back
untouched fails. Read, rename, change what you mean to change, send the whole document back:
anything left out goes back to its default rather than staying as it was.

```javascript
const current = await call('GetAuthenticationAndPasswordPolicy', { authenticationTicket: ticket });

// the reader says <Value>, the writer wants <AuthenticationAndPasswordPolicy>
const settings = current.querySelector('Value');
const renamed = document.createElementNS(null, 'AuthenticationAndPasswordPolicy');
while (settings.firstChild) renamed.appendChild(settings.firstChild);

// ... change what you mean to change ...

await call('SetAuthenticationAndPasswordPolicy', {
  authenticationTicket: ticket,
  settingsXml: new XMLSerializer().serializeToString(renamed)
});
```

## Notes

- **Password Expiration**: Set to `0` to disable password expiration
- **Minimum Length**: Automatically clamped to range 1-14
- **Complexity Requirements**: Multiple requirements can be enabled simultaneously for stronger security
- **Re-Prompt Actions**: Controls which administrative actions require password re-confirmation for security
- **Existing Users**: Changes do not force existing users to change passwords immediately
- **Next Password Change**: New policy applies when users change their passwords
- Settings are stored in the database and automatically refreshed in memory cache
- Audit logging should be handled at the application level

## Security Recommendations

### Strong Password Policy Example
```xml
<PasswordPolicy>
  <Expires>90</Expires>
  <MinLen>12</MinLen>
  <MustIncludeAlphaNumericCharacters>true</MustIncludeAlphaNumericCharacters>
  <MustIncludeNumericCharacters>true</MustIncludeNumericCharacters>
  <MustIncludeNonAlphaNumericCharacters>true</MustIncludeNonAlphaNumericCharacters>
  <MustNotEqualEmailAddress>true</MustNotEqualEmailAddress>
  <MustNotEqualUserName>true</MustNotEqualUserName>
  <MustNotInCommonPasswordList>true</MustNotInCommonPasswordList>
</PasswordPolicy>
```

### Critical Operations Protection
```xml
<PasswordRePromptActions>
  <DomainDelete>true</DomainDelete>
  <OnDelete>true</OnDelete>
  <UserDelete>true</UserDelete>
  <SecurityApply>true</SecurityApply>
  <OnOwnerChange>true</OnOwnerChange>
  <!-- Less critical operations -->
  <OnClassify>false</OnClassify>
  <OnReviewTask>false</OnReviewTask>
  <DomainDeleteSeconds>300</DomainDeleteSeconds>
  <OnDeleteSeconds>300</OnDeleteSeconds>
  <UserDeleteSeconds>300</UserDeleteSeconds>
  <SecurityApplySeconds>180</SecurityApplySeconds>
  <OnOwnerChangeSeconds>180</OnOwnerChangeSeconds>
  <OnClassifySeconds>180</OnClassifySeconds>
  <OnReviewTaskSeconds>60</OnReviewTaskSeconds>
</PasswordRePromptActions>
```

## Related APIs

- `GetAuthenticationAndPasswordPolicy` - Retrieve current policy settings
- `GetSystemBehaviorSettings` - Get login logging and delay settings
- `SetSystemBehaviorSettings` - Update system behavior settings
- `ChangeUserPassword` - Change a user's password
- `CreateUser` - Create new user with password

## Integration Example (C#)

```csharp
using System.Xml.Linq;
using System.Xml.Serialization;

// Get current policy
var getPolicyResponse = await client.GetAuthenticationAndPasswordPolicyAsync(authTicket);
var currentPolicy = DeserializePolicy(getPolicyResponse);

// Modify policy
currentPolicy.PasswordPolicy.Expires = 90;
currentPolicy.PasswordPolicy.MinLen = 12;
currentPolicy.PasswordPolicy.MustIncludeNumericCharacters = true;
currentPolicy.PasswordPolicy.MustIncludeNonAlphaNumericCharacters = true;

// Serialize to XML
var serializer = new XmlSerializer(typeof(AuthenticationAndPasswordPolicy));
string settingsXml;
using (var writer = new StringWriter())
{
    serializer.Serialize(writer, currentPolicy);
    settingsXml = writer.ToString();
}

// Update policy
var updateResponse = await client.SetAuthenticationAndPasswordPolicyAsync(
    authTicket,
    settingsXml
);

if (updateResponse.Root.Attribute("success")?.Value == "true")
{
    Console.WriteLine("Password policy updated successfully");
}
else
{
    var error = updateResponse.Root.Attribute("error")?.Value;
    Console.WriteLine($"Error updating policy: {error}");
}
```

## Version History

- Compatible with infoRouter 8.7 and later
- `AuthenticationAndPasswordPolicy` is serializable for XML transport
- Requires Workflow and Security modules for full functionality

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown |
| `4030` | a caller with no ticket, or one who may not update settings |
| `4000` | `settingsXml` is not well formed, or does not deserialize into the settings document |

