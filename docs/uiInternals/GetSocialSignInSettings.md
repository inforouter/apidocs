---
search:
  exclude: true
---

# GetSocialSignInSettings API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Returns the Google and Microsoft sign-in settings: both providers, a switched-off one included, so that switching one off and on again keeps its values. Administrators only; [SetSocialSignInSettings](SetSocialSignInSettings.md) changes them. Nothing in them is secret: no client secret is used, and the sign-in page gets the public values of a provider that is on from `GetAppInfo`.

## Endpoint

```
/api/UIInternals/GetSocialSignInSettings
```

## Methods

- **GET** `/api/UIInternals/GetSocialSignInSettings?authenticationTicket=...`
- **POST** `/api/UIInternals/GetSocialSignInSettings` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |

## Response

### Success Response
```xml
<response success="true" error="">
  <SocialSignInSettings>
    <Microsoft>
      <Enabled>true</Enabled>
      <ClientId>11111111-2222-3333-4444-555555555555</ClientId>
      <TenantId>aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee</TenantId>
      <Cloud>Commercial</Cloud>
    </Microsoft>
    <Google>
      <Enabled>false</Enabled>
      <ClientId>1234567890-abc.apps.googleusercontent.com</ClientId>
      <Domain>example.com</Domain>
    </Google>
  </SocialSignInSettings>
</response>
```

| Element | Description |
|---------|-------------|
| `Microsoft/Enabled` | Whether the sign-in page offers Microsoft |
| `Microsoft/ClientId` | The Entra application (client) ID |
| `Microsoft/TenantId` | The Entra directory (tenant) ID |
| `Microsoft/Cloud` | `Commercial`, `GCCHigh` or `DoD` |
| `Google/Enabled` | Whether the sign-in page offers Google |
| `Google/ClientId` | The OAuth 2.0 client ID |
| `Google/Domain` | The Google Workspace domain accounts must belong to; empty for any Google account |
| `SettingsProblem` | Only when `config/social-signin-setting.json` could not be read: why. Both providers are then off |

## Error Codes

| `errorCode` | When |
|---:|---|
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4030` | the caller may not change application settings (administrators only) |

## Notes
- [CheckSocialSignInConnection](CheckSocialSignInConnection.md) checks that the server can fetch the provider's signing keys.

- The settings are kept in the application folder's `config/social-signin-setting.json`. [FlushApplicationCache](FlushApplicationCache.md) reads a file edited by hand again.
- A file that switches Microsoft on without a client ID, or with a tenant that is not a directory ID, is read as switched off.
