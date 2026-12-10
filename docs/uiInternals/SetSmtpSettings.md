---
search:
  exclude: true
---

# SetSmtpSettings API

**Available in:** infoRouter 9.0 and later

!!! warning "Internal API"
    Made for infoRouter's own user interface. It is not part of the public web API: there is no SOAP
    form and no promise of backward compatibility, and it may change or be removed in any release
    without notice. Do not use it in an integration.

Replaces the email settings and applies them at once, without restarting infoRouter. Then connects and signs in with them, sending nothing, and returns whether that worked. Administrators only; [GetSmtpSettings](GetSmtpSettings.md) reads them.

infoRouter sends its email in one of two ways (`sendMethod`):

- **Smtp** (the default): through an SMTP server, signing in with an account and password when one is set.
- **MicrosoftGraph** (since 9.0.318): through Microsoft Graph, as the mailbox of the system email address, with an app registration in the Microsoft 365 tenant. For tenants where SMTP sign-in with a password is switched off or blocked (`535 5.7.139`). See [Sending through Microsoft Graph](#sending-through-microsoft-graph).

## Endpoint

```
/api/UIInternals/SetSmtpSettings
```

## Methods

- **GET** `/api/UIInternals/SetSmtpSettings?authenticationTicket=...&systemEmailAddress=...&smtpServer=...&smtpServerPort=...&smtpSSL=...&smtpConnectionTimeout=...&smtpSendUserName=...&smtpSendPassword=...&technicalContactEmail=...&sendMethod=...&graphTenantId=...&graphClientId=...&graphClientSecret=...`
- **POST** `/api/UIInternals/SetSmtpSettings` (form data)

Prefer POST: a GET puts the password or the client secret in the address, where proxies and server logs can keep it.

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `authenticationTicket` | string | Yes | Authentication ticket obtained from `AuthenticateUser` |
| `systemEmailAddress` | string | Yes | The address infoRouter's email comes from. Must be a valid email address |
| `smtpServer` | string | Yes, for Smtp | The SMTP server's host name or IP address. With `MicrosoftGraph` it may be empty; one given is checked and kept |
| `smtpServerPort` | int | Yes, for Smtp | The SMTP server's port, 1 to 65535: usually 25, 587 (STARTTLS) or 465 (TLS from the start). With `MicrosoftGraph` and no `smtpServer` it is not checked |
| `smtpSSL` | bool | No | `true`: the connection must be encrypted, with TLS from the start on port 465 and STARTTLS on any other port. `false` (default): STARTTLS is used when the server offers it |
| `smtpConnectionTimeout` | int | Yes | Seconds to wait for the SMTP server, 1 to 600. With `MicrosoftGraph`, the seconds to wait for Microsoft, at least 30 |
| `smtpSendUserName` | string | No | The account to sign in with. Empty: infoRouter does not sign in, and the saved password is cleared |
| `smtpSendPassword` | string | No | The account's password. Empty or left out: the saved password is kept, as long as `smtpServer`, `smtpServerPort` and `smtpSendUserName` are the saved ones. When one of them changes, the password must be sent again |
| `technicalContactEmail` | string | No | Who receives the technical status reports. Empty: nobody. Otherwise a valid email address |
| `sendMethod` | string | No | `Smtp` (default when empty or left out) or `MicrosoftGraph`, in any case |
| `graphTenantId` | string | Yes, for MicrosoftGraph | The Microsoft 365 tenant: its directory (tenant) ID, a GUID, or one of its domain names, such as `contoso.onmicrosoft.com` |
| `graphClientId` | string | Yes, for MicrosoftGraph | The application (client) ID of the app registration, a GUID |
| `graphClientSecret` | string | Yes, for MicrosoftGraph | The app registration's client secret (its value, not its ID). Empty or left out: the saved secret is kept, as long as `graphTenantId` and `graphClientId` are the saved ones. When one of them changes, the secret must be sent again |

All settings are replaced. To change one, send the others as GetSmtpSettings returned them; leave `smtpSendPassword` and `graphClientSecret` empty to keep the password and the secret. The Microsoft Graph values are kept with `sendMethod=Smtp` too, so switching back and forth needs the secret only once. The saved password belongs to the saved server, port and user name: a call that changes one of them and sends no password is refused with `4000` and changes nothing. The text values are trimmed.

## Response

### Success Response
```xml
<response success="true" error="">
  <Connection>
    <Connected>true</Connected>
  </Connection>
</response>
```

The settings are saved and in use. `Connection` says whether infoRouter could connect and sign in with them:

| Element | Type | Description |
|---------|------|-------------|
| `Connected` | bool | `true`: the SMTP server answered, and accepted the sign-in when there was one. With `MicrosoftGraph`: infoRouter signed in to the tenant with the app registration, and it has the `Mail.Send` permission. No email was sent |
| `Error` | string | Why not; only when it did not |

An SMTP server that does not answer, or refuses the sign-in, does not stop the save:

```xml
<response success="true" error="">
  <Connection>
    <Connected>false</Connected>
    <Error>535: 5.7.139 Authentication unsuccessful</Error>
  </Connection>
</response>
```

### Error Response
```xml
<response success="false" error="[ErrorCode] Error message" errorCode="4000" />
```

| errorCode | When |
|-----------|------|
| 4000 | `systemEmailAddress` is not a valid email address |
| 4000 | `smtpServer` is empty, or not a host name or IP address |
| 4000 | `smtpServerPort` is not between 1 and 65535, or `smtpConnectionTimeout` not between 1 and 600 |
| 4000 | `technicalContactEmail` is neither empty nor a valid email address |
| 4000 | `sendMethod` is neither `Smtp` nor `MicrosoftGraph` |
| 4000 | `MicrosoftGraph`: `graphTenantId` is not a GUID or a domain name, or `graphClientId` is not a GUID |
| 4000 | `MicrosoftGraph`: no `graphClientSecret`, and none saved for this tenant and client ID |
| 4010 | No authentication ticket, or an invalid or expired one |
| 4030 | The user is not allowed to change application settings |

Nothing is changed when the call fails.

## Required Permissions

The `UpdateApplicationSettingsAndPolicies` administrative right (system administrators), the same as the other application settings APIs.

## Example

### Request (POST)
```
POST /api/UIInternals/SetSmtpSettings HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&systemEmailAddress=inforouter%40example.com&smtpServer=smtp.office365.com&smtpServerPort=587&smtpSSL=true&smtpConnectionTimeout=20&smtpSendUserName=inforouter%40example.com&smtpSendPassword=&technicalContactEmail=it%40example.com
```

### Request (POST), through Microsoft Graph
```
POST /api/UIInternals/SetSmtpSettings HTTP/1.1
Content-Type: application/x-www-form-urlencoded

authenticationTicket=abc123&systemEmailAddress=inforouter%40contoso.com&smtpServer=&smtpServerPort=0&smtpConnectionTimeout=60&smtpSendUserName=&technicalContactEmail=it%40contoso.com&sendMethod=MicrosoftGraph&graphTenantId=contoso.onmicrosoft.com&graphClientId=5f0c7a39-3a52-4c7e-9a7e-2f1c2a6d9b11&graphClientSecret=...
```

## Sending through Microsoft Graph

Microsoft is switching off SMTP sign-in with a mailbox password (basic authentication) in Microsoft 365, and Conditional Access or sign-in risk can block it for one server while it still works elsewhere. With `sendMethod=MicrosoftGraph` infoRouter signs in as an application instead, with a client secret, and sends through Microsoft Graph's `sendMail`. No mailbox password is used.

A Microsoft 365 administrator sets it up once, in the Microsoft Entra admin center:

1. **App registrations** > **New registration**. Any name, such as "infoRouter Mailer"; single tenant; no redirect URI.
2. Note the **Application (client) ID** and the **Directory (tenant) ID** on its overview page: they are `graphClientId` and `graphTenantId`.
3. **API permissions** > **Add a permission** > **Microsoft Graph** > **Application permissions** > **Mail.Send**, then **Grant admin consent**.
4. **Certificates & secrets** > **New client secret**. Copy its **Value** at once (it is shown only then): it is `graphClientSecret`. Note when it expires; infoRouter stops sending then until a new one is saved.
5. The system email address must be a mailbox (a user or shared mailbox) in that tenant. Mail.Send lets the app send as any mailbox in the tenant; to limit it to infoRouter's mailbox, an Exchange administrator adds an application access policy (`New-ApplicationAccessPolicy -AccessRight RestrictAccess`) or an RBAC for Applications role assignment.

Then call SetSmtpSettings with `sendMethod=MicrosoftGraph`. `Connected` is `true` when the sign-in works and the app has Mail.Send; whether the app may send as the mailbox shows only at the first email, in the error log if it may not.

How it sends:

- Email goes out as the system email address's mailbox, and a copy is kept in its Sent Items. Email a user sends from infoRouter (SendEmail) still comes from the mailbox, with the user as Reply-To, so answers reach the user.
- One message, with its attachments, can be at most 4 MB as Microsoft Graph takes it (about 2 MB of attachments, since they are encoded twice). A larger one is set aside in the mail queue's Exceptions folder.
- When Microsoft refuses the sign-in (a wrong or expired secret, a removed permission, an unknown mailbox), no email is set aside: all of it stays queued, the reason goes to the error log, and it is sent once the settings are corrected. When Microsoft 365 is busy, the rest waits for the next run of the email job.

## Notes

- The settings are saved to `config\smtp-setting.json` in infoRouter's application folder, the password and the client secret encrypted, and email sent from then on uses them.
- infoRouter queues its email in a folder named after the system email address. When the address changes, email still queued under the previous one is moved to the new address's folder by the next run of the email job, and sent with the new settings. Email that failed before stays in the previous address's Exceptions folder.
- To change the file by hand instead, edit it and call [FlushApplicationCache](FlushApplicationCache.md); infoRouter reads it again without a restart. A password or client secret typed into the file in plain text is encrypted in the file when infoRouter reads it. The file's Microsoft Graph values are `SendMethod`, `GraphTenantId`, `GraphClientId` and `GraphClientSecret`.
- Secrets are encrypted with the installation's own key (AES-256-GCM, `/Crypto2:...`), kept in the database, so a copy of the config folder alone does not reveal them and servers sharing one database share the key. A secret in the form earlier versions wrote (`/Crypto:...`, the same key at every installation) is still read and is rewritten with the installation key when infoRouter reads the file. Since 9.0.322.
- [GetApplicationParameters](../getApplicationParameters.md) shows the new values at once.
