---
search:
  exclude: true
---

# SetSocialSignInSettings API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Replaces one provider's Google or Microsoft sign-in settings and applies them at once, without a restart. Answers both providers as saved, as [GetSocialSignInSettings](GetSocialSignInSettings.md) does. Administrators only.

## Endpoint

```
/api/UIInternals/SetSocialSignInSettings
```

## Methods

- **GET** `/api/UIInternals/SetSocialSignInSettings?authenticationTicket=...&provider=...&enabled=...`
- **POST** `/api/UIInternals/SetSocialSignInSettings` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `provider` | string | Yes | `Microsoft` or `Google` |
| `enabled` | boolean | No | `true` to offer the provider on the sign-in page. Default `false` |
| `clientId` | string | When enabled | Microsoft: the Entra application (client) ID. Google: the OAuth 2.0 client ID |
| `tenantId` | string | Microsoft, when enabled | The Entra directory (tenant) ID, a GUID. `common`, `organizations`, `consumers` and domain names are refused: only a fixed directory makes matching users by address safe |
| `cloud` | string | No | Microsoft: `Commercial` (empty: Commercial), `GCCHigh` or `DoD`, without regard to case |
| `domain` | string | No | Google: the Google Workspace domain accounts must belong to. Empty: any Google account with a verified address |

**The provider's record is replaced whole:** a value left out is empty (a cloud left out is `Commercial`). Send what [GetSocialSignInSettings](GetSocialSignInSettings.md) returned for what is not changed. The other provider is not touched. A provider switched off keeps the values sent with it.

## Response

### Success Response
```xml
<response success="true" error="">
  <SocialSignInSettings>
    <Microsoft>
      <Enabled>true</Enabled>
      <ClientId>11111111-2222-3333-4444-555555555555</ClientId>
      <TenantId>aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee</TenantId>
      <Cloud>GCCHigh</Cloud>
    </Microsoft>
    <Google>
      <Enabled>false</Enabled>
      <ClientId />
      <Domain />
    </Google>
  </SocialSignInSettings>
</response>
```

## Error Codes

| `errorCode` | When |
|---:|---|
| `4000` | `provider` is neither Microsoft nor Google; a provider switched on without a client ID; Microsoft with a tenant that is not a directory ID; an unknown cloud. Nothing is saved |
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4030` | the caller may not change application settings (administrators only) |

## Notes
- [CheckSocialSignInConnection](CheckSocialSignInConnection.md) checks that the server can fetch the provider's signing keys.

- Saved to the application folder's `config/social-signin-setting.json`.
- What the sign-in page reads changes at once: `GetAppInfo`'s `socialSignIn` carries, for a provider that is on, `enabled`, `clientId` and, for Microsoft, `tenantId` and `cloud` (`commercial`, `gcchigh`, `dod`), for Google `domain` when one is set. A provider that is off is `{ "enabled": false }`.
- Sign-in itself: [AuthenticateWithMicrosoft](../AuthenticateWithMicrosoft.md), [AuthenticateWithGoogle](../AuthenticateWithGoogle.md).
