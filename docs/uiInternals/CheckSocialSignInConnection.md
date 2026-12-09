---
search:
  exclude: true
---

# CheckSocialSignInConnection API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

The settings page's **Check connection** for Google or Microsoft sign-in: the server fetches the provider's signing keys now and says whether it could, and if not why. Every sign-in with the provider needs them, and only the server fetches them, so a proxy or firewall that keeps it from the provider shows here and nowhere else before people try to sign in. Administrators only.

## Endpoint

```
/api/UIInternals/CheckSocialSignInConnection
```

## Methods

- **GET** `/api/UIInternals/CheckSocialSignInConnection?authenticationTicket=...&provider=...`
- **POST** `/api/UIInternals/CheckSocialSignInConnection` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `provider` | string | Yes | `Microsoft` or `Google` |
| `tenantId` | string | No | Microsoft: the directory (tenant) ID to check, so the form can be checked before it is saved. Empty: the saved one |
| `cloud` | string | No | Microsoft: `Commercial`, `GCCHigh` or `DoD`. Empty: the saved one |

## Response

The check ran: `success="true"`, whether or not the server got through. `Connected` says how it went.

### Connected
```xml
<response success="true" error="">
  <SocialSignInConnection>
    <Provider>Microsoft</Provider>
    <Connected>true</Connected>
    <MetadataAddress>https://login.microsoftonline.com/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee/v2.0/.well-known/openid-configuration</MetadataAddress>
    <ExpectedIssuer>https://login.microsoftonline.com/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee/v2.0</ExpectedIssuer>
    <Issuer>https://login.microsoftonline.com/aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee/v2.0</Issuer>
    <SigningKeyCount>6</SigningKeyCount>
    <Problem></Problem>
    <Detail></Detail>
  </SocialSignInConnection>
</response>
```

### Not connected
```xml
<response success="true" error="">
  <SocialSignInConnection>
    <Provider>Microsoft</Provider>
    <Connected>false</Connected>
    <MetadataAddress>https://login.microsoftonline.com/11111111-2222-3333-4444-555555555555/v2.0/.well-known/openid-configuration</MetadataAddress>
    <ExpectedIssuer>https://login.microsoftonline.com/11111111-2222-3333-4444-555555555555/v2.0</ExpectedIssuer>
    <Issuer></Issuer>
    <SigningKeyCount>0</SigningKeyCount>
    <Problem>infoRouter could not fetch Microsoft's signing keys from https://login.microsoftonline.com/.../openid-configuration. The server needs outbound HTTPS to this address: check the proxy and the firewall, and for Microsoft the directory (tenant) ID and the cloud.</Problem>
    <Detail>HTTP 400 Bad Request: AADSTS90002: Tenant '11111111-2222-3333-4444-555555555555' not found. Check to make sure you have the correct tenant ID and are signing into the correct cloud. Check with your subscription administrator, this may happen if there are no active subscriptions for the tenant.</Detail>
  </SocialSignInConnection>
</response>
```

| Element | Description |
|---------|-------------|
| `Provider` | `Microsoft` or `Google` |
| `Connected` | `true` when the server fetched the configuration and it has signing keys for `ExpectedIssuer` |
| `MetadataAddress` | Where the server fetched it: the address the proxy and firewall must let through |
| `ExpectedIssuer` | The issuer the tokens must carry: the tenant and cloud for Microsoft, `https://accounts.google.com` for Google |
| `Issuer` | The issuer the provider answered for; empty when nothing came back |
| `SigningKeyCount` | How many signing keys it published |
| `Problem` | Empty when connected; otherwise what to look at, in the user's language |
| `Detail` | Empty when connected; otherwise what the server was told, as the provider or the network said it (English): an HTTP status with the provider's own explanation, such as Microsoft's `AADSTS90002` for an unknown tenant, or a network error such as `No such host is known.` |

## Error Codes

| `errorCode` | When |
|---:|---|
| `4000` | the provider is not `Microsoft` or `Google`, the cloud is unknown, or for Microsoft there is no tenant (none given and none saved) or it is not a directory ID |
| `4010` | the ticket is expired or unknown, or there is no ticket at all |
| `4030` | the caller may not change application settings (administrators only) |

## Notes

- The configuration is fetched past the server's cache, within 20 seconds. Fetched well, it replaces the cached one, so sign-ins see a repaired connection at once instead of after the cache's retry interval.
- Checking does not need the provider to be switched on, nor a client ID: the keys do not depend on it.
- A wrong client ID is not something the check can see: the provider only says so when someone signs in.
