# ForgotPasswordByUserName API

**Available in:** infoRouter 8.7 and 9.x

Initiates the self-service password-reset flow for the infoRouter user with the specified login name. The server generates a one-time reset token and sends a password-reset email to the address registered on that account. The token is then used with `ChangePasswordUsingSecretText` to set a new password.

This is the login-name variant of `ForgotPassword`. Use it when the user knows their user name but not the email address associated with their account, or when the calling application works with user names rather than email addresses.

No authentication ticket is required.

## Endpoint

```
/srv.asmx/ForgotPasswordByUserName
```

## Methods

- **GET** `/srv.asmx/ForgotPasswordByUserName?userName=...`
- **POST** `/srv.asmx/ForgotPasswordByUserName` (form data)
- **SOAP** Action: `http://tempuri.org/ForgotPasswordByUserName`

## Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `userName` | string | Yes | The infoRouter login name of the user requesting a password reset. Must not be empty. |

> **Note:** This method does not require an `authenticationTicket`.

## Response

### Success Response

```xml
<root success="true" />
```

### Error Response

```xml
<root success="false" error="Error message" />
```

## Required Permissions

- No authentication required.
- The SMTP email service must be configured in the application settings for the email to be delivered.

## Example

### Request (GET)

```
GET /srv.asmx/ForgotPasswordByUserName?userName=jsmith HTTP/1.1
Host: server.example.com
```

### Request (POST)

```
POST /srv.asmx/ForgotPasswordByUserName HTTP/1.1
Content-Type: application/x-www-form-urlencoded

userName=jsmith
```

### Request (SOAP 1.1)

```xml
POST /srv.asmx HTTP/1.1
Content-Type: text/xml; charset=utf-8
SOAPAction: "http://tempuri.org/ForgotPasswordByUserName"

<?xml version="1.0" encoding="utf-8"?>
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <ForgotPasswordByUserName xmlns="http://tempuri.org/">
      <userName>jsmith</userName>
    </ForgotPasswordByUserName>
  </soap:Body>
</soap:Envelope>
```

## Password Reset Flow

Once the API returns success, the user receives an email at their registered address containing a reset link in the form:

```
https://yourserver/inforouter-doclib/#/login?user=jsmith&code=3f2a1b4c-5d6e-7f8a-9b0c-1d2e3f4a5b6c
```

The link opens the sign-in page of the document library; the user name and the code in it are URL-escaped. The mail
also shows the code itself, labelled ("Reset code: ..."), for the user to paste into the page's "I already have a
code" form. The code is valid for one hour.

The code (a GUID) and the user name are then passed to `ChangePasswordUsingSecretText` together with the desired new
password to complete the reset.

Since 9.0.321. Before, the link named `resetpassword.aspx?username=...&secretText=...`, a page of the earlier user
interface that 9.0 does not serve, and only the English mail showed the code. A customised `ResetPassword` template
can use `<%=ResetPasswordLink%>`, `<%=ResetCode%>` (the code alone) and `<%=Password%>` (the labelled line; for an
account of an external authentication source, the notice that the account is managed there).

## JavaScript

Every call answers XML with HTTP 200, success or not, so `success` is the thing to branch on and
`errorCode` is the number to report. `call` below is used by the sample on every page.

```javascript
async function call(action, params) {
  const response = await fetch(`/srv.asmx/${action}?${new URLSearchParams(params)}`);
  const root = new DOMParser()
    .parseFromString(await response.text(), 'text/xml')
    .documentElement;

  if (root.getAttribute('success') !== 'true') {
    throw new Error(`${root.getAttribute('errorCode')}: ${root.getAttribute('error')}`);
  }
  return root;
}
```

The same round trip started from the user name rather than the address; the secret still goes to the
address on the account.

```javascript
await call('ForgotPasswordByUserName', { userName: 'jsmith' });
```

## Notes

- **Token expiry:** The reset token is valid for **1 hour** from the time the email is sent. After expiry, it cannot be used and a new reset must be initiated.
- **Single account:** Because `userName` is unique in infoRouter, exactly one account is processed per call -" unlike `ForgotPassword` which may match multiple accounts sharing the same email address.
- **External-auth users:** For accounts managed by an external authentication source (Windows/NTLM, LDAP, Active Directory), no reset token is generated. Instead, the user receives an informational email stating their account is externally managed and they should contact their administrator.
- **Users who sign in with Google or Microsoft (9.0.321 and later):** a user linked to a Google or Microsoft account (see [GetUserSocialSignInLinks](GetUserSocialSignInLinks.md)) is sent no reset token: passwords do not apply to them. The mail tells them to sign in with the provider, or to ask their administrator. An administrator who removes the link ([RemoveUserSocialSignInLink](RemoveUserSocialSignInLink.md)) makes the password resettable again.
- **Empty user name rejected:** Passing an empty or blank `userName` returns an error immediately without any database lookup.
- **The answer is the same whether or not there is such a user.** The call answers success for any user name that is not empty, and a mail goes out only if an account has it. Tell the person "if there is an account, a mail is on its way"; the answer cannot tell you more, and that is the point: it does not say which names are users'.
- **A user is sent at most 3 reset mails an hour.** Each mail carries a new token that replaces the one before. Further requests within the hour are answered success and send nothing, so the last token mailed stays valid for its hour. The count is kept by each server on its own.
- **A mail that could not be prepared is not reported to the caller.** It is written to the server's error log.
- **Email format and language:** The reset email is sent in the user's preferred format (HTML or plain text) and in the user's preferred language, both taken from the user's profile settings.
- **Alternative:** Use `ForgotPassword` to initiate a reset by registered email address instead of login name.

## Related APIs

- [ForgotPassword](ForgotPassword.md) - Initiate password reset by the user's registered email address
- [ChangePasswordUsingSecretText](ChangePasswordUsingSecretText.md) - Complete the reset by submitting the token and new password

## Error Codes

The `errorCode` values this operation returns, checked against a running server:

| `errorCode` | When |
|---:|---|
| `4000` | `userName` is empty |


| Error | Description |
|-------|-------------|
| `User name field cannot be empty.` | The `userName` parameter was empty or not supplied |
