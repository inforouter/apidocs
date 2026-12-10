---
search:
  exclude: true
---

# GetSignOnSettings API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Returns the sign-on settings in effect: the external authentication authorities, the OpenID Connect providers, the account sysadmin's password is also checked against, the trusted LDAP account, whether a temporary sysadmin password is set, and how a signed-in session behaves. Secrets are never returned: a client secret only masked, the temporary password not at all. Administrators only. Read-only: the settings are changed in their file (see Notes).

## Endpoint

```
/api/UIInternals/GetSignOnSettings
```

## Methods

- **GET** `/api/UIInternals/GetSignOnSettings?authenticationTicket=...`
- **POST** `/api/UIInternals/GetSignOnSettings` (form data)

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |

## Response

### Success Response
```xml
<response success="true" error="">
  <SignOnSettings>
    <AuthenticationAuthorities>
      <AuthenticationAuthority Name="LDAP1" Url="http://ldap-gw:8080/IRExternalAuthSrv.asmx" />
    </AuthenticationAuthorities>
    <OidcProviders>
      <OidcProvider Name="auth0" DisplayName="Sign in with Auth0" Authority="https://dev-x.us.auth0.com"
                    ClientId="MiykO4tiD6Ya" ClientSecretSet="true"
                    Scopes="openid profile email" UsernameClaim="preferred_username"
                    UsePkce="false" GetClaimsFromUserInfoEndpoint="true" />
    </OidcProviders>
    <SysadminCheckAccount>admin@LDAP1</SysadminCheckAccount>
    <TrustedLDAPAccount>svc-tickets@LDAP1</TrustedLDAPAccount>
    <TrustedLDAPAccountAddresses>
      <Address>10.1.2.3</Address>
    </TrustedLDAPAccountAddresses>
    <WindowsNameMatchingDomains />
    <SysadminTempPasswordSet>false</SysadminTempPasswordSet>
    <Session>
      <ProfileExpirationTime>30</ProfileExpirationTime>
      <OfficeEditExpirationTimeOffsetInHours>48</OfficeEditExpirationTimeOffsetInHours>
      <DavExpirationTimeOffsetInDays>30</DavExpirationTimeOffsetInDays>
      <HttpOnlyCookies>true</HttpOnlyCookies>
      <ShareTicketWithCustomPageAndForms>false</ShareTicketWithCustomPageAndForms>
      <StrictTransportSecurity>false</StrictTransportSecurity>
    </Session>
    <Warnings />
  </SignOnSettings>
</response>
```

| Element | Description |
|---------|-------------|
| `AuthenticationAuthorities` | The external authentication services. A user whose authentication source is an authority's `Name` signs in through the service at its `Url`. |
| `OidcProviders` | The OpenID Connect providers the sign-in page offers (see [GetSignInOptions](GetSignInOptions.md)). The client secret is not returned, not even masked: `ClientSecretSet` says whether there is one. `Scopes` is space separated. The callback address registered with the provider is `/oidc/callback/{Name}`. A sign-in is matched to the infoRouter account holding the address in the provider's `email` claim, or, without one, its `upn` claim (Entra ID, AD FS), so `Scopes` should include `email`. `UsernameClaim` is kept in the file but no longer read: a user name, even one with an `@`, is never taken for an address, because many providers let users choose it. |
| `SysadminCheckAccount` | `user@authority` (`authority\user` is read as the same account). When set, sysadmin signs in on the sign-in page with that account's password, checked by that authority; sysadmin's own infoRouter password is then not accepted. Empty: not used. |
| `TrustedLDAPAccount` | `user@authority` (or `authority\user`). [CreateTicketforUser](../CreateTicketforUser.md) callers sign in with this account's password. Empty: not used. |
| `TrustedLDAPAccountAddresses` | The addresses [CreateTicketforUser](../CreateTicketforUser.md) is accepted from, one `Address` each: an IP address or a network in CIDR form (`192.168.5.0/24`). Empty: only from the server itself. An entry that is neither is not used and is named in `Warnings`. |
| `WindowsNameMatchingDomains` | The Windows domains whose users, signed in by Windows authentication as `DOMAIN\name`, may use the infoRouter account (authentication source `INFOROUTER`) of the same name; one `Domain` each, the NetBIOS name as Windows writes it (`ACME`, not `acme.local`). Empty: only the server's own, its computer name (its local accounts) and the domain it is joined to. `*`: any domain, as up to 9.0.321. An account whose source is a domain is matched only from that domain, whatever this says. New in 9.0.322 |
| `SysadminTempPasswordSet` | Whether a temporary password is set for sysadmin. It is stored only as a salted hash and cannot be read back. |
| `Session` | How a signed-in session behaves; see Session below. |
| `Warnings` | Entries in the file that are not in use (a provider without a ClientId, a name listed twice, ...), and accounts naming an authority that is not listed. Empty when all is in use. |
| `SettingsProblem` | Present only when the file could not be read at all. Only infoRouter passwords are accepted until it is corrected. |

!!! danger "Risk to accept: passwords reach an external authentication service in clear text"

    A user whose authentication source is an authority types their directory (Windows/LDAP) password into
    infoRouter, and infoRouter sends that name and password to the service at the authority's `Url`.

    **When the `Url` starts with `http://` and the service is on another machine, every such password crosses
    the network unencrypted.** Anyone who can listen on that network segment can read the directory passwords
    of the people signing in.

    - **Recommended:** install the service on the infoRouter server itself and address it as `localhost`, or
      give it an `https://` address with a certificate the infoRouter server trusts.
    - **If neither is possible** (no certificate, or nobody to renew it before it expires), `http://` to another
      internal server works, and infoRouter does not refuse it. The organization then accepts that directory
      passwords travel in clear text between the two servers, and must keep both on a network only trusted
      machines can reach.
    - The service answers anyone who can reach its address. Allow only the infoRouter server to connect to it
      (firewall rule).
    - Where the directory offers OpenID Connect (Entra ID, AD FS and others), an `OidcProviders` entry signs
      people in without any password reaching infoRouter.

### Session

| Element | Default | Description |
|---------|---------|-------------|
| `ProfileExpirationTime` | `30` | Minutes of inactivity before a session expires, 5 to 240. |
| `OfficeEditExpirationTimeOffsetInHours` | `48` | Extra hours a session opened for editing in Microsoft Office lasts, 1 to 240. |
| `DavExpirationTimeOffsetInDays` | `30` | Days a WebDAV session lasts, 1 to 365. |
| `HttpOnlyCookies` | `true` | The `ticket` cookie is hidden from page scripts, so injected code cannot steal a session. `false` is logged as a warning. |
| `ShareTicketWithCustomPageAndForms` | `false` | The user's session ticket is written into custom pages and forms, for their scripts to call the API with. |
| `StrictTransportSecurity` | `false` | Answers over HTTPS carry `Strict-Transport-Security: max-age=31536000` (HSTS): a browser that has seen it refuses plain HTTP for the server's host name for a year, on every port. Turn it on only when everything served under that host name is on HTTPS with a certificate browsers trust. Never sent over plain HTTP. Applies without a restart. |

A number outside its range is brought inside it, with a warning in `Warnings`. The values are those in effect. `Session` may also hold elements for compatibility switches support turns on for a particular integration; each appears only while it is on, and its being on is listed in `Warnings`.

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4030" />
```

| errorCode | When |
|-----------|------|
| 4010 | No authentication ticket, or an invalid or expired one |
| 4030 | The user is not allowed to change application settings |

## Required Permissions

The `UpdateApplicationSettingsAndPolicies` administrative right (system administrators), the same as the other application settings APIs.

## Example

### Request (POST)
```
POST /api/UIInternals/GetSignOnSettings HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123
```

## Notes

- The settings are kept in their own file, `config\signon-setting.json` in infoRouter's application folder, not in `appsettings.json`:

  ```json
  {
    "AuthenticationAuthorities": [ { "Name": "LDAP1", "Url": "http://ldap-gw:8080/IRExternalAuthSrv.asmx" } ],
    "OidcProviders": [ { "Name": "auth0", "DisplayName": "Sign in with Auth0", "Authority": "https://dev-x.us.auth0.com",
                         "ClientId": "...", "ClientSecret": "...", "Scopes": [ "openid", "profile", "email" ],
                         "UsernameClaim": "preferred_username", "UsePkce": false, "GetClaimsFromUserInfoEndpoint": true } ],
    "SysadminCheckAccount": "admin@LDAP1",
    "TrustedLDAPAccount": "svc-tickets@LDAP1",
    "TrustedLDAPAccountAddresses": [ "10.1.2.3" ],
    "WindowsNameMatchingDomains": [ "ACME" ],
    "SysadminTempPassword": "...",
    "Session": { "ProfileExpirationTime": 30, "OfficeEditExpirationTimeOffsetInHours": 48, "DavExpirationTimeOffsetInDays": 30,
                 "HttpOnlyCookies": true, "ShareTicketWithCustomPageAndForms": false,
                 "StrictTransportSecurity": false }
  }
  ```

  Without the file only infoRouter's own passwords are accepted, and the session values are the defaults. Any value of the `Session` section may be left out. An authority may also be written the 8.7 way, `AuthorityName` and `AuthorityUrl`.
- While `SysadminCheckAccount` is set, sysadmin's own infoRouter password is not accepted on the sign-in page: only the check account's password is (and the temporary password). An account whose authority is not listed therefore shuts sysadmin's password sign-in; `Warnings` names it.
- A `ClientSecret` typed into the file in plain text is encrypted in the file, and a `SysadminTempPassword` typed in plain text is replaced by its salted hash, when infoRouter reads it.
- Secrets are encrypted with the installation's own key (AES-256-GCM, `/Crypto2:...`), kept in the database, so a copy of the config folder alone does not reveal them and servers sharing one database share the key. A secret in the form earlier versions wrote (`/Crypto:...`, the same key at every installation) is still read and is rewritten with the installation key when infoRouter reads the file. Since 9.0.322.
- Edit the file and call [FlushApplicationCache](FlushApplicationCache.md) to apply a change without a restart. OpenID Connect providers follow too: a new one can be signed in with at once, a changed one uses its new settings from its next sign-in, a removed one is no longer offered.
- Every sign-in with the temporary password is written to the error log, unless it is also sysadmin's own password. Remove `SysadminTempPassword` from the file once it is no longer needed.
- `TrustedLDAPAccountAddresses` is new in 9.0.300 and is not in an upgraded file: after an upgrade from 8.7, CreateTicketforUser is accepted only from the server itself until the calling application's address is added.
- `WindowsNameMatchingDomains` is new in 9.0.322. Before it, `ANYDOMAIN\sysadmin` signed in by Windows authentication was the infoRouter `sysadmin` account, from any domain. A site whose Windows users sign in to infoRouter accounts from a domain the server is not joined to must list that domain; until then those users are refused and continue as guests.
- infoRouter 8.7 kept the authorities, `TrustedLDAPAccount`, `SysadminCheckAccount`, `SysadminTempPassword` and the session values in `web.config`; the upgrade to 9.0 moves them to this file. An 8.7 `web.config` without `httpOnlyCookies` gets `true`.
- [GetSignInOptions](GetSignInOptions.md) returns the provider and authority names to everyone, and [GetApplicationParameters](../getApplicationParameters.md) the authority names to administrators.
